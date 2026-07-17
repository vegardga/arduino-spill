# Lys-stafett: Et samarbeidsspill for Arduino

Dette er et enkelt og engasjerende spill for to spillere, designet for barn. Spillerne må samarbeide for å sende et lys frem og tilbake mellom seg.

## Komponenter

*   1 x Arduino Uno
*   1 x WS2812B LED-lyslenke (45 piksler)
*   2 x Trykknapper (momentary push buttons)
*   Koblingsledninger

## Kobling

1.  **Lyslenke**:
    *   **5V** til 5V på Arduino.
    *   **GND** til GND på Arduino.
    *   **DIN** (Data inn) til pin **3** på Arduino.
2.  **Knapp 1 (Spiller 1)**:
    *   Ene siden til pin **5** på Arduino.
    *   Andre siden til **GND** på Arduino.
3.  **Knapp 2 (Spiller 2)**:
    *   Ene siden til pin **8** på Arduino.
    *   Andre siden til **GND** på Arduino.

## Spilleregler

1.  Spillet starter med at den første LED-en lyser i en klar farge. Dette er "stafettpinnen".
2.  Spiller 1 (ved den lysende enden) trykker på knappen sin for å "sende" lyset over til Spiller 2.
3.  Lyset vil nå reise langs lyslenken mot Spiller 2.
4.  Spiller 2 må trykke på knappen sin akkurat i det lyset når den siste LED-en.
5.  Hvis timingen er riktig, vil hele lyslenken blinke grønt for å vise at de klarte det! Lyset blir deretter "sendt" tilbake mot Spiller 1.
6.  Hvis Spiller 2 trykker for tidlig eller for sent, "mister" de lyset. Hele lyslenken vil blinke rødt, og spillet starter på nytt fra Spiller 1.
7.  Målet er å se hvor mange ganger dere klarer å sende lyset frem og tilbake uten å miste det! For hver vellykkede runde øker hastigheten på lyset, slik at det blir vanskeligere.

## Arduino-kode

Før du laster opp koden, må du installere "Adafruit NeoPixel"-biblioteket via Arduino IDE.
Gå til `Tools` > `Manage Libraries...`, søk etter `Adafruit NeoPixel` og trykk `Install`.

```cpp
#include <Adafruit_NeoPixel.h>

// Definerer pinner og antall lysdioder
#define BUTTON_PIN_1      5
#define BUTTON_PIN_2      8
#define LED_PIN           3
#define NUM_LEDS          45

// Oppretter et NeoPixel-objekt
Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUM_LEDS, LED_PIN, NEO_GRB + KHZ800);

// Spillets tilstandsvariabler
enum GameState {
  READY_TO_SEND, // Klar for at en spiller skal sende lyset
  BALL_IN_MOTION,  // Lyset er på vei over
  GAME_OVER,       // Spillet er tapt
  LEVEL_UP         // Vellykket runde
};

GameState currentState = READY_TO_SEND;
int currentPosition = 0;              // Posisjonen til lyset (0 til NUM_LEDS-1)
int direction = 1;                    // 1 = fra spiller 1 til 2, -1 = fra spiller 2 til 1
int currentLevel = 1;                 // Nåværende nivå, påvirker hastighet
int travelSpeed = 25;                 // Millisekunder mellom hvert steg (lavere = raskere)
unsigned long lastMoveTime = 0;       // Tidspunkt for forrige bevegelse

// Farger
uint32_t colorBall = strip.Color(255, 255, 255); // Hvitt lys for "ballen"
uint32_t colorSuccess = strip.Color(0, 255, 0);   // Grønt for suksess
uint32_t colorFail = strip.Color(255, 0, 0);       // Rødt for feil
uint32_t colorOff = strip.Color(0, 0, 0);         // Av

void setup() {
  // Setter opp knappene med intern pull-up-motstand
  // Dette gjør at knappen leser HIGH når den ikke er trykket, og LOW når den er trykket.
  pinMode(BUTTON_PIN_1, INPUT_PULLUP);
  pinMode(BUTTON_PIN_2, INPUT_PULLUP);

  // Starter lyslenken
  strip.begin();
  strip.show(); // Initialiserer alle piksler til 'av'
  strip.setBrightness(50); // Juster lysstyrken (0-255)
  
  // Plasserer den første ballen hos spiller 1
  resetGame();
}

void loop() {
  // Håndterer de ulike tilstandene i spillet
  switch (currentState) {
    case READY_TO_SEND:
      handleReadyState();
      break;
    case BALL_IN_MOTION:
      handleMotionState();
      break;
    case LEVEL_UP:
      handleLevelUpState();
      break;
    case GAME_OVER:
      handleGameOverState();
      break;
  }
}

// Håndterer logikk når spillet er klart for at en spiller skal sende
void handleReadyState() {
  // Venter på at riktig spiller trykker på knappen
  if (direction == 1 && digitalRead(BUTTON_PIN_1) == LOW) {
    // Spiller 1 sender
    strip.setPixelColor(currentPosition, colorOff); // Slå av lyset på startposisjonen
    currentState = BALL_IN_MOTION;
    lastMoveTime = millis();
  } else if (direction == -1 && digitalRead(BUTTON_PIN_2) == LOW) {
    // Spiller 2 sender
    strip.setPixelColor(currentPosition, colorOff); // Slå av lyset på startposisjonen
    currentState = BALL_IN_MOTION;
    lastMoveTime = millis();
  }
}

// Håndterer logikk når lyset er i bevegelse
void handleMotionState() {
  unsigned long currentTime = millis();

  // Flytter lyset ett steg hvis det har gått nok tid
  if (currentTime - lastMoveTime > travelSpeed) {
    lastMoveTime = currentTime;

    // Slå av den gamle posisjonen
    strip.setPixelColor(currentPosition, colorOff);

    // Flytt til neste posisjon
    currentPosition += direction;

    // Slå på den nye posisjonen
    strip.setPixelColor(currentPosition, colorBall);
    strip.show();
  }
  
  // Sjekker om lyset har nådd slutten
  if ((direction == 1 && currentPosition >= NUM_LEDS - 1) || (direction == -1 && currentPosition <= 0)) {
    // Lyset er fremme, venter på at mottakeren trykker
    unsigned long arrivalTime = millis();
    // Gir spilleren et lite "vindu" (her 3*travelSpeed ms) til å trykke
    while (millis() - arrivalTime < (unsigned long)(travelSpeed * 4)) {
      if ((direction == 1 && digitalRead(BUTTON_PIN_2) == LOW) || (direction == -1 && digitalRead(BUTTON_PIN_1) == LOW)) {
        // Riktig timing!
        currentState = LEVEL_UP;
        return;
      }
    }
    // For sent!
    currentState = GAME_OVER;
  }
  // Sjekker om noen trykker for tidlig
  else if ((direction == 1 && digitalRead(BUTTON_PIN_2) == LOW) || (direction == -1 && digitalRead(BUTTON_PIN_1) == LOW)) {
     currentState = GAME_OVER;
  }
}

// Håndterer feiltilstand
void handleGameOverState() {
  flashColor(colorFail, 3); // Blink rødt 3 ganger
  resetGame(); // Start spillet på nytt
}

// Håndterer vellykket runde
void handleLevelUpState() {
  flashColor(colorSuccess, 2); // Blink grønt 2 ganger
  
  // Bytt retning
  direction *= -1; 
  
  // Øk nivå og hastighet
  currentLevel++;
  if (travelSpeed > 5) { // Setter en maks hastighet
      travelSpeed -= 2; 
  }
  
  // Sikrer at posisjonen er innenfor grensene før vi fortsetter
  if(direction == 1) {
    currentPosition = 0;
  } else {
    currentPosition = NUM_LEDS - 1;
  }
  strip.clear();
  strip.setPixelColor(currentPosition, colorBall);
  strip.show();

  currentState = READY_TO_SEND;
}

// Tilbakestiller spillet til start
void resetGame() {
  strip.clear();
  currentLevel = 1;
  travelSpeed = 25;
  direction = 1; // Start alltid fra spiller 1
  currentPosition = 0;
  
  strip.setPixelColor(currentPosition, colorBall);
  strip.show();
  
  currentState = READY_TO_SEND;
}

// Hjelpefunksjon for å blinke hele stripen med en farge
void flashColor(uint32_t color, int flashes) {
  for (int i = 0; i < flashes; i++) {
    for (int j = 0; j < NUM_LEDS; j++) {
      strip.setPixelColor(j, color);
    }
    strip.show();
    delay(150);
    strip.clear();
    strip.show();
    delay(150);
  }
}
```
