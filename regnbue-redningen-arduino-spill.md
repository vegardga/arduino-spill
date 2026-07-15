# Regnbue-redningen

Et samarbeidsspill for to barn. En lysende regnbuedraape flyr frem og tilbake
langs lyslenken. Spilleren som draapen flyr mot, maa trykke paa knappen sin naar
draapen er blant de tre siste lysene. Hver redning gir laget ett poeng, og
draapen snur mot den andre spilleren. Etter 20 redninger har spillerne reddet
regnbuen sammen.

Spillet er tilgivende: Et bomforsok gir en kort rod animasjon, men laget mister
ingen poeng. Draapen starter deretter paa nytt fra midten. Den flyr litt raskere
etter hvert som laget lykkes.

## Utstyr

- Arduino Uno
- WS2812B-lyslenke med 45 lys
- To av-og-paa-trykknapper (normalt aapne/momentane knapper)
- 330-470 ohm motstand til datasignalet
- 1000 uF kondensator, minst 6,3 V, mellom `+5V` og `GND` ved lyslenken
- Ekstern, regulert 5 V stromforsyning anbefalt for lyslenken
- Adafruit NeoPixel-biblioteket fra Arduino Library Manager

## Kobling

1. Koble lyslenkens `DIN` via en 330-470 ohm motstand til Arduino pinne 3.
2. Koble knapp 1 mellom Arduino pinne 5 og `GND`.
3. Koble knapp 2 mellom Arduino pinne 8 og `GND`.
4. Koble lyslenkens `+5V` og `GND` til en egnet ekstern 5 V stromforsyning.
5. Koble stromforsyningens `GND` til Arduinoens `GND`. Felles jord er paakrevd.
6. Sett kondensatoren mellom lyslenkens `+5V` og `GND`, med riktig polaritet.

Ikke koble 45 lys med full lysstyrke direkte til Arduinoens 5 V-pinne. Koden
begrenser lysstyrken, men en separat stromforsyning er fortsatt den tryggeste
losningen. Koble fra strommen mens du bygger kretsen.

## Slik spiller dere

1. Last opp koden nedenfor. Begge ender pulserer blaatt mens spillet venter.
2. Hold begge knappene inne samtidig for aa starte.
3. Se hvilken vei den hvite regnbuedraapen flyr.
4. Trykk paa knappen ved den enden draapen naermer seg. Trykk naar draapen er
   blant de tre siste lysene ved enden.
5. Et gront blink betyr redning. Et rodt blink betyr bom, men laget beholder
   alle redningene sine.
6. De svake regnbuelysene bak draapen viser lagets fremgang. Redd draapen 20
   ganger for aa vinne.
7. Etter seiersanimasjonen kan begge holde knappene inne for aa spille igjen.

Tips: Sett en liten farget teipbit ved hver knapp, slik at barna lett ser hvilken
ende de passer paa.

## Arduino-kode

Opprett en ny Arduino-skisse, lim inn hele koden, installer `Adafruit NeoPixel`
via Library Manager og last skissen opp til Arduino Uno.

```cpp
#include <Adafruit_NeoPixel.h>

constexpr uint8_t LED_PIN = 3;
constexpr uint8_t LEFT_BUTTON_PIN = 5;
constexpr uint8_t RIGHT_BUTTON_PIN = 8;
constexpr uint16_t LED_COUNT = 45;
constexpr uint8_t BRIGHTNESS = 70;

constexpr uint8_t CATCH_ZONE_SIZE = 3;
constexpr uint8_t WIN_SCORE = 20;
constexpr unsigned long DEBOUNCE_MS = 25;
constexpr unsigned long START_HOLD_MS = 700;
constexpr unsigned long START_STEP_MS = 105;
constexpr unsigned long MIN_STEP_MS = 55;

Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

struct Button {
  uint8_t pin;
  bool rawPressed;
  bool pressed;
  bool pressedEvent;
  unsigned long changedAt;

  void begin() {
    pinMode(pin, INPUT_PULLUP);
    rawPressed = digitalRead(pin) == LOW;
    pressed = rawPressed;
    pressedEvent = false;
    changedAt = millis();
  }

  void update(unsigned long now) {
    pressedEvent = false;
    bool reading = digitalRead(pin) == LOW;

    if (reading != rawPressed) {
      rawPressed = reading;
      changedAt = now;
    }

    if (reading != pressed && now - changedAt >= DEBOUNCE_MS) {
      pressed = reading;
      pressedEvent = pressed;
    }
  }
};

Button leftButton{LEFT_BUTTON_PIN};
Button rightButton{RIGHT_BUTTON_PIN};

enum GameState { WAITING, PLAYING, CATCH_FLASH, MISS_FLASH, WIN_ANIMATION };
GameState state = WAITING;

int16_t dropPosition = LED_COUNT / 2;
int8_t direction = 1;
uint8_t score = 0;
unsigned long lastStepAt = 0;
unsigned long stateStartedAt = 0;
unsigned long bothPressedAt = 0;
bool startHoldActive = false;

uint32_t dimColor(uint32_t color, uint8_t scale) {
  uint8_t red = (uint8_t)(color >> 16) * scale / 255;
  uint8_t green = (uint8_t)(color >> 8) * scale / 255;
  uint8_t blue = (uint8_t)color * scale / 255;
  return strip.Color(red, green, blue);
}

uint32_t rainbowColor(uint8_t index) {
  return strip.gamma32(strip.ColorHSV((uint16_t)index * 65535UL / WIN_SCORE));
}

void clearStrip() {
  strip.clear();
}

void showWaiting(unsigned long now) {
  clearStrip();
  uint8_t pulse = 20 + (uint8_t)((now / 12) % 80);
  if ((now / 12) % 160 >= 80) {
    pulse = 179 - pulse;
  }

  uint32_t blue = strip.Color(0, pulse / 2, pulse);
  for (uint8_t i = 0; i < CATCH_ZONE_SIZE; i++) {
    strip.setPixelColor(i, blue);
    strip.setPixelColor(LED_COUNT - 1 - i, blue);
  }
  strip.show();
}

void showGame() {
  clearStrip();

  // Fremgangen vokser inn fra begge ender uten aa skjule den lyse draapen.
  for (uint8_t i = 0; i < score; i++) {
    uint16_t pixel = (i % 2 == 0) ? i / 2 : LED_COUNT - 1 - i / 2;
    strip.setPixelColor(pixel, dimColor(rainbowColor(i), 45));
  }

  for (int8_t trail = 2; trail >= 1; trail--) {
    int16_t pixel = dropPosition - direction * trail;
    if (pixel >= 0 && pixel < LED_COUNT) {
      strip.setPixelColor(pixel, strip.Color(10 / trail, 15 / trail, 25 / trail));
    }
  }
  strip.setPixelColor(dropPosition, strip.Color(255, 220, 130));
  strip.show();
}

void showSolid(uint32_t color) {
  strip.fill(color);
  strip.show();
}

void startGame(unsigned long now) {
  score = 0;
  dropPosition = LED_COUNT / 2;
  direction = (now & 1) ? 1 : -1;
  lastStepAt = now;
  state = PLAYING;
  startHoldActive = false;
  showGame();
}

void restartDrop(unsigned long now) {
  dropPosition = LED_COUNT / 2;
  lastStepAt = now;
  state = PLAYING;
  showGame();
}

void registerCatch(unsigned long now) {
  score++;
  direction = -direction;
  state = score >= WIN_SCORE ? WIN_ANIMATION : CATCH_FLASH;
  stateStartedAt = now;
  showSolid(strip.Color(0, 180, 35));
}

void checkStartGesture(unsigned long now) {
  if (leftButton.pressed && rightButton.pressed) {
    if (!startHoldActive) {
      startHoldActive = true;
      bothPressedAt = now;
    } else if (now - bothPressedAt >= START_HOLD_MS) {
      startGame(now);
    }
  } else {
    startHoldActive = false;
  }
}

void updatePlaying(unsigned long now) {
  bool leftCatch = direction < 0 && dropPosition < CATCH_ZONE_SIZE &&
                   leftButton.pressedEvent;
  bool rightCatch = direction > 0 && dropPosition >= LED_COUNT - CATCH_ZONE_SIZE &&
                    rightButton.pressedEvent;

  if (leftCatch || rightCatch) {
    registerCatch(now);
    return;
  }

  unsigned long speedUp = (unsigned long)score * 3;
  if (speedUp > START_STEP_MS - MIN_STEP_MS) {
    speedUp = START_STEP_MS - MIN_STEP_MS;
  }
  unsigned long stepMs = START_STEP_MS - speedUp;
  if (now - lastStepAt < stepMs) {
    return;
  }

  lastStepAt = now;
  dropPosition += direction;
  if (dropPosition < 0 || dropPosition >= LED_COUNT) {
    dropPosition = constrain(dropPosition, 0, LED_COUNT - 1);
    state = MISS_FLASH;
    stateStartedAt = now;
    direction = -direction;
    showSolid(strip.Color(180, 0, 0));
    return;
  }
  showGame();
}

void updateWinAnimation(unsigned long now) {
  unsigned long elapsed = now - stateStartedAt;
  if (elapsed >= 6000) {
    state = WAITING;
    startHoldActive = false;
    return;
  }

  for (uint16_t i = 0; i < LED_COUNT; i++) {
    uint16_t hue = (uint16_t)(i * 65535UL / LED_COUNT + elapsed * 35UL);
    strip.setPixelColor(i, strip.gamma32(strip.ColorHSV(hue)));
  }
  strip.show();
}

void setup() {
  leftButton.begin();
  rightButton.begin();
  strip.begin();
  strip.setBrightness(BRIGHTNESS);
  strip.show();
}

void loop() {
  unsigned long now = millis();
  leftButton.update(now);
  rightButton.update(now);

  switch (state) {
    case WAITING:
      showWaiting(now);
      checkStartGesture(now);
      break;

    case PLAYING:
      updatePlaying(now);
      break;

    case CATCH_FLASH:
      if (now - stateStartedAt >= 300) {
        lastStepAt = now;
        state = PLAYING;
        showGame();
      }
      break;

    case MISS_FLASH:
      if (now - stateStartedAt >= 650) {
        restartDrop(now);
      }
      break;

    case WIN_ANIMATION:
      updateWinAnimation(now);
      break;
  }
}
```

## Enkle justeringer

- Lettere spill: Oek `CATCH_ZONE_SIZE` fra `3` til `4` eller `5`.
- Kortere spill: Reduser `WIN_SCORE` fra `20` til for eksempel `12`.
- Langsommere spill: Oek `START_STEP_MS` og `MIN_STEP_MS`.
- Lysere eller svakere lys: Endre `BRIGHTNESS` mellom `20` og `100`.

Verdiene ligger samlet oeverst i koden. Unngaa full lysstyrke uten aa beregne
strombehovet og bruke en stromforsyning som taaler belastningen.
