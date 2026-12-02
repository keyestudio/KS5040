# Project 2: Button Input & Debounce

## Overview

Use an ESP32S3 Pro to read a tactile switch and control a red LED. Each press toggles the LED on/off with software debouncing, teaching GPIO input and state latching.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
|Tactile Switch 12*12*7.3mm Four-Pin Black Head Plug-In ×1| ![Img](../../media/thumb_tactile_switch.png) |
|F5-Red Hair Red-Short LED ×1| ![Img](../../media/thumb_led_red.png) |
|Metal Film Colour Ring Resistor 220Ω ×1| ![Img](../../media/thumb_resistor_220r.png) |
|Jumper Wire Male to Male 20 cm ×4| ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A tactile switch is a common push-button component: pressing it connects the internal contacts, releasing it disconnects them. It has four pins, usually connected in pairs; we use the two diagonal pins. A button cap can be fitted over the switch for easier, more comfortable operation.

## How It Works

A tactile switch acts as a controllable switch in the circuit: pressing allows current to flow, releasing cuts it off. The ESP32S3 Pro board uses an internal pull-up resistor to keep the signal pin normally at a high level; pressing the button pulls the signal pin low, and the program detects this change. The program uses 50ms software debouncing to confirm the press, toggling the LED state on each press and holding it — just like a wall light switch at home: press once to turn on, press again to turn off.

![Img](../../media/thumb_tactile_switch.png)

## Wiring Guide

First, power off the board to avoid mistakes while wiring. The overall idea is to connect one side of the tactile switch to a board signal pin and the other to ground, and connect the LED in series with a resistor to another signal pin and ground, forming two independent circuits. Prefer the yellow signal header in the top digital area.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Any pin of the tactile switch |Yellow S header in the top number area (silkscreened IO12, GPIO12)| Signal input, detect button state |
| Other pin of the tactile switch |Black G header in the top digital area|Ground|
|LED Long Leg (Positive)|Yellow S header in the top number area (silkscreened IO13, GPIO13)| Output to control LED on/off |
|LED Short Pin (Negative)| One end of the 220Ω resistor |Current-Limiting Protection|
| Other end of the 220Ω resistor |Black G header in the top digital area|Ground|

Note that the diagonal pins of the tactile switch are connected internally, so choose the correct pair when wiring; connect the LED's long leg to the signal pin and the short leg to the resistor; all ground wires must connect to the black G header. Check everything once more before powering on.

![Img](../../media/fritzing_02_anjian.png)

## Example Code

This code lets the board detect the button state: each press toggles the LED once (on to off, off to on), and the state is held after release.

```python
# Filename    : Project02_Button_Input_and_Debounce
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import time

led = Pin(13, Pin.OUT)
button = Pin(12, Pin.IN, Pin.PULL_UP)

led.value(0)

led_state = 0
last_button_state = 1       # Raw reading from the previous loop (edge detection)
button_state = 1            # Debounced stable state
last_debounce_ms = 0
debounce_delay = 50

while True:
    reading = button.value()
    now = time.ticks_ms()

    if reading != last_button_state:
        last_debounce_ms = now

    if time.ticks_diff(now, last_debounce_ms) > debounce_delay:
        if reading != button_state:
            button_state = reading
            if button_state == 0:        # Active low = pressed
                led_state = 1 - led_state
                led.value(led_state)

    last_button_state = reading
```

## Code Explanation

This program reads the button with 50ms software debouncing and toggles the LED on each press. Let's look at it in sections:

**1. Pins and state variables (global definitions)**

```python
led = Pin(13, Pin.OUT)
button = Pin(12, Pin.IN, Pin.PULL_UP)

led.value(0)

led_state = 0
last_button_state = 1       # Raw reading from the previous loop (edge detection)
button_state = 1            # Debounced stable state
last_debounce_ms = 0
debounce_delay = 50
```

*   `Pin(12, Pin.IN, Pin.PULL_UP)` uses a pull-up: reads **1** when released, **0** when pressed.
*   `Pin(13, Pin.OUT)` drives the LED, initialised with `value(0)` to turn it off.
*   `led_state` tracks the LED on/off state; two `button_state` variables work together to detect a "just pressed" event.

**2. 50ms debounce + edge toggle (main loop)**

```python
    reading = button.value()
    now = time.ticks_ms()

    if reading != last_button_state:
        last_debounce_ms = now

    if time.ticks_diff(now, last_debounce_ms) > debounce_delay:
        if reading != button_state:
            button_state = reading
            if button_state == 0:        # Active low = pressed
                led_state = 1 - led_state
                led.value(led_state)

    last_button_state = reading
```

*   Any change in the reading resets the timer; only a stable state lasting over **50ms** counts as a valid press.
*   `reading != button_state` ensures it is a new action, so holding the button will not toggle repeatedly.
*   `led_state = 1 - led_state` toggles the state; finally the raw reading is updated for the next comparison.

## Experiment Steps

1. Connect the tactile switch, LED, resistor and jumper wires according to the wiring table.
2. Connect the ESP32S3 Pro board to the computer with a USB cable and open Thonny or a similar MicroPython tool.
3. In Thonny, open `Project02_Button_Input_and_Debounce.py` in the project package (this page is titled "Button Debounce", while the source file is named `Button_Input`), copy the sample program into a new file, save it as main.py, and upload and run it.
4. Press the tactile switch once; the LED should light up and stay on. Press again and it should go off.

## Expected Results

Press the button once and the red LED lights up and stays on; after release it remains lit; press again and it goes off. Holding the button does not toggle repeatedly, and fast bouncing does not cause false triggers — this is the effect of 50ms software debouncing.

Demo Result:
![Img](../../media/project02_result.gif)

## FAQ and Safety Tips

**Problem: LED flickers repeatedly after one press**
Cause: the mechanical contacts bounce (rapid on/off) at the moment of closing, or the debounce time is too short.
Solution: confirm `debounce_delay = 50` (50ms), and check that both `last_button_state` and `button_state` are correctly updated at the end of the loop.

**Problem: LED toggles continuously while the button is held**
Cause: the program does not distinguish "newly pressed" from "still held", toggling once every loop.
Solution: confirm the LED state is toggled only when `reading != button_state` and `button_state == 0`.

**Problem: no response when the button is pressed**
Cause: wrong button pins used or pull-up not enabled.
Solution: confirm you are using two diagonal pins and that the Pin.IN and PULL_UP parameters are correct in the code.

Safety note: always disconnect board power before wiring; never let a metal wire touch 3.3V and GND at the same time to avoid a short circuit; the LED must have a 220Ω resistor in series to prevent excessive current from damaging components.
