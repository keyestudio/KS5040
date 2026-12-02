# Project 9: Ultrasonic Distance Measurement (HC-SR04)

## Overview

Use the HC-SR04's Trig/Echo together with the time module to measure the echo round-trip time, convert it to distance, and display it on the serial port, mastering ultrasonic ranging timing.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| HC-SR04 ultrasonic sensor module with straight male header pins, eco-friendly ×1 | ![Img](../../media/thumb_hc_sr04.png) |
| Jumper wires male-to-female 20CM ×4 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The HC-SR04 ultrasonic sensor is a module that can measure distance. It has two main function pins: Trig emits the ultrasonic wave, and Echo receives the echo.
The module also has two power pins, VCC and GND, with a nominal operating voltage of 5V. VCC must connect to 5V (red V in the top digital area); connecting 3.3V will not measure distance; Trig/Echo are 3.3V signal pins, so do not connect them to 5V.
This sensor obtains distance by measuring the round-trip time of the ultrasonic wave, suitable for measuring objects from about 20 centimetres to 4 meters away.

## How It Works

When the HC-SR04 works, first give Trig a short pulse and the module emits a burst of ultrasonic waves; after reflecting off an object, Echo outputs a high pulse whose duration is the round-trip time of the sound.
The board uses the time module to measure this pulse width, then converts it to distance using the speed of sound and prints it on the serial port.

![Img](../../media/thumb_hc_sr04.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to connect the sensor module's VCC to the board's power, GND to ground, and Trig and Echo to board signal pins, preferably using the yellow S header in the top digital area.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| VCC | Red V header in the top digital area (5V) | Connect to 5V power; 3.3V will not measure distance |
| GND | Black G header in the top digital area |Ground|
| Trig | Yellow S header below the top digital area (silkscreened IO12, GPIO12) | Trigger signal |
| Echo | Yellow S header below the top digital area (silkscreened IO13, GPIO13) | Echo signal |

After wiring, check the power and signal connections once more against the table before powering the board.

![Img](../../media/fritzing_09_ultrasonic.png)

## Example Code

This code makes the board continuously measure distance and print it to the serial port.

```python
# Filename    : Project09_Ultrasonic_Distance_Measurement_HC-SR04
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, time_pulse_us
import time

trig = Pin(12, Pin.OUT)
echo = Pin(13, Pin.IN)

while True:
    trig.value(0)
    time.sleep_us(2)
    trig.value(1)
    time.sleep_us(10)
    trig.value(0)

    duration = time_pulse_us(echo, 1, 30000)
    if duration > 0:
        distance = duration * 0.0343 / 2
        print("Distance: {:.1f} cm".format(distance))
    else:
        print("Out of range")
    time.sleep(0.5)
```

## Code Explanation

This program triggers the ultrasonic wave, measures the echo pulse width, and converts it to distance. Let's look at it in sections:

**1. Trigger pin and echo pin**

```python
trig = Pin(12, Pin.OUT)
echo = Pin(13, Pin.IN)
```

*   `trig` is given a short pulse so the module emits a burst of **40kHz** ultrasonic waves.
*   `echo` goes high after receiving the reflected wave; the duration of the high level represents how long the sound traveled.
*   One output and one input — reversing them means either no measurement or a constant 0.

**2. Send a 10-microsecond trigger pulse**

```python
    trig.value(0)
    time.sleep_us(2)
    trig.value(1)
    time.sleep_us(10)
    trig.value(0)
```

*   First pull low for **2 µs**, then high for **10 µs** — the trigger width required by the HC-SR04.
*   `sleep_us()` works in microseconds; using `sleep()` would oversleep and the module would not receive it.
*   After being pulled low the module automatically sends 8 pulses; then wait for echo to go high.

**3. Measure the high pulse width and convert to distance**

```python
    duration = time_pulse_us(echo, 1, 30000)
    if duration > 0:
        distance = duration * 0.0343 / 2
```

*   `time_pulse_us(echo, 1, 30000)` waits at most **30000 µs** (about 5 meters) and returns a negative value on timeout.
*   Speed of sound **343m/s** = **0.0343cm/µs**; divide by 2 for the round trip.
*   `duration > 0` filters out timeouts first, otherwise a negative distance would be calculated.

## Experiment Steps

1. Connect the HC-SR04 module and board according to the wiring table.
2. Open `Project09_Ultrasonic_Distance_Measurement_HC-SR04.py` in the project package (this page is titled "Ultrasonic Timing", the source file is named `Ultrasonic_Ranging`), copy the code into Thonny or another MicroPython tool, connect the board, and run it.
3. Open Thonny's Shell area and observe the output (Thonny automatically shows print output; no baud rate needed).
4. Move your hand or an object in front of the sensor within the range of 20 centimetres to 4 meters and watch the values change.

## Expected Results

After running, the serial port prints the distance every 0.5 seconds, e.g. `Distance: 30.5 cm` (varying between `17.3 cm`~`37.3 cm` in the screenshot).
Move an object closer to or farther from the sensor and the value changes in real time; beyond the range it shows "Out of range".
A successful experiment is indicated by stable, changing values that closely match the actual distance.

Serial Output:
![Img](../../media/mp_serial-09.png)

## FAQ and Safety Tips

**Problem: no serial output or always Out of range**
Cause: Trig or Echo connected to the wrong pin, or the module is not properly powered.
Solution: power off, check the wiring table, ensure IO12 and IO13 are connected correctly, then power on and test again.

**Problem: distance values jump a lot or are inaccurate**
Cause: interference from obstacles during measurement or a wrong sensor angle.
Solution: keep the sensor facing the object directly, avoid large reflective surfaces within 2 meters, and average multiple measurements.

Safety note: always disconnect power before wiring to avoid a short circuit that could burn the board; the HC-SR04's VCC must connect to 5V (red V in the top digital area) — 3.3V will not measure distance, and Trig/Echo are 3.3V signal pins, so do not connect them to 5V; during measurement, do not aim the ultrasonic waves directly at eyes or ears and keep a safe distance.
