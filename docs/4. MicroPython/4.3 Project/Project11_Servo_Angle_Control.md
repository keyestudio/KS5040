# Project 11: Servo Angle Control

## Overview

Use the ESP32S3 Pro's PWM output to control a 9G servo's pulse width, sweeping the angle back and forth between 0 and 180 degrees, mastering the correspondence between pulse width and angle.

## Required Components

|Component|Image|
|------|------|
| ESP32 S3 PRO Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| 9G Servo ×1 | ![Img](../../media/thumb_servo_9g.png) |

## Getting to Know the Components

The Keyestudio 9G servo is a small angle-control actuator with an internal motor and gear set that turns to a specific angle according to the input signal. A servo usually has three wires: red is power positive, brown or black is power negative, and yellow or orange is the signal line. Its range is generally 0 to 180 degrees, suitable for simple projects needing precise angles.

## How It Works

A servo determines its angle by the width of the pulse it receives. A pulse width of about 0.5ms to 2.5ms corresponds to 0 to 180 degrees, and the board continuously sends these pulses using Python's PWM. The servo's internal circuit converts the pulses into motor rotation until the angle matches, holding steadily at the set position. The program sweeps the full range in 10-degree steps, pausing 0.5 seconds and printing the angle at each step, creating a back-and-forth sweep.

![Img](../../media/thumb_servo_9g.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The servo has a built-in three-wire plug that connects directly to the S/V/G headers in the top digital area — no jumper wires needed: red wire to red V (5V), brown wire to black G, yellow signal wire to yellow S (silkscreened IO12).

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Servo red wire (VCC) | Red V header (top digital area) |Connect to 5V|
| Servo brown wire (GND) | Black G header (top digital area) |Ground|
| Servo yellow wire (signal) | Yellow S header in the top digital area (silkscreened IO12, GPIO12) | PWM signal controls angle |

Be careful that the servo signal wire must connect to GPIO12 and power uses red V and black G. After wiring, check the colours and positions once more before powering on. (Project 23's remote pan-tilt moves the servo signal to IO21 and the infrared to IO12 — exactly swapped relative to this project; when doing Project 23, follow that project's wiring table, do not copy this one.)

> **Servo power**: A single unloaded 9G servo can be plugged into the board's red V (5 V) for a demo; with a load, at stall, or during long runs, use an external supply and connect the grounds together.

![Img](../../media/fritzing_11_servo.png)

## Example Code

This code makes the servo gradually turn from 0 to 180 degrees, then back to 0, running continuously.

```python
# Filename    : Project11_Servo_Angle_Control
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

servo = PWM(Pin(12), freq=50)

def set_angle(angle):
    angle = max(0, min(180, angle))
    # 500us~2500us at 50Hz maps 0-180 deg (hand-written PWM duty, no servo library)
    servo.duty_u16(int(1638 + angle * (8192 - 1638) / 180))

while True:
    for angle in range(0, 181, 10):
        set_angle(angle)
        print("Current angle:", angle)
        time.sleep(0.5)
    for angle in range(180, -1, -10):
        set_angle(angle)
        print("Current angle:", angle)
        time.sleep(0.5)
```

## Code Explanation

This program uses 50Hz PWM to sweep the servo back and forth between 0–180 degrees, stepping 10 degrees and printing the angle. Let's look at it in sections:

**1. The 50Hz PWM signal (the servo's language)**

```python
servo = PWM(Pin(12), freq=50)
```

*   A servo recognises only **pulse width**: one pulse every **20ms**, so the frequency must be **50Hz**.
*   A high level of 0.5–2.5ms corresponds to 0–180 degrees; the signal wire connects to **IO12**; this is a hand-written PWM duty-cycle conversion, not the ESP32Servo library. It is normal for individual servos not to reach the extreme angles — do not force the pulse width to the mechanical endpoint.

**2. Convert angle to duty cycle**

```python
def set_angle(angle):
    angle = max(0, min(180, angle))
    # 500us~2500us at 50Hz maps 0-180 deg (hand-written PWM duty, no servo library)
    servo.duty_u16(int(1638 + angle * (8192 - 1638) / 180))
```

*   `max(0, min(180, angle))` first clamps the angle to **0–180**; passing 200 is treated as 180.
*   `duty_u16()` takes **0–65535**: at 50Hz, 1638 is about **0.5ms** and 8192 about **2.5ms**.
*   Linear interpolation from 1638 to 8192, with `angle / 180` setting the ratio — no need to memorize a pulse-width table.

**3. Sweep back and forth and print the angle (main loop)**

```python
while True:
    for angle in range(0, 181, 10):
        set_angle(angle)
        print("Current angle:", angle)
        time.sleep(0.5)
    for angle in range(180, -1, -10):
        set_angle(angle)
        print("Current angle:", angle)
        time.sleep(0.5)
```

*   `range(0, 181, 10)` goes from 0 to 180 in steps of 10; the second loop steps down by 10 back to 0.
*   Each step `sleep(0.5)` lets the servo reach position, and `print()` sends the angle to the serial port, same as the Arduino version.
*   One round of 19+19 steps takes about 19 seconds, then it starts over.

## Experiment Steps

1. Insert the servo's built-in three-wire plug directly into the S/V/G headers in the top digital area per the wiring table, confirming colours match red V, black G, yellow S.
2. Copy the code into Thonny or a similar tool, connect the board, and run it.
3. Open Thonny's serial area and check whether it prints 0, 10, 20…180 and then back to 0.
4. Observe whether the servo turns 10 degrees per printed value, sweeping back and forth.

## Expected Results

After running, the serial port prints `Current angle:` plus the angle value line by line; the screenshot shows `0`, `10`, `20`…`80` (only up to `80`, no `180` yet), and the servo's cross horn turns 10 degrees every 0.5 seconds in sync. If the servo jitters or does not turn, first confirm the signal wire is on GPIO12. (Note: the angle sequence in the figures below is a measured example; actual angles and timing follow the code.)

Demo Result:

![Img](../../media/project11_result.gif)

Serial Output:

![Img](../../media/mp_serial-11.png)

## FAQ and Safety Tips

**Problem: servo does not rotate at all**

Cause: power or signal wire wired incorrectly, or the board is not powered.

Solution: after powering off, recheck the three wires' colours and positions, and confirm the V header outputs 5V.

**Problem: servo angle inaccurate or jittering**

Cause: deviation in PWM frequency or duty-cycle calculation.

Solution: confirm freq=50 and that `duty_u16()` ranges between 1638 and 8192; try fine-tuning the values to test.

**Problem: servo stops after rotating**

Cause: loop interval too short or a pin conflict.

Solution: increase the time.sleep duration and confirm GPIO12 is not used by another function.

Safety note: do not forcibly turn the servo gears by hand while it is operating, to avoid damaging the internal structure. A single unloaded 9G servo can be plugged into the board's red V (5 V) for a demo; with a load, at stall, or during long runs, use an external supply and connect the grounds together. When using a 5V supply, make sure the signal wire does not touch high-voltage pins such as VIN. Disconnect power promptly after the experiment to avoid heat from prolonged operation.
