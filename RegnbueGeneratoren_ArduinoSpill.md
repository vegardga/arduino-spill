# Regnbue-Generatoren 🌈 (Et Samarbeidsspill for Arduino Uno)

Dette er et engasjerende, fargerikt og morsomt samarbeidsspill spesielt designet for to spillere. Spillet er utviklet for å være enkelt å forstå, fysisk aktivt og kjempegøy for barn under 10 år, samtidig som det krever kommunikasjon og rytme framfor bare vill knappetrykking.

---

## 🎮 Spillets Konsept

Spillerne sitter i hver sin ende av en **45-leds WS2812B-lyslenke**.

- **Spiller A** sitter ved LED-lys 0 og har en knapp koblet til **Pin 5**.
- **Spiller B** sitter ved LED-lys 44 og har en knapp koblet til **Pin 8**.

Midt på lyslenken (ved LED-lys 22) svinner det en **energikjerne**. Målet er å samarbeide om å lade opp energikjernen slik at den vokser og fyller hele lyslenken!

### Spillets Regler og Mekanikker:

1. **Start Motoren! 🚀**
   Når spillet slås på, pulserer endene i spillernes farger (Turkis og Magenta). For å starte spillet må begge spillerne trykke på knappene sine **samtidig**. Da utløses en hvit startbølge som møtes i midten!

2. **Skyt Energidråper! 💧**
   Når spillet er i gang, kan spillerne skyte energidråper mot midten ved å trykke på knappen sin.
   - Spiller A skyter **turkise dråper** som reiser fra venstre mot høyre.
   - Spiller B skyter **rosa/magenta dråper** som reiser fra høyre mot venstre.
   - Når en dråpe treffer kjernen i midten, vokser kjernen med 1 LED i hver retning, og fargen på kjernen endrer seg basert på hvor mye energi den har!

3. **Energilekkasje! ⚠️**
   Kjernen i midten lekker konstant energi og krymper sakte over tid. Spillerne må hele tiden mate den med nye dråper. Hvis kjernen krymper helt bort til 0, slokner lyset og det blir **Game Over** (lyslenken blinker rødt).

4. **Perfekt Synk-Bonus (Super-dråpe)! ✨**
   Hvis spillerne klarer å trykke på knappene sine nesten nøyaktig samtidig (innen 150 millisekunder), skjer det noe magisk! Det skytes ut **gylne Super-dråper** fra begge sider. Disse reiser dobbelt så raskt, og når de treffer kjernen, vokser den dobbelt så mye! Spillerne må snakke sammen ("1, 2, 3, trykk!") for å klare dette.

5. **Ikke juks! Overoppheting! 🔥**
   Hvis en spiller trykker vilt og raskt på knappen sin (knappemasing/button spamming), blir generatoren **overopphetet**! Enden av lyslenken blinker rødt, og spilleren blir låst ute i 1.5 sekund og kan ikke skyte dråper. Dette lærer barna å finne en god rytme og samarbeide i stedet for å bare hamre løs på knappene.

6. **Nivåer og Seier! 🏆**
   Når kjernen har vokst så mye at den fyller hele lyslenken (alle 45 lysene), har spillerne vunnet! Det spilles av et fantastisk roterende regnbueshow. Etterpå øker spillet til neste nivå (opp til nivå 5). For hvert nivå lekker kjernen energi raskere, og spillerne må være enda raskere og flinkere til å synkronisere!

---

## 🛠️ Komponenter og Tilkobling

### Du trenger:

- **1x** Arduino Uno (eller kompatibel)
- **1x** WS2812B LED-lyslenke med **45 LED-lys**
- **2x** Trykknapper (av-og-på-knapper / momentary pushbuttons)
- Koblingskabler
- Strømkilde (f.eks. USB-kabel til PC/strømbank)

### Koblingsskjema:

Takket være de innebygde _pull-up-motstandene_ i Arduinoen, trenger du ingen eksterne motstander for knappene! De kobles direkte mellom GPIO-pinnen og GND (jord).

| Komponent               | Arduino Pin | Merknad                                |
| :---------------------- | :---------- | :------------------------------------- |
| **WS2812B DIN (Data)**  | **Pin 3**   | Kobles til data-inngangen på lyslenken |
| **WS2812B 5V (VCC)**    | **5V**      | Kobles til 5V på Arduino               |
| **WS2812B GND**         | **GND**     | Kobles til GND på Arduino              |
| **Knapp A (Spiller 1)** | **Pin 5**   | Kobles mellom Pin 5 og GND             |
| **Knapp B (Spiller 2)** | **Pin 8**   | Kobles mellom Pin 8 og GND             |

_🔌 **Viktig sikkerhetstips for strøm:** En lyslenke med 45 LED-lys kan trekke mye strøm hvis alle lyser hvitt på full styrke. I kildekoden har vi satt lysstyrken til ca. 23 % (`60` av 255). Dette sparer strøm, beskytter Arduinoen din, og gjør at du trygt kan drive hele spillet direkte fra USB-porten på PC-en eller en vanlig mobillader!_

---

## 💾 Slik installerer du spillet

1. Åpne **Arduino IDE** på datamaskinen din.
2. Installer biblioteket **Adafruit NeoPixel** (hvis du ikke har det fra før):
   - Gå til **Sketch** -> **Include Library** -> **Manage Libraries...**
   - Søk etter `Adafruit NeoPixel`
   - Klikk **Install** på biblioteket laget av _Adafruit_.
3. Opprett en ny skisse (sketch) i Arduino IDE, lim inn kildekoden nedenfor, og last den opp til din Arduino Uno!

---

## 💻 Arduino Kildekode

Her er den komplette, ferdige kildekoden til spillet. Koden er godt kommentert slik at du enkelt kan lese og forstå hvordan de ulike mekanikkene fungerer.

```cpp
/**
 * REGNBUE-GENERATOREN 🌈
 * Et fargerikt samarbeidsspill for 2 spillere med 45 WS2812B LED-lys.
 *
 * Oppkobling:
 * - LED-ring/stripe DIN: Pin 3
 * - Knapp Spiller A (venstre): Pin 5 (kobles til GND)
 * - Knapp Spiller B (høyre): Pin 8 (kobles til GND)
 */

#include <Adafruit_NeoPixel.h>

#define PIN_LED          3     // GPIO-pin for LED-lyslenken
#define NUM_LEDS         45    // Antall lys i lenken
#define PIN_BUTTON_A     5     // GPIO-pin for Spiller A (venstre)
#define PIN_BUTTON_B     8     // GPIO-pin for Spiller B (høyre)

// Initialiser NeoPixel-objektet
Adafruit_NeoPixel strip(NUM_LEDS, PIN_LED, NEO_GRB + NEO_KHZ800);

// De ulike tilstandene spillet kan være i (Game States)
enum GameState {
  STATE_START,      // Venter på at begge trykker samtidig for å starte
  STATE_PLAYING,    // Aktiv spilling
  STATE_VICTORY,    // Vunnet runde, feiring og regnbueshow!
  STATE_GAMEOVER    // Kjernen slukket, rød blink og nullstilling
};

GameState currentState = STATE_START;

// Spillvariabler for kjernen
int coreWidth = 3;             // Radius av kjernen rundt midten (startstørrelse)
unsigned long lastDecayTime = 0;
unsigned long decayInterval = 4000; // Millisekunder mellom hver gang kjernen krymper (nivå 1)
int currentLevel = 1;          // Startnivå

// Variabler for knappene (kantdeteksjon for umiddelbar respons)
bool lastButtonStateA = HIGH;
bool lastButtonStateB = HIGH;
unsigned long lastDebounceTimeA = 0;
unsigned long lastDebounceTimeB = 0;
const unsigned long DEBOUNCE_DELAY = 30; // Millisekunder for avprelling

// Overoppheting (cooldown) for å unngå knappemasing
unsigned long lastPressTimeA = 0;
unsigned long lastPressTimeB = 0;
unsigned long overheatEndTimeA = 0;
unsigned long overheatEndTimeB = 0;
const unsigned long COOLDOWN_TIME = 350;     // Minimum tid (ms) mellom tillatte trykk
const unsigned long OVERHEAT_PENALTY = 1500;  // Straffetid (ms) ved for rask trykking

// Struktur for energidråper som reiser langs linjen
struct Droplet {
  bool active;            // Er dråpen i bevegelse?
  int position;           // Nåværende LED-posisjon (0-44)
  int direction;          // Retning: +1 for Spiller A (høyre), -1 for Spiller B (venstre)
  uint32_t color;         // Dråpens farge
  bool isCombo;           // Er dette en gylden Super-dråpe?
  unsigned long lastMoveTime;
};

const int MAX_DROPLETS = 12; // Maks antall aktive dråper på skjermen samtidig
Droplet droplets[MAX_DROPLETS];
const unsigned long DROPLET_MOVE_INTERVAL = 25; // Hvor raskt dråpene reiser (ms per LED-steg)

// Fargedefinisjoner
const uint32_t COLOR_PLAYER_A = strip.Color(0, 180, 255);  // Turkis farge for Spiller A
const uint32_t COLOR_PLAYER_B = strip.Color(255, 0, 150);  // Magenta farge for Spiller B
const uint32_t COLOR_COMBO    = strip.Color(255, 200, 0);    // Gylden gul for Super-dråper
const uint32_t COLOR_OVERHEAT = strip.Color(255, 0, 0);      // Rød blinkende farge ved overoppheting

void setup() {
  // Start LED-lenken
  strip.begin();
  strip.setBrightness(60); // Moderat lysstyrke (beskytter øynene og begrenser strømforbruk)
  strip.show();            // Slukk alle lys i starten

  // Konfigurer knappene med intern pull-up (aktiv lav)
  pinMode(PIN_BUTTON_A, INPUT_PULLUP);
  pinMode(PIN_BUTTON_B, INPUT_PULLUP);
}

void loop() {
  // Les av knappetrykk kontinuerlig
  checkButtons();

  // Kjør spill-logikk basert på hvilken tilstand vi er i
  switch (currentState) {
    case STATE_START:
      runStartState();
      break;

    case STATE_PLAYING:
      updateDroplets();
      handleDecay();
      drawGame();
      delay(15); // Sikrer stabil oppdateringsfrekvens (ca. 60 FPS)
      break;

    case STATE_VICTORY:
      runVictoryState();
      break;

    case STATE_GAMEOVER:
      runGameOverState();
      break;
  }
}

/**
 * START-TILSTAND: Venter på at begge spillere trykker på knappen samtidig.
 * Viser en rolig pulserende glød i spillernes respektive ender.
 */
void runStartState() {
  unsigned long now = millis();
  strip.clear();

  // Lag en behagelig pulserende sinusbølge for lysstyrke (mellom 30 og 230)
  int pulse = (sin(now / 350.0) + 1.0) * 100 + 30;

  // Spiller A sin ende (LED 0-4) pulserer i turkis
  for (int i = 0; i < 5; i++) {
    strip.setPixelColor(i, strip.Color(0, pulse * 0.7, pulse));
  }

  // Spiller B sin ende (LED 40-44) pulserer i magenta
  for (int i = 0; i < 5; i++) {
    strip.setPixelColor(NUM_LEDS - 1 - i, strip.Color(pulse, 0, pulse * 0.6));
  }

  // En svak, hvit "guide-prikk" i midten (LED 22)
  strip.setPixelColor(22, strip.Color(30, 30, 30));

  strip.show();

  // Sjekk om begge knappene holdes nede samtidig for å starte!
  bool btnA = (digitalRead(PIN_BUTTON_A) == LOW);
  bool btnB = (digitalRead(PIN_BUTTON_B) == LOW);

  if (btnA && btnB) {
    startGame();
  }
}

/**
 * Starter spillet og spiller av en kul oppstarts-animasjon!
 */
void startGame() {
  // Animasjon: To hvite bølger starter i hver sin ende og raser mot midten
  for (int i = 0; i < 22; i++) {
    strip.clear();
    strip.setPixelColor(i, strip.Color(255, 255, 255));
    strip.setPixelColor(NUM_LEDS - 1 - i, strip.Color(255, 255, 255));
    strip.show();
    delay(20);
  }

  // Eksplosjonseffekt i midten som utvider seg
  for (int r = 0; r < 8; r++) {
    strip.clear();
    for (int i = 22 - r; i <= 22 + r; i++) {
      if (i >= 0 && i < NUM_LEDS) {
        strip.setPixelColor(i, strip.Color(255, 255, 255));
      }
    }
    strip.show();
    delay(25);
  }

  // Nullstill spill-parametere
  currentState = STATE_PLAYING;
  coreWidth = 3; // Kjernen starter med å lyse opp 7 dioder (19 til 25)
  currentLevel = 1;
  decayInterval = 4000; // Kjernen krymper hvert 4. sekund på nivå 1
  lastDecayTime = millis();

  // Deaktiver eventuelle gamle dråper
  for (int i = 0; i < MAX_DROPLETS; i++) {
    droplets[i].active = false;
  }

  // Sørg for at ingen starter overopphetet
  overheatEndTimeA = 0;
  overheatEndTimeB = 0;
}

/**
 * Håndterer knappetrykk for begge spillere med kjapp respons og overopphetingssjekk.
 */
void checkButtons() {
  unsigned long now = millis();

  // --- SPILLER A ---
  bool currentA = digitalRead(PIN_BUTTON_A);
  if (currentA == LOW && lastButtonStateA == HIGH) { // Knapp trykket ned
    if (now - lastDebounceTimeA > DEBOUNCE_DELAY) {
      handlePressA();
      lastDebounceTimeA = now;
    }
  }
  lastButtonStateA = currentA;

  // --- SPILLER B ---
  bool currentB = digitalRead(PIN_BUTTON_B);
  if (currentB == LOW && lastButtonStateB == HIGH) { // Knapp trykket ned
    if (now - lastDebounceTimeB > DEBOUNCE_DELAY) {
      handlePressB();
      lastDebounceTimeB = now;
    }
  }
  lastButtonStateB = currentB;
}

void handlePressA() {
  unsigned long now = millis();

  // Vi reagerer bare på trykk når vi faktisk spiller
  if (currentState != STATE_PLAYING) return;

  // Er spilleren overopphetet (straffetid)?
  if (now < overheatEndTimeA) return;

  // Sjekk om spilleren trykker for raskt (mashing-detektor)
  if (now - lastPressTimeA < COOLDOWN_TIME) {
    overheatEndTimeA = now + OVERHEAT_PENALTY;
    lastPressTimeA = now;
    return; // Avbryt, dråpen blir ikke skutt ut
  }

  lastPressTimeA = now;

  // Sjekk for Perfekt Synk (Combo)
  bool combo = false;
  if (now - lastPressTimeB < 150) {
    combo = true;
    // Finn Spiller B sin siste aktive dråpe og gjør den også gylden!
    for (int i = 0; i < MAX_DROPLETS; i++) {
      if (droplets[i].active && droplets[i].direction == -1 && !droplets[i].isCombo) {
        droplets[i].isCombo = true;
        droplets[i].color = COLOR_COMBO;
        break;
      }
    }
  }

  // Skyt dråpe fra venstre (posisjon 0, retning +1)
  launchDroplet(0, 1, combo ? COLOR_COMBO : COLOR_PLAYER_A, combo);
}

void handlePressB() {
  unsigned long now = millis();

  if (currentState != STATE_PLAYING) return;

  if (now < overheatEndTimeB) return;

  if (now - lastPressTimeB < COOLDOWN_TIME) {
    overheatEndTimeB = now + OVERHEAT_PENALTY;
    lastPressTimeB = now;
    return;
  }

  lastPressTimeB = now;

  // Sjekk for Perfekt Synk (Combo)
  bool combo = false;
  if (now - lastPressTimeA < 150) {
    combo = true;
    // Finn Spiller A sin siste aktive dråpe og gjør den også gylden!
    for (int i = 0; i < MAX_DROPLETS; i++) {
      if (droplets[i].active && droplets[i].direction == 1 && !droplets[i].isCombo) {
        droplets[i].isCombo = true;
        droplets[i].color = COLOR_COMBO;
        break;
      }
    }
  }

  // Skyt dråpe fra høyre (posisjon 44, retning -1)
  launchDroplet(44, -1, combo ? COLOR_COMBO : COLOR_PLAYER_B, combo);
}

/**
 * Aktiverer en ny energidråpe i første ledige plass i tabellen.
 */
void launchDroplet(int startPos, int dir, uint32_t col, bool combo) {
  for (int i = 0; i < MAX_DROPLETS; i++) {
    if (!droplets[i].active) {
      droplets[i].active = true;
      droplets[i].position = startPos;
      droplets[i].direction = dir;
      droplets[i].color = col;
      droplets[i].isCombo = combo;
      droplets[i].lastMoveTime = millis();
      break;
    }
  }
}

/**
 * Oppdaterer posisjonene til alle aktive dråper og sjekker om de treffer kjernen.
 */
void updateDroplets() {
  unsigned long now = millis();

  // Grensene til kjernen akkurat nå
  int coreLeft = 22 - coreWidth;
  int coreRight = 22 + coreWidth;

  for (int i = 0; i < MAX_DROPLETS; i++) {
    if (!droplets[i].active) continue;

    // Flytt dråpen når intervallet har passert (Super-dråper reiser dobbelt så fort!)
    unsigned long interval = droplets[i].isCombo ? (DROPLET_MOVE_INTERVAL / 1.7) : DROPLET_MOVE_INTERVAL;

    if (now - droplets[i].lastMoveTime >= interval) {
      droplets[i].lastMoveTime = now;
      droplets[i].position += droplets[i].direction;

      int pos = droplets[i].position;

      // Sjekk om dråpen har nådd kjernen
      if (droplets[i].direction == 1) { // Venstre-til-høyre dråpe
        if (pos >= coreLeft) {
          droplets[i].active = false;
          // Øk kjerne-bredden (Super-dråpe gir +2, vanlig gir +1)
          coreWidth += (droplets[i].isCombo ? 2 : 1);

          if (coreWidth > 22) {
            coreWidth = 22;
            currentState = STATE_VICTORY;
          }
          lastDecayTime = now; // Gi spillerne litt ekstra tid når de treffer!
        }
      } else { // Høyre-til-venstre dråpe
        if (pos <= coreRight) {
          droplets[i].active = false;
          coreWidth += (droplets[i].isCombo ? 2 : 1);

          if (coreWidth > 22) {
            coreWidth = 22;
            currentState = STATE_VICTORY;
          }
          lastDecayTime = now;
        }
      }

      // Sikkerhetssjekk for ut-av-grenser
      if (pos < 0 || pos >= NUM_LEDS) {
        droplets[i].active = false;
      }
    }
  }
}

/**
 * Drar ut energi fra kjernen over tid (lekkasje).
 */
void handleDecay() {
  unsigned long now = millis();
  if (now - lastDecayTime >= decayInterval) {
    lastDecayTime = now;

    coreWidth--; // Krymp med 1 piksel på hver side

    // Hvis kjernen dør helt, er det over!
    if (coreWidth < 0) {
      coreWidth = 0;
      currentState = STATE_GAMEOVER;
      lastDecayTime = now; // Brukes som tidtaker for Game Over-sekvensen
    }
  }
}

/**
 * Regner ut fargen til energikjernen basert på hvor stor den er.
 * Dette gir barna en god visuell indikasjon på fremgangen!
 */
uint32_t getCoreColor(int width) {
  if (width < 6) {
    return strip.Color(230, 40, 0);   // Svak energi: Varm rød/oransje
  } else if (width < 12) {
    return strip.Color(220, 140, 0);  // Middels energi: Gul-oransje
  } else if (width < 18) {
    return strip.Color(0, 220, 40);   // God energi: Frisk grønn
  } else {
    return strip.Color(0, 100, 255);  // Superladet: Elektrisk blå
  }
}

/**
 * Toner ut en farge for å skape en stilig slepe-effekt (hale) etter dråpene.
 */
uint32_t dimColor(uint32_t color, float factor) {
  byte r = (color >> 16) & 0xFF;
  byte g = (color >> 8) & 0xFF;
  byte b = color & 0xFF;
  return strip.Color(r * factor, g * factor, b * factor);
}

/**
 * Tegner og oppdaterer lyslenken i sanntid.
 */
void drawGame() {
  strip.clear();

  // 1. Tegn energikjernen i midten
  int coreLeft = 22 - coreWidth;
  int coreRight = 22 + coreWidth;
  uint32_t coreColor = getCoreColor(coreWidth);

  for (int i = coreLeft; i <= coreRight; i++) {
    if (i >= 0 && i < NUM_LEDS) {
      strip.setPixelColor(i, coreColor);
    }
  }

  // 2. Tegn alle aktive dråper med lysende hale
  for (int i = 0; i < MAX_DROPLETS; i++) {
    if (!droplets[i].active) continue;

    int pos = droplets[i].position;

    // Tegn bare hvis dråpen ikke har gått inn i kjernen ennå
    if (pos >= 0 && pos < NUM_LEDS && (pos < coreLeft || pos > coreRight)) {
      strip.setPixelColor(pos, droplets[i].color);

      // Tegn en liten "hale" bak dråpen
      int tailPos = pos - droplets[i].direction;
      if (tailPos >= 0 && tailPos < NUM_LEDS && (tailPos < coreLeft || tailPos > coreRight)) {
        uint32_t tailColor = dimColor(droplets[i].color, 0.35); // 35 % lysstyrke på halen
        strip.setPixelColor(tailPos, tailColor);
      }
    }
  }

  // 3. Tegn advarselslys ved overoppheting (blinker rødt på spillernes ender)
  unsigned long now = millis();

  if (now < overheatEndTimeA) {
    if ((now / 150) % 2 == 0) { // Kjapp blinking
      for (int i = 0; i < 3; i++) {
        strip.setPixelColor(i, COLOR_OVERHEAT);
      }
    }
  }

  if (now < overheatEndTimeB) {
    if ((now / 150) % 2 == 0) {
      for (int i = NUM_LEDS - 3; i < NUM_LEDS; i++) {
        strip.setPixelColor(i, COLOR_OVERHEAT);
      }
    }
  }

  // Vis alt på lyslenken
  strip.show();
}

/**
 * GAME OVER-TILSTAND: Kjernen slukket. Viser røde lysglimt.
 */
void runGameOverState() {
  // Blink rødt 3 ganger over hele stripa
  for (int flash = 0; flash < 3; flash++) {
    for (int i = 0; i < NUM_LEDS; i++) {
      strip.setPixelColor(i, strip.Color(180, 0, 0));
    }
    strip.show();
    delay(200);

    strip.clear();
    strip.show();
    delay(200);
  }

  // Gå tilbake til startskjermen
  currentState = STATE_START;
}

/**
 * Hjelpefunksjon for å generere regnbuefarger (fargehjul).
 */
uint32_t Wheel(byte WheelPos) {
  WheelPos = 255 - WheelPos;
  if (WheelPos < 85) {
    return strip.Color(255 - WheelPos * 3, 0, WheelPos * 3);
  }
  if (WheelPos < 170) {
    WheelPos -= 85;
    return strip.Color(0, WheelPos * 3, 255 - WheelPos * 3);
  }
  WheelPos -= 170;
  return strip.Color(WheelPos * 3, 255 - WheelPos * 3, 0);
}

/**
 * VICTORY-TILSTAND: Spillerne har fullført energibrua!
 * Spiller av et vakkert roterende regnbueshow og øker nivået.
 */
void runVictoryState() {
  unsigned long victoryStart = millis();
  uint16_t rainbowOffset = 0;

  // Kjør regnbue-feiring i 5 sekunder
  while (millis() - victoryStart < 5000) {
    for (int i = 0; i < NUM_LEDS; i++) {
      // Lag en fargerik flytende regnbue
      strip.setPixelColor(i, Wheel(((i * 256 / NUM_LEDS) + rainbowOffset) & 255));
    }
    strip.show();
    delay(10);
    rainbowOffset += 2; // Roterer regnbuen
  }

  // Gå videre til neste nivå!
  currentLevel++;
  if (currentLevel > 5) {
    currentLevel = 1; // Looper tilbake til nivå 1 hvis de klarer nivå 5!
  }

  // Reduser intervallet for energitap for å øke vanskelighetsgraden
  // Nivå 1: 4.0s, Nivå 2: 3.3s, Nivå 3: 2.6s, Nivå 4: 1.9s, Nivå 5: 1.2s
  decayInterval = 4000 - (currentLevel - 1) * 700;
  if (decayInterval < 1000) decayInterval = 1000; // Sikrer minimum 1.0 sekund

  // Vis hvilket nivå spillerne skal starte på ved å blinke i gult
  for (int blinkCount = 0; blinkCount < currentLevel; blinkCount++) {
    strip.clear();
    // Tenn opp dioder i midten tilsvarende nivånummeret
    for (int i = 22 - blinkCount; i <= 22 + blinkCount; i++) {
      strip.setPixelColor(i, strip.Color(255, 120, 0));
    }
    strip.show();
    delay(400);
    strip.clear();
    strip.show();
    delay(200);
  }

  // Start neste runde!
  coreWidth = 3;
  lastDecayTime = millis();
  for (int i = 0; i < MAX_DROPLETS; i++) {
    droplets[i].active = false;
  }

  // Nullstill overoppheting
  overheatEndTimeA = 0;
  overheatEndTimeB = 0;

  currentState = STATE_PLAYING;
}
```

---

## 💡 Nyttige Tips for Ekstra Moro og Læring for Barna

- **Heie og telle høyt:** Oppfordre barna til å telle høyt sammen for å treffe knappene samtidig. "Klar, ferdig, GÅ!" Det styrker samarbeidet og rytmefølelsen.
- **Taktiske valg:** Barna vil raskt finne ut at hvis de overopphetes, krymper kjernen kjempefort. De må lære seg å trykke med en rolig "tikk-takk"-rytme i stedet for å stresse.
- **Feiring:** Når regnbuen snurrer ved seier, oppfordre dem til å ta en "high-five"! Spillopplevelsen blir enda morsommere når seier markeres fysisk.
