# Project 13: Membrane Keypad Input

## Overview

Use a 4x4 membrane keypad with row-column scanning to identify 16 keys and print their numbers over serial, learning how a matrix keypad detects many keys with only a few pins.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `Keypad.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| 4x4 membrane keypad x1 | ![Img](../../media/thumb_keypad_4x4.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x8 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The 4x4 membrane keypad is a thin-film input device with 16 keys. It looks like a plastic sheet with keys on it, and 8 pins on the back are split into 4 rows and 4 columns. This kind of keypad is common in calculators, access-control systems, and old mobile phones. When you press a key, it tells the board which key was pressed through a row-column combination.

**4x4 Membrane Keypad (MD0090)**

|Item|Specification|
| --- | --- |
| Type | 4x4 matrix membrane keypad |
| Button | 16 keys (0-9, *, #, A-D) |
| Pin | 8-pin ribbon cable = 4 rows + 4 columns |
| Interface | Passive matrix, connects straight to GPIO, no power needed |
| Operating Mode | Row scanning (pull one row low, read the column lines); the row-column intersection identifies the key |
| Common Uses | Password entry, parameter setting, access control |

## How It Works

The keypad uses a 4-row by 4-column cross of wires to cut down the pin count: each time one row is pulled low, the four column lines are read; whichever column is pulled low together with it marks the intersection that was pressed. Eight pins are enough to locate 16 keys. We drive the rows and columns with digital pins, and the program scans in a loop to keep checking for key changes. Pressing a key connects the matching row and column, and the serial port prints the key position so we can watch it.

## Wiring Guide

Power off the board first, then connect the 8 keypad wires to the header pins in the top digital area with jumper wires. The idea is to connect all 4 row lines and 4 column lines to the yellow signal pins in the top digital area. The keypad is a passive matrix and all 8 wires are signal lines, with no VCC or GND pin, so no extra power is needed.

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| Row 1 | Top digital area yellow S header (silkscreen IO11, GPIO11) | Outputs the scan signal |
| Row 2 | Top digital area yellow S header (silkscreen IO10, GPIO10) | Outputs the scan signal |
| Row 3 | Top digital area yellow S header (silkscreen IO48, GPIO48) | Outputs the scan signal |
| Row 4 | Top digital area yellow S header (silkscreen IO47, GPIO47) | Outputs the scan signal |
| Column 1 | Top digital area yellow S header (silkscreen IO42, GPIO42) | Inputs the detection signal |
| Column 2 | Top digital area yellow S header (silkscreen IO41, GPIO41) | Inputs the detection signal |
| Column 3 | Top digital area yellow S header (silkscreen IO40, GPIO40) | Inputs the detection signal |
| Column 4 | Top digital area yellow S header (silkscreen IO38, GPIO38) | Inputs the detection signal |

Note that all 8 wires go to yellow S pins. Do not connect them to red V or black G - the keypad has no power or ground pin. After wiring, check carefully against the table before powering up.

![Img](../../media/fritzing_13_membrane_keypad.png)

## Example Code

This code keeps scanning the keypad and prints the key number over serial when a key is pressed.

```cpp
/*
 * Filename    : Project13_Membrane_Keypad_Input
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <Keypad.h>

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {11, 10, 48, 47};
byte colPins[COLS] = {42, 41, 40, 38};

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

void setup() {
  Serial.begin(115200);
}

void loop() {
  char key = keypad.getKey();
  if (key) {
    Serial.println(key);
  }
}
```

## Code Explanation

This program is like a little detective inside a calculator: it knocks on each row in turn and reports the pressed key to the serial port. Let us go through it block by block:

**1. Character map (global definition)**

```cpp
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
```

*   `char keys[ROWS][COLS]`: a table with 4 rows and 4 columns, 16 characters in total. A row number crossed with a column number uniquely identifies one key; if you press "1", the table holds "1". `ROWS = 4` and `COLS = 4` at the top fix the size, and **the size of the character table must match the row and column counts** - one missing character and the mapping breaks.
*   The table holds the digits 1 to 9, then 0, the letters A to D, plus star and hash. Whichever key you press, the serial port prints that character.

**2. Row and column pins (global definition)**

```cpp
byte rowPins[ROWS] = {11, 10, 48, 47};
byte colPins[COLS] = {42, 41, 40, 38};
```

*   `rowPins[ROWS]`: the four row lines go to GPIO11, 10, 48, 47 in that order; `colPins[COLS]`: the four column lines go to GPIO42, 41, 40, 38 in that order. The order must match the wiring table one to one, or keys will be crossed.
*   There is also the line `Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);`, which hands both the character table and the two pin arrays to the library and creates the `keypad` object; `#include <Keypad.h>` is what brings the library in.

**3. Reading keys (loop function)**

```cpp
void loop() {
  char key = keypad.getKey();
  if (key) {
    Serial.println(key);
  }
}
```

*   `keypad.getKey()`: the library does the **row-column scanning** for us - it pulls each row low in turn and reads the column lines; whichever line is pulled low marks a pressed intersection, and the table lookup gives the character. When no key is pressed it returns the empty value `NO_KEY`.
*   `if (key)`: this is true only when a real character comes back, and empty values are skipped, so nothing is printed at random when no key is pressed.
*   `Serial.println(key)`: prints the character to the serial monitor.

## Experiment Steps

1. According to the wiring table, connect the 8 keypad wires to the matching yellow S headers in the top digital area of the board.
2. Copy the program into the Arduino IDE, select the correct board and port, then click Upload.
3. After uploading, open the serial monitor and set the baud rate to 115200.
4. Press any key on the keypad and watch the serial output.

## Expected Results

After uploading and opening the serial monitor, pressing a digit or letter key shows the matching character immediately; the screenshot shows `8`, `C`, `9`, `*`, `0`, `D`, `#` in turn. If a key does nothing, first check whether the row and column pins are reversed, then confirm the serial baud rate is correct.

Serial Output:
![Img](../../media/arduino_serial-13.png)

## FAQ and Safety Tips

**Problem: no key appears on the serial monitor**
Cause: the row or column pins are wired wrong, or the keypad is not pressed down properly
Fix: recheck the GPIO number of every wire against the table, and use a multimeter to test row-to-column continuity while pressing a key

**Problem: characters are garbled or repeated**
Cause: baud rate mismatch or poor key contact
Fix: set the serial monitor baud rate to 115200, and press gently around the edge of the keypad for better contact
