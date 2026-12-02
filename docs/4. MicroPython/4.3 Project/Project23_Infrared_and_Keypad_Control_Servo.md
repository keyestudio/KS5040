# Project 23: Infrared & Keypad Control Servo

## Overview

Take angle input from a membrane keypad and commands from an infrared remote on the ESP32S3 Pro, turn the servo to the target angle on the confirm key, and learn how to merge several input paths.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Module 4x4 membrane keypad x1 | ![Img](../../media/thumb_keypad_4x4.png) |
| Keyestudio 9G 23*12.2*29mm servo x1 | ![Img](../../media/thumb_servo_9g.png) |
| keyestudio 2021 new DIY electronic building block infrared receiver module, black, eco-friendly ×1 | ![Img](../../media/thumb_ir_receiver.png) |
| Remote control Keyestudio JMFP-4, 17 keys, 86*40*6.5MM, yellow, RoHS x1 | ![Img](../../media/thumb_ir_remote.png) |
| Jumper wire, male-to-female 20CM x11 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The infrared receiver module is a component that receives the infrared signal sent by a remote; inside are a receiver diode and a decoding circuit, and like the small dark window on the front of a television, it passes the remote's commands to the board.
The 4x4 membrane keypad is a thin membrane sheet with 16 keys, with 8 wires brought out on the back split into 4 row lines and 4 column lines. The keys are marked 0-9, *, #, and A-D, like a phone or calculator keypad, and we use it to enter angle digits, with `#` as the confirm key.
The bundled 17-key remote has 4 direction keys, 1 OK key, and 12 number keys, and this project uses only the three: the two direction keys turn left and right, and OK recentres.
The Keyestudio 9G servo is a motor that turns to a precise angle; inside are a motor, gears, and feedback circuitry, and the angle is set by a pulse signal, making it suitable for moving a pan-tilt head left and right or up and down.

## How It Works

After the infrared receiver picks up the light from a remote key, its OUT pin outputs a train of high and low levels. The remote uses **NEC encoding**: it first sends a fixed leader, then 32 bits of data, with each bit represented by the length of a high level as `0` or `1`; the program measures each level's length, reassembles the 32 bits, and compares them with the common key codes to know which key was pressed.

The membrane keypad uses row-column scanning: pull each row low in turn and then read the four column lines; whichever column goes low with it is the key at that row and column. The servo outputs a pulse whose width matches the angle - a smaller angle means a shorter pulse, and changing the width slightly within a fixed period moves the arm slightly. This project uses a uniform **500-2500 µs (0.5-2.5ms) for 0-180 degrees**, consistent with the Arduino version.

"Input" and "execute" are two separate steps: the number keys only store the angle in the input area, and `#` hands it to the servo so it turns to the target in one move rather than stepping per digit, with values out of range clamped to the limit; the remote takes another path, where the left and right keys add or subtract a fixed step from the current angle and OK recentres.

The codes for the three keys:

| Remote key | Received 32-bit code | Action in this project |
| --- | --- | --- |
| Left arrow | `0x00FF10EF` | Subtract 10 degrees from the current angle |
| Right arrow | `0x00FF5AA5` | Add 10 degrees to the current angle |
| OK | `0x00FF38C7` | Return to the 90 degree centre |

**Note on code notation**: Arduino project 23 uses the `IRremote 4.x` library, and the `IR raw` printed over serial is that library's **raw bit order (least significant bit first)**, for example `0xBB44FF00` for the left arrow; reversing all 32 bits gives the common NEC notation `0x00FF22DD` (the `0xFF22DD` of older tutorials). This MicroPython version does not use a decoding library, so the three constants follow the common NEC notation of "address / address complement / key value / key complement" (`0x00FF10EF` means address `0x00`, complement `0xFF`, key value `0x10`, complement `0xEF`). The two versions have different bit orders and different numbers, so **never copy a value from one version into the other**; when changing remotes, use the actual code printed by each version's serial port or Shell - this project prints `ir: 0x...` for unrecognised keys, so replace the three `IR_*` constants with that value.

![Img](../../media/diagram_23_ir_keypad_servo.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The plan: the keypad's 8 wires plug straight into the top digital area with male-to-female jumper wires, exactly as in the basic membrane keypad experiment; the infrared receiver uses IO12; the servo comes with a three-wire connector that plugs directly into the S/V/G header of the IO21 group with no jumper wires, so the two each take a group and do not clash. Power comes from the red V throughout and ground from the black G. **Note that in this project the infrared OUT uses IO12 and the servo signal uses IO21, exactly swapped compared with doing project 11 (servo on IO12) and project 12 (infrared on IO21) on their own; those two projects follow their own wiring tables, but for this project the table below is authoritative - do not copy the wiring from the previous two projects.**

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Infrared receiver OUT | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | Receives the infrared signal (module OUT is a 3.3V level that goes straight into a GPIO, no divider needed) |
| Infrared receiver VCC | Red V | Connect to 5V |
| Infrared receiver GND | Black G | Ground |
| Keypad row 1 | Top digital area yellow S header (silkscreen IO11, GPIO11) | Outputs the scan signal |
| Keypad row 2 | Top digital area yellow S header (silkscreen IO10, GPIO10) | Outputs the scan signal |
| Keypad row 3 | Top digital area yellow S header (silkscreen IO48, GPIO48) | Outputs the scan signal |
| Keypad row 4 | Top digital area yellow S header (silkscreen IO47, GPIO47) | Outputs the scan signal |
| Keypad column 1 | Top digital area yellow S header (silkscreen IO42, GPIO42) | Reads the column state |
| Keypad column 2 | Top digital area yellow S header (silkscreen IO41, GPIO41) | Reads the column state |
| Keypad column 3 | Top digital area yellow S header (silkscreen IO40, GPIO40) | Reads the column state |
| Keypad column 4 | Top digital area yellow S header (silkscreen IO38, GPIO38) | Reads the column state |
| Servo signal wire | Top digital area yellow S header (silkscreen IO21, GPIO21) | Sets the angle |
| Servo VCC | Red V | Connect to 5V |
| Servo GND | Black G | Ground |

After wiring, check once more against the table that every yellow S, red V, and black G matches, then power up to test. The keypad ribbon has a direction, and plugging it in backwards gives "press 1, get 4", so identify R1-R4 and C1-C4 on the ribbon before inserting.

![Img](../../media/fritzing_23_IR_KEY_SERVO.png)

## Example Code

This code brings the keypad and the remote onto the same angle: the number keys only enter the angle, `#` confirms and turns, `*` clears for re-entry; on the remote, each press of left or right adds or subtracts 10 degrees from the current angle, and OK returns to the 90 degree centre.

```python
# Filename    : Project23_Infrared_and_Keypad_Control_Servo
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM, time_pulse_us
import time
import _thread

ir_pin = Pin(12, Pin.IN)          # IR receiver on IO12
servo = PWM(Pin(21), freq=50)     # Servo signal on IO21

rows = [Pin(11, Pin.OUT), Pin(10, Pin.OUT), Pin(48, Pin.OUT), Pin(47, Pin.OUT)]
cols = [Pin(42, Pin.IN, Pin.PULL_UP), Pin(41, Pin.IN, Pin.PULL_UP), Pin(40, Pin.IN, Pin.PULL_UP), Pin(38, Pin.IN, Pin.PULL_UP)]

keys = [
    ["1", "2", "3", "A"],
    ["4", "5", "6", "B"],
    ["7", "8", "9", "C"],
    ["*", "0", "#", "D"]
]

IR_LEFT = 0x00FF10EF
IR_RIGHT = 0x00FF5AA5
IR_OK = 0x00FF38C7

ir_code = 0
angle = 0
input_value = 0
digits = 0


def turn_to(a):
    global angle
    if a < 0:
        a = 0
    if a > 180:
        a = 180
    angle = a
    # 500us~2500us at 50Hz: 0.5ms=0deg, 2.5ms=180deg
    servo.duty_u16(int(1638 + a * (8192 - 1638) / 180))
    print("angle:", angle)
    return angle


def scan_keypad():
    for i in range(4):
        for r in rows:
            r.value(1)
        rows[i].value(0)
        for j in range(4):
            if cols[j].value() == 0:
                time.sleep(0.05)
                if cols[j].value() == 0:
                    return keys[i][j]
    return None


def ir_read():
    t = time_pulse_us(ir_pin, 0, 30000)
    if t < 8000:
        return 0
    t = time_pulse_us(ir_pin, 1, 6000)
    if t < 3500 or t > 5500:
        return 0
    code = 0
    for i in range(32):
        time_pulse_us(ir_pin, 0, 1500)
        t = time_pulse_us(ir_pin, 1, 2500)
        code = code << 1
        if t > 1000:
            code = code | 1
    return code


def ir_thread():
    global ir_code
    while True:
        code = ir_read()
        if code != 0:
            ir_code = code


_thread.start_new_thread(ir_thread, ())
turn_to(0)

while True:
    if ir_code != 0:
        code = ir_code
        ir_code = 0
        if code == IR_LEFT:
            turn_to(angle - 10)
            input_value, digits = 0, 0
        elif code == IR_RIGHT:
            turn_to(angle + 10)
            input_value, digits = 0, 0
        elif code == IR_OK:
            turn_to(90)
            input_value, digits = 0, 0
        elif code != 0xFFFFFFFF:
            print("ir:", hex(code))

    key = scan_keypad()
    if key is None:
        time.sleep(0.02)
    elif key == "*":
        input_value, digits = 0, 0
        print("clear")
        time.sleep(0.3)
    elif key == "#":
        turn_to(input_value)
        input_value, digits = 0, 0
        time.sleep(0.3)
    elif key in "ABCD":
        time.sleep(0.3)
    else:
        n = int(key)
        if digits >= 3:
            input_value, digits = n, 1
        else:
            input_value = input_value * 10 + n
            digits += 1
        print("input:", input_value)
        time.sleep(0.3)
```

## Code Explanation

The keypad enters an angle and `#` confirms it, the remote's direction keys add or subtract directly, and both end up in `turn_to`. Let us go through it block by block:

**1. Pins for the three peripherals**

```python
ir_pin = Pin(12, Pin.IN)
servo = PWM(Pin(21), freq=50)

rows = [Pin(11, Pin.OUT), Pin(10, Pin.OUT), Pin(48, Pin.OUT), Pin(47, Pin.OUT)]
cols = [Pin(42, Pin.IN, Pin.PULL_UP), Pin(41, Pin.IN, Pin.PULL_UP), Pin(40, Pin.IN, Pin.PULL_UP), Pin(38, Pin.IN, Pin.PULL_UP)]
```

*   Infrared OUT goes to **IO12** and the servo signal to **IO21**, one in and one out with no interference; this is the exact opposite of project 11 (servo on IO12) and project 12 (infrared on IO21) and is the pin assignment for this project, so do not copy the wiring from the previous two.
*   The keypad's 4 rows are set as **outputs** and its 4 columns as **pull-up inputs**, in the same order as the basic membrane keypad experiment.
*   `PWM(Pin(21), freq=50)` gives **50Hz**, since a 20ms period is the servo's language.

**2. Clamping the angle to 0-180 first, then returning the actual angle**

```python
def turn_to(a):
    global angle
    if a < 0:
        a = 0
    if a > 180:
        a = 180
    angle = a
    # 500us~2500us at 50Hz: 0.5ms=0deg, 2.5ms=180deg
    servo.duty_u16(int(1638 + a * (8192 - 1638) / 180))
    print("angle:", angle)
    return angle
```

*   Two `if`s clamp the angle to **0-180** before storing it in the global `angle`.
*   `duty_u16()` takes **0-65535**: 1638 is about 0.5ms and 8192 about 2.5ms (50Hz, 20ms period), which maps to 0-180 degrees and is the same range as `attach(21, 500, 2500)` in the Arduino version.
*   `print("angle:", angle)` prints the angle on every move; `return angle` hands back the clamped value.

**3. Scanning the membrane keypad and returning the character on the key**

```python
def scan_keypad():
    for i in range(4):
        for r in rows:
            r.value(1)
        rows[i].value(0)
        for j in range(4):
            if cols[j].value() == 0:
                time.sleep(0.05)
                if cols[j].value() == 0:
                    return keys[i][j]
    return None
```

*   Drive the 4 rows high first, then pull row `i` low; if a column also reads low, that key is pressed.
*   Read again after **50 milliseconds** and accept it only if it is still low.
*   `keys[i][j]` gives the character on the key face, not the row and column numbers.

**4. Number keys only enter, they do not turn**

```python
        n = int(key)
        if digits >= 3:
            input_value, digits = n, 1
        else:
            input_value = input_value * 10 + n
            digits += 1
        print("input:", input_value)
        time.sleep(0.3)
```

*   `input_value * 10 + n` appends one digit: press 9 then 0 to get 90.
*   This block does not call `turn_to`, so the servo does not move while digits are typed.
*   `digits` restarts after **3 digits**, so the number cannot grow indefinitely.

**5. Hash confirms, star clears**

```python
    elif key == "*":
        input_value, digits = 0, 0
        print("clear")
        time.sleep(0.3)
    elif key == "#":
        turn_to(input_value)
        input_value, digits = 0, 0
        time.sleep(0.3)
```

*   `#` calls `turn_to` to turn and clears to 0 (which prints `angle: ...` internally), and anything above 180 is clamped to 180.
*   `*` clears only the input area, and the servo stays where it is.
*   `sleep(0.3)` gives the finger a buffer so holding the key does not repeat.

**6. Decoding one infrared frame**

```python
def ir_read():
    t = time_pulse_us(ir_pin, 0, 30000)
    if t < 8000:
        return 0
    t = time_pulse_us(ir_pin, 1, 6000)
    if t < 3500 or t > 5500:
        return 0
    code = 0
    for i in range(32):
        time_pulse_us(ir_pin, 0, 1500)
        t = time_pulse_us(ir_pin, 1, 2500)
        code = code << 1
        if t > 1000:
            code = code | 1
    return code
```

*   `time_pulse_us()` measures how long a level lasts, in microseconds.
*   It first measures the **9000 µs** leader low and 4.5ms high, then receives 32 bits.
*   560 µs counts as `0` and 1690 µs as `1`; the threshold is **1000 µs**, and noise returns 0.
*   The notation for the three `IR_*` constants is explained in the "note on code notation" above: it is not the same notation as the raw code printed by `IRremote 4.x` in the Arduino version, so when changing remotes copy the actual `ir: 0x...` value from the Shell and do not copy across versions.

**7. Receiving codes on a thread, with the main loop only reading results**

```python
def ir_thread():
    global ir_code
    while True:
        code = ir_read()
        if code != 0:
            ir_code = code

_thread.start_new_thread(ir_thread, ())
```

*   Decoding one frame measures 34 levels and blocks, so a separate thread writes `ir_code`.
*   `global ir_code` is mandatory, otherwise the main loop never sees the change.
*   If the firmware has no `_thread`, call `ir_read()` in the main loop instead.

**8. Remote turns left and right, OK recentres**

```python
    if ir_code != 0:
        code = ir_code
        ir_code = 0
        if code == IR_LEFT:
            turn_to(angle - 10)
            input_value, digits = 0, 0
        elif code == IR_RIGHT:
            turn_to(angle + 10)
            input_value, digits = 0, 0
        elif code == IR_OK:
            turn_to(90)
            input_value, digits = 0, 0
        elif code != 0xFFFFFFFF:
            print("ir:", hex(code))
```

*   Take `ir_code` first and then clear it, so one frame executes only once.
*   Left subtracts 10 degrees and right adds 10, stopping at **0/180**.
*   Any remote press clears the input area; other unrecognised keys print `ir: 0x...` so the code is easy to look up.

## Experiment Steps

1. Per the wiring table, connect the keypad's 8 wires and the infrared module's 3 wires, plug the servo's three-wire connector straight into the S/V/G header at IO21, and confirm the power and ground wires are correct.
2. Copy the code into Thonny or a similar tool, connect the board, and upload and run it.
3. Press `9` then `0` and watch whether the servo stays **still** and the serial port shows `input: 90`; then press `#` and see whether the servo turns to 90 degrees.
4. Press `1`, `8`, `0` and press `#` to confirm, and see whether it turns to 180 degrees; then press `2`, `0`, `0` and press `#`, and confirm the servo stops at 180 without turning further.
5. Press `*` to clear the input, press `4`, `5` again, and press `#` to confirm, and see whether it turns to 45 degrees.
6. Point the remote at the infrared module, press left to see the angle drop by 10 each time, press right to add 10 each time, and press OK to return to 90 degrees; after reaching 0, keep pressing left and confirm it no longer turns.

## Expected Results

After uploading, the serial port first prints one line `angle: 0`. Pressing number keys prints a hint such as `input: 90` and the servo stays still; only pressing `#` calls `turn_to` once to turn to the target angle and prints `angle: 90`. Pressing `1`, `8`, `0` and then `#` turns it to 180 degrees, and entering 200 and pressing `#` also turns only to 180. After `*` the input resets and prints `clear`, while the servo holds position. Each press of left or right on the remote turns the servo 10 degrees and prints `angle: ...`, stopping at either end; OK recentres directly and prints `angle: 90`; unrecognised keys print `ir: 0x...`. Throughout, the servo moves smoothly with no jitter or random turning.

Demo Result:
![Img](../../media/project23_result.gif)

## FAQ and Safety Tips

**Problem: the servo does not move when number keys are pressed**
Cause: this is by design - the number keys only enter, they do not execute.
Fix: after entering the angle, press `#` to confirm; `*` clears for re-entry.

**Problem: the servo jumps to 0 degrees as soon as `#` is pressed**
Cause: no digits were entered before `#`, so the input area is still 0.
Fix: press digits first and then `#`; the order is "digits, then confirm".

**Problem: the angle after `#` differs from what was entered**
Cause: the angle is limited to 0-180, so entering 200 only turns to 180.
Fix: decide the target angle beforehand; this servo's travel is only 180 degrees.

Safety note: do not block the servo with your hand while it turns, to avoid pinching your fingers; the board's GPIOs tolerate only 3.3V, so 5V may only go to the red V power pins and never to signal pins; always power off before wiring.
