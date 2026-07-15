# Sammen om lyset — et samarbeidsspill for to spillere

## Hva trenger du?

- 1 × Arduino Uno
- 1 × WS2812B LED-stripe med 45 lys
- 2 × trykknapper (av/på)
- 2 × 10kΩ motstand (til knappene, valgfritt hvis du bruker INPUT_PULLUP)
- Ledninger og brødbrett

## Koblinger

| Komponent                 | Arduino pin |
| ------------------------- | ----------- |
| LED-stripe (data)         | 3           |
| Knapp spiller 1 (venstre) | 5           |
| Knapp spiller 2 (høyre)   | 8           |
| LED-stripe 5V             | 5V          |
| LED-stripe GND            | GND         |
| Knapper GND               | GND         |

Koble knappene mellom angitt GPIO-pin og GND (bruker innebygd pull-up).

## Hvordan spille

Spiller 1 sitter i venstre ende av lyslenken, spiller 2 i høyre ende.

**Mål**: Fyll hele lyslenken med lys!

**Slik spiller dere**:

1. Spillet starter med at midten blinker grønt — klart til kamp!
2. Spiller 1 trykker på knappen sin → et blått lys tennes fra venstre side
3. Spiller 2 trykker på knappen sin → et rødt lys tennes fra høyre side
4. Dere må veksle på å trykke — blå og rød vokser seg innover mot midten
5. Når blå og rød møtes, vinner dere! ⭐ Hele stripen eksploderer i regnbuefeiring!
6. Trykk på en av knappene for å starte på nytt.

Det er ikke noe straff for å trykke feil — bare prøv igjen! Samarbeid og oppmuntring er nøkkelen.

## Installere koden

1. Installer **FastLED**-biblioteket i Arduino IDE (Verktøy → Behandle biblioteker → søk "FastLED")
2. Kopier koden under inn i Arduino IDE
3. Velg riktig board (Arduino Uno) og port
4. Last opp!

---

## Arduino-kode

```cpp
#include <FastLED.h>

#define LED_PIN      3
#define NUM_LEDS    45
#define BRIGHTNESS 128

#define BTN_VENSTRE  5
#define BTN_HOYRE    8

#define DEBOUNCE_MS 200

CRGB leds[NUM_LEDS];

int venstreTeller = 0;
int hoyreTeller   = 0;

bool vunnet = false;

bool venstreSist = HIGH;
bool hoyreSist   = HIGH;
unsigned long venstreTid = 0;
unsigned long hoyreTid   = 0;

unsigned long pulsTimer = 0;
bool pulsPa = false;

void setup() {
  pinMode(BTN_VENSTRE, INPUT_PULLUP);
  pinMode(BTN_HOYRE, INPUT_PULLUP);

  FastLED.addLeds<WS2812B, LED_PIN, GRB>(leds, NUM_LEDS);
  FastLED.setBrightness(BRIGHTNESS);

  FastLED.clear();
  FastLED.show();

  // Klar-signal: blink grønt i midten
  for (int i = 0; i < 6; i++) {
    leds[NUM_LEDS / 2] = (i & 1) ? CRGB::Black : CRGB::Green;
    FastLED.show();
    delay(200);
  }

  pulsTimer = millis();
}

void loop() {
  if (vunnet) {
    // Regnbuefeiring
    static unsigned long t = 0;
    static uint8_t hue = 0;
    if (millis() - t >= 30) {
      fill_rainbow(leds, NUM_LEDS, hue++, 7);
      FastLED.show();
      t = millis();
    }

    if (trykket(BTN_VENSTRE, venstreSist, venstreTid) ||
        trykket(BTN_HOYRE, hoyreSist, hoyreTid)) {
      nullstill();
    }
    return;
  }

  bool v = trykket(BTN_VENSTRE, venstreSist, venstreTid);
  bool h = trykket(BTN_HOYRE, hoyreSist, hoyreTid);

  if (v && venstreTeller + hoyreTeller < NUM_LEDS) {
    int idx = venstreTeller;
    if (idx < NUM_LEDS - hoyreTeller) {
      leds[idx] = CRGB::White;
      FastLED.show();
      delay(60);
      leds[idx] = CRGB::Blue;
      venstreTeller++;
      FastLED.show();
      pulsTimer = millis();
    }
  }

  if (h && venstreTeller + hoyreTeller < NUM_LEDS) {
    int idx = NUM_LEDS - 1 - hoyreTeller;
    if (idx >= venstreTeller) {
      leds[idx] = CRGB::White;
      FastLED.show();
      delay(60);
      leds[idx] = CRGB::Red;
      hoyreTeller++;
      FastLED.show();
      pulsTimer = millis();
    }
  }

  if (venstreTeller + hoyreTeller >= NUM_LEDS) {
    vunnet = true;
    fill_solid(leds, NUM_LEDS, CRGB::Gold);
    FastLED.show();
    delay(1500);
    return;
  }

  pulsMellomrom();
  FastLED.show();
  delay(5);
}

bool trykket(int pin, bool &sist, unsigned long &tid) {
  bool verdi = digitalRead(pin);
  if (verdi == LOW && sist == HIGH && millis() - tid > DEBOUNCE_MS) {
    tid = millis();
    sist = verdi;
    return true;
  }
  sist = verdi;
  return false;
}

void pulsMellomrom() {
  if (millis() - pulsTimer < 350) return;
  pulsTimer = millis();
  pulsPa = !pulsPa;

  int start = venstreTeller;
  int slutt = NUM_LEDS - 1 - hoyreTeller;
  if (start > slutt) return;

  CRGB farge = pulsPa ? CRGB::DarkGreen : CRGB::Black;
  for (int i = start; i <= slutt; i++) {
    leds[i] = farge;
  }
  FastLED.show();
}

void nullstill() {
  venstreTeller = 0;
  hoyreTeller   = 0;
  vunnet = false;
  FastLED.clear();
  FastLED.show();

  for (int i = 0; i < 6; i++) {
    leds[NUM_LEDS / 2] = (i & 1) ? CRGB::Black : CRGB::Green;
    FastLED.show();
    delay(200);
  }

  pulsTimer = millis();
}
```
