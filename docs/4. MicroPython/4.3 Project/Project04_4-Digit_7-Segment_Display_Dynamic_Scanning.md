# Project 4: 4-Digit 7-Segment Display Dynamic Scanning

## Overview

Use an ESP32S3 Pro to drive a four-digit 7-segment display, cyclically showing a counter that increments each second via dynamic scanning, mastering the principles of digit select and segment select scanning.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| 7-segment display 3461AS 4-digit 0.36-inch common-cathode red ×1 | ![Img](../../media/thumb_seven_seg_4digit.png) |
| Metal film colour-band resistor 220Ω ×8 | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wires male-to-male 20CM ×12 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The 3461AS four-digit display is a common-cathode display component. Of its 12 pins, 8 are light-emitting segments (a–g seven segments plus decimal point dp), and the other 4 are the separate common cathodes of the four digits.
Each digit consists of 7 bar LEDs plus a decimal point; we achieve simultaneous display by rapidly switching between the different digits.
It needs external resistors to limit current, otherwise it is easily damaged.

**3461AS Four-Digit 7-Segment Display (27200008)**

|Item|Specification|
| --- | --- |
|Type| 4-digit common-cathode 7-segment display (3461AS) |
| Digits | 4 digits, 0.36-inch character height, red |
| Segments | a~g seven segments + decimal point dp per digit |
|Pin| 12 pins = 8 segment pins + 4 digit common pins |
|Polarity| Common cathode; a digit is selected when its common pin is LOW |
|Current Limiting| 220Ω in series with each segment pin |
|Operating Mode| Dynamic scanning, lighting digits rapidly in turn using persistence of vision |

The 3461AS has 12 pins in total: the top row from left to right is `12 11 10 9 8 7`, the bottom row is `1 2 3 4 5 6`. The segment pins are `11(a) 7(b) 4(c) 2(d) 1(e) 10(f) 5(g) 3(dp)`, and the digit common pins are `12(DIG1) 9(DIG2) 8(DIG3) 6(DIG4)`. Refer to the figure below to identify which pin corresponds to which segment and which digit; if a digit is inserted backwards, it will be missing segments or stay completely dark.

![Img](../../media/3461as_pinout.png)

![Img](../../media/3461as_internal.png)

The segment-code table gives the segment levels for 0~9 and various letters. The 3461AS is **common cathode**, so use the `Common Cathode` codes in the table below (1 = on, 0 = off). The `digitPattern` in the code is written segment by segment for common cathode — do not use a common-anode table.

![Img](../../media/3461as_common_cathode_codes.png)

## How It Works

A four-digit display cannot light all digits at once, or the current would be too large.
We use dynamic scanning: light only one digit at a time, cycling rapidly through all four, so the human eye perceives all four as lit together.
The ESP32S3 Pro board uses the Pin function to control the segment and digit pins, with a 4ms delay implementing the scan cycle; meanwhile `time.ticks_ms()` keeps time, incrementing the count every full second and splitting it into thousands, hundreds, tens, and units digits for display.

![Img](../../media/thumb_seven_seg_4digit.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to connect each segment of the display through 220Ω resistors to board signal pins, and connect the 4 common cathodes directly to board signal pins as digit-select lines. Prefer the yellow S header in the top digital area.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Segment a | Yellow S in the top digital area (silkscreened IO12, GPIO12) |Via 220Ω Resistor|
| Segment b | Yellow S in the top digital area (silkscreened IO13, GPIO13) |Via 220Ω Resistor|
| Segment c | Yellow S in the top digital area (silkscreened IO11, GPIO11) |Via 220Ω Resistor|
| Segment d | Yellow S in the top digital area (silkscreened IO10, GPIO10) |Via 220Ω Resistor|
| Segment e | Yellow S in the top digital area (silkscreened IO48, GPIO48) |Via 220Ω Resistor|
| Segment f | Yellow S in the top digital area (silkscreened IO47, GPIO47) |Via 220Ω Resistor|
| Segment g | Yellow S in the top digital area (silkscreened IO42, GPIO42) |Via 220Ω Resistor|
| Segment dp | Yellow S in the top digital area (silkscreened IO41, GPIO41) |Via 220Ω Resistor|
| Digit 1 (leftmost) | Yellow S in the top digital area (silkscreened IO40, GPIO40) |Direct Connection|
| Digit 2 | Yellow S in the top digital area (silkscreened IO38, GPIO38) |Direct Connection|
| Digit 3 | Yellow S in the top digital area (silkscreened IO21, GPIO21) |Direct Connection|
| Digit 4 | Yellow S in the top digital area (silkscreened IO20, GPIO20) |Direct Connection|

Note: the 3461AS's 4 common cathodes are the "master switches" for each digit, and this project has already connected them to IO40, IO38, IO21, and IO20 respectively. **Do not run a separate wire to GND.** Grounding all four common pins would select all four digits at once, blurring the numbers into unreadable gibberish.
After wiring, check once more against the table, confirm there is no short circuit, then power on.

![Img](../../media/fritzing_04_4digit_7seg.png)

## Example Code

This code makes the four-digit display cycle from 0, incrementing by 1 each second (0, 1, 2, 3…9, 0…).

```python
# Filename    : Project04_4-Digit_7-Segment_Display_Dynamic_Scanning
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import time

segments = [Pin(12, Pin.OUT), Pin(13, Pin.OUT), Pin(11, Pin.OUT), Pin(10, Pin.OUT),
            Pin(48, Pin.OUT), Pin(47, Pin.OUT), Pin(42, Pin.OUT), Pin(41, Pin.OUT)]
digits = [Pin(40, Pin.OUT), Pin(38, Pin.OUT), Pin(21, Pin.OUT), Pin(20, Pin.OUT)]
for d in digits:
    d.value(1)

PATTERNS = [
    [1,1,1,1,1,1,0,0], # 0
    [0,1,1,0,0,0,0,0], # 1
    [1,1,0,1,1,0,1,0], # 2
    [1,1,1,1,0,0,1,0], # 3
    [0,1,1,0,0,1,1,0], # 4
    [1,0,1,1,0,1,1,0], # 5
    [1,0,1,1,1,1,1,0], # 6
    [1,1,1,0,0,0,0,0], # 7
    [1,1,1,1,1,1,1,0], # 8
    [1,1,1,1,0,1,1,0], # 9
]

count = 0
digits_buf = [0, 0, 0, 0]
last_tick = time.ticks_ms()

def update_digits(n):
    digits_buf[0] = n // 1000
    digits_buf[1] = n // 100 % 10
    digits_buf[2] = n // 10 % 10
    digits_buf[3] = n % 10

def display_digit(num):
    for i in range(8):
        segments[i].value(PATTERNS[num][i])

while True:
    # 1) Dynamic scanning: one digit at a time, four digits in about 16 ms
    for i in range(4):
        for d in digits:
            d.value(1)
        digits[i].value(0)
        display_digit(digits_buf[i])
        time.sleep(0.004)

    # 2) Increment the count once per second, 0~9999
    if time.ticks_diff(time.ticks_ms(), last_tick) >= 1000:
        last_tick = time.ticks_add(last_tick, 1000)
        count += 1
        if count > 9999:
            count = 0
        update_digits(count)
```

## Code Explanation

This program uses dynamic scanning to show a counter that increments once per second on the four-digit display. Let's look at it in sections:

**1. Segment pins and digit pins (two groups)**

```python
segments = [Pin(12, Pin.OUT), Pin(13, Pin.OUT), Pin(11, Pin.OUT), Pin(10, Pin.OUT),
            Pin(48, Pin.OUT), Pin(47, Pin.OUT), Pin(42, Pin.OUT), Pin(41, Pin.OUT)]
digits = [Pin(40, Pin.OUT), Pin(38, Pin.OUT), Pin(21, Pin.OUT), Pin(20, Pin.OUT)]
for d in digits:
    d.value(1)
```

*   `segments` is the **8 segment pins**, `digits` is the **4 digit pins**, all pulled high at power-up to turn them off.
*   The list order must match the actual wiring, or the numbers will be correct but in the wrong positions.

**2. 0–9 pattern table**

```python
PATTERNS = [
    [1,1,1,1,1,1,0,0], # 0
    ...
    [1,1,1,1,0,1,1,0], # 9
]
```

*   Each row of 8 zeros/ones corresponds to a–g and dp, with `1` meaning on; all ten patterns **0–9** are included.

**3. Dynamic scanning + per-second counting (main loop)**

```python
while True:
    for i in range(4):
        for d in digits:
            d.value(1)
        digits[i].value(0)
        display_digit(digits_buf[i])
        time.sleep(0.004)

    if time.ticks_diff(time.ticks_ms(), last_tick) >= 1000:
        last_tick = time.ticks_add(last_tick, 1000)
        count += 1
        if count > 9999:
            count = 0
        update_digits(count)
```

*   Light only one digit at a time for **4ms**; four rounds take **16ms**, appearing simultaneous to the eye.
*   `update_digits()` splits into thousands `n//1000`, hundreds `n//100%10`, and so on for four digits.
*   Using `ticks_add(last_tick, 1000)` avoids accumulated drift; it resets to zero above **9999**.

## Experiment Steps

1. Insert all wires according to the wiring table, confirming the resistors are in series with the segment pins.
2. Open `Project04_4-Digit_7-Segment_Display_Dynamic_Scanning.py` in the project package, copy the code fully into Thonny or a similar tool, connect the board, and run.
3. Observe whether the display shows a count starting from 0 and incrementing each second; if there is flicker or gibberish, check the wiring order.

## Expected Results

The display starts at "0000" and increments by 1 every second, showing "0001", "0002"… up to "9999", then returning to "0000". The four digits are stable without flicker and the strokes are complete.
If only one digit lights, the delay may be too long or a digit-select pin is wired incorrectly.

Demo Result:
![Img](../../media/project04_result.gif)

## FAQ and Safety Tips

**Problem: only one digit lights, or the display is completely dark**
Cause: digit-select or segment pins wired in the wrong order, or the common cathodes are not connected to the digit-select pins.
Solution: after powering off, check each wire against the table and confirm each is inserted into the correct yellow S header.

**Problem: displayed digits have wrong strokes**
Cause: segment pin mapping reversed or a resistor is missing.
Solution: re-verify the mapping from segment a through dp to GPIO12 through GPIO41.

**Problem: count does not advance or skips numbers**
Cause: `time.ticks_diff()` timing is affected by the scan delay, or `ticks_add` is used incorrectly.
Solution: confirm you use `time.ticks_add(last_tick, 1000)` to advance the baseline time, not `last_tick = time.ticks_ms()`.

Safety note: always disconnect power before wiring; all segment pins must have 220Ω resistors in series; do not leave the display fully lit for a long time to avoid excessive current.
