# Stjernebroen: samarbeidsspill for to spillere

To spillere sitter ved hver sin ende av en lyslenke. Sammen skal de hjelpe en stjerne over en magisk bro. Den lysende stjernen beveger seg fra den ene enden av broen til den andre og stopper ved små porter.

Ved hver port viser lyset hvem som skal trykke:

- Blå port: Spilleren ved knapp på pinne 5 trykker.
- Rød port: Spilleren ved knapp på pinne 8 trykker.
- Grønn port: Begge holder inne knappen samtidig.

Hver vellykkede port fyller litt mer av broen med regnbuefarger. Klarer spillerne alle seks portene før tiden er ute, feirer hele lyslenken. Hvis de ikke rekker det, blinker den oransje og de kan prøve igjen. Dette er et samarbeids- og reaksjonsspill uten tapere mot hverandre.

## Du trenger

- Arduino Uno.
- WS2812B-lyslenke med 45 lysdioder.
- To vanlige av-og-på-knapper.
- `Adafruit NeoPixel`-biblioteket.
- Gjerne en 330-470 ohm motstand i dataledningen og en 1000 uF kondensator mellom `+5V` og `GND` ved lyslenken. Dette gjør lyslenken mer stabil.

## Kobling

Koble alle jordledninger (`GND`) sammen.

| Del | Arduino Uno |
| --- | --- |
| WS2812B `DIN` | Digital pinne 3, helst gjennom 330-470 ohm motstand |
| WS2812B `+5V` | 5V eller en separat, egnet 5V-strømforsyning |
| WS2812B `GND` | GND |
| Venstre knapp, ett bein | Digital pinne 5 |
| Venstre knapp, andre bein | GND |
| Høyre knapp, ett bein | Digital pinne 8 |
| Høyre knapp, andre bein | GND |

Koden bruker `INPUT_PULLUP`. Knappene skal derfor kobles mellom pinnen og `GND`; det trengs ikke eksterne motstander. En knapp er trykket når den leses som `LOW`.

> En lyslenke med 45 WS2812B kan i verste fall bruke mye strøm. Koden begrenser lysstyrken til 50, men bruk separat 5V-strømforsyning dersom lyslenken blir svak, Arduinoen starter på nytt, eller du vil ha sterkere lys. Koble også strømforsyningens GND til Arduino GND.

## Slik spiller dere

1. Last opp koden under til Arduinoen. Installer først **Adafruit NeoPixel** fra Library Manager i Arduino IDE.
2. Begge spillerne trykker og slipper sin knapp for å starte en runde.
3. Følg den hvite stjernen når den glir langs broen.
4. Når stjernen stopper ved en farget port, gjør dere det porten viser. Dere har litt over ett sekund.
5. Etter seks porter er broen komplett. Begge trykker igjen for en ny runde.

## Arduino-kode

```cpp
#include <Adafruit_NeoPixel.h>

const uint8_t LED_PIN = 3;
const uint8_t LEFT_BUTTON_PIN = 5;
const uint8_t RIGHT_BUTTON_PIN = 8;
const uint8_t LED_COUNT = 45;

const uint8_t BRIGHTNESS = 50;
const uint8_t GATES_TO_WIN = 6;
const unsigned long DEBOUNCE_MS = 25;
const unsigned long TRAVEL_STEP_MS = 32;
const unsigned long GATE_TIME_MS = 1400;

Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

enum GateType { LEFT_GATE, RIGHT_GATE, TOGETHER_GATE };

bool leftPressed = false;
bool rightPressed = false;
bool lastLeftReading = false;
bool lastRightReading = false;
unsigned long leftChangedAt = 0;
unsigned long rightChangedAt = 0;

bool leftWasReleased = true;
bool rightWasReleased = true;

void setPixelSafe(int index, uint32_t color) {
  if (index >= 0 && index < LED_COUNT) {
    strip.setPixelColor(index, color);
  }
}

void updateButtons() {
  unsigned long now = millis();
  bool leftReading = digitalRead(LEFT_BUTTON_PIN) == LOW;
  bool rightReading = digitalRead(RIGHT_BUTTON_PIN) == LOW;

  if (leftReading != lastLeftReading) {
    leftChangedAt = now;
    lastLeftReading = leftReading;
  }
  if (rightReading != lastRightReading) {
    rightChangedAt = now;
    lastRightReading = rightReading;
  }

  if (now - leftChangedAt >= DEBOUNCE_MS) {
    leftPressed = leftReading;
  }
  if (now - rightChangedAt >= DEBOUNCE_MS) {
    rightPressed = rightReading;
  }

  if (!leftPressed) leftWasReleased = true;
  if (!rightPressed) rightWasReleased = true;
}

bool bothPressForStart() {
  updateButtons();
  if (leftPressed && rightPressed && leftWasReleased && rightWasReleased) {
    leftWasReleased = false;
    rightWasReleased = false;
    return true;
  }
  return false;
}

void showWaiting() {
  uint8_t pulse = (sin(millis() / 180.0) + 1.0) * 18;
  strip.clear();
  for (uint8_t i = 0; i < LED_COUNT; i += 4) {
    strip.setPixelColor(i, strip.Color(pulse, pulse, pulse));
  }
  strip.show();
}

void showBridge(uint8_t completedGates) {
  strip.clear();
  uint8_t completedLeds = (uint16_t) completedGates * LED_COUNT / GATES_TO_WIN;
  for (uint8_t i = 0; i < completedLeds; i++) {
    uint16_t hue = map(i, 0, LED_COUNT - 1, 0, 65535);
    strip.setPixelColor(i, strip.gamma32(strip.ColorHSV(hue, 255, 180)));
  }
}

void moveStar(uint8_t from, uint8_t to, uint8_t completedGates) {
  int direction = from <= to ? 1 : -1;
  for (int position = from; position != to + direction; position += direction) {
    showBridge(completedGates);
    setPixelSafe(position - direction, strip.Color(20, 20, 35));
    setPixelSafe(position, strip.Color(255, 255, 255));
    setPixelSafe(position + direction, strip.Color(50, 50, 80));
    strip.show();
    delay(TRAVEL_STEP_MS);
  }
}

GateType chooseGate(uint8_t gateNumber) {
  // The first three gates introduce each instruction once.
  if (gateNumber == 0) return LEFT_GATE;
  if (gateNumber == 1) return RIGHT_GATE;
  if (gateNumber == 2) return TOGETHER_GATE;
  return (GateType) random(0, 3);
}

bool waitForGate(GateType gate, uint8_t position, uint8_t completedGates) {
  unsigned long startedAt = millis();
  uint32_t gateColor;
  bool leftReady = !leftPressed;
  bool rightReady = !rightPressed;

  if (gate == LEFT_GATE) gateColor = strip.Color(0, 0, 255);
  else if (gate == RIGHT_GATE) gateColor = strip.Color(255, 0, 0);
  else gateColor = strip.Color(0, 255, 0);

  while (millis() - startedAt < GATE_TIME_MS) {
    updateButtons();
    if (!leftPressed) leftReady = true;
    if (!rightPressed) rightReady = true;
    showBridge(completedGates);
    setPixelSafe(position, gateColor);
    setPixelSafe(position - 1, gateColor);
    setPixelSafe(position + 1, gateColor);
    strip.show();

    if (gate == LEFT_GATE && leftReady && leftPressed) return true;
    if (gate == RIGHT_GATE && rightReady && rightPressed) return true;
    if (gate == TOGETHER_GATE && leftReady && rightReady && leftPressed && rightPressed) return true;
  }
  return false;
}

void flashSuccess(uint8_t position) {
  for (uint8_t flash = 0; flash < 2; flash++) {
    showBridge(0);
    setPixelSafe(position - 2, strip.Color(255, 255, 255));
    setPixelSafe(position - 1, strip.Color(255, 255, 255));
    setPixelSafe(position, strip.Color(255, 255, 255));
    setPixelSafe(position + 1, strip.Color(255, 255, 255));
    setPixelSafe(position + 2, strip.Color(255, 255, 255));
    strip.show();
    delay(90);
    showBridge(0);
    strip.show();
    delay(70);
  }
}

void celebrate() {
  for (uint8_t round = 0; round < 4; round++) {
    for (uint8_t i = 0; i < LED_COUNT; i++) {
      uint16_t hue = (uint32_t)i * 65535 / LED_COUNT + round * 10000;
      strip.setPixelColor(i, strip.gamma32(strip.ColorHSV(hue, 255, 255)));
    }
    strip.show();
    delay(260);
  }
}

void showTryAgain() {
  for (uint8_t flash = 0; flash < 3; flash++) {
    strip.fill(strip.Color(255, 70, 0));
    strip.show();
    delay(180);
    strip.clear();
    strip.show();
    delay(150);
  }
}

bool playRound() {
  uint8_t starPosition = 0;

  for (uint8_t gateNumber = 0; gateNumber < GATES_TO_WIN; gateNumber++) {
    uint8_t target = random(6, LED_COUNT - 6);
    moveStar(starPosition, target, gateNumber);

    GateType gate = chooseGate(gateNumber);
    if (!waitForGate(gate, target, gateNumber)) {
      return false;
    }

    flashSuccess(target);
    starPosition = target;
  }
  return true;
}

void setup() {
  pinMode(LEFT_BUTTON_PIN, INPUT_PULLUP);
  pinMode(RIGHT_BUTTON_PIN, INPUT_PULLUP);

  strip.begin();
  strip.setBrightness(BRIGHTNESS);
  strip.show();

  randomSeed(analogRead(A0) + micros());
}

void loop() {
  showWaiting();
  if (bothPressForStart()) {
    if (playRound()) celebrate();
    else showTryAgain();

    leftWasReleased = false;
    rightWasReleased = false;
  }
}
```

## Enkle justeringer

- Endre `GATE_TIME_MS` for mer eller mindre tid ved portene. `1800` passer godt for yngre barn.
- Endre `GATES_TO_WIN` til `4` for en kortere runde eller `8` for en lengre utfordring.
- Endre `BRIGHTNESS` hvis lysene er for sterke eller svake. Hold den lav når lyslenken får strøm fra Arduinoens 5V-pin.
