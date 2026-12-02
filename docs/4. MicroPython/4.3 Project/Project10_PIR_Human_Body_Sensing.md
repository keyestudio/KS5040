# Project 10: PIR Human Body Sensing

## Overview

Use an ESP32S3 Pro to read the OUT level of a PIR human infrared motion sensor, report whether human movement is detected on the serial port, and practice digital input detection.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block human infrared motion sensor, black, eco-friendly ×1 | ![Img](../../media/thumb_pir.png) |
| Jumper wires male-to-female 20CM ×3 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

A PIR human infrared motion sensor senses the infrared heat emitted by the human body. It normally outputs a low level and outputs a high level when it detects someone moving. The black module used in this project has three pins — VCC, GND, and OUT — with no complicated adjustment knobs, making it suitable for direct connection.

## How It Works

The sensor contains two pyroelectric elements that generate a weak electrical signal when human body heat changes; after on-module processing this becomes a high/low level output. Light or stationary objects do not trigger it — only a moving human with a changing temperature makes the OUT pin go high. The board uses Python's Pin function to continuously read this pin's state and print it on the serial port so we can see the detection result. When the module is first powered on its internal circuit is still stabilizing, requiring a 30~60 second warm-up, during which the output may stay high.

![Img](../../media/thumb_pir.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to correctly connect the sensor module's power and signal lines to the board, preferably using the yellow S header below the top digital area as the signal input.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Module VCC | Red V in the top digital area |Connect to 5V|
| Module GND | Black G in the top digital area |Ground|
| Module OUT | Yellow S header below the top digital area (silkscreened IO48, GPIO48) | Signal output, connected to a board input pin |

Be careful not to reverse the module pin order; VCC and GND must be correct. After wiring, check once more before powering on.

![Img](../../media/fritzing_10_PIR.png)

## Example Code

This code continuously reads the sensor's OUT pin state and outputs the detection result on the serial port.

```python
# Filename    : Project10_PIR_Human_Body_Sensing
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import time

pir = Pin(48, Pin.IN)
print("PIR motion detection started")
while True:
    if pir.value() == 1:
        print("Motion detected!")
    else:
        print("No motion detected")
    time.sleep(0.5)
```

## Code Explanation

This program continuously reads the PIR's OUT level and prints the detection result to the serial port. Let's look at it in sections:

**1. One input pin**

```python
pir = Pin(48, Pin.IN)
```

*   `Pin.IN` only reads the level; the PIR has its own output drive and needs no board pull-up.
*   **IO48** is in the top digital area: VCC to red V, GND to black G, OUT to yellow S.
*   The module output is a **3.3V** level, an exact match; disconnect power before wiring.

**2. Read the level to decide if someone is present**

```python
    if pir.value() == 1:
        print("Motion detected!")
    else:
        print("No motion detected")
```

*   When a person enters the field of view the module outputs **1**, and stays high for a while after they leave.
*   `pir.value()` is only **0** or **1**, so no ADC is needed.
*   In a project you can replace `print` with lighting an LED or sounding a buzzer.

**3. Poll every half second**

```python
while True:
    ...
    time.sleep(0.5)
```

*   PIR response is on the order of seconds; checking every **0.5 seconds** is enough; keep `while True`.
*   For "light on when someone comes, delayed off when they leave", replace `sleep` with a timing variable.

## Experiment Steps

1. With power off, wire according to the table: VCC to the top red V (5V), GND to black G, OUT to yellow S (IO48).
2. Open `Project10_PIR_Human_Body_Sensing.py` in the project package, copy the code into Thonny or a similar tool, save as main.py, and upload to the board.
3. Open Thonny's Shell area (Thonny automatically shows print output; no baud rate needed).
4. After powering on, let the PIR module sit still for about 30~60 seconds to warm up (output may be unstable during warm-up), then walk in front of the sensor and observe changes in the Shell area.

## Expected Results

During the first 30~60 seconds after power-up the module is warming up and the Shell area may keep printing `Motion detected!` even with nobody in front of the sensor — this is normal; stable detection begins only after warm-up.

After uploading, the serial port continuously prints `No motion detected` (5 consecutive lines in the screenshot). When you approach within about 2-3 meters and move, the output changes to `Motion detected!` (6 consecutive lines in the screenshot), and returns to `No motion detected` a few seconds after you stop. Stable behaviour means the experiment succeeded.

Serial Output:
![Img](../../media/mp_serial-10.png)

## FAQ and Safety Tips

**Problem: Shell keeps showing `No motion detected`, no change even when walking**
Cause: the PIR module has a warm-up period after power-on (about 30~60 seconds) during which output may be unstable; or the sensor pins are reversed or the signal line is not properly connected to GPIO48.
Solution: power on and let it sit 30~60 seconds for warm-up before testing; if still no change, power off and check VCC to red V, GND to black G, OUT to yellow S (IO48), then power on and test again.

**Problem: sensor occasionally triggers falsely**
Cause: nearby heat sources or wind causing temperature changes.
Solution: place the sensor away from heat sources, far from air-conditioner vents or direct sunlight.

Safety note: always disconnect power before wiring to avoid a short circuit that could burn the board; connect the module's VCC to 5V (red V in the top digital area); disconnect power promptly after the experiment to preserve components.
