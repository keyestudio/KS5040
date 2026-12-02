# Project 1: LED Introduction — Blink, Breathing Light & RGB Mixing

> Note: the resource package has no file named after this page. The three programs are separate files in `MicroPython.7z` - `Project01_LED_Resistor.py`, `Project01_LED_Breathing.py`, and `Project01_LED_RGB.py` - so search for those names.

## Overview

Drive a red LED with the ESP32S3 Pro, make a PWM breathing light with `duty()`, then mix colours on a common-cathode RGB LED with three PWM channels, learning the basics of pulse width modulation (PWM).

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| RGB LED x1 (common cathode F5) | ![Img](../../media/thumb_led_rgb.png) |
| 220 ohm resistor x1 (basic/breathing light) or x3 (RGB mixing) | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wire (male-to-male) x2 (x4 for RGB mixing) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

An LED is a light-emitting diode with only two legs, the long one positive and the short one negative, and it lights when powered. The current-limiting resistor controls how much current flows through the LED so it is not burned out by too much current. This project uses a red LED and a 220 ohm resistor.

An RGB LED packages red, green, and blue dies in one case. In the common-cathode package the longest leg is the common negative and goes to GND; the other three legs are the R, G, and B anodes, each going through a 220 ohm resistor to a PWM pin on the board. Adding the three channels at different brightness gives different colours. The pin order may differ between batches, so with a new batch fit the resistors first and test each colour one at a time.

**F5 Full-Colour RGB LED (common cathode)**

|Item|Specification|
| --- | --- |
| Type | 5mm (F5) through-hole full-colour RGB, common-cathode package |
| Polarity | Longest leg is the common negative (to GND), the other three are the R/G/B anodes |
| Forward voltage | Red DC 2.0-2.2V; green/blue DC 3.0-3.2V (IF = 20mA) |
| Current Limiting | 220 ohm in series on each channel to a 3.3V signal pin |
| Operating Mode | Three separate PWM channels, 0-1023 duty for colour mixing |
| Common Uses | Status indication, ambient lighting, colour mixing experiments |
| Pin order | Usually R/G/B from the side nearest the longest leg, but batches differ, so test each through 220 ohms |
| Power / viewing angle | 0.06W; 30 degree viewing angle |
| Mixing capability | Three 10-bit PWM channels, in theory 16777216 colours |

**Common cathode and common anode**

An RGB LED is really three dies, red, green, and blue, in one clear case, with just one extra "common pin". Depending on whether that common pin goes to negative or positive, there are two packages:

- **Common cathode**: the three cathodes are joined as the common pin, which goes to GND. Applying a high level to any of R, G, or B lights that colour, and a larger duty cycle is brighter.
- **Common anode**: the three anodes are joined as the common pin, which goes to 3.3V. Any of R, G, or B lights only when its cathode is pulled low, and a larger duty cycle is actually dimmer.

This kit uses the **common-cathode** type, with the common pin to GND, so in the program `duty()` at 1023 is brightest and 0 is off. With a common-anode part the same code would make larger numbers dimmer, and brightness would have to be inverted (`1023 - brightness`) for the same effect.

![Img](../../media/rgb_common_cathode_vs_anode.png)

**Identifying the four pins**

An RGB LED has 4 legs: **the longest is the common pin** (to GND on a common-cathode part), and the other three are the R, G, and B anodes. Hold the LED as in the figure below, with the second leg from the left being the longest, and the order is **red, GND, green, blue**. Manufacturers and batches may differ, so confirm before wiring.

![Img](../../media/rgb_pin_order_4pins.png)

Without a datasheet, use the multimeter's **diode test** on each leg in turn: put the black probe on the common pin and touch the red probe to each of the other three (for a common-cathode part), and whichever leg makes the die glow faintly is that colour's anode.

![Img](../../media/rgb_multimeter_diode_test.png)

## How It Works

### Basic: LED and Current-Limiting Resistor

An LED needs current to flow from anode to cathode, but too much current damages it, so a resistor must be in series to limit it. It is like a valve in a water pipe: the larger the resistance the smaller the current. A 220 ohm resistor keeps the current in a safe range so the LED lights normally without overheating. The ESP32S3 Pro board outputs 3.3V, which after the resistor is just right for the LED. The basic program drives this LED with PWM: the higher the duty cycle, the longer the pin stays high each cycle and the brighter the LED looks.

![Img](../../media/thumb_led_red.png)

### Advanced: PWM Dimming

PWM is pulse width modulation: switching the pin rapidly between high and low and changing the proportion of time spent high (the duty cycle) changes the average voltage. The higher the proportion, the brighter the LED; thanks to persistence of vision the rapid switching looks like continuous dimming. MicroPython sets the duty cycle with `duty()`, ranging from `0` to `1023` (10 bits), where `0` is off, `1023` is brightest, and `512` is about half; `freq=1000` means 1 kHz, far above the flicker rate the eye can notice. The `analogWrite()` in the Arduino tutorial is `0`-`255` (8 bits), which converts to about a factor of 4: `analogWrite(255)` is equivalent to `duty(1023)`.

### Advanced: RGB Colour Mixing

The common negative of the common-cathode RGB LED goes to GND, and the R, G, and B channels each go through 220 ohms to a PWM channel. The three brightnesses add: red plus green gives yellow, red plus blue gives magenta, green plus blue gives cyan, all three at `1023` approach white, and all at `0` go dark. Before the RGB experiment, unplug the single-colour LED from the basic experiment so it does not keep occupying IO12.

![Img](../../media/rgb_additive_mixing.png)

Adding three colours at different intensities produces new colours, with the intensity set by the duty cycle of each PWM channel. The three dies are so close together that the eye cannot resolve them as separate points and sees the sum instead - that is additive colour. For more on additive colour and the RGB model see [Additive colour](https://en.wikipedia.org/wiki/Additive_color) and [RGB colour model](https://en.wikipedia.org/wiki/RGB_color_model).

![Img](../../media/thumb_led_rgb.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The basic and breathing-light experiments share the same wiring: put the LED and resistor in series, one end to a signal pin and one end to ground, forming a circuit. Prefer the yellow signal pins on the top digital area headers.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| LED Long Leg (Positive) | Through a 220 ohm resistor to the top digital area yellow S header (silkscreen IO12, GPIO12) | Basic experiment outputs high; advanced outputs PWM |
| LED Short Pin (Negative) | Top digital area black G header (GND) | Grounded to complete the circuit |
| 220 ohm resistor | In series between the LED long leg and IO12 | Current-limiting protection |

After wiring, check the polarity, then plug in the USB cable to power up.

![Img](../../media/shared_led_wiring.png)

**RGB mixing wiring diagram**

![Img](../../media/fritzing_01_RGB.png)

For RGB mixing, power off and unplug the single-colour LED, replacing it with the common-cathode RGB LED:

| RGB pin | Board area and pin | Description |
|---------|------------------|------|
| Longest leg (common negative) | Top digital area black G header (GND) | Common cathode to ground, not to power |
| R pin | Through 220 ohms to yellow S header (silkscreen IO12) | Red channel |
| G pin | Through 220 ohms to yellow S header (silkscreen IO13) | Green channel |
| B pin | Through 220 ohms to yellow S header (silkscreen IO11) | Blue channel |

Each channel has its own 220 ohm resistor, and the common pin goes only to GND; the pin order may differ between batches, so when a colour is wrong first write `1023` to one channel alone to test it.


## Example Code - Basic: PWM Breathing Light

In Thonny open `Project01_LED_Resistor.py`, save it as `main.py` on the board and run it, and the LED fades smoothly from off to bright and back again, over and over. It has the same effect as the breathing-light program that follows.

```python
# Filename    : Project01_LED_Resistor
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

led = PWM(Pin(12), freq=1000)

while True:
    for duty in range(0, 1024, 4):
        led.duty(duty)
        time.sleep(0.01)
    for duty in range(1023, -1, -4):
        led.duty(duty)
        time.sleep(0.01)
```

## Code Explanation - Basic

This program makes the LED fade smoothly brighter and then dimmer. Let us go through it block by block:

**1. Importing the hardware library and creating the PWM object (global definition)**

```python
from machine import Pin, PWM
import time

led = PWM(Pin(12), freq=1000)
```

*   `from machine import Pin, PWM`: `machine` manages the hardware, `Pin` is the pin class, and `PWM` handles pulse width modulation.
*   `PWM(Pin(12), freq=1000)`: **12** is the GPIO number, that is **IO12**, with the frequency set to **1kHz**; changing pins means editing this.
*   `led` is the name of the PWM object; `import time` provides the delay.

**2. Fading up and down in the loop**

```python
for duty in range(0, 1024, 4):
    led.duty(duty)
    time.sleep(0.01)
```

*   `while True:` is an endless loop, so the brightness change repeats forever.
*   `duty()` writes a duty cycle from **0** to **1023**: `0` is off, `1023` brightest, and each step waits 0.01 seconds, which looks like continuous brightening.
*   The second `for` uses `range(1023, -1, -4)` to go from brightest back to off, and one breath in and out makes one cycle.

**3. Why the 220 ohm resistor is essential (the circuit)**

*   **3.3V** straight onto an LED draws hundreds of milliamps and burns it out; through **220 ohms** it is about **6mA**.
*   Resistors have no polarity; use the one marked **220Ω**, not the **10kΩ**.
*   If it looks dim, check the resistor and the jumper wires first, then suspect the pin.

## Improved Program - Breathing Light: PWM Dimming

The wiring is unchanged; in Thonny open `Project01_LED_Breathing.py` and save it as `main.py` to run. The LED fades smoothly from off to bright and back, over and over.

```python
# Filename    : Project01_LED_Breathing
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

led = PWM(Pin(12), freq=1000)

while True:
    for duty in range(0, 1024, 4):
        led.duty(duty)
        time.sleep(0.01)
    for duty in range(1023, -1, -4):
        led.duty(duty)
        time.sleep(0.01)
```

## Code Explanation - Breathing Light

The breathing light replaces switching with continuous adjustment, adding one PWM object and two loops. Let us go through it block by block:

**1. Creating the PWM object (global definition)**

```python
from machine import Pin, PWM
import time

led = PWM(Pin(12), freq=1000)
```

*   `from machine import Pin, PWM` additionally takes the `PWM` class.
*   `PWM(Pin(12), freq=1000)` binds **IO12** at **1kHz**.
*   The 220 ohm resistor is still needed; `duty()` has **1024 levels from 0 to 1023**.

**2. Climbing the duty cycle from 0 to 1023 (main loop)**

```python
for duty in range(0, 1024, 4):
    led.duty(duty)
    time.sleep(0.01)
```

*   `range(0, 1024, 4)` adds 4 each time, giving **256** steps, matching 0-255 in Arduino.
*   `duty()`: `0` off, `512` half, `1023` brightest.
*   `sleep(0.01)` waits 0.01 seconds per step, so fading up takes about 2.56 seconds.

**3. Then going back from 1023 (main loop)**

```python
for duty in range(1023, -1, -4):
    led.duty(duty)
    time.sleep(0.01)
```

*   `range(1023, -1, -4)` needs the end written as `-1` to include `0`.
*   The two `for` loops meet end to end, making one cycle about 5 seconds.
*   If it looks steppy, change the step to `2` or the delay to `0.02`.

## Improved Program - RGB Mixing: Three-Channel PWM

Power off, swap in the common-cathode RGB LED and three 220 ohm resistors per the RGB wiring table, then open `Project01_LED_RGB.py`, save it as `main.py`, and run.

```python
# Filename    : Project01_LED_RGB
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

pinR = 12
pinG = 13
pinB = 11

red = PWM(Pin(pinR), freq=1000)
green = PWM(Pin(pinG), freq=1000)
blue = PWM(Pin(pinB), freq=1000)

def set_color(r, g, b):
    red.duty(r)
    green.duty(g)
    blue.duty(b)

while True:
    set_color(1023, 0, 0)
    time.sleep(1)
    set_color(0, 1023, 0)
    time.sleep(1)
    set_color(0, 0, 1023)
    time.sleep(1)
```

## Code Explanation - RGB

Three PWM channels each control one colour, wrapped in a function so the main loop only says which colour it wants. Let us go through it block by block:

**1. Pin definitions (global definition)**

```python
pinR = 12
pinG = 13
pinB = 11
```

*   `pinR`, `pinG`, and `pinB` record the GPIO numbers: R = **IO12**, G = **IO13**, B = **IO11**.
*   Changing a wire means editing only these three lines; the pins must support PWM, or `PWM()` raises an error.

**2. Creating the three PWM objects (global definition)**

```python
red = PWM(Pin(pinR), freq=1000)
green = PWM(Pin(pinG), freq=1000)
blue = PWM(Pin(pinB), freq=1000)
```

*   Each of the three pins gets its own `PWM` object, all at `1000` (1kHz).
*   Each channel has its own 220 ohm resistor; the common-cathode pin goes only to GND, never to power.

**3. The colour function (set_color function)**

```python
def set_color(r, g, b):
    red.duty(r)
    green.duty(g)
    blue.duty(b)
```

*   `set_color(r, g, b)` writes all three duty cycles at once, in the range **0-1023**.
*   Arduino uses `0-255`, so here it is about a factor of 4: half-brightness red is `512`, not `128`.

**4. Cycling the three primary colours (main loop)**

```python
while True:
    set_color(1023, 0, 0)
    time.sleep(1)
    set_color(0, 1023, 0)
    time.sleep(1)
    set_color(0, 0, 1023)
    time.sleep(1)
```

*   Three `set_color()` calls light full red, green, and blue in turn, **1 second** each.
*   Change the arguments: `(1023,1023,0)` for yellow, `(0,1023,1023)` for cyan, `(1023,0,1023)` for magenta.
*   If a colour does not light, write `1023` to that channel alone first, then check its 220 ohm resistor; do not judge pin order from the silkscreen.

## Experiment Steps

1. Connect the LED, resistor, and jumper wires per the basic wiring table.
2. In Thonny open `Project01_LED_Resistor.py`, save it as `main.py` on the board, and run it, watching the LED brightness change smoothly.
3. With the wiring unchanged, open `Project01_LED_Breathing.py`, save it as `main.py`, and run it - the same breathing effect.
4. Power off, unplug the single-colour LED, and connect the common-cathode RGB LED with three 220 ohm resistors per the RGB wiring table.
5. Open `Project01_LED_RGB.py`, save it as `main.py`, and run it, watching red, green, and blue light in turn.
6. Change the three arguments of `set_color()` to mix yellow, cyan, magenta, and white, and compare the results.

Each save as `main.py` overwrites the previous program on the board; the three `.py` source files stay in the source folder on the computer, so you can switch back at any time.

## Expected Results

After running the basic program `Project01_LED_Resistor.py` (or its twin `Project01_LED_Breathing.py`), the red LED fades smoothly from off to brightest and back down, completing one cycle in about 5 seconds with no visible jumps. It is normal for the LED to feel slightly warm but not hot; if the change seems too fast or slow, adjust the step `4` or the delay `0.01` in the loop.

Demo Result:
![Img](../../media/project01_rgb_result.gif)

After running the RGB program, the common-cathode RGB LED cycles red, green, and blue for 1 second each; change the `set_color()` arguments to `(1023, 1023, 0)`, `(0, 1023, 1023)`, `(1023, 0, 1023)`, and `(1023, 1023, 1023)` to see yellow, cyan, magenta, and white respectively.

Demo Result:
![Img](../../media/project01_result.gif)

## FAQ and Safety Tips

**Problem: the LED does not light or the brightness is wrong**
Cause: reversed polarity, a wrong pin number, the 220 ohm resistor missing or too large, or a short in the wiring; for the breathing light it may also be an old `main.py`, a wrong `duty()` or PWM pin, or a step of `4` / `time.sleep(0.01)` that looks steppy.
Fix: long leg through 220 ohms to IO12, short leg to ground and pushed in firmly; try another 220 ohm resistor and clear any shorts; confirm `PWM(Pin(12), freq=1000)` and `led.duty(duty)` with `duty` between `0` and `1023`, save as `main.py`, and rerun; for stepping, change the step to `2` or the delay to `0.02`.

**Problem: the RGB colour is wrong or one colour does not light**
Cause: the common-cathode leg is not grounded, a 220 ohm resistor is missing on one channel, the pin order differs by batch, or the basic LED still occupies IO12.
Fix: longest leg to GND, 220 ohms on all three channels, write `1023` to one channel to test or change `set_color()`; unplug the basic LED before the RGB experiment.

Safety note: power off before wiring, put 220 ohms in series with the LED and each RGB channel, and remember all GPIOs are 3.3V - never connect 5V.
