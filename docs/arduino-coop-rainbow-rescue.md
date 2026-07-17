# Arduino-spill: Rainbow Rescue

## Kort om spillet
Dette er et samarbeidsspill for to barn. En WS2812B-lyslenke med 45 lys ligger som en "stjernevei" mellom spillerne. En liten stjerne beveger seg langs lenken. Når stjernen når en spiller, må den spilleren trykke på sin knapp for å sende stjernen videre. Hvis begge spillerne trykker samtidig mens stjernen er i midten, får stjernen en magisk boost og hopper lengre.

Målet er å holde stjernen i gang i 20 gode sendinger. Da blir hele lyslenken en glad regnbuefest.

## Hvordan det fungerer
- En spiller sitter i hver ende av lyslenken.
- Når stjernen er ved venstre ende, må venstre spiller trykke på knappen.
- Når stjernen er ved høyre ende, må høyre spiller trykke på knappen.
- Hvis begge trykker samtidig, blir stjernen superhurtig og hopper lenger.
- Hvis en spiller trykker feil tid eller på feil side, blir spillet over og lysene blir røde.

## Koble opp
- WS2812B-data til Arduino GPIO-pin 3
- Knapp 1 til GPIO-pin 5
- Knapp 2 til GPIO-pin 8
- Begge knapper kobles til GND
- 5V til lyslenken sin +5V
- GND til lyslenken sin GND
- Bruk gjerne en 330 ohm motstand mellom Arduino-pin 3 og data-innen på lyslenken

## Forberedelser i Arduino IDE
- Installer biblioteket: Adafruit NeoPixel
- Velg board: Arduino Uno
- Velg riktig port

## Arduino-kode
```cpp
#include <Adafruit_NeoPixel.h>

const uint8_t LED_PIN = 3;
const uint8_t BTN_LEFT_PIN = 5;
const uint8_t BTN_RIGHT_PIN = 8;
const uint8_t NUM_LEDS = 45;
const uint8_t BRIGHTNESS = 90;

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

enum GameState {
  WAIT_LEFT,
  TRAVELING,
  WAIT_RIGHT,
  GAME_OVER,
  GAME_WIN
};

GameState state = WAIT_LEFT;
int pos = 0;
int direction = 1;
unsigned long lastMove = 0;
unsigned long flashUntil = 0;
uint32_t flashColor = 0;
int passes = 0;
int targetPasses = 20;
unsigned long moveInterval = 180;

void setup() {
  pinMode(BTN_LEFT_PIN, INPUT_PULLUP);
  pinMode(BTN_RIGHT_PIN, INPUT_PULLUP);

  strip.begin();
  strip.setBrightness(BRIGHTNESS);
  strip.show();

  startAnimation();
}

void loop() {
  bool leftPressed = (digitalRead(BTN_LEFT_PIN) == LOW);
  bool rightPressed = (digitalRead(BTN_RIGHT_PIN) == LOW);

  if (state == GAME_OVER) {
    if (leftPressed || rightPressed) {
      resetGame();
    }
  } else if (state == GAME_WIN) {
    if (leftPressed || rightPressed) {
      resetGame();
    }
  } else {
    handleButtons(leftPressed, rightPressed);
    updateTravel();
  }

  drawScene();
  strip.show();
  delay(10);
}

void handleButtons(bool leftPressed, bool rightPressed) {
  if (state == WAIT_LEFT) {
    if (leftPressed) {
      startMove(1, 1);
    } else if (rightPressed) {
      triggerMiss();
    }
    return;
  }

  if (state == WAIT_RIGHT) {
    if (rightPressed) {
      startMove(NUM_LEDS - 2, -1);
    } else if (leftPressed) {
      triggerMiss();
    }
    return;
  }

  if (state == TRAVELING) {
    if (leftPressed && rightPressed) {
      pos += direction * 2;
      if (pos < 0) pos = 0;
      if (pos >= NUM_LEDS) pos = NUM_LEDS - 1;
      flashColor = strip.Color(255, 0, 255);
      flashUntil = millis() + 100;
      lastMove = millis();
    }
  }
}

void startMove(int startPos, int newDirection) {
  pos = startPos;
  direction = newDirection;
  state = TRAVELING;
  passes++;
  if (passes >= targetPasses) {
    state = GAME_WIN;
    return;
  }

  moveInterval = max(80, moveInterval - 5);
  lastMove = millis();
  flashColor = strip.Color(0, 255, 0);
  flashUntil = millis() + 120;
}

void updateTravel() {
  if (state != TRAVELING) {
    return;
  }

  if (millis() - lastMove < moveInterval) {
    return;
  }

  lastMove = millis();

  pos += direction;

  if (direction > 0) {
    if (pos >= NUM_LEDS - 1) {
      pos = NUM_LEDS - 1;
      state = WAIT_RIGHT;
      flashColor = strip.Color(255, 140, 0);
      flashUntil = millis() + 140;
    }
  } else {
    if (pos <= 0) {
      pos = 0;
      state = WAIT_LEFT;
      flashColor = strip.Color(255, 140, 0);
      flashUntil = millis() + 140;
    }
  }
}

void triggerMiss() {
  state = GAME_OVER;
  flashColor = strip.Color(255, 0, 0);
  flashUntil = millis() + 220;
}

void resetGame() {
  state = WAIT_LEFT;
  pos = 0;
  direction = 1;
  passes = 0;
  moveInterval = 180;
  lastMove = millis();
}

void drawScene() {
  strip.clear();

  if (state == GAME_OVER) {
    for (int i = 0; i < NUM_LEDS; i++) {
      strip.setPixelColor(i, strip.Color(80, 0, 0));
    }
    strip.setPixelColor(pos, strip.Color(255, 255, 255));
    return;
  }

  if (state == GAME_WIN) {
    for (int i = 0; i < NUM_LEDS; i++) {
      uint8_t hue = (millis() / 20 + i * 5) & 255;
      strip.setPixelColor(i, wheel(hue));
    }
    strip.setPixelColor(pos, strip.Color(255, 255, 255));
    return;
  }

  if (flashUntil > millis()) {
    for (int i = 0; i < NUM_LEDS; i++) {
      strip.setPixelColor(i, flashColor);
    }
  } else {
    for (int i = 0; i < NUM_LEDS; i++) {
      uint8_t hue = map(i, 0, NUM_LEDS - 1, 0, 255);
      strip.setPixelColor(i, wheel(hue));
    }
  }

  if (state == WAIT_LEFT) {
    strip.setPixelColor(0, strip.Color(0, 255, 0));
  } else if (state == WAIT_RIGHT) {
    strip.setPixelColor(NUM_LEDS - 1, strip.Color(255, 140, 0));
  }

  strip.setPixelColor(pos, strip.Color(255, 255, 255));
}

void startAnimation() {
  for (int i = 0; i < NUM_LEDS; i++) {
    strip.clear();
    strip.setPixelColor(i, strip.Color(255, 255, 255));
    strip.show();
    delay(18);
  }
  strip.clear();
  strip.show();
}

uint32_t wheel(byte wheelPos) {
  wheelPos = 255 - wheelPos;
  if (wheelPos < 85) {
    return strip.Color(255 - wheelPos * 3, 0, wheelPos * 3);
  }
  if (wheelPos < 170) {
    wheelPos -= 85;
    return strip.Color(0, wheelPos * 3, 255 - wheelPos * 3);
  }
  wheelPos -= 170;
  return strip.Color(wheelPos * 3, 255 - wheelPos * 3, 0);
}
```

## Tips for å få det til å føles ekstra gøy
- Start med lav hastighet og øk tempoet litt etter hvert.
- La barna være i samme rom og rope "nå!" når stjernen kommer frem.
- Hvis du vil, kan du bytte ut stjernen med et hjerte, en rakett eller en liten drage.

Ferdig, kom og tørk!
