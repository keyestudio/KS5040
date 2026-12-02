# Project 19: Desk Lamp

## Overview

Use an ESP32S3 Pro to read a photoresistor's divided voltage and automatically light an LED when it gets dark, turning it off when bright (a lamp that turns on at dusk), mastering analog-input threshold decisions.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Photoresistor 5516 ×1 | ![Img](../../media/thumb_ldr.png) |
| LED F5-red-red-short ×1 | ![Img](../../media/thumb_led_red.png) |
| Resistor metal film colour-band 1/4W 1% 220Ω ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| Resistor metal film colour-band 1/4W 1% 10kΩ ×1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wires male-to-male 20CM ×6 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A photoresistor is a component that changes its resistance according to light intensity: brighter light means lower resistance, dimmer light means higher resistance — like a switch that can "sense" light and dark. An LED is a diode that emits light when powered, often used as an indicator. Used together, these two components enable a simple light-control function.

## How It Works

The photoresistor and a 10kΩ resistor form a voltage divider (10kΩ pull-up to 3V3, photoresistor pull-down to ground): the darker it is, the higher the photoresistor's resistance, the higher the divider-point voltage, and the larger the reading; brighter light does the opposite. The board continuously reads this voltage through an analog pin; when the reading rises high enough (meaning it is dark) it lights the LED, otherwise it turns it off — just like a lamp that switches on automatically at dusk.

![Img](../../media/diagram_19_ldr_lamp.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to connect the photoresistor and 10kΩ resistor as a voltage divider to an analog pin in the bottom ANALOG area, and connect the LED in series with a 220Ω resistor to a signal pin in the top digital area, using the breadboard for support. Connect according to the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| One end of 10kΩ resistor | Red 3V3 header in bottom POWER area (red jumper) | Pull-up to power positive |
| Other end of 10kΩ resistor + one end of photoresistor | Same column on the breadboard (divider node), then to IO2 in the ANALOG area | Signal input and divider node |
| Other end of photoresistor | Blue GND power rail at the bottom of the breadboard (black jumper) |Grounded to complete the circuit|
| One end of 220Ω resistor | Yellow S header in the top digital area (silkscreened IO12, GPIO12, blue jumper) | Powered by IO12 |
| Other end of 220Ω resistor + LED long leg (positive) | Same column on the breadboard | Series current limiting, protects the LED |
| LED short leg (negative) | Black G header on the left of the top digital area (black jumper) |Ground|

![Img](../../media/fritzing_19_led_ldr_labeled.png)

The figure marks two resistors: alongside the photoresistor is the **10kΩ (marked 10k, colour bands brown-black-orange)**, forming the upper arm of the divider; between IO12 and the LED is the **220Ω (marked 220, colour bands red-red-brown)**, used only for current limiting. The divider node (the column where the 10kΩ meets the photoresistor) connects with a blue jumper to **IO2** in the ANALOG area; the photoresistor's other end connects with a black jumper to the blue GND rail at the bottom of the breadboard, and another wire connects that rail to the board's G to complete the ground return. The table is authoritative for wiring; the figure only shows where components are inserted.

After wiring, check the power and ground connections once more against the physical setup before powering on for the test.

## Example Code

This code makes the board continuously read the photoresistor's analog value and print it to the serial port; when the value exceeds the threshold it lights the LED, achieving an automatic desk-lamp effect. The threshold is written separately in `THRESHOLD` — to adjust for your classroom's lighting, just change that one line.

```python
# Filename    : Project19_Desk_Lamp
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, ADC
import time

led = Pin(12, Pin.OUT)
light_sensor = ADC(Pin(2))
light_sensor.atten(ADC.ATTN_11DB)

THRESHOLD = 1500   # Light threshold, same as Arduino

while True:
    value = light_sensor.read()
    print(value)
    if value > THRESHOLD:
        led.value(1)
    else:
        led.value(0)
    time.sleep(0.2)
```

## Code Explanation

This program makes the LED turn on and off automatically with the light: on when the reading is above the threshold, off when below. Let's look at it in sections:

**1. Output pin and analog input**

```python
led = Pin(12, Pin.OUT)
light_sensor = ADC(Pin(2))
```

*   `Pin(12, Pin.OUT)` drives the LED; remember the **220Ω** resistor in series.
*   `ADC(Pin(2))` connects **IO2** to the analog-to-digital converter, reading a continuous voltage, not 0/1.
*   The photoresistor and fixed resistor form a divider; stronger light lowers its resistance.

**2. Widen the measurement range**

```python
light_sensor.atten(ADC.ATTN_11DB)
```

*   `atten(ADC.ATTN_11DB)` widens the range to about **0–3.1V** (11dB attenuation measured full scale, slightly below the nominal 3.3V, with 4095 at full scale); without it you can only measure **0–1V**.
*   It must be called after creating the object and before reading, otherwise `read()` is always full scale.

**3. Set the threshold, read the value, and compare**

```python
THRESHOLD = 1500   # Light threshold, same as Arduino

while True:
    value = light_sensor.read()
    print(value)
    if value > THRESHOLD:
        led.value(1)
    else:
        led.value(0)
    time.sleep(0.2)
```

*   `THRESHOLD = 1500` is placed outside the loop; to tune sensitivity, change only this line (default for dark≈1500, adjust according to measured serial values).
*   `read()` returns **0–4095** (12-bit); darker means a larger reading, brighter means smaller.
*   First open the serial port and watch `print(value)` to set the threshold; classroom lighting varies and needs fine-tuning.

**4. Check every 0.2 seconds**

```python
    time.sleep(0.2)
```

*   `sleep(0.2)` samples every **0.2 seconds**, imperceptible to the human eye.
*   Without a delay the serial port floods the screen; raising it to 1 second saves power but slows the response.

## Experiment Steps

1. Connect all components according to the wiring table and check that power and ground are correct.
2. Copy the code into Thonny or a similar MicroPython editor, connect the board, upload and run, keeping the serial area open.
3. First watch the scrolling readings in the serial area: cover the photoresistor with your hand and note the darker value, then remove your hand and note the normal-light value.
4. Put the midpoint of those two values into `THRESHOLD` at the top of the code, then upload and run again.
5. Cover and uncover again to see whether the LED lights when dark and turns off when bright; if still not right, fine-tune `THRESHOLD` and retry.

## Expected Results

After running, Thonny's serial area prints a 0–4095 reading every 0.2 seconds: covering the photoresistor (darker) makes the number rise noticeably, and uncovering makes it fall. When the reading is below `THRESHOLD` the LED stays off; when covering makes it dark and the reading exceeds 1500, the LED lights within about 0.2 seconds — the lamp turns on at dusk and off at dawn, repeatedly. To tune sensitivity for your environment, just change `THRESHOLD` according to the two printed numbers.

Demo Result:
![Img](../../media/project19_result.gif)

## FAQ and Safety Tips

**Problem: environment gets dark but the LED does not light**
Cause: `THRESHOLD` set too high (the dark reading never exceeds it), or the divider direction is reversed so the reading actually decreases in the dark.
Solution: look at the printed readings and note one for covered (dark) and one for lit (bright); the dark reading should be larger; set `THRESHOLD` between the two; if the direction really is reversed, change the condition to `value < THRESHOLD`.

**Problem: LED flickers repeatedly at the critical brightness**
Cause: the reading jitters near the threshold, flipping back and forth with a single threshold.
Solution: add hysteresis of 100~200 — use two different thresholds for turning on and off to avoid flicker at the boundary.

**Problem: covering the sensor produces no change in the reading**
Cause: the photoresistor is not connected between IO2 and GND, or the 10kΩ pull-up is not connected to 3V3, so no divider point exists.
Solution: power off and check the divider circuit, confirming the middle node connects to IO2, the photoresistor's other end to GND, and the 10kΩ to 3V3.

Safety note: always disconnect power before wiring to avoid a short circuit that could damage the board; the photoresistor and resistors have no polarity but the LED's long leg must connect to the signal side; do not power the module directly with a supply above 3.3V during the experiment.
