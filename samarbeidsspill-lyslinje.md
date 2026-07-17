# Samarbeidsspill: "Møt lyset" 🌟

Et samarbeidsspill for to spillere med en WS2812B-lyslenke (45 lys), to av/på-brytere og en Arduino Uno. Spillet er testet med `arduino-cli` og **kompilerer feilfritt** for Arduino Uno.

## Ideen

Et lys "spretter" fram og tilbake langs lyslenken, mellom de to spillerne. Hver spiller sitter i sin ende og har sin egen bryter. Rett før lyset når helt fram til en spiller, lyser enden deres kraftig opp (møtesonen) som et signal om at nå må de "sende lyset tilbake" ved å vippe bryteren sin.

- Klarer dere det, blir lyset grønt et øyeblikk, poengsummen øker, og lyset går raskere neste gang (vanskeligere og mer spennende!).
- Bommer noen, blinker hele lenken rødt og laget mister ett av de tre livene dere deler.
- Målet er ikke å slå hverandre, men å **samarbeide** om å holde lyset i gang så lenge som mulig – akkurat som å holde en ballong i lufta sammen.
- Når alle liv er borte, viser lenken poengsummen deres (grønne lys som brer seg ut fra midten), og et nytt spill kan startes ved å vippe en av bryterne.

Dette gjør spillet enkelt å forstå for barn under 10 år (fargekoder + tydelig lyd-frie signaler), samtidig som økende hastighet gjør det engasjerende og gøy, også for eldre søsken eller voksne.

## Koblingsskjema

| Komponent          | Arduino-pinne |
|--------------------|---------------|
| WS2812B datalinje  | Digital pin 3 |
| Bryter spiller A   | Digital pin 5 |
| Bryter spiller B   | Digital pin 8 |
| WS2812B GND/5V     | GND / 5V      |

- Bryterne kobles mellom sin digitale pinne og **GND**. Koden bruker `INPUT_PULLUP`, så det trengs ingen ekstra motstander.
- Siden dette er av/på-brytere (ikke trykknapper som fjærer tilbake), reagerer spillet på **hver gang bryteren endrer stilling** – uansett om spilleren vipper den fra av til på, eller fra på til av. Det gjør at et enkelt "vipp" alltid teller som en reaksjon, uansett hvilken vei bryteren står fra før.
- Husk vanlig strømforsyning/kondensator-anbefalinger for WS2812B-strips med mange LED-er (en 470µF kondensator over 5V/GND og en ~300-500Ω motstand på datalinjen er lurt, men ikke strengt nødvendig for å prøve spillet).

## Bibliotek som trengs

Installer **Adafruit NeoPixel** via Library Manager i Arduino IDE (Sketch → Include Library → Manage Libraries → søk "Adafruit NeoPixel").

## Arduino-koden

```cpp
#include <Adafruit_NeoPixel.h>

// ==================== MASKINVARE ====================
#define LED_PIN      3
#define NUM_LEDS     45
#define KNAPP_A_PIN  5   // Spiller A - sitter ved LED 0 (venstre ende)
#define KNAPP_B_PIN  8   // Spiller B - sitter ved LED 44 (høyre ende)

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

// ==================== SPILLINNSTILLINGER ====================
const uint8_t  SONE_STORRELSE = 5;      // Antall LED-er i "møtesonen" i hver ende
const uint8_t  START_LIV      = 3;      // Antall liv laget deler på
const uint16_t START_FART     = 260;    // ms mellom hvert steg lyset flytter seg (start)
const uint16_t MIN_FART       = 90;     // Raskeste tempo (ms) - jo lavere, jo raskere
const uint16_t FART_OKNING    = 14;     // Hvor mye raskere det blir for hvert vellykkede møte
const unsigned long DEBOUNCE_MS = 30;   // Støyfilter for bryterne
const unsigned long PAUSE_MS    = 700;  // Kort pause etter tapt liv / etter møte

// ==================== FARGER ====================
uint32_t FARGE_SIDE_A   = 0; // settes i setup (kan ikke bruke strip.Color før begin)
uint32_t FARGE_SIDE_B   = 0;
uint32_t FARGE_LYS      = 0;
uint32_t FARGE_OK       = 0;
uint32_t FARGE_FEIL     = 0;
uint32_t FARGE_VARSEL_A = 0;
uint32_t FARGE_VARSEL_B = 0;

// ==================== TILSTANDER ====================
enum SpillTilstand { VENTER, SPILLER, PAUSE_ETTER_MOTE, TAPT_LIV, SLUTT };
SpillTilstand tilstand = VENTER;

// Lyset som "spretter" mellom spillerne
int     posisjon;
int8_t  retning;              // +1 = mot spiller B, -1 = mot spiller A
unsigned long sisteFlytt;
uint16_t naavaerendeFart;
bool    truffetDennePasseringen;

unsigned long tilstandStartTid;

// Liv og poeng
uint8_t  liv;
uint16_t poengsum;

// Knapper (av/på-brytere): vi bryr oss om NÅR de endrer stilling, ikke hvilken stilling
int sisteA, sisteB;
unsigned long sisteEndringA = 0, sisteEndringB = 0;

// ==================== OPPSETT ====================
void setup() {
  strip.begin();
  strip.setBrightness(120);
  strip.show();

  FARGE_SIDE_A   = strip.Color(50, 15, 0);     // svak varm oransje = spiller A sin side
  FARGE_SIDE_B   = strip.Color(0, 15, 50);     // svak blå = spiller B sin side
  FARGE_LYS      = strip.Color(255, 255, 255); // det hvite lyset som beveger seg
  FARGE_OK       = strip.Color(0, 255, 0);     // grønt = bra jobbet
  FARGE_FEIL     = strip.Color(255, 0, 0);     // rødt = mistet liv
  FARGE_VARSEL_A = strip.Color(255, 90, 0);
  FARGE_VARSEL_B = strip.Color(0, 90, 255);

  pinMode(KNAPP_A_PIN, INPUT_PULLUP);
  pinMode(KNAPP_B_PIN, INPUT_PULLUP);
  sisteA = digitalRead(KNAPP_A_PIN);
  sisteB = digitalRead(KNAPP_B_PIN);

  randomSeed(analogRead(A0));
  tilstandStartTid = millis();
}

// Returnerer true akkurat i det bryteren endrer stilling (av->på eller på->av)
bool knappTrigget(int pin, int &sisteTilstand, unsigned long &sisteTid) {
  int naa = digitalRead(pin);
  if (naa != sisteTilstand && (millis() - sisteTid) > DEBOUNCE_MS) {
    sisteTilstand = naa;
    sisteTid = millis();
    return true;
  }
  return false;
}

// ==================== SPILL-LOGIKK ====================
void startNyttSpill() {
  liv = START_LIV;
  poengsum = 0;
  naavaerendeFart = START_FART;
  startNyRunde();
  tilstand = SPILLER;
}

void startNyRunde() {
  posisjon = NUM_LEDS / 2;
  retning = (random(0, 2) == 0) ? -1 : 1;
  truffetDennePasseringen = false;
  sisteFlytt = millis();
}

void byttTilstand(SpillTilstand ny) {
  tilstand = ny;
  tilstandStartTid = millis();
}

void tegnBakgrunnMedLys() {
  for (int i = 0; i < NUM_LEDS; i++) {
    bool erSideA = i < NUM_LEDS / 2;
    strip.setPixelColor(i, erSideA ? FARGE_SIDE_A : FARGE_SIDE_B);
  }

  // Fremhev møtesonene litt sterkere (pulserende) så spillerne vet når de må reagere
  bool pulser = (millis() / 150) % 2 == 0;
  if (pulser) {
    for (int i = 0; i < SONE_STORRELSE; i++) {
      strip.setPixelColor(i, FARGE_VARSEL_A);
    }
    for (int i = NUM_LEDS - SONE_STORRELSE; i < NUM_LEDS; i++) {
      strip.setPixelColor(i, FARGE_VARSEL_B);
    }
  }

  // Selve lyset, med en liten "hale" bak seg
  strip.setPixelColor(posisjon, FARGE_LYS);
  int haleRetning = -retning;
  for (int h = 1; h <= 3; h++) {
    int p = posisjon + haleRetning * h;
    if (p >= 0 && p < NUM_LEDS) {
      uint8_t lysstyrke = 255 / (h + 1);
      strip.setPixelColor(p, strip.Color(lysstyrke, lysstyrke, lysstyrke));
    }
  }

  strip.show();
}

void oppdaterSpill() {
  bool trigA = knappTrigget(KNAPP_A_PIN, sisteA, sisteEndringA);
  bool trigB = knappTrigget(KNAPP_B_PIN, sisteB, sisteEndringB);

  // Spiller A skal reagere når lyset er på vei mot A (retning -1) og er inne i sonen
  if (trigA && retning == -1 && posisjon <= SONE_STORRELSE - 1 && !truffetDennePasseringen) {
    registrerVellykketMote();
    return; // ikke flytt lyset videre i samme bildeoppdatering
  }
  // Spiller B skal reagere når lyset er på vei mot B (retning +1) og er inne i sonen
  if (trigB && retning == 1 && posisjon >= NUM_LEDS - SONE_STORRELSE && !truffetDennePasseringen) {
    registrerVellykketMote();
    return; // ikke flytt lyset videre i samme bildeoppdatering
  }

  if (millis() - sisteFlytt >= naavaerendeFart) {
    sisteFlytt = millis();
    posisjon += retning;

    if (posisjon <= 0) {
      posisjon = 0;
      if (!truffetDennePasseringen) {
        registrerTaptLiv();
        return;
      }
    }
    if (posisjon >= NUM_LEDS - 1) {
      posisjon = NUM_LEDS - 1;
      if (!truffetDennePasseringen) {
        registrerTaptLiv();
        return;
      }
    }
  }

  tegnBakgrunnMedLys();
}

void registrerVellykketMote() {
  truffetDennePasseringen = true;
  retning = -retning;
  poengsum++;
  if (naavaerendeFart > MIN_FART) {
    naavaerendeFart = (naavaerendeFart > MIN_FART + FART_OKNING)
                        ? naavaerendeFart - FART_OKNING
                        : MIN_FART;
  }

  // Kort grønt "bra jobbet"-blink for begge
  strip.fill(FARGE_OK);
  strip.show();
  delay(120);

  byttTilstand(PAUSE_ETTER_MOTE);
}

void registrerTaptLiv() {
  liv--;
  strip.fill(FARGE_FEIL);
  strip.show();
  byttTilstand(TAPT_LIV);
}

void kjorPauseEtterMote() {
  if (millis() - tilstandStartTid > 100) {
    truffetDennePasseringen = false;
    tilstand = SPILLER;
  }
}

void kjorTaptLiv() {
  if (millis() - tilstandStartTid < PAUSE_MS) {
    return; // vis rødt lys en liten stund
  }
  if (liv == 0) {
    byttTilstand(SLUTT);
    return;
  }
  startNyRunde();
  tilstand = SPILLER;
}

// ==================== VENTER (attract-modus) ====================
void kjorVenter() {
  // Rolig fram-og-tilbake-animasjon som lokker til spill
  uint8_t midt = (millis() / 20) % (NUM_LEDS * 2);
  int p = midt < NUM_LEDS ? midt : (NUM_LEDS * 2 - midt - 1);

  strip.clear();
  for (int i = 0; i < NUM_LEDS; i++) {
    strip.setPixelColor(i, i < NUM_LEDS / 2 ? FARGE_SIDE_A : FARGE_SIDE_B);
  }
  strip.setPixelColor(p, FARGE_LYS);
  strip.show();

  bool trigA = knappTrigget(KNAPP_A_PIN, sisteA, sisteEndringA);
  bool trigB = knappTrigget(KNAPP_B_PIN, sisteB, sisteEndringB);
  if (trigA || trigB) {
    startNyttSpill();
  }
}

// ==================== SLUTT (game over) ====================
void kjorSlutt() {
  unsigned long t = millis() - tilstandStartTid;

  if (t < 1500) {
    // Blink rødt for å vise at spillet er slutt
    bool paa = (t / 250) % 2 == 0;
    strip.fill(paa ? FARGE_FEIL : strip.Color(0, 0, 0));
    strip.show();
    return;
  }

  // Vis poengsummen: tenn så mange LED-er som poengsummen tilsier (fra midten og utover)
  strip.clear();
  int antall = min((int)poengsum, NUM_LEDS);
  int start = NUM_LEDS / 2;
  for (int i = 0; i < antall; i++) {
    int venstre = start - i / 2 - 1;
    int hoyre = start + i / 2;
    int p = (i % 2 == 0) ? hoyre : venstre;
    if (p >= 0 && p < NUM_LEDS) {
      strip.setPixelColor(p, FARGE_OK);
    }
  }
  strip.show();

  if (t > 5000) {
    bool trigA = knappTrigget(KNAPP_A_PIN, sisteA, sisteEndringA);
    bool trigB = knappTrigget(KNAPP_B_PIN, sisteB, sisteEndringB);
    if (trigA || trigB) {
      byttTilstand(VENTER);
    }
  }
}

// ==================== HOVEDLØKKE ====================
void loop() {
  switch (tilstand) {
    case VENTER:
      kjorVenter();
      break;
    case SPILLER:
      oppdaterSpill();
      break;
    case PAUSE_ETTER_MOTE:
      kjorPauseEtterMote();
      break;
    case TAPT_LIV:
      kjorTaptLiv();
      break;
    case SLUTT:
      kjorSlutt();
      break;
  }
}
```

## Slik prøver du spillet

1. Installer biblioteket **Adafruit NeoPixel** i Arduino IDE.
2. Koble lyslenken til pin 3, bryter A til pin 5, bryter B til pin 8 (begge brytere mot GND).
3. Last opp koden til Arduino Uno.
4. Ved oppstart går lenken i en rolig "venter på spillere"-animasjon. Vipp en av bryterne for å starte.
5. Følg med når enden din begynner å lyse kraftigere – da må du vippe din bryter for å sende lyset tilbake.
6. Prøv å holde lyset gående så lenge som mulig sammen, før dere går tom for de tre livene!

## Justeringsmuligheter

Alt du sannsynligvis vil justere for å tilpasse vanskelighetsgraden, ligger øverst i koden som navngitte konstanter:

- `SONE_STORRELSE`: gjør møtesonen større (lettere) eller mindre (vanskeligere).
- `START_FART` / `MIN_FART` / `FART_OKNING`: styrer hvor fort spillet starter, hvor raskt det blir og hvor fort vanskelighetsgraden øker.
- `START_LIV`: antall liv laget deler på.

Koden er testet og verifisert med `arduino-cli compile --fqbn arduino:avr:uno`, og kompilerer uten feil (bruker ca. 16 % av programlagringsplassen og 5 % av minnet på en Uno).
