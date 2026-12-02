# Project 20: Ultrasonic & Buzzer Parking Radar

## Overview

Read distance with an HC-SR04 on the ESP32S3 Pro and drive a buzzer, sounding faster as an obstacle gets closer, learning distance conversion and rhythm control.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Module HC-SR04 ultrasonic sensor x1 | ![Img](../../media/thumb_hc_sr04.png) |
| Buzzer, passive, 12*8.5MM, 5V, 2K, separate type x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ resistor x1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ resistor x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wire, male-to-male 20CM x10 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The HC-SR04 ultrasonic sensor is a module that transmits and receives ultrasound, judging distance from the round-trip time of the sound, much like a bat feeling its way with ultrasound.
A passive buzzer needs an external signal to make sound, and different signal frequencies give different pitches, just like a simple doorbell. In this project it is driven from IO11 through a 1kΩ resistor and a transistor: the red wire goes to 5V, the blue wire to the transistor collector, and the transistor switches it. Its **pitch** is set by the signal frequency, while **when it sounds, how long, and how long it pauses** are controlled by the program - this project makes the beeping urgent by changing "how long it pauses".

## How It Works

The ultrasonic sensor sends a pulse from Trig and catches the echo on Echo, and the board works out the distance from the time difference.
The alarm rule has three stages: **silent when far away**; in the middle range **each beep is followed by a pause, and the closer it gets the shorter the pause**, so it sounds more and more urgent; **up close the pause disappears and it sounds continuously**, the final warning that a collision is imminent. "How long to pause" is converted from the distance proportionally, so changing the alarm distances means changing the few numbers in that conversion.
Note that what changes is **not the pitch** - the frequency never changes, only the rhythm of "sound a while, pause a while"; a faster rhythm is what sounds urgent.
The program runs "beep -> pause -> measure again", and the closer it is the shorter the cycle and the faster the refresh, so it reacts more sharply up close.

![Img](../../media/diagram_20_radar.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The idea is to connect the HC-SR04 Trig and Echo to yellow S signal pins in the top digital area, while the buzzer is driven through a transistor with the red wire on 5V, using the breadboard to hold things.
Connect as in the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| HC-SR04 VCC | Top digital area red V header (5V) | 5V supply; at 3.3V it cannot measure distance |
| HC-SR04 GND | Top digital area black G header | Ground |
| HC-SR04 Trig | Top digital area yellow S header (silkscreen IO12, GPIO12) | Sends the ultrasonic signal |
| HC-SR04 Echo | Top digital area yellow S header (silkscreen IO13, GPIO13) | Receives the echo signal |
| IO11 -> 1kΩ resistor -> transistor base | Top digital area yellow S header (silkscreen IO11, GPIO11) | PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Top digital area black G header | Base pull-down, prevents false triggering |
| Transistor emitter | Top digital area black G header | Ground |
| Buzzer red wire | V in the POWER area (5V) | 5V supplies the operating current |
| Buzzer blue wire -> transistor collector | - | Switched on and off by the transistor |

![Img](../../media/fritzing_20_ultrasonic_buzzer.png)

While wiring, make sure the ultrasonic module's VCC and GND are not reversed, the buzzer red wire goes to 5V and the blue wire to the transistor, and the transistor's three legs are not reversed. It is a good idea to check against the table once more before powering up.

## Example Code

This code measures distance with ultrasound and controls the buzzer in three stages by distance: silent at 30 centimetres and above, more urgent the closer it gets between 5 and 30 centimetres (30 excluded), and continuous at 5 centimetres or less.

```python
# Filename    : Project20_Ultrasonic_and_Buzzer_Parking_Radar
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import machine
import time

trig = machine.Pin(12, machine.Pin.OUT)
echo = machine.Pin(13, machine.Pin.IN)
buzzer = machine.PWM(machine.Pin(11))
buzzer.freq(2000)

def get_distance():
    trig.value(0)
    time.sleep_us(2)
    trig.value(1)
    time.sleep_us(10)
    trig.value(0)

    # 30 ms safety timeout (much shorter than Arduino pulseIn()'s 1 s default),
    # so a missing echo cannot hang the program forever.
    t0 = time.ticks_us()
    while echo.value() == 0:
        if time.ticks_diff(time.ticks_us(), t0) > 30000:
            return -1
    start = time.ticks_us()
    while echo.value() == 1:
        if time.ticks_diff(time.ticks_us(), start) > 30000:
            return -1
    end = time.ticks_us()
    duration = time.ticks_diff(end, start)
    distance = duration * 0.034 / 2
    return distance

while True:
    dist = get_distance()
    if dist > 0 and dist < 30:
        if dist <= 5:
            buzzer.duty(512)
            time.sleep_ms(80)
        else:
            buzzer.duty(512)
            time.sleep_ms(50)
            buzzer.duty(0)
            gap = int((dist - 5) * 340 / 25 + 60)
            time.sleep_ms(gap)
    else:
        buzzer.duty(0)
        time.sleep_ms(100)
```

## Code Explanation

This program measures distance first, converts it into a pause length, and finally alarms in stages by distance. Let us go through it block by block:

**1. The three pins and the buzzer**

```python
trig = machine.Pin(12, machine.Pin.OUT)
echo = machine.Pin(13, machine.Pin.IN)
buzzer = machine.PWM(machine.Pin(11))
buzzer.freq(2000)
```

*   `trig` outputs the trigger and `echo` takes the echo; reversed, you get no reading or wild jumps.
*   IO11 outputs PWM through a 1kΩ resistor to the transistor base; the buzzer red wire goes to 5V, and DC would only give a single "click".
*   `freq(2000)` lands on the resonance point **2000Hz** and is set only once; this project changes the rhythm, not the pitch.

**2. Send a 10-microsecond trigger pulse**

```python
    trig.value(0)
    time.sleep_us(2)
    trig.value(1)
    time.sleep_us(10)
    trig.value(0)
```

*   Pull low for 2 µs then high for **10 µs**, and the HC-SR04 sends eight 40kHz pulses.
*   `sleep_us()` takes microseconds; writing `sleep(0.01)` would mean 10ms.

**3. Measuring the high width with ticks_us**

```python
    # 30 ms safety timeout (much shorter than Arduino pulseIn()'s 1 s default),
    # so a missing echo cannot hang the program forever.
    t0 = time.ticks_us()
    while echo.value() == 0:
        if time.ticks_diff(time.ticks_us(), t0) > 30000:
            return -1
    start = time.ticks_us()
    while echo.value() == 1:
        if time.ticks_diff(time.ticks_us(), start) > 30000:
            return -1
    end = time.ticks_us()
    duration = time.ticks_diff(end, start)
```

*   The two `while` loops wait for echo to go high and then low, measuring the echo width.
*   `ticks_diff()` handles counter wraparound; a direct subtraction gives a wrong answer at the wrap.
*   Both loops have a 30ms timeout (a safety time chosen by this program, much shorter than the 1 second default of Arduino's `pulseIn()`), so the program does not hang when there is no echo; a timeout returns -1, meaning an invalid reading.

**4. Converting time to distance**

```python
    distance = duration * 0.034 / 2
    return distance
```

*   The speed of sound is **340m/s**, that is **0.034cm/us**, and dividing by 2 accounts for the round trip.
*   With no echo the function returns -1, and `dist > 0` filters out that invalid reading so the buzzer stays quiet instead of false-triggering a long tone.

**5. Three stages: silent far away, urgent up close, continuous at contact**

```python
    if dist > 0 and dist < 30:
        if dist <= 5:
            buzzer.duty(512)
            time.sleep_ms(80)
        else:
            buzzer.duty(512)
            time.sleep_ms(50)
            buzzer.duty(0)
            gap = int((dist - 5) * 340 / 25 + 60)
            time.sleep_ms(gap)
    else:
        buzzer.duty(0)
        time.sleep_ms(100)
```

*   Anything outside `dist > 0 and dist < 30` takes the `else` branch and makes no sound.
*   **Within 5 centimetres** it only turns on and never off, giving an unbroken tone.
*   From 5 to 30cm it sounds at `duty(512)` for **50ms** and then pauses for `gap`, getting more urgent as it closes in.

**6. No map(), one line of arithmetic for the pause**

```python
            gap = int((dist - 5) * 340 / 25 + 60)
```

*   There is no `map()`; this line linearly maps 5cm to 60ms and 30cm to 400ms.
*   `/ 25` is the span of 25, `* 340` the amplitude of 340, and `+ 60` supplies the 60ms starting point.
*   `int()` truncates to an integer, because `sleep_ms()` only accepts integers.

## Experiment Steps

1. Connect the ESP32S3 Pro board with Thonny IDE and select the matching port.
2. Copy the whole example program into the editor, save it as main.py, and upload it to the board.
3. Run the program and hold a book or your palm at **about 30 centimetres (say 29), then 20, then 10 centimetres**, listening to how the beeping speeds up.
4. Move closer to **within 5 centimetres** and confirm the sound becomes a continuous tone.
5. Move the object slowly away and confirm the buzzer stops once it reaches 30 centimetres or more.

## Expected Results

After the program runs, at about 30 centimetres (say 29) it beeps roughly twice a second, at 20 centimetres about three times, and at 10 centimetres about 5-6 times, more urgent the closer you get; within 5 centimetres the sound stops breaking and becomes one long tone. Move the object back to 30 centimetres or more and the buzzer falls silent at once. The pitch is always the same 2000Hz; what changes is the rhythm - this is the "slow, fast, continuous" three-stage warning of a parking radar.

Demo Result:
![Img](../../media/project20_result.gif)

## FAQ and Safety Tips

**Problem: the buzzer makes no sound**
Cause: the measuring and alarming blocks are not connected, or the reading is invalid (the echo wait timed out and returned -1).
Fix: the program does not print distance by default (there is no `print`), so run the buzzer part alone first to confirm GPIO11 and the `freq` value; both wait loops have a 30ms timeout and return `-1` (an invalid reading) on timeout, in which case the buzzer stays silent.

**Problem: the buzzer sounds continuously and will not stop**
Cause: the object is within 5 centimetres, so the program is in the continuous stage; if Echo is not connected the timeout returns -1, an invalid reading, which `dist > 0` filters out so the buzzer stays quiet rather than sounding forever.
Fix: move the object back to around 20 centimetres and confirm it leaves the continuous stage; if it still will not stop when moved away, check the wiring and whether the program was rewritten correctly.

**Problem: near and far sound about equally urgent**
Cause: the `340` in the calculation was made smaller, compressing the difference in speed.
Fix: put `340` back to 340 or even 500, and reduce `60` to 40 for a clearer contrast.

Safety note: always power off before wiring to avoid a short damaging the module; HC-SR04 VCC must go to 5V (red V in the top digital area), since at 3.3V it cannot measure distance, and Trig/Echo are 3.3V signal pins, so do not connect them to 5V; do not touch the buzzer directly while it is working, to avoid its slight vibration.
