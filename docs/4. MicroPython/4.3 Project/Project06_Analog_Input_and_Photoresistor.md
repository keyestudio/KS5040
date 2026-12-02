# Project 6: Analog Input & Photoresistor

## Overview

First build a voltage divider with a trimmer potentiometer to get familiar with ADC readings, then switch to a photoresistor to measure ambient brightness and output it on the serial port, mastering analog input and the voltage-divider principle.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Trimmer potentiometer 3386 MU 103, 3-pin inline, 10kΩ ×1 | ![Img](../../media/thumb_potentiometer.png) |
| Photoresistor 5516 ×1 | ![Img](../../media/thumb_ldr.png) |
| Resistor metal film colour-band 10kΩ ×1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wires male-to-male 20CM/40P ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A trimmer potentiometer (3386) is a component whose resistance you change by hand; its three pins are in a row and the middle one is the wiper. The two ends connect to power and ground, and the wiper's output voltage varies continuously between 0V and 3.3V as the knob turns — like a "voltage-divider resistor you turn by hand".

A photoresistor is a light-sensitive component: stronger light lowers its resistance, weaker light raises it. The 5516 model used in this project has two pins with no polarity distinction, so it can be connected in either direction.

## How It Works

This project does not rush to the photoresistor: first build the simplest voltage divider with the trimmer potentiometer, turn the knob to see how the reading changes, and understand the idea of "voltage becoming a number"; then replace the potentiometer with the photoresistor, letting light change the resistance instead of your hand.

The photoresistor and a 10kΩ resistor form a voltage divider (photoresistor to 3V3, 10kΩ to ground, midpoint to IO2): in strong light the photoresistor's resistance is low, so it drops less voltage and the midpoint voltage and ADC value are high; when shaded, its resistance is high, the midpoint voltage and ADC value are low. So a larger number means stronger (brighter) light — shading lowers the reading, shining a flashlight raises it.

![Img](../../media/thumb_ldr.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. This project is wired in two steps: first use the trimmer potentiometer to understand voltage division and readings, then switch to the photoresistor. Both steps use only the yellow S pin, red 3V3, and black G of the ANALOG header at the bottom right.

### Step 1: Potentiometer Warm-Up

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Potentiometer pin 1 (one end) | Bottom ANALOG area red 3V3 | Connect to power |
| Potentiometer pin 3 (other end) | Bottom ANALOG area black G |Ground|
| Potentiometer pin 2 (middle wiper) | Bottom ANALOG area yellow S (silkscreened IO2, GPIO2) | Output voltage varies continuously with the knob |

With the three pins facing down and the knob up, the middle one is the wiper; swapping pins 1 and 3 does not affect the result. After wiring, power on and turn the knob — the serial value should change continuously between 0 and 4095 (same range as Arduino's analogRead()). The 0–3.3V here is the voltage the potentiometer can **actually output**; with 11dB attenuation the ADC's full-scale 4095 corresponds to about **0–3.1V** measured, and the reading saturates at 4095 near 3.3V.

![Img](../../media/fritzing_06_potentiometer.png)

### Step 2: Switch to the Photoresistor

With power off, unplug the potentiometer and replace it with the photoresistor and 10kΩ resistor as below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Photoresistor one end | Bottom ANALOG area red 3V3 | Connect to power |
| Photoresistor other end | Bottom ANALOG area yellow S (silkscreened IO2, GPIO2) | Connect to analog input |
| 10kΩ resistor one end | Bottom ANALOG area yellow S (silkscreened IO2, GPIO2) | Connected to the photoresistor's other end |
| 10kΩ resistor other end | Bottom ANALOG area black G |Ground|

![Img](../../media/fritzing_06_ldr.png)

Note that the photoresistor has no polarity; when wiring, make sure the middle point connects both the photoresistor and the 10kΩ resistor and then goes to GPIO2.

## Example Code

This code makes the board continuously read the photoresistor's value and print it to the serial port.

```python
# Filename    : Project06_Analog_Input_and_Photoresistor
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, ADC
import time

light_pin = ADC(Pin(2))
light_pin.atten(ADC.ATTN_11DB)

while True:
    value = light_pin.read()
    print("Light value:", value)
    time.sleep(0.5)
```

## Code Explanation

This program repeatedly reads the divider value on the analog pin and prints it to the serial port. Let's look at it in sections:

**1. Configure the pin as analog input (ADC object)**

```python
light_pin = ADC(Pin(2))
light_pin.atten(ADC.ATTN_11DB)
```

*   `ADC(Pin(2))` connects **IO2** to the analog-to-digital converter, reading a continuous voltage, not 0/1.
*   `atten(ADC.ATTN_11DB)` widens the range to about **0–3.1V** (11dB attenuation measured full scale, slightly below nominal 3.3V, full-scale reading 4095); without it you can only measure **0–1V**.
*   The photoresistor and fixed resistor form a divider; stronger light lowers its resistance.

**2. Read a 12-bit number (read)**

```python
value = light_pin.read()
```

*   `read()` returns **0–4095** (12-bit); full scale 4095 corresponds to about **0–3.1V** (11dB attenuation measured value).
*   The number has no unit; first record readings for shaded, indoor, and flashlight conditions.
*   The ADC is non-linear; differences of tens to hundreds are normal — do not treat it as a precision instrument.

**3. Sample in a loop and print**

```python
while True:
    value = light_pin.read()
    print("Light value:", value)
    time.sleep(0.5)
```

*   `sleep(0.5)` samples every **0.5 seconds**; faster is too quick to read.
*   `print("Light value:", value)` reads the value directly in the serial area.
*   Shading changes it one way and flashlight changes it the other — use this to check the wiring.

## Experiment Steps

First follow "Step 1" to insert the trimmer potentiometer on the breadboard: ends to 3V3 and G, middle wiper to IO2. Connect the board to the computer with USB, open Thonny or a similar tool, run `Project06_Analog_Input_and_Photoresistor.py` from the project package, and turn the knob to confirm the value changes continuously between 0 and 4095.

With power off, unplug the potentiometer and replace it with the photoresistor and 10kΩ resistor following "Step 2" (insert both components in the same column of the breadboard); power on again and run the same `Project06_Analog_Input_and_Photoresistor.py`, shading with your hand and shining a flashlight to observe the serial values.

## Expected Results

With the potentiometer, turning the knob changes the serial value smoothly between 0 and 4095, stabilizing wherever you stop.

After switching to the photoresistor, every 0.5 seconds the serial port prints a line `Light value:` plus a number; in the screenshot the dark segment is `869`~`1188`, rising to `2826`~`3229` under a flashlight. Covering the photoresistor with your hand lowers the value noticeably; removing your hand or shining a flashlight raises it. If the value never changes, first check whether the wiring is loose.

Serial Output:
![Img](../../media/mp_serial-06.png)

## FAQ and Safety Tips

**Problem: serial always outputs 0 or 4095**
Cause: pin wired incorrectly or the resistor is not connected properly, causing an abnormal voltage.
Solution: power off and check that GPIO2 is correctly connected to the divider midpoint, and confirm the 10kΩ resistor's ground end is firmly connected.

**Problem: turning the potentiometer does not change the value, or it jumps erratically**
Cause: the wiper was connected to an end pin, or 3V3 / G is not properly connected.
Solution: confirm the middle pin (pin 2) connects to IO2 and the two ends to 3V3 and G; power off and reinsert once, then retry.

**Problem: value changes are not obvious**
Cause: the photoresistor is exposed to direct strong light or the ambient light is too stable.
Solution: test in a place with more obvious light changes, or slowly cover it with your hand and observe the change.

Safety note: always disconnect power before wiring to avoid a short circuit that could burn the board; do not reverse the photoresistor and resistor positions, or correct readings may not be obtained; do not power the photoresistor directly with a supply above 3.3V during the experiment.
