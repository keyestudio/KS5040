# Project 23: Infrared & Keypad Control Servo

## Overview

Enter an angle on a 4x4 membrane keypad and press # to confirm, fine-tune with the remote's direction keys, and together control a servo pan-tilt to a given angle between 0 and 180 degrees; this idea of "set or remote-control a rotation angle" applies to camera pan-tilts, smart blinds, and robot joints.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `ESP32Servo.zip`, `IRremote.zip`, and `Keypad.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Module keyestudio 2021 new DIY electronic building block infrared receiver module, black, RoHS x1 | ![Img](../../media/thumb_ir_receiver.png) |
| Module 4x4 membrane keypad x1 | ![Img](../../media/thumb_keypad_4x4.png) |
| Keyestudio servo Keyestudio 9G 23*12.2*29mm with cross arm, blue, 90 degrees (not self-locking when unpowered) x1 | ![Img](../../media/thumb_servo_9g.png) |
| Remote control Keyestudio JMFP-4, 17 keys, 86*40*6.5MM, yellow, RoHS x1 | ![Img](../../media/thumb_ir_remote.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/12-strand copper, 24AWG x11 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The keyestudio 2021 new DIY electronic building block infrared receiver module is a small module that receives infrared remote signals. It looks like a small black box with three pins for power, ground, and signal output, and like the receiver in a television set-top box it turns the light signal from a remote into an electrical signal.
The 4x4 membrane keypad is a thin membrane sheet with 16 keys, with 8 wires brought out on the back split into 4 row lines and 4 column lines; the keys are marked 0-9, *, #, and A-D. We use it to enter angle digits, with `#` as the confirm key, just like pressing the minutes and then "start" on a microwave panel.
The bundled 17-key remote has 4 direction keys, 1 OK key, and 12 number keys, and this project uses only the three: the two direction keys turn left and right, and OK recentres.
The Keyestudio 9G servo is a motor that turns to a precise angle, with three wires for power, ground, and signal; different pulses from the board make it turn left or right, and we use it to drive the pan-tilt.

**Infrared Receiver Module (KS6036)**

|Item|Specification|
| --- | --- |
| Type | Infrared receiver module (built-in 38kHz demodulator) |
| Pin | 3 pins: VCC / OUT / GND |
| Power Supply | 3.3-5V (this project uses the red V header, 5V) |
| Output | High level normally, pulled low when a 38kHz infrared signal is received |
| Encoding | NEC protocol with the Keyestudio JMFP-4 remote |
| Common Uses | Remote decoding, infrared control |

**4x4 Membrane Keypad (MD0090)**

|Item|Specification|
| --- | --- |
| Type | 4x4 matrix membrane keypad |
| Button | 16 keys (0-9, *, #, A-D) |
| Pin | 8-pin ribbon = 4 rows + 4 columns |
| Interface | Passive matrix, connects straight to GPIO, no power needed |
| Operating Mode | Row-by-row scanning, locating keys by row-column crossing |
| Common Uses | Password entry, parameter setting, access control |

**17-Key Infrared Remote (67800114)**

|Item|Specification|
| --- | --- |
| Type | Infrared remote Keyestudio JMFP-4 |
| Button | 17 keys (4 direction + OK + 12 number) |
| Encoding | NEC protocol, 38kHz carrier |
| Battery | CR2025 button cell (not included) |
| Use in this kit | This project uses only the left / right / OK keys |
|Dimensions| 86 × 40 × 6.5mm |

**9G Servo (KS0209)**

|Item|Specification|
| --- | --- |
| Type | 9G micro servo (small motor + reduction gears + potentiometer + control chip) |
| Pin | 3 wires: brown = GND, red = VCC, orange = signal |
| Power Supply | 4.8-6V; 4 AA cells with a shared ground to the board are recommended |
| Operating Mode | 50Hz PWM (20ms period); pulse width sets the angle |
| Angle | 0.5ms to 0 degrees, 2.5ms to 180 degrees |
| Current | About 200mA unloaded, 600-750mA when stalled |
| Common Uses | Pan-tilt mounts, robot joints, automatic doors |

> Note: this project uses **500-2500 µs (0.5-2.5ms) for 0-180 degrees** throughout; Arduino specifies this range with `attach(21, 500, 2500)` and MicroPython computes the same width with `duty_u16`, so both versions agree. It is normal for an individual servo not to quite reach 180 degrees.

## How It Works

After the infrared receiver picks up the remote's 38kHz infrared light, the signal pin outputs a train of pulses. The remote uses **NEC encoding**: each key first sends a leader (9ms low + 4.5ms high), then 32 bits of data; each bit starts with a 560 microsecond low, followed by 560 microseconds high for `0` or 1690 microseconds high for `1`. The decoding library reassembles the 32 bits into a hexadecimal code, and comparing it with the common keys tells you which one was pressed.

The 4x4 membrane keypad works by row-column scanning: pull each row low and read the column lines, and the shorted crossing is the pressed key. The servo takes 50Hz PWM, and this project specifies a pulse width of 500-2500 µs (0.5-2.5ms) for 0-180 degrees, identical in both versions of the code.

"Input" and "execute" are two separate steps: the number keys only store the angle in the input area, and `#` hands it to the servo so it turns to the target in one move rather than stepping per digit; values above 180 are treated as 180. The remote takes another path: left and right add or subtract 10 degrees from the current angle, and OK recentres at 90 degrees.

The codes for the three keys on the bundled remote:

| Remote key | Received code | Action in this project |
| :--- | :--- | :--- |
| Left arrow | `0xBB44FF00` | Subtract 10 degrees from the current angle |
| Right arrow | `0xBC43FF00` | Add 10 degrees to the current angle |
| OK | `0xBF40FF00` | Return to the 90 degree centre |

![Img](../../media/diagram_23_ir_keypad_servo.png)

## Wiring Guide

Power off the ESP32S3 Pro board first, then connect the components to the board per the table. The keypad's 8 wires plug straight into the top digital area with male-to-female jumper wires, exactly as in the basic membrane keypad experiment; the infrared receiver uses IO12; the servo comes with a three-wire connector that plugs directly into the S/V/G header of the IO21 group with no jumper wires; power comes from the red V throughout and ground from the black G.

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| Infrared receiver OUT | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | Receives the infrared signal (module OUT is a 3.3V level that goes straight into a GPIO, no divider needed) |
| Infrared receiver VCC | Red V | Connect to 5V |
| Infrared receiver GND | Black G | Ground |
| Keypad R1 | Top digital area yellow S header (silkscreen IO11, GPIO11) | Keypad row line |
| Keypad R2 | Top digital area yellow S header (silkscreen IO10, GPIO10) | Keypad row line |
| Keypad R3 | Top digital area yellow S header (silkscreen IO48, GPIO48) | Keypad row line |
| Keypad R4 | Top digital area yellow S header (silkscreen IO47, GPIO47) | Keypad row line |
| Keypad C1 | Top digital area yellow S header (silkscreen IO42, GPIO42) | Keypad column line |
| Keypad C2 | Top digital area yellow S header (silkscreen IO41, GPIO41) | Keypad column line |
| Keypad C3 | Top digital area yellow S header (silkscreen IO40, GPIO40) | Keypad column line |
| Keypad C4 | Top digital area yellow S header (silkscreen IO38, GPIO38) | Keypad column line |
| Servo signal wire | Top digital area yellow S header (silkscreen IO21, GPIO21) | PWM control signal |
| Servo VCC | Red V | Connect to 5V |
| Servo GND | Black G | Ground |

After wiring, check that all jumper wires are seated and confirm there is no short before powering up. The keypad ribbon has a direction, and plugging it in backwards gives "press 1, get 4", so identify R1-R4 and C1-C4 on the ribbon before inserting.

![Img](../../media/fritzing_23_IR_KEY_SERVO.png)

## Example Code

This code brings the keypad and the remote onto the same angle: the number keys only enter the angle, `#` confirms and turns, `*` clears for re-entry; on the remote, each press of left or right adds or subtracts 10 degrees from the current angle and OK recentres at 90 degrees, while the serial port prints the angle and every infrared code received. The infrared part uses the new `IRremote 4.x` interface, and the serial port prints `IR raw: 0x...`, which makes it easy to check the remote's code values.

```cpp
/*
 * Filename    : Project23_Infrared_and_Keypad_Control_Servo
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <Keypad.h>
#include <ESP32Servo.h>
#include <IRremote.hpp>

Servo myservo;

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

const unsigned long IR_LEFT = 0xBB44FF00;
const unsigned long IR_RIGHT = 0xBC43FF00;
const unsigned long IR_OK = 0xBF40FF00;

int angle = 0;
int inputValue = 0;
int digits = 0;

void setup() {
  Serial.begin(115200);
  myservo.attach(21, 500, 2500); // 500-2500us pulse range for 0-180 degrees
  IrReceiver.begin(12);
  turnTo(0);
  Serial.println("Ready: IR remote or keypad.");
}

void loop() {
  if (IrReceiver.decode()) {
    // Holding a key makes the remote send repeat frames: in 4.x decodedRawData=0
    // and flags carry IRDATA_FLAGS_IS_REPEAT. Skip them, or the log floods with "IR raw: 0x0".
    if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT)) {
      unsigned long code = IrReceiver.decodedIRData.decodedRawData;
      if (code != 0) {                 // 0 means invalid decode, skip it too
        Serial.print("IR raw: 0x");
        Serial.println(code, HEX);
        handleIR(code);
      }
    }
    IrReceiver.resume();
  }
  char key = keypad.getKey();
  if (key) {
    handleKey(key);
  }
}

int turnTo(int a) {
  if (a < 0) a = 0;
  if (a > 180) a = 180;
  angle = a;
  myservo.write(angle);
  Serial.print("angle: ");
  Serial.println(angle);
  return angle;
}

void handleKey(char key) {
  if (key == '*') {
    inputValue = 0;
    digits = 0;
    Serial.println("clear");
    return;
  }
  if (key == '#') {
    turnTo(inputValue);
    inputValue = 0;
    digits = 0;
    return;
  }
  if (key < '0' || key > '9') return;
  int n = key - '0';
  if (digits >= 3) {
    inputValue = n;
    digits = 1;
  } else {
    inputValue = inputValue * 10 + n;
    digits = digits + 1;
  }
  Serial.print("input: ");
  Serial.println(inputValue);
}

void handleIR(unsigned long code) {
  if (code == IR_LEFT) {
    turnTo(angle - 10);
    inputValue = 0;
    digits = 0;
  } else if (code == IR_RIGHT) {
    turnTo(angle + 10);
    inputValue = 0;
    digits = 0;
  } else if (code == IR_OK) {
    turnTo(90);
    inputValue = 0;
    digits = 0;
  }
}
```

## Code Explanation

This program is like a "remote turntable" with a confirm key: the number keys only type the angle into the input area and `#` is the starting gun; the remote takes another path, adding or subtracting directly from the current angle, and both end up in `turnTo`. Let us go through it block by block:

**1. Three libraries and three objects (global definition)**

```cpp
#include <Keypad.h>
#include <ESP32Servo.h>
#include <IRremote.hpp>
```

*   `Keypad.h` scans the membrane keypad (already used in the basic membrane keypad experiment), `ESP32Servo.h` outputs the servo pulses, and `IRremote.hpp` decodes the infrared codes.
*   All three libraries must be imported from the library archives in the course resource package, and the Arduino IDE must be restarted after installing for them to be recognised. The **new IRremote 4.x interface** with the `.hpp` extension is required here; do not write the `IRremote.h` plus `decode_results` of older tutorials - that 2.x style fails in the 4.x library because no memory is allocated for the `rawbuf` pointer, so no code decodes and the servo appears to "do nothing at all".
*   Only one `Servo myservo;` is created globally to manage the servo; for infrared, use the library's own global object `IrReceiver` rather than defining your own receiver and result objects.

**2. Key map and row/column pins (global definition)**

```cpp
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {11, 10, 48, 47};
byte colPins[COLS] = {42, 41, 40, 38};
```

*   4 rows by 4 columns gives 16 characters, and `keys[row][col]` is the character printed at that position on the key face, matching the hardware one to one.
*   The 8 pins are **identical** to the basic membrane keypad experiment, so wiring follows that experiment and needs no re-learning.
*   The later line `Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);` hands the character table and the two pin groups to the library, which then takes care of pulling rows low, reading columns back, and debouncing.

**3. Remote key values (global definition)**

```cpp
const unsigned long IR_LEFT = 0xBB44FF00;
const unsigned long IR_RIGHT = 0xBC43FF00;
const unsigned long IR_OK = 0xBF40FF00;
```

*   These three numbers are the NEC codes of the remote keys: left is `0xBB44FF00`, right is `0xBC43FF00`, and OK is `0xBF40FF00`.
*   Note that these are the **raw bit order (LSB first) output by the 4.x interface**: the same key is written `0xFF22DD` in older tutorials, while 4.x's `decodedRawData` gives the byte-reversed `0xBB44FF00`. **So the key values must be copied exactly as printed by `IR raw` on the serial port, never from older tutorials**, or the key will never match.
*   They are declared `unsigned long` because infrared codes are **32 bits**, which an `int` (16 bits) cannot hold and would truncate into a different number.
*   When changing to another remote, note the codes printed over serial and replace just these three lines; the rest of the code needs no change.

**4. Initialising the three peripherals (setup function)**

```cpp
void setup() {
  Serial.begin(115200);
  myservo.attach(21, 500, 2500); // 500-2500us pulse range for 0-180 degrees
  IrReceiver.begin(12);
  turnTo(0);
  Serial.println("Ready: IR remote or keypad.");
}
```

*   `Serial.begin(115200)` opens the serial port, and the monitor must be set to **115200** or the output is garbled.
*   `myservo.attach(21, 500, 2500)` binds the servo to silkscreen IO21 and sets the pulse range to **500-2500 µs for 0-180 degrees** (the library default is only 1000-2000 µs; here it is widened to the full travel for this servo; the MicroPython version computes the same 0.5-2.5ms with `duty_u16`). This project attaches only one servo.
*   `IrReceiver.begin(12)` starts infrared reception and sets the signal pin to IO12, which is the 4.x style (the older style was `enableIRIn()`); `turnTo(0)` returns to 0 degrees at power-up so students see the starting position at once.
*   Finally it prints `Ready`, which means the program is running and infrared reception is enabled; if it does not appear, the program is stuck in uploading or power.

**5. Polling infrared and the keypad (loop function)**

```cpp
void loop() {
  if (IrReceiver.decode()) {
    // Holding a key makes the remote send repeat frames: in 4.x decodedRawData=0
    // and flags carry IRDATA_FLAGS_IS_REPEAT. Skip them, or the log floods with "IR raw: 0x0".
    if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT)) {
      unsigned long code = IrReceiver.decodedIRData.decodedRawData;
      if (code != 0) {                 // 0 means invalid decode, skip it too
        Serial.print("IR raw: 0x");
        Serial.println(code, HEX);
        handleIR(code);
      }
    }
    IrReceiver.resume();
  }
  char key = keypad.getKey();
  if (key) {
    handleKey(key);
  }
}
```

*   `IrReceiver.decode()` enters the branch when a frame is decoded, takes the 32-bit raw code from `IrReceiver.decodedIRData.decodedRawData` into `code`, and passes it to `handleIR` to decide which key it is.
*   **Why holding a key down keeps printing `IR raw: 0x0`**: when a remote key is held, the first press sends the full code and every 110ms after that sends a **repeat frame** with only the frame header. In 4.x, `decode()` still returns `true` for a repeat frame, but `decodedRawData` is **0** (not the old `0xFFFFFFFF`). So `flags & IRDATA_FLAGS_IS_REPEAT` is used to filter repeat frames, plus a `code != 0` double check. That way holding a key prints once and turns once, without flooding the output.
*   `IR raw: 0x...` is a **debug print**: it shows the raw code for every frame received. If a remote key does not match, look at the code printed here and replace the three key values with your remote's actual codes.
*   `IrReceiver.resume()` must be called to allow the next frame after handling; leave it out and only the first frame is ever received.
*   `keypad.getKey()` returns a character only on a "new press", so holding a key does not flood the output; when it returns an empty value, `if (key)` simply skips it.
*   The two blocks do not block each other: `decode` returns at once when there is no infrared signal, and `getKey` returns at once when no key is pressed, so keys and remote can be used interchangeably at any time.

**6. Angle clamping (turnTo function)**

```cpp
int turnTo(int a) {
  if (a < 0) a = 0;
  if (a > 180) a = 180;
  angle = a;
  myservo.write(angle);
  Serial.print("angle: ");
  Serial.println(angle);
  return angle;
}
```

*   The two `if`s are where "at least 0 degrees and at most 180 degrees" actually takes effect, and whatever comes in from outside is clamped back into range.
*   `angle = a` writes the clamped angle **back to the global variable**, so that pressing right repeatedly on the remote adds from the real position instead of climbing to 200.
*   `myservo.write()` accepts only **0-180**, and out-of-range values are truncated by the library, but behaviour differs slightly between versions, so clamping once yourself is safer.
*   The serial print `angle: 90` uses English, avoiding garbled Chinese text in the serial monitor.

**7. Keypad handling (handleKey function)**

```cpp
  if (key == '*') {
    inputValue = 0;
    digits = 0;
    Serial.println("clear");
    return;
  }
  if (key == '#') {
    turnTo(inputValue);
    inputValue = 0;
    digits = 0;
    return;
  }
  if (key < '0' || key > '9') return;
```

*   `#` is the **confirm key**: it passes `inputValue` from the input area to `turnTo`, so the servo turns to the target angle in one move, with anything above 180 clamped to 180 here.
*   It then clears `inputValue` and `digits` immediately, so the next entry starts fresh instead of appending to the previous angle.
*   `*` is the **clear key**: it clears only the input area and the servo stays where it is, so a mistake needs no power cycle.
*   `if (key < '0' || key > '9') return;` keeps A-D out; the `return` at the end of each branch ends handling there, so digit assembly does not run afterwards.

**8. Building the angle digit by digit (handleKey function)**

```cpp
  int n = key - '0';
  if (digits >= 3) {
    inputValue = n;
    digits = 1;
  } else {
    inputValue = inputValue * 10 + n;
    digits = digits + 1;
  }
  Serial.print("input: ");
  Serial.println(inputValue);
```

*   `key - '0'` turns the character `'9'` into the number **9**, a common way to convert characters to digits in C++.
*   `inputValue * 10 + n` is "append one digit": press 9 to get 9, then 0 to get 90, and the serial port shows `input: 90`.
*   This block **does not call** `turnTo`, so the servo does not move while digits are pressed and the angle is only typed into the input area.
*   `digits` counts how many have been entered, and once it reaches **3 digits** the next press discards the old record and restarts from this digit.

**9. Remote handling (handleIR function)**

```cpp
void handleIR(unsigned long code) {
  if (code == IR_LEFT) {
    turnTo(angle - 10);
    inputValue = 0;
    digits = 0;
  } else if (code == IR_RIGHT) {
    turnTo(angle + 10);
    inputValue = 0;
    digits = 0;
  } else if (code == IR_OK) {
    turnTo(90);
    inputValue = 0;
    digits = 0;
  }
}
```

*   Left is `angle - 10` and right is `angle + 10`, **10 degrees** per press, 18 steps from 0 to 180; pressing left at 0 keeps it at 0, and pressing right at 180 keeps it at 180.
*   The OK key simply calls `turnTo(90)`, recentring in one press, faster than typing a string of digits.
*   Any remote action clears the input area, avoiding the awkward case of "keypad typed 90, remote turned it away, then `#` jumps back to 90".
*   Only the three defined keys are handled here, and the rest (up, down, number keys) do nothing; like repeat codes, their raw codes are printed by the `IR raw` line in `loop`, which is exactly how to find "what code does this key on my remote send".

## Experiment Steps

1. Per the wiring table, connect the keypad's 8 wires and the infrared module's 3 wires, and plug the servo's three-wire connector straight into the S/V/G header at IO21.
2. Copy the code into the Arduino IDE, select the ESP32S3 Pro board and the matching port, and click Upload.
3. After uploading, open the serial monitor and set the baud rate to 115200.
4. Press `9` then `0` and see whether the serial port shows `input: 90` while the servo stays still; then press `#` and see whether the servo turns to 90 degrees and the serial port prints `angle: 90`.
5. Press `1`, `8`, `0` and press `#` to confirm, and see whether it turns to 180 degrees; then press `2`, `0`, `0` and press `#`, and confirm the servo stops at 180 without turning further.
6. Press `*` to clear the input, press `4`, `5` again, and press `#` to confirm, and see whether it turns to 45 degrees.
7. Point the remote at the infrared module, press left to see the angle drop by 10 each time, press right to add 10 each time, and press OK to return to 90 degrees; after reaching 0, keep pressing left and confirm it no longer turns.

## Expected Results

After uploading, the serial port prints messages such as `input: 90` and `angle: 90`. Pressing number keys prints only `input:` and the servo stays still; only pressing `#` turns the servo once to the target angle. Pressing `1`, `8`, `0` and then `#` turns it to 180 degrees, and entering 200 and pressing `#` also turns only to 180. Pressing `*` prints `clear` and the servo holds position. Each press of left or right on the remote turns the servo 10 degrees in a step (a fixed jump per press, not a smooth continuous sweep), stopping at either end; OK recentres at 90 degrees. Signs of success are that both the keypad and the remote control the angle as expected, with no stalling or unresponsiveness.

Demo Result:
![Img](../../media/project23_result.gif)

## FAQ and Safety Tips

**Problem: the servo does not move at all when remote keys are pressed**
Cause: wrong infrared library version (the 2.x `IRremote.h` plus `decode_results` interface conflicts with the 4.x library installed), or the remote codes do not match the program; it may also be insufficient servo power.
Fix: confirm the code uses the `IRremote.hpp` and `IrReceiver` new interface, open the serial port and press remote keys to watch the `IR raw` output: if it prints but nothing moves, replace the three key values with the actual codes; if nothing prints at all, check the wiring and the battery; if pressing `#` on the keypad also does nothing, give the servo its own 5V supply with a shared ground to the board.

**Problem: holding a remote key floods the serial port with "IR raw: 0x0"**
Cause: in 4.x a repeat frame's `decodedRawData` is 0, and the old style that only filters `0xFFFFFFFF` cannot catch it.
Fix: use `flags & IRDATA_FLAGS_IS_REPEAT` to skip repeat frames and add `code != 0`; printing once and turning once while held is normal.

**Problem: keypad keys do nothing**
Cause: a row or column line is reversed or making poor contact
Fix: check each jumper wire against the table and confirm it is on the right GPIO

Safety note: a single unloaded servo can plug straight into the on-board 5V (red V); with a pan-tilt load or when stalled, switch to an independent 5V supply with a shared ground to the board, and do not draw large currents from the board's 5V for long periods; power off before wiring and confirm there is no short before powering up.
