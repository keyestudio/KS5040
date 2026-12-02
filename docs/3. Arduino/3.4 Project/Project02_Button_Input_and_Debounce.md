# Project 2: Button Input & Debounce

## Overview

Connect a tactile switch to the board as an input, read its level, and apply software debouncing so each press toggles the LED on or off. This project teaches switch bouncing and the basics of input detection.

## Required Components

| Component | Image |
|------|------|
| ESP32S3 Pro development board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard ×1 | ![Img](../../media/thumb_breadboard.png) |
| F5 red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| Metal film resistor 220Ω ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| Tactile switch, 12×12×7.3 mm, 4-pin, black cap, through-hole ×1 | ![Img](../../media/thumb_tactile_switch.png) |
| Jumper wires, male-to-male, 20 cm ×4 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A tactile switch is a button whose internal contacts close when pressed and spring open when released. Its four pins form two groups, with the two pins on the same side internally connected. In use, one pin from one group connects to the signal and one from the other group to ground (the two diagonally opposite pins), so pressing pulls the signal low. A keycap can be fitted over the switch to make pressing more comfortable.

**12×12 Tactile Switch (22700069)**

| Item | Specification |
| --- | --- |
| Type | 12×12 tactile switch |
| Pins | 4 pins; the two pins on each side are internally connected |
| Connection | One pin to signal, one to GND; pressing pulls the signal low |
| Operating mode | Press to connect, release to disconnect; mechanical bounce requires software debouncing |
| Accessory | Accepts an A24 keycap |
| Dimensions | 12 × 12 × 7.3 mm |

**Keycap (64400017)**

| Item | Specification |
| --- | --- |
| Type | Round A24 keycap |
| Colour | Yellow |
| Compatible with | 12 × 12 × 7.3 mm tactile switch |
| Function | Fits over the switch to enlarge the pressing surface and improve feel |

## How It Works

Pressing a tactile switch closes the circuit, just like a doorbell button at home. The board detects a press by reading the change in pin level, but mechanical buttons bounce when pressed, so the program needs a delay or timer to filter out that bounce and avoid counting one press as several. Reading high and low levels on a digital pin is the most basic form of input control.

## Wiring Guide

Disconnect power from the board first, then insert the LED, resistor, and switch into the breadboard. The idea is to use one digital pin to control the LED through a resistor and another digital pin to read the switch state.

| Component pin | Board area and pin | Description |
|---------|------------------|------|
| LED long lead (anode) | Yellow S header in the top digital area (silkscreen IO13, GPIO13) | Connected through a resistor; LED lights when the output is high |
| LED short lead (cathode) | Black G header in the top digital area | Grounded to complete the circuit |
| 220Ω resistor | In series between the LED's long lead and IO13 | Limits current to protect the LED |
| One tactile-switch pin | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | Reads the button state |
| Diagonally opposite switch pin | Black G header in the top digital area | Ground; pressing pulls the signal low |

Be sure to use diagonally opposite pins on the switch, or pressing may have no effect. Power the board only after confirming all wiring.

![Img](../../media/fritzing_02_anjian.png)

## Example Code

This code turns the LED on with one press and off with the next, with a simple delay to handle button bounce.

```cpp
/*
 * Filename    : Project02_Button_Input_and_Debounce
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int ledPin = 13;
const int buttonPin = 12;
bool ledState = false;
bool lastButtonState = HIGH; // Raw reading from the previous iteration (only used to detect changes)
bool buttonState = HIGH; // Debounced stable state (only used to detect edges)
unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 50;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
  digitalWrite(ledPin, LOW);
}

void loop() {
  int reading = digitalRead(buttonPin);

  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }

  if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading != buttonState) {      // Compare against the stable state; this is where they differ
      buttonState = reading;
      if (buttonState == LOW) {        // Active low = pressed
        ledState = !ledState;
        digitalWrite(ledPin, ledState ? HIGH : LOW);
      }
    }
  }

  lastButtonState = reading;
}
```

## Code Explanation

This program toggles the LED on every press and filters out bounce-induced false triggers. Let's look at it block by block:

**1. Define Pins and State Variables (Global Definitions)**

```cpp
const int ledPin = 13;
const int buttonPin = 12;
bool ledState = false;
bool lastButtonState = HIGH; // previous raw reading (used only to detect a change)
bool buttonState = HIGH; // debounced stable state (used only to detect an edge)
unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 50;
```

* `ledPin = 13`, `buttonPin = 12`: the LED is on GPIO13 and the button on GPIO12 (GPIO = general-purpose input/output). To change pins, edit only these two lines.
* `ledState` remembers whether the LED is on; `lastButtonState` stores the previous reading. Together they identify a "just pressed" event.
* `lastDebounceTime` records the last change time and `debounceDelay` sets the wait period — **50 ms** in this project. `unsigned long` is used because `millis()` returns large values.

**2. Initialisation (setup Function)**

```cpp
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
  digitalWrite(ledPin, LOW);
```

* `pinMode(buttonPin, INPUT_PULLUP)` sets **input with pull-up**: the pin is internally pulled high, so it reads `HIGH` when not pressed and `LOW` when pressed to ground, eliminating the need for an external resistor.
* `digitalWrite(ledPin, LOW)` turns the LED off at startup, matching the initial `ledState = false`.

**3. Read the Level and Record the Time (loop Function)**

```cpp
  int reading = digitalRead(buttonPin);

  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }
```

* `digitalRead(buttonPin)` reads the current level into `reading`; any difference from `lastButtonState` could indicate a state change.
* `lastDebounceTime = millis()` records the moment of change using `millis()` so the code can later compute how long the level has been stable.
* Metal contacts bounce for a few milliseconds when they close, making the level jump between `HIGH` and `LOW` — this is **mechanical bounce**. Judging directly would count one press as several.

**4. Debounce Confirmation and Toggle (loop Function)**

```cpp
  if ((millis() - lastDebounceTime) > debounceDelay) {
    if (reading != buttonState) {      // differs from the stable state, so this counts as a change
      buttonState = reading;
      if (buttonState == LOW) {        // active low = pressed
        ledState = !ledState;
        digitalWrite(ledPin, ledState ? HIGH : LOW);
      }
    }
  }
```

* `(millis() - lastDebounceTime) > debounceDelay`: the level is trusted only after it has been stable for **50 ms**. This is the core of the project!
* `reading != buttonState`: only the instant of "not pressed → pressed" counts, so holding the button down will not cause repeated toggles.
* `ledState = !ledState` inverts the LED state and `digitalWrite` writes it out: one press turns it on, the next turns it off.

## Experiment Steps

1. Insert all components and jumper wires into the breadboard according to the wiring table.
2. Connect the board to the computer with a USB cable, open Arduino IDE, and select the correct port and board.
3. Copy the example code into the editor and click Upload.
4. After a successful upload, press the tactile switch once and observe the LED change state.
5. If the result is wrong, disconnect power, check the wiring, and upload again.

## Expected Results

After uploading, press the tactile switch once and the LED turns from off to on; press again and it turns from on to off. Each press produces a clean transition with no rapid flicker, showing that debouncing works. If you hold the button down, the LED changes state only once.

Demo result:
![Img](../../media/project02_result.gif)

## FAQ and Safety Tips

**Problem: Pressing the button produces no LED response**
Cause: adjacent pins of the switch were used instead of diagonally opposite ones, or a switch pin is wired incorrectly.
Solution: with power off, check that the diagonal pins connect to GPIO12 and ground respectively, and reseat the jumper wires.

**Problem: One press makes the LED flicker several times**
Cause: the debounce delay is too short to filter out mechanical bounce.
Solution: change `debounceDelay` to 100 ms and upload again to test.
