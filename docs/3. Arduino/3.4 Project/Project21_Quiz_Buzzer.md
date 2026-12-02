# Project 21: Quiz Buzzer

## Overview

Make a two-player quiz buzzer with two tactile switches, a four-digit display, and a buzzer. The display splits in two: the **first two digits are the countdown** (press the on-board BOOT button and it counts down from `03` by 1 each second to `00`), and the **last two digits show who buzzed in** (standby `00`, `01` for player 1 on IO2, `02` for player 2 on IO3 - there is always a number in all four digits). BOOT starts and resets the round, and the player buttons **work only after BOOT's countdown reaches `00`** (presses during standby or while at `03`/`02`/`01` are ignored, which prevents jumping the gun). A press locks it: the display **freezes** (nothing can change it without pressing BOOT to reset) and the buzzer sounds for about 1.5 seconds; there is no automatic reset, so BOOT must be pressed again to return to `00`.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Tactile switch, 12*12*7.3MM, four-pin, black cap, through-hole x2 | ![Img](../../media/thumb_tactile_switch.png) |
| 7-segment display 3461AS 4-digit 0.36-inch common-cathode red ×1 | ![Img](../../media/thumb_seven_seg_4digit.png) |
| Buzzer, passive, 12*8.5MM, 5V, 2K x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ resistor x1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ resistor x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Resistor, metal film colour band, 1/4W 1%, 220Ω x8 | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL x18 | ![Img](../../media/thumb_dupont_mm.png) |

> Starting and resetting use the board's **on-board BOOT button** (GPIO0) with no extra wiring, which is why it is not in the parts list.

## Getting to Know the Components

A tactile switch closes when pressed and opens when released; of its four legs the adjacent pairs are connected, so straddling the breadboard centre gap gives two usable terminals, and we use it to stand in for a quiz button. The 3461AS is a four-digit common-cathode display, each digit made of segments a-g plus a decimal point; of its 12 pins, 8 are segments and 4 are the common terminals of the individual digits, and the segment pins must have series resistors for current limiting. A passive buzzer has no oscillator inside, so a steady high level makes no sound - the board must send a square wave (this one resonates at 2K, and the program sends 2700Hz, which also sounds fine). In this project the buzzer is driven through an NPN transistor: the PWM from IO15 controls the transistor through a 1kΩ resistor, the 10kΩ resistor pulls the base down to GND, and the buzzer sits between 5V and the transistor, so the GPIO never drives the load directly.

**12×12 Tactile Switch (22700069)**

|Item|Specification|
| --- | --- |
|Type|12×12 Tactile Switch|
|Pin|4 pins, with internal connection between the two pins on the same side|
|Connection|One pin is connected to the signal, and the other pin is connected to GND. Press to pull the signal low.|
|Operating Mode|Press to connect, release to disconnect; mechanical jitter requires software debouncing.|
|Accessory|A24 Keycap Compatible|
|Dimensions| 12 × 12 × 7.3mm |

**3461AS Four-Digit 7-Segment Display (27200008)**

|Item|Specification|
| --- | --- |
| Type | 4-digit common-cathode 7-segment display (3461AS) |
| Digits | 4 digits, 0.36-inch character height, red |
| Segments | a~g seven segments + decimal point dp per digit |
| Pin | 12 pins = 8 segment pins + 4 digit common terminals |
| Polarity | Common cathode; a digit is selected by pulling its common terminal low |
| Current Limiting | A 220 ohm resistor in series with each segment pin |
| Operating Mode | Dynamic scanning, lighting digits in turn so persistence of vision blends them |

**Passive Buzzer (24900004)**

|Item|Specification|
| --- | --- |
| Type | Passive buzzer (no internal oscillator circuit) |
| Pin | 2 pins: red wire to 5V, black wire to the transistor collector |
| Power Supply | 5V (supplied by the board's V header) |
| Drive | IO15 controls the transistor through a 1kΩ resistor; the 10kΩ resistor pulls the base down to GND |
| Operating Mode | Needs a PWM square wave to sound; a steady high level does nothing |
| Frequency | Resonance at 2kHz, loudest near the resonance point; this program sends 2700Hz, and changing the frequency changes the pitch |
| Common Uses | Alarms, prompts, doorbells |

**Metal Film Resistor 220Ω (24200172)**

|Item|Specification|
| --- | --- |
| Type | Metal film colour-band resistor |
|Resistance| 220Ω |
|Power / Tolerance| 1/4W, ±1% |
|Polarity|Non-polarized|
| Common Uses | LED current limiting; 7-segment segment current limiting |
| Mounting | Through-hole / breadboard |

## How It Works

One end of each tactile switch goes to IO2 and IO3 and the other ends share a ground; with internal pull-up they normally read high, and being pulled low to LOW when pressed means someone buzzed in. The display's 8 segment pins go through 220 ohm resistors to IO12/IO13/IO11/IO10/IO48/IO47/IO42/IO41, and the 4 digit selects go to IO40/IO38/IO21/IO20; only one digit is lit at a time for 3 milliseconds, and persistence of vision makes all four look lit together - the first two digits show the countdown and the last two show the buzzer's number.

The whole machine has three states: `IDLE` standby, `COUNT` countdown, and `LOCKED` locked:

*   At power-up it sits in `IDLE` showing `0000`. Press BOOT (GPIO0, internal pull-up, low when pressed) to enter `COUNT`, counting down from `03` by 1 each second to `00`.
*   Player buttons are live only after the countdown reaches `00`; whichever is read low first locks in as the winner and enters `LOCKED`, with the last two digits becoming `01` (IO2) or `02` (IO3).
*   Locking also calls `tone()` to make IO15 output a 2700Hz square wave, driving the transistor through the 1kΩ resistor so the buzzer between 5V and the transistor sounds for 1.5 seconds; the 10kΩ resistor pulls the base down to GND. The GPIO only outputs the control signal and never drives the buzzer directly, and **do not feed DC to the buzzer**.
*   At the moment of buzzing the four digits freeze, and neither the countdown nor the other buttons can change them; another press of BOOT returns to `IDLE`. BOOT does nothing during the countdown, and if nobody buzzes in after it reaches zero it stays at `00`, where a player button can still lock it.

BOOT uses "two consecutive frames plus edge detection", triggering only at the instant it goes from released to pressed and not repeating while held. The player buttons use the **50ms debounce** from the basic button experiment: any change in the reading restarts the timer, the level must stay stable for more than 50 milliseconds to be confirmed, and it triggers once only on the stable press edge. The serial port at 115200 prints `secondsLeft=2/1/0` each second and `WINNER=1/2` after a buzz.

![Img](../../media/diagram_21_quiz_buzzer.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. All 12 yellow signal pins in the top digital area are needed for the display (exactly as in the basic 7-segment experiment), so the two buttons move to the IO2 and IO3 signal pins in the bottom ANALOG area. The buzzer is transistor-driven: run a blue jumper wire from the IO15 pin in the left blue header of the board through the 1kΩ resistor to the transistor base; the buzzer's operating current comes from the red V (5V) at the top. Connect as in the table below (note: the blue wire is the control line from IO15 to the transistor base, while the black wire runs from the buzzer negative to the transistor collector - they are not the same wire):

|Component Pin|Board Pin|Description|
|----------|------------|------|
| Display segment A | Top digital area yellow S (silkscreen IO12, GPIO12) | 220Ω in series |
| Display segment B | Top digital area yellow S (silkscreen IO13, GPIO13) | 220Ω in series |
| Display segment C | Top digital area yellow S (silkscreen IO11, GPIO11) | 220Ω in series |
| Display segment D | Top digital area yellow S (silkscreen IO10, GPIO10) | 220Ω in series |
| Display segment E | Top digital area yellow S (silkscreen IO48, GPIO48) | 220Ω in series |
| Display segment F | Top digital area yellow S (silkscreen IO47, GPIO47) | 220Ω in series |
| Display segment G | Top digital area yellow S (silkscreen IO42, GPIO42) | 220Ω in series |
| Display segment DP | Top digital area yellow S (silkscreen IO41, GPIO41) | 220Ω in series; not lit in this project |
| Display DIG1 (digit 1) | Top digital area yellow S (silkscreen IO40, GPIO40) | Direct connection |
| Display DIG2 (digit 2) | Top digital area yellow S (silkscreen IO38, GPIO38) | Direct connection |
| Display DIG3 (digit 3) | Top digital area yellow S (silkscreen IO21, GPIO21) | Direct connection |
| Display DIG4 (digit 4) | Top digital area yellow S (silkscreen IO20, GPIO20) | Direct connection |
| One end of button 1 | Bottom ANALOG area yellow S (silkscreen IO2, GPIO2) | Other end to the common negative |
| One end of button 2 | Bottom ANALOG area yellow S (silkscreen IO3, GPIO3) | Other end to the common negative |
| Other ends of both buttons | Common negative rail on the breadboard, one wire to the board's black G | Common ground |
| IO15 -> 1kΩ resistor -> transistor base | Left blue header pin (silkscreen IO15, GPIO15), brought out with a blue jumper wire | PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Breadboard negative rail, to the board's G | Base pull-down, prevents false triggering |
| Transistor emitter | Breadboard negative rail, to the board's G | Ground |
| Buzzer red wire | Top digital area red header V (5V) | 5V supplies the operating current |
| Buzzer black wire -> transistor collector | - | Switched on and off by the transistor |

**The BOOT button needs no wiring**: it is the small button on the board labelled BOOT, already connected to GPIO0 with a pull-up, and the program only reads it. Do not hold it down while powering up or downloading, or it may be taken as a signal to enter download mode.

The four common terminals of the display are DIG1-DIG4, already connected to IO40, IO38, IO21, and IO20 respectively - **do not ground them separately**, or all four digits will stay lit together. The two buttons straddle the breadboard centre gap, where the legs on the same side are connected, so use one leg for the signal and the other for the negative rail. **Do not connect the buzzer straight to IO15**: IO15 goes through the 1kΩ resistor to the transistor base, the 10kΩ resistor connects the base to GND, and the emitter goes to GND; the buzzer red wire goes to 5V and the black wire to the transistor collector. Do not connect 5V to IO15, and do not short the two buzzer terminals. After wiring, check once more against the table, then plug in USB power.

![Img](../../media/fritzing_21_keypad_7seg_buzzer_resistor.png)

## Example Code

This code shows `0000` in standby at power-up; press BOOT to start the `03` countdown, and the player buttons work only after it reaches `00` (condition `key != 0 && state == STATE_COUNT && secondsLeft == 0`); after the first player button is pressed the last two digits go from `00` to `01`/`02` with one long beep, and the countdown freezes at `00`; presses during standby and while at `03`/`02`/`01` are all ignored. Press BOOT again to reset to `0000`.

```cpp
/*
 * Filename    : Project21_Quiz_Buzzer
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int segA = 12;
const int segB = 13;
const int segC = 11;
const int segD = 10;
const int segE = 48;
const int segF = 47;
const int segG = 42;
const int segDP = 41;
const int digit1 = 40;
const int digit2 = 38;
const int digit3 = 21;
const int digit4 = 20;

const int buttonPins[2] = {2, 3}; // Player 1 on IO2, player 2 on IO3
const int buzzerPin = 15;
const int bootPin = 0; // onboard BOOT button

const int STATE_IDLE = 0;
const int STATE_COUNT = 1;
const int STATE_LOCKED = 2;

int state = STATE_IDLE;
int secondsLeft = 0;
int winner = 0;
int lastBoot = HIGH;
bool bootDown = false;
unsigned long lastTick = 0;

// Display buffer: same as Project 4, write 0/1 to each segment for digits 0-9
int digits[4] = {0, 0, 0, 0};
int lockedDigits[4] = {0, 0, 0, 0}; // snapshot taken at the buzz moment; display freezes after lock
byte digitPattern[10][8] = {
  {1,1,1,1,1,1,0,0}, // 0
  {0,1,1,0,0,0,0,0}, // 1
  {1,1,0,1,1,0,1,0}, // 2
  {1,1,1,1,0,0,1,0}, // 3
  {0,1,1,0,0,1,1,0}, // 4
  {1,0,1,1,0,1,1,0}, // 5
  {1,0,1,1,1,1,1,0}, // 6
  {1,1,1,0,0,0,0,0}, // 7
  {1,1,1,1,1,1,1,0}, // 8
  {1,1,1,1,0,1,1,0}  // 9
};

// Buzzer state machine: drive the passive buzzer with a tone() square wave, then stop
// Note: never feed DC to a passive buzzer with digitalWrite(HIGH); its low DC resistance overloads the pin and resets the board
unsigned long beepStart = 0;
bool beeping = false;

// Button debounce: same as Project 2, reset the timer on each reading change, confirm after a stable 50 ms, trigger once on the stable press edge
const unsigned long debounceDelay = 50;
int lastRaw[2] = {HIGH, HIGH}; // previous raw reading
int stableState[2] = {HIGH, HIGH}; // debounced stable state
unsigned long lastDebounceTime[2] = {0, 0};

void setup() {
  Serial.begin(115200);
  pinMode(segA, OUTPUT);
  pinMode(segB, OUTPUT);
  pinMode(segC, OUTPUT);
  pinMode(segD, OUTPUT);
  pinMode(segE, OUTPUT);
  pinMode(segF, OUTPUT);
  pinMode(segG, OUTPUT);
  pinMode(segDP, OUTPUT);
  pinMode(digit1, OUTPUT);
  pinMode(digit2, OUTPUT);
  pinMode(digit3, OUTPUT);
  pinMode(digit4, OUTPUT);
  digitalWrite(digit1, HIGH);
  digitalWrite(digit2, HIGH);
  digitalWrite(digit3, HIGH);
  digitalWrite(digit4, HIGH);

  pinMode(buttonPins[0], INPUT_PULLUP);
  pinMode(buttonPins[1], INPUT_PULLUP);
  pinMode(bootPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(buzzerPin, LOW);

  // At power-up no button is pressed; initialize raw readings and stable states to the current level
  lastRaw[0] = digitalRead(buttonPins[0]);
  lastRaw[1] = digitalRead(buttonPins[1]);
  stableState[0] = lastRaw[0];
  stableState[1] = lastRaw[1];
  Serial.println("Project21 ready. Press BOOT to start.");
}

// Same as Project 4 displayDigit: write 0/1 to each segment
void displayDigit(int num) {
  digitalWrite(segA, digitPattern[num][0]);
  digitalWrite(segB, digitPattern[num][1]);
  digitalWrite(segC, digitPattern[num][2]);
  digitalWrite(segD, digitPattern[num][3]);
  digitalWrite(segE, digitPattern[num][4]);
  digitalWrite(segF, digitPattern[num][5]);
  digitalWrite(segG, digitPattern[num][6]);
  digitalWrite(segDP, digitPattern[num][7]);
}

// Same as Project 4 scan: turn all four digits off, then pull the current digit low
void scanDisplay() {
  for (int i = 0; i < 4; i++) {
    digitalWrite(digit1, HIGH);
    digitalWrite(digit2, HIGH);
    digitalWrite(digit3, HIGH);
    digitalWrite(digit4, HIGH);
    if (i == 0) digitalWrite(digit1, LOW);
    else if (i == 1) digitalWrite(digit2, LOW);
    else if (i == 2) digitalWrite(digit3, LOW);
    else digitalWrite(digit4, LOW);
    if (digits[i] >= 0 && digits[i] <= 9) displayDigit(digits[i]);
    delay(3);
  }
}

void refreshDigits() {
  if (state == STATE_LOCKED) {
    // Freeze display after a buzz: do not refresh the digits until BOOT resets
    for (int i = 0; i < 4; i++) digits[i] = lockedDigits[i];
    return;
  }
  digits[0] = secondsLeft / 10;
  digits[1] = secondsLeft % 10;
  digits[2] = 0;
  digits[3] = winner;
}

// Debounce same as Project 2: reset the timer on each reading change, accept a new state only after a stable 50 ms,
// trigger once on the stable press (LOW edge); holding or mechanical bounce will not retrigger
int readKey() {
  for (int i = 0; i < 2; i++) {
    int reading = digitalRead(buttonPins[i]);
    if (reading != lastRaw[i]) {
      lastDebounceTime[i] = millis(); // level is bouncing, restart the timer
      lastRaw[i] = reading;
    }
    if ((millis() - lastDebounceTime[i]) > debounceDelay && reading != stableState[i]) {
      stableState[i] = reading; // stable for 50 ms, accept the new state
      if (stableState[i] == LOW) return i + 1; // active LOW: return once on the press edge
    }
  }
  return 0;
}

void startBeep() {
  beepStart = millis();
  beeping = true;
  tone(buzzerPin, 2700); // passive buzzer: 2700 Hz square wave, square wave only
}

// Non-blocking beep: stop with noTone() after 1500 ms of square wave, without blocking display scanning
// no digitalWrite(HIGH) DC phase at all - that is what resets a passive buzzer setup
void updateBeep() {
  if (!beeping) return;
  if (millis() - beepStart >= 1500) {
    noTone(buzzerPin);
    digitalWrite(buzzerPin, LOW);
    beeping = false;
  }
}

void lockWinner(int key) {
  winner = key;
  // take a snapshot of all four digits at the buzz moment, then freeze the display
  lockedDigits[0] = secondsLeft / 10;
  lockedDigits[1] = secondsLeft % 10;
  lockedDigits[2] = 0;
  lockedDigits[3] = winner;
  state = STATE_LOCKED;
  startBeep();
  Serial.print("WINNER=");
  Serial.println(winner);
}

void handleBoot() {
  if (state == STATE_IDLE) {
    secondsLeft = 3;
    lastTick = millis();
    winner = 0;
    state = STATE_COUNT;
    Serial.println("BOOT -> COUNT");
  } else if (state == STATE_LOCKED || (state == STATE_COUNT && secondsLeft == 0)) {
    secondsLeft = 0;
    winner = 0;
    state = STATE_IDLE;
    Serial.println("BOOT -> RESET");
  }
}

void loop() {
  // BOOT edge detection: two consecutive LOW readings with the previous state not pressed, trigger only on release-then-press
  int b = digitalRead(bootPin);
  bool down = (b == LOW && lastBoot == LOW);
  lastBoot = b;
  if (down && !bootDown) handleBoot();
  bootDown = down;

  // countdown decrements only in COUNT while seconds > 0; fully frozen after LOCKED
  if (state == STATE_COUNT && secondsLeft > 0 && millis() - lastTick >= 1000) {
    lastTick += 1000;
    secondsLeft--;
    Serial.print("secondsLeft=");
    Serial.println(secondsLeft);
  }

  // Buzzer input: read keys every loop to maintain Project 2 debounce, but a press counts only after the countdown reaches 00;
  // presses in IDLE or during 03/02/01 are ignored, preventing an early buzz before the round ends
  int key = readKey();
  if (key != 0 && state == STATE_COUNT && secondsLeft == 0) {
    lockWinner(key);
  }

  updateBeep();
  refreshDigits();
  scanDisplay();
}
```

## Code Explanation

This program is like a quiz match with a referee: the referee (the on-board BOOT button) blows the whistle to start and counts down, the two players guard a button each, and whoever raises a hand first shows their number and gets a beep; only another whistle starts a new round, and once someone buzzes in the screen freezes and nobody can change it. Let us go through it block by block:

**1. Pin definitions (global)**

```cpp
const int segA = 12;
const int segB = 13;
const int segC = 11;
const int segD = 10;
const int segE = 48;
const int segF = 47;
const int segG = 42;
const int segDP = 41;
const int digit1 = 40;
const int digit2 = 38;
const int digit3 = 21;
const int digit4 = 20;

const int buttonPins[2] = {2, 3};
const int buzzerPin = 15;
const int bootPin = 0;
```

*   The eight `segX` are the display's A-DP segment pins, and the four `digitX` are the DIG1-DIG4 digit selects. **These names and pins are identical to the basic 7-segment experiment**, so copying them over avoids the confusing "some digits will not light" wiring problems.
*   `buttonPins[2]` are IO2 and IO3 for the two players; `buzzerPin` is IO15 (controlling the transistor through a 1kΩ resistor, not connected to the buzzer directly); `bootPin` is the on-board BOOT (GPIO0), needing no wiring.

**2. States and display buffer (global definition)**

```cpp
const int STATE_IDLE = 0;
const int STATE_COUNT = 1;
const int STATE_LOCKED = 2;

int state = STATE_IDLE;
int secondsLeft = 0;
int winner = 0;
int lastBoot = HIGH;
bool bootDown = false;
unsigned long lastTick = 0;

int digits[4] = {0, 0, 0, 0};
int lockedDigits[4] = {0, 0, 0, 0};
```

*   Three states: `STATE_IDLE` standby, `STATE_COUNT` countdown, `STATE_LOCKED` locked; power-up starts in standby.
*   `secondsLeft` is the seconds remaining, and `lastTick` records when the last 1 was subtracted; `winner` is 0 for nobody, 1 for player 1, and 2 for player 2.
*   `digits[4]` holds the four digits currently shown, and `lockedDigits[4]` is the "snapshot" taken at the instant of buzzing in - **after locking the screen shows this snapshot and no longer follows the countdown**, which is the key to "no refresh without BOOT".

**3. Segment table (global definition)**

```cpp
byte digitPattern[10][8] = {
  {1,1,1,1,1,1,0,0}, // 0
  {0,1,1,0,0,0,0,0}, // 1
  {1,1,0,1,1,0,1,0}, // 2
  {1,1,1,1,0,0,1,0}, // 3
  {0,1,1,0,0,1,1,0}, // 4
  {1,0,1,1,0,1,1,0}, // 5
  {1,0,1,1,1,1,1,0}, // 6
  {1,1,1,0,0,0,0,0}, // 7
  {1,1,1,1,1,1,1,0}, // 8
  {1,1,1,1,0,1,1,0}  // 9
};
```

*   The ten rows correspond to 0-9, and each row's 8 numbers are the A, B, C, D, E, F, G, and DP segments, where **1 lights and 0 is off**. This table is **character for character the same as the basic 7-segment experiment** - for example `0` lights the first six segments and turns G and DP off.
*   An earlier version used a one-byte `digitMap` to select the digit to light; this was changed to the intuitive style of the basic 7-segment experiment to reduce errors.

**4. Initialisation (setup function)**

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(segA, OUTPUT);
  // ... same for the other seven segments ...
  pinMode(digit1, OUTPUT);
  // ... same for the other three digits ...
  digitalWrite(digit1, HIGH);
  digitalWrite(digit2, HIGH);
  digitalWrite(digit3, HIGH);
  digitalWrite(digit4, HIGH);

  pinMode(buttonPins[0], INPUT_PULLUP);
  pinMode(buttonPins[1], INPUT_PULLUP);
  pinMode(bootPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(buzzerPin, LOW);
  Serial.println("Project21 ready. Press BOOT to start.");
}
```

*   Segment and digit pins are all set as outputs; the four digit selects are written `HIGH` first to turn them off (a common-cathode digit pin goes dark at high level), so nothing glitches at power-up.
*   Both player buttons and BOOT use `INPUT_PULLUP` internal pull-up, reading high normally and going low to ground when pressed, which saves external resistors. BOOT is read only and must not be set as an output.
*   `Serial.begin(115200)` opens the serial port: after uploading, opening the serial monitor shows `Project21 ready. Press BOOT to start.`, then `BOOT -> COUNT` after BOOT is pressed, the per-second `secondsLeft=2/1/0` during the countdown, `WINNER=1/2` after a buzz, and `BOOT -> RESET` on reset. Together with the display you can follow the whole process.

**5. Digit-by-digit scanning (displayDigit and scanDisplay functions)**

```cpp
void displayDigit(int num) {
  digitalWrite(segA, digitPattern[num][0]);
  digitalWrite(segB, digitPattern[num][1]);
  // ... same for C, D, E, F, G, DP ...
}

void scanDisplay() {
  for (int i = 0; i < 4; i++) {
    digitalWrite(digit1, HIGH);
    digitalWrite(digit2, HIGH);
    digitalWrite(digit3, HIGH);
    digitalWrite(digit4, HIGH);
    if (i == 0) digitalWrite(digit1, LOW);
    else if (i == 1) digitalWrite(digit2, LOW);
    else if (i == 2) digitalWrite(digit3, LOW);
    else digitalWrite(digit4, LOW);
    if (digits[i] >= 0 && digits[i] <= 9) displayDigit(digits[i]);
    delay(3);
  }
}
```

*   These two are the basic 7-segment experiment unchanged: `displayDigit` writes a digit to the eight segments per the table, and `scanDisplay` turns all four off each round, then pulls only digit i low, writes that digit, and waits 3 milliseconds. Four digits cycle in about 12 milliseconds, and persistence of vision makes them look lit together.
*   `if (digits[i] >= 0 && digits[i] <= 9)` is a range guard; normally only 0-9 is passed in, so all four digits light.

**6. Display content and freezing (refreshDigits function)**

```cpp
void refreshDigits() {
  if (state == STATE_LOCKED) {
    for (int i = 0; i < 4; i++) digits[i] = lockedDigits[i];
    return;
  }
  digits[0] = secondsLeft / 10;
  digits[1] = secondsLeft % 10;
  digits[2] = 0;
  digits[3] = winner;
}
```

*   When not locked: the first two digits split `secondsLeft` into tens and units (showing `00`-`03`), and the last two have a fixed 0 in the tens place with `winner` in the units, so standby composes `00` and a buzz composes `01`/`02`. All four digits always show a number.
*   **Once in `STATE_LOCKED`, `lockedDigits` is written straight back and the function `return`s**: the content is no longer updated from the seconds or the buttons. So after anyone buzzes in the screen content freezes completely, and nothing can change it without pressing BOOT to reset.

**7. Reading keys and beeping (readKey, startBeep, updateBeep, lockWinner functions)**

```cpp
// Debounce same as Project 2: reset the timer on each reading change, accept a new state only after a stable 50 ms,
// trigger once on the stable press (LOW edge); holding or mechanical bounce will not retrigger
int readKey() {
  for (int i = 0; i < 2; i++) {
    int reading = digitalRead(buttonPins[i]);
    if (reading != lastRaw[i]) {
      lastDebounceTime[i] = millis(); // level is bouncing, restart the timer
      lastRaw[i] = reading;
    }
    if ((millis() - lastDebounceTime[i]) > debounceDelay && reading != stableState[i]) {
      stableState[i] = reading; // stable for 50 ms, accept the new state
      if (stableState[i] == LOW) return i + 1; // active LOW: return once on the press edge
    }
  }
  return 0;
}

void startBeep() {
  beepStart = millis();
  beeping = true;
  tone(buzzerPin, 2700); // passive buzzer: 2700 Hz square wave, square wave only
}

void updateBeep() {
  if (!beeping) return;
  if (millis() - beepStart >= 1500) {
    noTone(buzzerPin);
    digitalWrite(buzzerPin, LOW);
    beeping = false;
  }
}

void lockWinner(int key) {
  winner = key;
  lockedDigits[0] = secondsLeft / 10;
  lockedDigits[1] = secondsLeft % 10;
  lockedDigits[2] = 0;
  lockedDigits[3] = winner;
  state = STATE_LOCKED;
  startBeep();
  Serial.print("WINNER=");
  Serial.println(winner);
}
```

*   `readKey`'s debouncing is **exactly as in the basic button experiment**: each key keeps `lastRaw` (the previous raw reading), `stableState` (the debounced stable state), and `lastDebounceTime` (when it last changed). Any change in the reading resets the timer; `stableState` updates only after more than `debounceDelay` (50 milliseconds) of stability, and **the key number is returned only when the stable state becomes LOW (the press edge)**. This way mechanical bounce and holding the button down never repeat, and a new buzz needs a release and a fresh press.
*   `lockWinner` first takes a snapshot of the four digits, switches to locked, starts the beep, and then prints the winner over serial. Once the key is confirmed by debouncing it returns only once, and locking means freezing.
*   The beep uses **only a `tone(2700)` square wave throughout**, and `noTone()` stops it after a full 1.5 seconds. IO15 drives the transistor through the 1kΩ resistor, the buzzer is powered from 5V with the transistor switching it, and the GPIO never drives the coil directly. **Do not change this to `digitalWrite(HIGH)` DC**, and do not connect the buzzer straight to IO15. Timing with `millis()` keeps the main loop non-blocking, so the display keeps scanning while the beep sounds.

**8. BOOT edges and overall flow (handleBoot and loop functions)**

```cpp
void handleBoot() {
  if (state == STATE_IDLE) {
    secondsLeft = 3;
    lastTick = millis();
    winner = 0;
    state = STATE_COUNT;
  } else if (state == STATE_LOCKED || (state == STATE_COUNT && secondsLeft == 0)) {
    secondsLeft = 0;
    winner = 0;
    state = STATE_IDLE;
  }
}

void loop() {
  int b = digitalRead(bootPin);
  bool down = (b == LOW && lastBoot == LOW);
  lastBoot = b;
  if (down && !bootDown) handleBoot();
  bootDown = down;

  if (state == STATE_COUNT && secondsLeft > 0 && millis() - lastTick >= 1000) {
    lastTick += 1000;
    secondsLeft--;
  }

  int key = readKey();
  if (key != 0 && state == STATE_COUNT && secondsLeft == 0) {
    lockWinner(key);
  }

  updateBeep();
  refreshDigits();
  scanDisplay();
}
```

*   `handleBoot` handles only two valid actions: pressing BOOT in standby starts the round (countdown set to 3 and enter COUNT), and pressing BOOT when locked or after the countdown reached zero resets it (back to `00`, enter IDLE). Pressing BOOT during the countdown does nothing, avoiding an accidental restart.
*   `down = (b == LOW && lastBoot == LOW)` with `!bootDown` performs edge detection: only the released-to-pressed instant counts, so holding BOOT down does not repeatedly start or reset.
*   The countdown uses `lastTick += 1000` rather than assigning `millis()`, so it does not drift slower over long runs.
*   The buzz condition `key != 0 && state == STATE_COUNT && secondsLeft == 0` makes sure **buttons work only after the countdown reaches `00`**: presses during standby and while at `03`/`02`/`01` do not lock, preventing a buzz before the start or before the count ends. The keys are read every round to maintain the basic-experiment debounce state, but `lockWinner` is called only when the condition holds. After locking the state becomes `STATE_LOCKED`, the condition no longer holds, and together with the display freezing in section 6 this gives "nothing changes after a buzz without BOOT". Finally each round updates the beep, refreshes the display buffer, and scans the four digits in turn.

## Experiment Steps

1. Disconnect the board's power, straddle the display across the breadboard centre gap, connect each of the 8 segment pins through a 220 ohm resistor to IO12, IO13, IO11, IO10, IO48, IO47, IO42, and IO41 in the top digital area, and connect the 4 common terminals to IO40, IO38, IO21, and IO20.
2. Straddle the two tactile switches across the breadboard centre gap, connect one leg of each to IO2 and IO3 respectively, connect all the other legs to the breadboard negative rail, and run one wire from that rail to the board's black G.
3. Connect IO15 through the 1kΩ resistor to the transistor base, connect the 10kΩ resistor from the base to GND and the emitter to GND as well; the buzzer red wire goes to V (5V) at the top and the black wire to the transistor collector.
4. Plug the USB cable into the board and the computer, open the Arduino IDE, select the ESP32S3 Pro board and the matching port, paste the whole example program in, and click Upload.
5. After uploading, open the serial monitor first (baud rate 115200) and you should see `Project21 ready`. The display shows `0000` in all four digits. Pressing a player button now **does nothing** (standby is inactive); press BOOT once to start the `03` countdown (printed each second over serial), and presses while at `03`/`02`/`01` are also ignored. Once it reaches `00`, press button 1: the last two digits go from `00` to `01`, the buzzer sounds once, and the serial port prints `WINNER=1`; the screen now **freezes**, and pressing button 2 or letting the countdown run cannot change it - that is "no refresh after a buzz". Press BOOT to reset to `0000` before the next round.

## Expected Results

After power-up the four digits show `0000` with even brightness and no flicker; the serial monitor (115200) first shows the ESP32 boot log (such as `rst:0x1 (POWERON)`), then prints `Project21 ready. Press BOOT to start.`
- **Buttons are inactive during standby and the countdown**: pressing a player button without pressing BOOT first, or pressing while at `03`/`02`/`01` after BOOT, leaves the display unchanged - this is the preparation phase, not a buzz.
- **Only after reaching `00` can you buzz**: after pressing BOOT the serial port prints `BOOT -> COUNT`, then `secondsLeft=2`, `secondsLeft=1`, `secondsLeft=0` line by line (the screenshot counts from 2 to 0); after it reaches `0`, pressing IO2 shows `01` and pressing IO3 shows `02`, the buzzer sounds for about 1.5 seconds, the serial port prints `WINNER=1` / `WINNER=2` (the screenshot shows `WINNER=2`), and the first two digits stay at `00`.

**The screen freezes after a buzz**: once either player buzzes in, the four digits lock at that instant, and pressing other player buttons or letting the countdown run no longer changes them; only one press of BOOT resets to `0000` and starts the next round. Holding BOOT down triggers only once.

**Buzzer**: driven by the transistor, with the 2700Hz square wave from IO15 switched through the 1kΩ resistor, sounding for about 1.5 seconds and stopping, with a clear tone; timing uses `millis()`, so the display keeps lit while it beeps. Note that DC must not be applied, and the buzzer must not be connected straight to IO15.

**Signs of success**: the four digits change correctly to `0001`/`0002` on a buzz and freeze, the serial port prints `WINNER=`, the buzzer sounds, and pressing BOOT resets it. (Note: the buzz numbers and serial output above are measured examples; actual results follow the order of the presses and the code logic.)
Demo Result:
![Img](../../media/project21_result.gif)

Serial Output:
![Img](../../media/arduino_serial-21.png)

## FAQ and Safety Tips

**Problem: the display is completely dark, or only one digit lights**
Cause: wrong digit select wiring, wrong common terminal connection, or a segment resistor not properly in series.
Fix: power off and check each of IO40, IO38, IO21, IO20 and IO12-IO10, IO48, IO47, IO42, IO41, and confirm all 8 220 ohm resistors are in series with the segment pins.

**Problem: pressing a button does nothing and the last two digits stay at `00`**
Cause: most often **it is not yet time to buzz** - buttons only work after BOOT's countdown reaches `00`, and presses during standby and at `03`/`02`/`01` are ignored; next, loose wiring, a press shorter than the 50ms debounce, or being already locked and needing BOOT to reset. Holding BOOT while powering up can also enter download mode, which looks like repeated resets.
Fix: press BOOT once, wait for the first two digits to count from `03` to `00`, then press a player button, and release BOOT while powering up. If it still does not respond, open the serial port (115200) and see whether `WINNER=1/2` prints when you press: output means the signal is arriving, and no output at all means a wiring problem - confirm the button signal legs go to IO2/IO3 and the other legs go to the breadboard negative rail, and that the rail is connected to the board's G.

**Problem: the buzzer does not sound, only clicks, or the chip restarts as soon as it sounds**
Cause: the transistor drive circuit is wired wrong, or the buzzer/5V was connected straight to IO15; it may also be a voltage-driven active buzzer (this project supplies a passive one).
Fix: power off and check IO15 -> 1kΩ -> transistor base, the 10kΩ from base to GND, the emitter to GND, the buzzer red wire to 5V, and the black wire to the collector. If it still restarts, measure the resistance across the buzzer's two pins with a multimeter; near 0 ohm means an internal short or wires touching, and it needs replacing.

Safety note: every segment pin of the display must have a 220 ohm resistor, and the common terminals must not go to GND; the buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO15, do not sound it continuously for long periods, and disconnect power promptly after the experiment.
