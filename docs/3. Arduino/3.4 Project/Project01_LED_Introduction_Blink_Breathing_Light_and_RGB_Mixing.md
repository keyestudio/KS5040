# Project 1: LED Introduction — Blink, Breathing Light & RGB Mixing

> Note: the resource package has no folder named after this page. The three programs are three separate projects - `Project01_LED_Blink`, `Project01_LED_Breathing`, and `Project01_LED_RGB` - so search for those names in `Arduino.7z`.

## Overview

This project starts by lighting an LED: first digital blinking with `HIGH` / `LOW`, then a PWM breathing light using the 0–255 duty cycle of `analogWrite()`, and finally RGB colour mixing driven by three PWM channels. The three programs are stored as three separate projects — `Project01_LED_Blink`, `Project01_LED_Breathing`, and `Project01_LED_RGB`. Open whichever project you want to upload; they do not interfere with one another.

## Required Components

| Component | Image |
|------|------|
| ESP32S3 Pro development board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard ×1 | ![Img](../../media/thumb_breadboard.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| RGB LED ×1 (common cathode, F5) | ![Img](../../media/thumb_led_rgb.png) |
| 220Ω resistor ×1 (basic / breathing) or ×3 (RGB mixing) | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wires (male-to-male) ×2 (×4 for RGB mixing) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

An LED is a light-emitting diode that conducts in only one direction. The long lead is the anode (+), the short lead the cathode (−), and it glows when current flows. A 220Ω resistor limits current to protect the LED from burning out. The ESP32S3 Pro board controls the LED by outputting high/low levels or PWM signals from its pins. An RGB LED packs red, green, and blue dies in one package; dimming each channel with PWM lets you mix different colours.

**F5 Red LED (22400032)**

| Item | Specification |
| --- | --- |
| Type | 5 mm (F5) through-hole LED, red |
| Polarity | Long lead anode, short lead cathode |
| Forward voltage | 1.8–2.2 V |
| Current limiting | 220Ω in series to 3.3 V |
| Operating mode | Lights on high level; brightness adjustable by PWM |
| Common uses | Indicator light, breathing light, automatic lamp |

**F5 Full-Colour RGB LED (Common Cathode)**

| Item | Specification |
| --- | --- |
| Type | 5 mm (F5) through-hole full-colour RGB, common-cathode package |
| Polarity | Longest lead is the common cathode (to GND); the other three are R/G/B anodes |
| Forward voltage | Red DC 2.0–2.2 V; green/blue DC 3.0–3.2 V (IF = 20 mA) |
| Current limiting | One 220Ω resistor in series per channel to a 3.3 V signal pin |
| Operating mode | Three PWM channels, 0–255 duty cycle for colour mixing |
| Common uses | Status indication, ambient lighting, colour-mixing experiments |
| Pin order | The side nearest the longest lead is usually R/G/B; batches may differ — test each colour with a 220Ω resistor |
| Power / viewing angle | 0.06 W; viewing angle 30° |
| Mixing capability | Three 8-bit PWM channels, theoretically 16,777,216 colours |

**Common Cathode vs. Common Anode**

An RGB LED is really three dies — red, green, and blue — sealed in one transparent package, with one extra "common pin" added. Depending on whether the common pin is connected to the negative or positive side, there are two package types:

- **Common cathode**: the cathodes of all three dies are soldered together as the common pin, which connects to GND. Give any R, G, or B anode a high level and that colour lights; a larger duty cycle means brighter.
- **Common anode**: the anodes of all three dies are soldered together as the common pin, which connects to 3.3 V. A colour lights only when its R, G, or B cathode is pulled low; a larger duty cycle means dimmer.

This kit uses the **common-cathode** type. Connect the common pin to GND; writing 255 gives maximum brightness and 0 turns it off. If you switch to a common-anode type, the same code will behave as "larger value, dimmer" and you must invert the brightness (`255 - brightness`) to get the same effect.

![Img](../../media/rgb_common_cathode_vs_anode.png)

**Identifying the Four Pins**

An RGB LED has four pins: **the longest one is the common pin** (to GND for a common-cathode type), and the other three are the R, G, and B anodes. Orient the LED as shown in the figure; the second pin from the left is the longest, and the pin order is **red, GND, green, blue**. Different manufacturers and batches may vary, so confirm before wiring.

![Img](../../media/rgb_pin_order_4pins.png)

If you have no datasheet at hand, use a multimeter's **diode test mode** on each pin: place the black probe on the common pin and touch the red probe to each of the other three in turn (for a common-cathode type). The pin that makes the LED glow faintly is that colour's anode.

![Img](../../media/rgb_multimeter_diode_test.png)

**Metal Film Resistor 220Ω (24200172)**

| Item | Specification |
| --- | --- |
| Type | Metal film colour-coded resistor |
| Resistance | 220Ω |
| Power / Tolerance | 1/4 W, ±1% |
| Polarity | Non-polarized |
| Common uses | LED current limiting; 7-segment segment current limiting |
| Mounting | Through-hole / breadboard |

**ESP32S3 Pro Development Board (KS5034)**

| Item | Specification |
| --- | --- |
| Type | ESP32-S3 main control development board (ESP32-S3-WROOM-1 module) |
| Main chip | Dual-core 240 MHz, 16 MB Flash, onboard Wi-Fi and Bluetooth |
| Pin markings | In the top digital area, yellow S = signal, red V = power, black G = ground |
| Logic level | All GPIOs are 3.3 V; never connect a signal pin to 5 V |
| Interfaces | Type-C (power / programming), TF card slot, onboard I2C (SDA = IO8, SCL = IO9) |
| Power supply | 5 V via USB |
| Dimensions | 69 × 54 mm |

## How It Works

### Basics: Digital Output

For an LED to light, current must flow in from the long lead and out the short lead. A digital pin outputting high lights the LED; outputting low turns it off — this is the binary control of digital I/O. A resistor in series limits the current to a safe range.

### Advanced: PWM Dimming

By rapidly switching a pin on and off and changing the fraction of each cycle spent high (the duty cycle), the board changes the average voltage and current. The human eye cannot resolve the fast flicker and perceives only the average brightness — this is persistence of vision. `analogWrite()` sets the duty cycle in 256 steps from 0 to 255: 0 is nearly off and 255 is fully bright.

### Advanced: RGB Colour Mixing

On a common-cathode RGB LED, the longest pin is the shared cathode of the three dies and connects to GND; each of the R/G/B anodes connects through a 220Ω resistor to a PWM output. Varying the three brightness levels produces additive colour mixing: all three at 255 gives near-white, all at 0 turns the LED off, red + green is yellow, red + blue is magenta, and green + blue is cyan. With the common-cathode wiring, a larger duty cycle means brighter. Pin order may differ between batches, so wire the resistors first, test each colour, then fix the wiring.

![Img](../../media/rgb_additive_mixing.png)

Combining the three colours at different intensities produces new colours, with intensity set by the duty cycle of each PWM channel. The three dies sit extremely close together, so the eye cannot resolve them as separate points and sees only their combined result — this is additive colour. For more on additive colour and the RGB colour model, see [Additive colour](https://en.wikipedia.org/wiki/Additive_color) and [RGB colour model](https://en.wikipedia.org/wiki/RGB_color_model).

## Wiring Guide

The basic and breathing-light setups share the same wiring: GPIO12 drives the LED through a 220Ω resistor. RGB mixing uses three channels; before building the third part, remove the basic single-colour LED so it no longer occupies IO12.

| Component pin | Board area and pin | Description |
|---------|------------------|------|
| LED long lead (anode) | Via 220Ω resistor to the yellow S header in the top digital area (silkscreen IO12, GPIO12) | Basic: output high; advanced: output PWM |
| LED short lead (cathode) | Black G header in the top digital area | Grounded to complete the circuit |
| 220Ω resistor | In series between the LED's long lead and IO12 | Current limiting |

After wiring, check the LED orientation and resistor against the table before powering the board.

**Basic wiring diagram**
![Img](../../media/shared_led_wiring.png)

**Advanced wiring diagram (same as basic)**

The breathing light is wired exactly like the basic version, so no separate diagram is repeated — refer to the basic wiring diagram above.

**RGB colour-mixing wiring (remove the basic single-colour LED first)**

| Component pin | Board area and pin | Description |
|---------|------------------|------|
| RGB longest pin (common cathode) | Black G in the top digital area | Common cathode to ground |
| RGB R pin | Through 220Ω to the yellow S header (silkscreen IO12, GPIO12) | Red channel |
| RGB G pin | Through 220Ω to the yellow S header (silkscreen IO13, GPIO13) | Green channel |
| RGB B pin | Through 220Ω to the yellow S header (silkscreen IO11, GPIO11) | Blue channel |

Each of the three channels must have its own 220Ω resistor. Connect the longest pin only to G, never to power. The R/G/B order may differ between batches, so add the resistors, test each colour, then fix the wiring.

![Img](../../media/fritzing_01_RGB.png)

## Example Code - Basic: digitalWrite Blink

This code blinks the LED once per second.

```cpp
/*
 * Filename    : Project01_LED_Blink
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int ledPin = 12;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
}
```

## Code Explanation - Basic

This program blinks the LED once per second. Let's look at it block by block:

**1. Define the Pin (Global Definitions)**

```cpp
const int ledPin = 12;
```

* `ledPin`: stores pin number **12** in a `const int` constant; if you change the wiring, edit only this line.
* The 12 here means GPIO12, corresponding to silkscreen IO12; the long lead connects through a 220Ω resistor to the signal pin and the short lead to ground.

**2. Initialisation (setup Function)**

```cpp
  pinMode(ledPin, OUTPUT);
```

* `pinMode(ledPin, OUTPUT)` sets the pin to output mode so the board can actively drive it high or low.

**3. Blink Loop (loop Function)**

```cpp
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
```

* `digitalWrite(ledPin, HIGH)` outputs a high level, completing the circuit and lighting the LED; `LOW` outputs a low level and turns it off.
* `delay(1000)` is in milliseconds, so 1000 means 1 second; `HIGH` / `LOW` are the only two states of digital output.

## Improved Program - Breathing Light: analogWrite PWM

This is the second complete program, corresponding to the separate `Project01_LED_Breathing` project in the code directory (`Project01_LED_Breathing\Project01_LED_Breathing.ino`). The wiring is the same as the basic version. Open this project in Arduino IDE and upload it; the LED will fade from dim to bright and back, cycling like breathing. The three projects are independent and do not interfere.

```cpp
/*
 * Filename    : Project01_LED_Breathing
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int ledPin = 12;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
}
```

## Code Explanation - Breathing Light

This breathing-light program uses PWM to change brightness. Let's look at it block by block:

**1. Duty Cycle and Brightness (loop Function)**

```cpp
    analogWrite(ledPin, brightness);
```

* `brightness` ranges **0–255** (8 bits), corresponding to the PWM duty cycle.
* A larger duty cycle means a higher average voltage and a brighter LED; the eye sees smooth brightness rather than flicker.

**2. Fade-In and Fade-Out Loops (loop Function)**

```cpp
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
```

* The two `for` loops join end to end, so brightness rises smoothly and then falls.
* `delay(10)` sets the dwell time at each step; increase it for slower breathing, decrease it for faster.

## Improved Program - RGB Mixing: Three-Channel PWM

This is the third complete program, corresponding to the separate `Project01_LED_RGB` project (`Project01_LED_RGB\Project01_LED_RGB.ino`). First remove the basic single-colour LED, then wire the common-cathode RGB LED and three 220Ω resistors as in the RGB wiring table above, and open this project to upload.

```cpp
/*
 * Filename    : Project01_LED_RGB
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int pinR = 12;
const int pinG = 13;
const int pinB = 11;

void setColor(int r, int g, int b) {
  analogWrite(pinR, r);
  analogWrite(pinG, g);
  analogWrite(pinB, b);
}

void setup() {
  pinMode(pinR, OUTPUT);
  pinMode(pinG, OUTPUT);
  pinMode(pinB, OUTPUT);
}

void loop() {
  setColor(255, 0, 0);
  delay(1000);
  setColor(0, 255, 0);
  delay(1000);
  setColor(0, 0, 255);
  delay(1000);
}
```

## Code Explanation - RGB

This program mixes colours with three PWM channels. Let's look at it block by block:

**1. Pin Definitions (Global Definitions)**

```cpp
const int pinR = 12;
const int pinG = 13;
const int pinB = 11;
```

* `pinR`, `pinG`, and `pinB` store the pin numbers **12**, **13**, and **11** for the red, green, and blue channels, corresponding to silkscreen IO12, IO13, and IO11.
* All three pins must support PWM; when changing the wiring, edit only these three lines — the functions below stay the same.

**2. Colour-Mixing Function (setColor Function)**

```cpp
void setColor(int r, int g, int b) {
  analogWrite(pinR, r);
  analogWrite(pinG, g);
  analogWrite(pinB, b);
}
```

* `setColor()` writes three 0–255 duty cycles to the three PWM channels at once; change the arguments to change the colour.
* With common-cathode wiring, 255 is brightest and 0 is off; all three at 255 gives near-white and all at 0 turns the LED off.
* Red + green is yellow, red + blue is magenta, and green + blue is cyan — this is additive colour mixing from three channels.

**3. Pin Initialisation (setup Function)**

```cpp
  pinMode(pinR, OUTPUT);
  pinMode(pinG, OUTPUT);
  pinMode(pinB, OUTPUT);
```

* All three channels must first be set to `OUTPUT` with `pinMode()` before the board will actively output PWM.
* Omitting any one channel means that colour will never light.

**4. Primary-Colour Loop (loop Function)**

```cpp
  setColor(255, 0, 0);
  delay(1000);
  setColor(0, 255, 0);
  delay(1000);
  setColor(0, 0, 255);
  delay(1000);
```

* The three calls light red, green, and blue in turn, each held for 1 second by `delay(1000)`, and the sequence repeats.
* Change the arguments to `(255, 255, 0)`, `(0, 255, 255)`, `(255, 0, 255)`, and `(255, 255, 255)` to see yellow, cyan, magenta, and white.

## Experiment Steps

1. Wire the single-colour LED and 220Ω resistor according to the basic wiring table.
2. Open `Project01_LED_Blink` in Arduino IDE, upload "basic blink", and observe the LED turning on and off once per second.
3. Open `Project01_LED_Breathing` instead, upload again, and watch the LED smoothly brighten and dim.
4. Disconnect power, remove the single-colour LED, and wire the common-cathode RGB LED with three 220Ω resistors per the RGB table.
5. Open `Project01_LED_RGB`, upload "RGB mixing", and observe the red → green → blue cycle.
6. Change the three arguments of `setColor()` to mix yellow, cyan, magenta, and white, and compare the results.

## Expected Results

Basic experiment: the LED turns on and off every 1 second at a steady rhythm. There is no separate result image for the basic blink — just observe it using the steps above.

Advanced experiment (breathing light): the LED fades smoothly from off to full brightness and back, completing one breathing cycle in about 5 seconds with no visible jumps.

Demo result:
![Img](../../media/project01_rgb_result.gif)

RGB experiment: the common-cathode RGB LED cycles red, green, and blue for 1 second each.

Demo result:
![Img](../../media/project01_result.gif)

## FAQ and Safety Tips

**Problem: The LED does not light or is abnormally dim**
Cause: reversed polarity, a wrong pin number, a missing 220Ω resistor, or the program was not uploaded. For the breathing light, the pin may not support PWM, `brightness` may be outside 0–255, or `delay(10)` may be unsuitable.
Solution: connect the long lead through 220Ω to GPIO12 and the short lead to ground; check the pin number and re-upload. For the breathing light, use GPIO12, keep `brightness` within 0–255, and adjust `delay(10)` to 20–30. Reseat any loose wires.

**Problem: RGB colours are wrong or one colour does not light**
Cause: the common cathode is not grounded, a 220Ω resistor is missing on a channel, the R/G/B order differs from the batch assumption, or the basic LED still occupies IO12.
Solution: connect the longest pin to G, put a 220Ω resistor in each channel, and test each colour by writing 255 to it alone. Remove the basic LED before doing the RGB part.

Safety note: the LED and resistor must be connected in series correctly; each of the three RGB channels needs its own 220Ω resistor, and the common cathode connects only to GND, never to power.
