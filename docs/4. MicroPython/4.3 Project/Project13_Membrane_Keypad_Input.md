# Project 13: Membrane Keypad Input

## Overview

Use the ESP32S3 Pro to scan a 4x4 membrane keypad by rows and columns, print pressed keys over serial, and learn how matrix keypad scanning locates a key.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Module 4x4 membrane keypad x1 | ![Img](../../media/thumb_keypad_4x4.png) |
| Jumper wire, male-to-female 20CM x8 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The 4x4 membrane keypad is a thin-film switch panel with 16 keys arranged in 4 rows and 4 columns. It has 8 pins, 4 of them row lines and 4 column lines, and pressing different keys connects the matching row and column lines. This keypad suits simple key-input practice: low operating voltage and straightforward wiring.

## How It Works

The keypad determines which key is pressed by scanning the crossings of its row and column lines. We pull the row lines low one at a time and then read the column lines; if a column is also low, the key at that crossing is pressed. The board uses MicroPython's Pin feature to drive these pins high and low, which quickly finds the pressed key and prints it.

![Img](../../media/thumb_keypad_4x4.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The idea is to connect the keypad's 8 pins to the yellow signal pins in the top digital area of the board. Prefer the top digital area headers to avoid conflicts with other modules.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Row 1 | Top digital area yellow S header (silkscreen IO11, GPIO11) | Outputs the scan signal |
| Row 2 | Top digital area yellow S header (silkscreen IO10, GPIO10) | Outputs the scan signal |
| Row 3 | Top digital area yellow S header (silkscreen IO48, GPIO48) | Outputs the scan signal |
| Row 4 | Top digital area yellow S header (silkscreen IO47, GPIO47) | Outputs the scan signal |
| Column 1 | Top digital area yellow S header (silkscreen IO42, GPIO42) | Reads the input state |
| Column 2 | Top digital area yellow S header (silkscreen IO41, GPIO41) | Reads the input state |
| Column 3 | Top digital area yellow S header (silkscreen IO40, GPIO40) | Reads the input state |
| Column 4 | Top digital area yellow S header (silkscreen IO38, GPIO38) | Reads the input state |

After wiring, carefully check that every wire is seated and confirm once more that nothing is shorted before powering up.

![Img](../../media/fritzing_13_membrane_keypad.png)

## Example Code

This code keeps scanning the keypad and, when a key press is detected, prints the matching key number over serial.

```python
# Filename    : Project13_Membrane_Keypad_Input
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import time

rows = [Pin(11, Pin.OUT), Pin(10, Pin.OUT), Pin(48, Pin.OUT), Pin(47, Pin.OUT)]
cols = [Pin(42, Pin.IN, Pin.PULL_UP), Pin(41, Pin.IN, Pin.PULL_UP), Pin(40, Pin.IN, Pin.PULL_UP), Pin(38, Pin.IN, Pin.PULL_UP)]

keys = [
    ['1', '2', '3', 'A'],
    ['4', '5', '6', 'B'],
    ['7', '8', '9', 'C'],
    ['*', '0', '#', 'D']
]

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

while True:
    key = scan_keypad()
    if key:
        print(key)
        time.sleep(0.3)
    time.sleep(0.05)
```

## Code Explanation

This program checks the keys of a 4x4 keypad one by one with row-column scanning and prints the characters over serial. Let us go through it block by block:

**1. Row outputs and column inputs**

```python
rows = [Pin(11, Pin.OUT), Pin(10, Pin.OUT), Pin(48, Pin.OUT), Pin(47, Pin.OUT)]
cols = [Pin(42, Pin.IN, Pin.PULL_UP), Pin(41, Pin.IN, Pin.PULL_UP), Pin(40, Pin.IN, Pin.PULL_UP), Pin(38, Pin.IN, Pin.PULL_UP)]
```

*   `rows` are the 4 **output** row lines; the program drives them high and low on its own.
*   `cols` are the 4 **pull-up inputs**; they normally sit high and are pulled low by a row line when a key is pressed.
*   **16** keys use only **8** wires: 4 rows by 4 columns.

**2. Key map**

```python
keys = [
    ['1', '2', '3', 'A'],
    ...
]
```

*   `keys[row][col]` is the character printed on the key face and matches the hardware one to one.
*   The table holds **characters**, not pin numbers; scanning only works out the row and column.
*   Changing the keypad layout means changing only this table, with not a single line of scanning logic touched.

**3. Pulling rows low one at a time, reading columns back**

```python
    for i in range(4):
        for r in rows:
            r.value(1)
        rows[i].value(0)
```

*   First drive all four rows high, then pull row `i` low so that only one row is low at any moment.
*   If a column also reads low, the crossing of that row and column is the pressed key.
*   Each time the row changes we must drive all rows high first, otherwise a leftover low level will produce crossed keys.

**4. Debounce confirm and return the character**

```python
            if cols[j].value() == 0:
                time.sleep(0.05)
                if cols[j].value() == 0:
                    return keys[i][j]
```

*   Reading low the first time only means a press is possible; read again after **50 milliseconds** and accept it only if it is still low.
*   `return keys[i][j]` hands the character back, and if none of the four loops hits, it returns `None`.
*   `sleep(0.05)` runs only on a suspected press, so it does not slow down the overall scan.

**5. Main loop and repeat triggering**

```python
    key = scan_keypad()
    if key:
        print(key)
        time.sleep(0.3)
```

*   `if key:` relies on `None` being falsy, so it acts only when something was scanned.
*   `sleep(0.3)` keeps one held key from being printed dozens of times.
*   The trailing `sleep(0.05)` sets the pace of the whole scan round.

## Experiment Steps

1. Connect the 8 jumper wires according to the wiring table and confirm each one is in the right position.
2. Copy the code into Thonny or a similar tool, save it as main.py, and upload it to the board.
3. Open Thonny's Shell area (Thonny automatically shows print output; no baud rate needed).
4. Press any key on the keypad and watch the output in the Shell area.

## Expected Results

After uploading, pressing any key on the keypad prints that key's character directly; the screenshot shows `2`, `A`, `3`, `4`, `5`, `B`, `6`, `7`, `8`, `C`, `9`, `0`, `D`, `#` in turn, with no prefix such as `Key pressed`. Pressing the same key repeatedly prints it again after a short gap, which shows the scan is working correctly.

Serial Output:
![Img](../../media/mp_serial-13.png)

## FAQ and Safety Tips

**Problem: nothing happens on the serial port after pressing a key**
Cause: pins are reversed or contact is poor, so the scan sees no signal.
Fix: power off and recheck where each wire is connected, and use a multimeter to confirm continuity.

**Problem: the same key keeps printing**
Cause: the contact does not fully reset after release, or the delay is too short.
Fix: increase the delay after release, or press gently so the key springs back fully.

**Problem: the output is confused when several keys are pressed at once**
Cause: row-column scanning does not handle simultaneous presses.
Fix: test one key at a time; complex multi-key features are left for later projects.

Safety note: always power off while wiring to prevent a short from damaging the board; all pins are 3.3V level, so do not connect 5V; do not bend the keypad pins sharply or the internal traces may break.
