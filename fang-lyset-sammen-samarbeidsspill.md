# Fang Lyset Sammen! 🌟

Et samarbeidsspill for to spillere, laget for barn under 10 år.

## Historien

Et lysende energiball suser frem og tilbake mellom dere to. Dere sitter i hver
deres ende av lyslenken. **Når ballen kommer helt bort til DIN side, må du trykke
på knappen din for å sprette den tilbake!**

- Trykker du **for tidlig** eller **for sent** – da mister dere ballen, alt blinker
  rødt, og dere starter på nytt.
- Klarer dere å sprette ballen frem og tilbake, går den **litt raskere for hver
  gang**. Spennende!
- For hver vellykkede sprett fyller en **grønn seiersprikk** seg opp på midten.
- Klarer dere **10 spretter sammen**, vinner dere – og hele lenken feirer med et
  regnbue-lysshow! 🎉

Dette er et **samarbeidsspill**: ingen vinner alene. Dere må hjelpe hverandre og
holde takten sammen.

## Utstyr

| Del                   | Antall | Kobling               |
| --------------------- | ------ | --------------------- |
| Arduino Uno           | 1      | –                     |
| WS2812B-lyslenke      | 45 lys | Data → GPIO-pin **3** |
| Trykknapp (spiller 1) | 1      | GPIO-pin **5**        |
| Trykknapp (spiller 2) | 1      | GPIO-pin **8**        |

### Koblingsskjema

- **Lyslenke:** Data-inn til pin 3, `+5V` til `5V`, `GND` til `GND`.
  (Bruker mange lys mye strøm, kan en ekstern 5V-strømforsyning brukes. For lav
  lysstyrke, som i denne koden, går det fint på USB.)
- **Knappene:** Koden bruker interne pull-up-motstander. Koble derfor hver knapp
  mellom sin pin og **GND**. Ingen ekstra motstand trengs.
  - Knapp 1: mellom pin 5 og GND
  - Knapp 2: mellom pin 8 og GND

## Slik installerer du

1. Åpne **Arduino IDE**.
2. Installer biblioteket **Adafruit NeoPixel**:
   _Verktøy → Administrer bibliotek → søk «Adafruit NeoPixel» → Installer._
3. Lim inn koden nedenfor, velg **Arduino Uno** som kort, og last opp.

## Slik spiller dere

1. Ved oppstart glir et hvitt lys rolig frem og tilbake – dette er "hvilemodus".
   Trykk på en knapp for å starte!
2. Følg med på det lysende energiballet.
3. **Trykk knappen din i det øyeblikket ballen når din ende** (de siste lysene på
   din side lyser opp som et "trykk-nå"-signal).
4. Samarbeid, tell høyt sammen, og hei hverandre frem!

---

## Arduino-kode

```cpp
#include <Adafruit_NeoPixel.h>

// ---------- Innstillinger ----------
#define LED_PIN     3
#define LED_COUNT   45
#define BUTTON_1    5   // Spiller 1 (venstre ende)
#define BUTTON_2    8   // Spiller 2 (høyre ende)

#define BRIGHTNESS  60      // 0-255, holdt lavt så USB-strøm rekker
#define WIN_SCORE   10      // Antall spretter for å vinne
#define HIT_ZONE    4       // Hvor mange lys i enden som er "trykk-sonen"

Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

// ---------- Spilltilstand ----------
enum State { IDLE, PLAYING, MISS, WIN };
State state = IDLE;

float ballPos      = 0;      // Ballens posisjon (0 .. LED_COUNT-1)
int   direction    = 1;      // 1 = mot spiller 2, -1 = mot spiller 1
float ballSpeed    = 0.25;   // Lys per oppdatering
int   score        = 0;

unsigned long lastMove = 0;
const int moveInterval = 16; // ms mellom hver bevegelse (~60 fps)

// Knapp-hjelpere (aktiv-lav med intern pull-up)
bool btn1Prev = false;
bool btn2Prev = false;

bool pressed(int pin) {
  return digitalRead(pin) == LOW;   // trykket = LOW
}

// Fanger et NYTT trykk (bare i det knappen går fra sluppet til trykket)
bool justPressed(int pin, bool &prev) {
  bool now = pressed(pin);
  bool edge = now && !prev;
  prev = now;
  return edge;
}

void setup() {
  pinMode(BUTTON_1, INPUT_PULLUP);
  pinMode(BUTTON_2, INPUT_PULLUP);
  strip.begin();
  strip.setBrightness(BRIGHTNESS);
  strip.show();
  randomSeed(analogRead(A0));
}

void loop() {
  switch (state) {
    case IDLE:    idleMode();   break;
    case PLAYING: playMode();   break;
    case MISS:    missMode();   break;
    case WIN:     winMode();    break;
  }
}

// ---------- Hvilemodus: rolig lys som glir frem og tilbake ----------
void idleMode() {
  static float p = 0;
  static int   d = 1;
  p += 0.15 * d;
  if (p <= 0 || p >= LED_COUNT - 1) d = -d;

  strip.clear();
  int i = (int)p;
  strip.setPixelColor(i, strip.Color(60, 60, 60));
  if (i > 0)            strip.setPixelColor(i - 1, strip.Color(20, 20, 20));
  if (i < LED_COUNT-1)  strip.setPixelColor(i + 1, strip.Color(20, 20, 20));
  strip.show();
  delay(20);

  // Start spillet når noen trykker
  if (pressed(BUTTON_1) || pressed(BUTTON_2)) {
    startGame();
  }
}

void startGame() {
  score     = 0;
  ballSpeed = 0.25;
  ballPos   = 0;
  direction = 1;
  btn1Prev  = pressed(BUTTON_1);
  btn2Prev  = pressed(BUTTON_2);
  state     = PLAYING;
  countdown();
}

// Liten nedtelling: 3-2-1 med farger
void countdown() {
  uint32_t colors[3] = {
    strip.Color(255, 0, 0),
    strip.Color(255, 150, 0),
    strip.Color(0, 200, 0)
  };
  for (int c = 0; c < 3; c++) {
    for (int i = 0; i < LED_COUNT; i++) strip.setPixelColor(i, colors[c]);
    strip.show();
    delay(400);
    strip.clear();
    strip.show();
    delay(150);
  }
}

// ---------- Selve spillet ----------
void playMode() {
  unsigned long now = millis();
  if (now - lastMove >= moveInterval) {
    lastMove = now;
    ballPos += ballSpeed * direction;
  }

  // Sjekk knappetrykk (kun nye trykk)
  bool p1 = justPressed(BUTTON_1, btn1Prev);
  bool p2 = justPressed(BUTTON_2, btn2Prev);

  // Spiller 1 sin sone er de første HIT_ZONE lysene
  bool inZone1 = (ballPos <= HIT_ZONE - 1);
  // Spiller 2 sin sone er de siste HIT_ZONE lysene
  bool inZone2 = (ballPos >= LED_COUNT - HIT_ZONE);

  if (p1) {
    if (inZone1 && direction == -1) { successHit(1); }
    else { miss(); return; }
  }
  if (p2) {
    if (inZone2 && direction == 1) { successHit(-1); }
    else { miss(); return; }
  }

  // Bommet: ballen traff enden uten at knappen ble trykket
  if (ballPos < 0 || ballPos > LED_COUNT - 1) {
    miss();
    return;
  }

  drawBall();
}

// Vellykket sprett
void successHit(int newDir) {
  direction = newDir;
  // Sett ballen akkurat innenfor kanten så den ikke "bommer" med en gang
  ballPos = constrain(ballPos, 0, LED_COUNT - 1);
  score++;

  // Grønt blink i spillerens ende som bekreftelse
  flashEnd(newDir == 1 ? 1 : 2, strip.Color(0, 255, 0));

  // Litt raskere for hver sprett
  ballSpeed += 0.05;

  if (score >= WIN_SCORE) {
    state = WIN;
  }
}

// Tegn ballen + poeng-prikker på midten
void drawBall() {
  strip.clear();

  // "Trykk-nå"-signal: lys opp sonen når ballen nærmer seg en ende
  if (direction == -1 && ballPos <= HIT_ZONE + 2) {
    for (int i = 0; i < HIT_ZONE; i++)
      strip.setPixelColor(i, strip.Color(0, 0, 40));
  }
  if (direction == 1 && ballPos >= LED_COUNT - HIT_ZONE - 3) {
    for (int i = LED_COUNT - HIT_ZONE; i < LED_COUNT; i++)
      strip.setPixelColor(i, strip.Color(0, 0, 40));
  }

  // Ballen med en liten hale
  int i = (int)ballPos;
  strip.setPixelColor(i, strip.Color(255, 255, 255));
  if (i - direction >= 0 && i - direction < LED_COUNT)
    strip.setPixelColor(i - direction, strip.Color(80, 80, 120));

  // Poeng-prikker på midten (grønne): en for hver sprett
  int mid = LED_COUNT / 2;
  for (int s = 0; s < score; s++) {
    int offset = (s % 2 == 0) ? (s / 2) : -((s / 2) + 1);
    int pos = mid + offset;
    if (pos >= 0 && pos < LED_COUNT)
      strip.setPixelColor(pos, strip.Color(0, 120, 0));
  }

  strip.show();
}

// Kort blink i en ende
void flashEnd(int player, uint32_t color) {
  int start = (player == 1) ? 0 : LED_COUNT - HIT_ZONE;
  for (int i = start; i < start + HIT_ZONE; i++)
    strip.setPixelColor(i, color);
  strip.show();
  delay(60);
}

// ---------- Bommet ----------
void miss() {
  state = MISS;
}

void missMode() {
  // Alt blinker rødt 3 ganger
  for (int b = 0; b < 3; b++) {
    for (int i = 0; i < LED_COUNT; i++)
      strip.setPixelColor(i, strip.Color(255, 0, 0));
    strip.show();
    delay(250);
    strip.clear();
    strip.show();
    delay(250);
  }
  state = IDLE;   // Tilbake til hvilemodus – prøv igjen sammen!
}

// ---------- Seier ----------
void winMode() {
  // Regnbue-feiring som løper langs lenken
  for (int loop = 0; loop < 3; loop++) {
    for (int j = 0; j < 256; j += 4) {
      for (int i = 0; i < LED_COUNT; i++) {
        strip.setPixelColor(i, wheel((i * 256 / LED_COUNT + j) & 255));
      }
      strip.show();
      delay(8);
    }
  }
  // Grønt "seiersblink"
  for (int b = 0; b < 4; b++) {
    for (int i = 0; i < LED_COUNT; i++)
      strip.setPixelColor(i, strip.Color(0, 255, 0));
    strip.show();
    delay(200);
    strip.clear();
    strip.show();
    delay(200);
  }
  state = IDLE;
}

// Regnbue-hjelper
uint32_t wheel(byte pos) {
  pos = 255 - pos;
  if (pos < 85)  return strip.Color(255 - pos * 3, 0, pos * 3);
  if (pos < 170) { pos -= 85; return strip.Color(0, pos * 3, 255 - pos * 3); }
  pos -= 170;    return strip.Color(pos * 3, 255 - pos * 3, 0);
}
```

## Tips for foreldre / voksne

- **For yngre barn:** øk `HIT_ZONE` (f.eks. til `6`) og senk start-`ballSpeed`
  (f.eks. `0.18`) for enklere spill.
- **For større utfordring:** senk `HIT_ZONE` til `3` eller øk fartsøkningen
  (`ballSpeed += 0.08`).
- **For færre runder:** senk `WIN_SCORE` til f.eks. `6`.
- Blir lysene for svake eller for sterke? Juster `BRIGHTNESS` (0–255).

God fornøyelse – og husk: dere vinner **sammen**! 💚
