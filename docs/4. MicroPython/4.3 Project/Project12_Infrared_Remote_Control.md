# Project 12: Infrared Remote Control

## Overview

Use an ESP32S3 Pro to detect output-level changes from an infrared receiver module and print a message when a signal is received, mastering the process of receiving infrared signals. This project's code only detects the level — it does not decode or print key values.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block infrared receiver module, black, eco-friendly ×1 | ![Img](../../media/thumb_ir_receiver.png) |
| Remote control Keyestudio JMFP-4, 17 keys, 86*40*6.5MM, yellow, eco-friendly ×1 | ![Img](../../media/thumb_ir_remote.png) |
| Jumper wires male-to-male 20CM ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

An infrared receiver module receives infrared signals sent by a remote control. It has three pins: VCC to power positive, GND to power negative, and OUT outputs the signal. The remote is a yellow 17-key remote; pressing different buttons sends infrared light with different codes. Used together, these two components enable simple remote-control detection, ideal for beginners practicing signal reception.

## How It Works

Pressing a remote button emits infrared light with a specific code; the receiver module internally demodulates the 38kHz carrier and outputs high/low level changes on the OUT pin. The board uses Python's Pin to continuously check this pin: any high-to-low falling edge indicates a button press, and the program prints a message. This project only answers "was an infrared signal received?" — it does not parse the NEC protocol or show which specific button was pressed; key-code decoding is done in Project 23 using an infrared library.

![Img](../../media/thumb_ir_receiver.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to correctly connect the infrared receiver module's power and signal lines to the board, preferably using the module's built-in G/V/S header. Connect according to the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Module OUT | Yellow S header below the top digital area (silkscreened IO21, GPIO21) | Signal output, detect infrared signal |
| Module VCC |Red V|Connect to 5V|
| Module GND |Black G| Connect to power negative |

Note the module pins have a direction: VCC must connect to power positive, and reversing it may damage the module. After wiring, it is advisable to check once more to avoid a short circuit before powering the board. (Project 23's remote pan-tilt moves the infrared OUT to IO12 and the servo to IO21 — exactly swapped relative to this project; when doing Project 23, follow that project's wiring table, do not copy this one.)

![Img](../../media/fritzing_12_IR.png)

## Example Code

This code continuously detects the infrared receiver module's signal and prints a message when a remote button is pressed, without decoding the key value.

```python
# Filename    : Project12_Infrared_Remote_Control
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import time

ir_pin = Pin(21, Pin.IN)
last_state = 1
print("IR receiver started")

while True:
    current_state = ir_pin.value()
    if current_state == 0 and last_state == 1:
        print("IR signal received")
        time.sleep(0.2)
    last_state = current_state
    time.sleep(0.01)
```

## Code Explanation

This program prints once, only at the instant the infrared level jumps from high to low. Let's look at it in sections:

**1. Input pin and previous level**

```python
ir_pin = Pin(21, Pin.IN)
last_state = 1
```

*   `Pin(21, Pin.IN)` sets **IO21** as input, only reading the level and not supplying power.
*   `last_state = 1` remembers the previous round was high; the receiver head outputs high when idle.
*   The module internally demodulates **38kHz**, pulling this pin low only when an infrared signal is received.

**2. Read the current level each round**

```python
    current_state = ir_pin.value()
```

*   `ir_pin.value()` returns **0 or 1**, the actual level on the pin at that moment.
*   First store it in a variable, to be compared with `last_state` and saved later.

**3. Trigger only at the high-to-low instant**

```python
    if current_state == 0 and last_state == 1:
        print("IR signal received")
        time.sleep(0.2)
```

*   `current_state == 0 and last_state == 1` is a **falling edge**.
*   Checking only `current_state == 0` would print dozens of lines while a button is held.
*   `sleep(0.2)` filters out subsequent transitions within the same pulse train.

**4. Save the current level and polling rhythm**

```python
    last_state = current_state
    time.sleep(0.01)
```

*   `last_state = current_state` must be written after the check, or the edge detection fails.
*   `sleep(0.01)` means checking **100 times per second**; increasing it will miss short pulses.

## Experiment Steps

1. Connect the module and remote according to the wiring table.
2. Connect the board to the computer with USB, open Thonny IDE, and select the ESP32S3 Pro port.
3. Copy and paste the sample program into the editor and click Run.
4. Open Thonny's Shell area (Thonny automatically shows print output; no baud rate needed).
5. Point the remote at the receiver module and press any button; observe the Shell output.

## Expected Results

When the program runs, the serial port first prints `IR receiver started`, then stays quiet; only when a remote button causes the OUT pin to produce a high-to-low falling edge does it print `IR signal received` (7 consecutive lines in the screenshot), one line per falling edge, so holding a button will not flood the screen. Different buttons all trigger the same message, showing the module has successfully received a signal.

Serial Output:
![Img](../../media/mp_serial-12.png)

## FAQ and Safety Tips

**Problem: no serial output after pressing the remote**
Cause: the module's signal line may be misconnected or power not properly connected, so the signal cannot get through.
Solution: check that the module's OUT is on GPIO21 and VCC/GND are correct, then run the program again.

**Problem: serial keeps printing `IR signal received`**
Cause: ambient light interference or a poor module pin contact.
Solution: point the remote close to the module when pressing, and check whether the jumper wires are loose.

Safety note: always disconnect power before wiring to avoid damaging the module through live operation. Use original batteries in the remote to avoid leakage and corrosion.
