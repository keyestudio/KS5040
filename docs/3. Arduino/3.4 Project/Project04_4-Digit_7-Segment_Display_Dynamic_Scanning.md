# Project 4: 4-Digit 7-Segment Display Dynamic Scanning

## Overview

Build an electronic counter with a 3461AS four-digit common-cathode 7-segment display: starting at 0000 on power-up, it increments by 1 every second up to 9999, then wraps to zero after one more second and starts again at 0000. This teaches segment select and digit select, persistence of vision, current-limiting resistor wiring, and how to time with millis() while scanning.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| 3461AS 4-digit 0.36-inch common-cathode red ×1 | ![Img](../../media/thumb_seven_seg_4digit.png) |
| Metal film colour-band resistor 220Ω ×8 | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wires male-to-male 20CM ×12 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A four-digit 7-segment display integrates four 7-segment units into one component, able to show 0-9 and a few letters. The 3461AS is a common-cathode type: a digit can light only when its common pin is driven low. Each digit has seven segments a–g plus the decimal point dp, eight light-emitting segments in total. External resistors are needed to limit current and avoid burning out the LEDs. Such displays are common in electronic clocks, timers, and appliance panels.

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

**Metal Film Resistor 220Ω (24200172)**

|Item|Specification|
| --- | --- |
|Type| Metal film colour-band resistor |
|Resistance| 220Ω |
|Power / Tolerance| 1/4W, ±1% |
|Polarity|Non-polarized|
|Common Uses| LED current limiting; 7-segment segment-pin current limiting |
|Mounting| Through-hole / breadboard |

## How It Works

In a common-cathode display, the common cathode is pulled low and a segment lights when its anode is driven high. To display four digits at once using only a few pins, dynamic scanning is used: only one digit is lit at a time, switching rapidly among all four, and persistence of vision makes them appear lit simultaneously. The program lights each digit in turn, and a delay of a few milliseconds produces a stable display. Resistors in series with each segment keep the current within a safe range, protecting the display. This project counts while scanning, so you cannot use delay(1000) to wait — that would stop scanning entirely and leave only one digit lit; instead use millis() to check whether 1000 ms have elapsed since the last increment.

## Wiring Guide

First power off the board, then insert the display and resistors on the breadboard. The overall idea is to connect the display's eight segments through 220Ω resistors to digital pins on the board, and the four common pins to four other digital pins; a digit is enabled when its common pin is low. Prefer the yellow signal pins in the top digital area.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Segment a | Yellow S in the top digital area (silkscreened IO12, GPIO12) | Connected via a 220Ω resistor |
| Segment b | Yellow S in the top digital area (silkscreened IO13, GPIO13) | Connected via a 220Ω resistor |
| Segment c | Yellow S in the top digital area (silkscreened IO11, GPIO11) | Connected via a 220Ω resistor |
| Segment d | Yellow S in the top digital area (silkscreened IO10, GPIO10) | Connected via a 220Ω resistor |
| Segment e | Yellow S in the top digital area (silkscreened IO48, GPIO48) | Connected via a 220Ω resistor |
| Segment f | Yellow S in the top digital area (silkscreened IO47, GPIO47) | Connected via a 220Ω resistor |
| Segment g | Yellow S in the top digital area (silkscreened IO42, GPIO42) | Connected via a 220Ω resistor |
| Segment dp | Yellow S in the top digital area (silkscreened IO41, GPIO41) | Connected via a 220Ω resistor |
| Digit 1 common pin | Yellow S in the top digital area (silkscreened IO40, GPIO40) |Direct Connection|
| Digit 2 common pin | Yellow S in the top digital area (silkscreened IO38, GPIO38) |Direct Connection|
| Digit 3 common pin | Yellow S in the top digital area (silkscreened IO21, GPIO21) |Direct Connection|
| Digit 4 common pin | Yellow S in the top digital area (silkscreened IO20, GPIO20) |Direct Connection|

Note: the 3461AS's four common pins are the digit-select lines for digits 1–4, already connected to IO40, IO38, IO21, and IO20 respectively. **Do not connect them separately to GND**, or all four digits will stay on together and the numbers will blur into one.
After wiring, check against the table that every wire is firmly inserted, confirm the resistors are in series with the segment pins, and only then power on.

![Img](../../media/fritzing_04_4digit_7seg.png)

## Example Code

This code makes the four-digit display act as a counter: dynamic scanning handles the display, millis() handles timing, incrementing the count every full second and resetting to zero after reaching 9999.

```cpp
/*
 * Filename    : Project04_4-Digit_7-Segment_Display_Dynamic_Scanning
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int segA = 12;
const int segB = 13;
const int segC = 11;
const int segD = 10;
const int segE = 48;
const int segF = 47;
const int segG = 42;
const int segDP = 41;
const int digit1 = 40;
const int digit2 = 38;
const int digit3 = 21;
const int digit4 = 20;

int digits[4] = {0, 0, 0, 0}; // The four digits currently displayed: thousands, hundreds, tens, ones
byte digitPattern[10][8] = {
  {1,1,1,1,1,1,0,0}, // 0
  {0,1,1,0,0,0,0,0}, // 1
  {1,1,0,1,1,0,1,0}, // 2
  {1,1,1,1,0,0,1,0}, // 3
  {0,1,1,0,0,1,1,0}, // 4
  {1,0,1,1,0,1,1,0}, // 5
  {1,0,1,1,1,1,1,0}, // 6
  {1,1,1,0,0,0,0,0}, // 7
  {1,1,1,1,1,1,1,0}, // 8
  {1,1,1,1,0,1,1,0}  // 9
};

unsigned long lastTick = 0; // The last time the count was incremented by 1
int count = 0; // Current count value, 0~9999

void setup() {
  pinMode(segA, OUTPUT);
  pinMode(segB, OUTPUT);
  pinMode(segC, OUTPUT);
  pinMode(segD, OUTPUT);
  pinMode(segE, OUTPUT);
  pinMode(segF, OUTPUT);
  pinMode(segG, OUTPUT);
  pinMode(segDP, OUTPUT);
  pinMode(digit1, OUTPUT);
  pinMode(digit2, OUTPUT);
  pinMode(digit3, OUTPUT);
  pinMode(digit4, OUTPUT);
  digitalWrite(digit1, HIGH);
  digitalWrite(digit2, HIGH);
  digitalWrite(digit3, HIGH);
  digitalWrite(digit4, HIGH);
}

void displayDigit(int num) {
  digitalWrite(segA, digitPattern[num][0]);
  digitalWrite(segB, digitPattern[num][1]);
  digitalWrite(segC, digitPattern[num][2]);
  digitalWrite(segD, digitPattern[num][3]);
  digitalWrite(segE, digitPattern[num][4]);
  digitalWrite(segF, digitPattern[num][5]);
  digitalWrite(segG, digitPattern[num][6]);
  digitalWrite(segDP, digitPattern[num][7]);
}

// Split the count into four digits, e.g. 1234 -> 1 2 3 4
void updateDigits(int n) {
  digits[0] = n / 1000; // thousands
  digits[1] = n / 100 % 10; // hundreds
  digits[2] = n / 10 % 10; // tens
  digits[3] = n % 10; // ones
}

void loop() {
  // 1) Dynamic scanning: light one digit at a time; a full sweep of all four takes about 16 ms
  for (int i = 0; i < 4; i++) {
    digitalWrite(digit1, HIGH);
    digitalWrite(digit2, HIGH);
    digitalWrite(digit3, HIGH);
    digitalWrite(digit4, HIGH);
    if (i == 0) digitalWrite(digit1, LOW);
    else if (i == 1) digitalWrite(digit2, LOW);
    else if (i == 2) digitalWrite(digit3, LOW);
    else digitalWrite(digit4, LOW);
    displayDigit(digits[i]);
    delay(4);
  }

  // 2) Timing: increment the count by 1 every full second
  if (millis() - lastTick >= 1000) {
    lastTick += 1000; // Add 1000 instead of assigning millis() directly, so it won't drift slower over long runs
    count++;
    if (count > 9999) {          // After 9999, one more second wraps it back to zero
      count = 0;
    }
    updateDigits(count);
  }
}
```

## Code Explanation

This program scans the display and keeps time at the same time, without the two interfering. Let's look at it in sections:

**1. Pins, buffer, and segment-code table (global definitions)**

```cpp
int digits[4] = {0, 0, 0, 0}; // the four digits to show: thousands, hundreds, tens, ones
byte digitPattern[10][8] = {
  {1,1,1,1,1,1,0,0}, // 0
  {0,1,1,0,0,0,0,0}, // 1
  {1,1,0,1,1,0,1,0}, // 2
  {1,1,1,1,0,0,1,0}, // 3
  {0,1,1,0,0,1,1,0}, // 4
  {1,0,1,1,0,1,1,0}, // 5
  {1,0,1,1,1,1,1,0}, // 6
  {1,1,1,0,0,0,0,0}, // 7
  {1,1,1,1,1,1,1,0}, // 8
  {1,1,1,1,0,1,1,0}  // 9
};
```

*   `digits[4]`: the **four digits currently displayed**, from thousands, hundreds, tens to units. At power-up it is `0 0 0 0`, so the display shows `0000`.
*   `digitPattern[10][8]` is the **segment-code table**: 10 rows for 0~9, each row 8 bits for a~g plus dp, **1 = on, 0 = off**. The 8th bit (dp) is all 0, so the decimal point is not used in this project.
*   `segA`~`segDP` and `digit1`~`digit4` are separate constants managing segments and digits respectively, not arrays.

**2. Set pins as outputs (setup function)**

```cpp
  pinMode(segA, OUTPUT);
  pinMode(segB, OUTPUT);
  pinMode(segC, OUTPUT);
  pinMode(segD, OUTPUT);
  pinMode(segE, OUTPUT);
  pinMode(segF, OUTPUT);
  pinMode(segG, OUTPUT);
  pinMode(segDP, OUTPUT);
  pinMode(digit1, OUTPUT);
  pinMode(digit2, OUTPUT);
  pinMode(digit3, OUTPUT);
  pinMode(digit4, OUTPUT);
```

*   `pinMode(..., OUTPUT)`: all eight segment pins and four digit-select pins are set to **output mode**.
*   The four digit-select pins `digit1`~`digit4` are also set as outputs here; missing one means that digit will never light.

**3. Turn the display off first at power-up (setup function)**

```cpp
  digitalWrite(digit1, HIGH);
  digitalWrite(digit2, HIGH);
  digitalWrite(digit3, HIGH);
  digitalWrite(digit4, HIGH);
```

*   At startup the four common pins are pulled `HIGH`, turning all digits off, and the loop then enables them one by one — this avoids random flicker at power-on.
*   The 3461AS is **common cathode**: a digit is selected when its common pin is `LOW`, and a segment lights when driven `HIGH`. For a common-anode display, both polarity and segment codes must be inverted.

**4. Split the four digits (updateDigits function)**

```cpp
void updateDigits(int n) {
  digits[0] = n / 1000; // thousands
  digits[1] = n / 100 % 10; // hundreds
  digits[2] = n / 10 % 10; // tens
  digits[3] = n % 10; // ones
}
```

*   Thousands = integer division by 1000; hundreds = integer division by 100 then modulo 10; tens = integer division by 10 then modulo 10; units = modulo 10 — division and remainder "slice" a number digit by digit.
*   Example: `count = 754`, thousands = 0, hundreds = 7, tens = 5, units = 4, so `digits` becomes `{0,7,5,4}` and the display shows **0754**.
*   Because it counts in decimal, `0059` becomes `0060` after one second, `0099` becomes `0100`, continuing all the way to `9999` with no skipped numbers.

**5. Dynamic scanning (loop function)**

```cpp
    if (i == 0) digitalWrite(digit1, LOW);
    else if (i == 1) digitalWrite(digit2, LOW);
    else if (i == 2) digitalWrite(digit3, LOW);
    else digitalWrite(digit4, LOW);
    displayDigit(digits[i]);
    delay(4);
```

*   Each `digitalWrite(digitX, LOW)` is **digit select**: first all four are pulled high to turn them off, then only one is enabled. This is the core of the project.
*   `displayDigit(digits[i])` is **segment select**: it looks up the digit's value in the table and lights the corresponding segments; digit select decides "which digit", segment select decides "what shape".
*   `delay(4)` holds each digit for 4 ms; a full round of four digits takes about 16 ms, refreshing over 60 times per second, so **persistence of vision** makes all four appear lit at once.

**6. millis timing (loop function)**

```cpp
  if (millis() - lastTick >= 1000) {
    lastTick += 1000; // add 1000 instead of reading millis(), so it never drifts on long runs
    count++;
    if (count > 9999) {          // wrap to zero one second after 9999
      count = 0;
    }
    updateDigits(count);
  }
```

*   `millis()` returns the number of milliseconds since power-on; you **check and move on without blocking**, so scanning continues normally.
*   `lastTick += 1000` rather than `lastTick = millis()`: it accumulates by whole seconds, so it will not drift slower over long runs.
*   `9999` is the maximum value a four-digit display can show; after one more second `count` becomes 10000, the condition triggers a reset, and the display starts again from `0000`.
*   Counting from 0000 to 9999 takes 10000 seconds (about 2 hours 47 minutes); to see the reset sooner, temporarily change `1000` to `50` for an increment every 0.05 seconds.
*   If you lazily write `delay(1000)` here, scanning will stop for a full second and only one digit will remain lit — this is the most common pitfall in this project.

## Experiment Steps

1. Insert the four-digit display and 12 jumper wires according to the wiring table; confirm segment and digit pins are not misinserted.
2. Connect the board with USB, open the project `Project04_4-Digit_7-Segment_Display_Dynamic_Scanning`.
3. Select the ESP32S3 Dev Module board and the correct port, compile, and upload.
4. After power-up the display shows `0000` and starts incrementing once per second.
5. Press the RESET button on the board and confirm counting restarts from `0000`.
6. To see the reset sooner, temporarily change `1000` to `50` and upload again.

## Expected Results

After uploading and powering on, the four-digit display first shows 0000, then increments by 1 each second: 0001, 0002… after 0059 it does not jump to 0100 but goes 0060, 0061 in proper decimal order, and only after 0099 does it reach 0100. It counts up to 9999 this way, then jumps back to 0000 after one more second to restart. The four digits appear lit simultaneously with no obvious flicker. Press RESET and the count immediately returns to 0000; to verify its accuracy, compare against a phone stopwatch for a minute to see whether it has added exactly 60. If a digit is dark, ghosted, or flickering, first check whether that digit's common pin is wired correctly and whether its segment resistors are missing.

Demo Result:
![Img](../../media/project04_result.gif)

## FAQ and Safety Tips

**Problem: only one digit lights, or the display is completely dark**
Cause: common pins connected incorrectly or segment resistors not seated, so current cannot form a circuit.
Solution: after powering off, check each common pin is connected to GPIO40, 38, 21, 20, and confirm resistors are in series with the segment pins.

**Problem: all four digits light together, numbers blur into one**
Cause: the four common pins were also connected to GND, selecting all four digits at once.
Solution: connect the common pins only to the four digit-select lines IO40, IO38, IO21, IO20, not to GND; check whether an extra ground wire was inserted on the breadboard.

**Problem: displayed numbers do not match expectations**
Cause: segment pin definitions do not match the actual wiring, or the 0s and 1s in the digitPattern array are reversed.
Solution: re-verify the GPIO number for each segment against the wiring table, and swap the pin numbers in the code if necessary.

Safety note: all segment pins must have 220Ω resistors in series to prevent excessive current from burning out the display. The display heats up during operation; disconnect power promptly after the experiment and avoid running continuously for more than 30 minutes.
