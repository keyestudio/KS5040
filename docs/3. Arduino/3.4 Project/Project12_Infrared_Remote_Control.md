# Project 12: Infrared Remote Control

## Overview

Use an infrared receiver module to detect a remote control's infrared signal (output goes low) and print a message when a signal is received, understanding the level-change process of infrared reception. This project's code only detects the level — it does not decode or print key values.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block infrared receiver module, black, eco-friendly ×1 | ![Img](../../media/thumb_ir_receiver.png) |
| Remote control Keyestudio JMFP-4, 17 keys, 86*40*6.5MM, yellow, eco-friendly ×1 | ![Img](../../media/thumb_ir_remote.png) |
| Jumper wires male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG, BL, eco-friendly ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The keyestudio 2021 new DIY infrared receiver module is a small module that receives infrared signals. It looks like a small black box with three pins for power, ground, and signal output. Such modules are common in home TV, air-conditioner, and audio remote controls: just supply power and it converts the remote's infrared light into electrical signals. The Keyestudio JMFP-4 remote is a small yellow handheld device with 17 buttons; pressing one emits infrared light with a specific code.

**Infrared Receiver Module (KS6036)**

|Item|Specification|
| --- | --- |
|Type| Infrared receiver module (built-in 38kHz demodulation) |
|Pin| 3 pins VCC / OUT / GND |
|Power Supply| 5V |
|Output| Normally high, pulled low when a 38kHz infrared signal is received |
| Encoding | Remote uses the NEC protocol (hardware demodulation); this project's code only reads the level, no decoding |
|Common Uses| Remote decoding, infrared control |

**17-Key Infrared Remote (67800114)**

|Item|Specification|
| --- | --- |
|Type| Infrared remote Keyestudio JMFP-4 |
|Button| 17 keys (4 directions + OK + 12 numbers) |
| Encoding | NEC protocol, 38kHz carrier (demodulated by hardware, not parsed in code) |
| Battery | CR2025 button cell (not included) |
|Dimensions| 86 × 40 × 6.5mm |

## How It Works

Infrared remote control transmits 38kHz pulsed light through an infrared LED; pressing different buttons emits light signals with different codes. The infrared receiver module internally demodulates the light signal into level changes, which the board reads through a digital pin: when a signal arrives the pin is pulled low (`digitalRead(irPin) == LOW`), and the serial port only prints `IR signal received` — no specific key value is visible. This project uses a simple digital-read method to capture signal changes, without NEC decoding.

## Wiring Guide

First power off the board, then connect the infrared receiver module directly to the board with jumper wires. The overall idea is for the board to read the module's output signal through one digital pin while supplying the module with 5V power and ground.

|Component Pin| Board area and header |Description|
|---------|------------------|------|
| Module OUT | Yellow S header in the top digital area (silkscreened IO21, GPIO21) | Read infrared signal |
| Module VCC |Red V|Connect to 5V|
| Module GND |Black G| Connect to power ground |

Note that the module pins must match the colours: VCC to red V, GND to black G, OUT to yellow S. After wiring, check once more before powering on to avoid reverse connection.

![Img](../../media/fritzing_12_IR.png)

## Example Code

This code makes the board continuously read the infrared receiver module's signal and print a message when a button is detected — only indicating "signal received", with no key value.

```cpp
/*
 * Filename    : Project12_Infrared_Remote_Control
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int irPin = 21;
void setup() {
  Serial.begin(115200);
  pinMode(irPin, INPUT);
  Serial.println("IR receiver started");
}
void loop() {
  if (digitalRead(irPin) == LOW) {
    Serial.println("IR signal received");
    delay(200);
  }
}
```

## Code Explanation

This program is like a sensored doorbell: press the remote and the serial port reports "infrared signal received". Let's look at it in sections:

**1. Receive pin (global definition)**

```cpp
const int irPin = 21;
```

*   `const int irPin = 21;`: records the pin number connected to the module's OUT as the constant **21**; used later for reading the level and setting input — to change pins, edit only this place.

**2. Power-on initialisation (setup function)**

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(irPin, INPUT);
  Serial.println("IR receiver started");
}
```

*   `Serial.begin(115200)`: opens the serial port at baud rate **115200**, ready to send messages to the computer.
*   `pinMode(irPin, INPUT)`: sets GPIO21 to **input mode**, because the module converts infrared light into a level sent inward; the board only reads, does not send out.
*   `Serial.println("IR receiver started")`: reports once at power-up; seeing it means the program is running — a very useful startup marker.

**3. Detect whether a signal is present (loop function)**

```cpp
void loop() {
  if (digitalRead(irPin) == LOW) {
    Serial.println("IR signal received");
    delay(200);
  }
}
```

*   `digitalRead(irPin) == LOW`: the receiver head normally keeps OUT high and pulls it low on receiving a carrier; so detecting a **low level** means an infrared signal has arrived.
*   `Serial.println("IR signal received")`: prints only a message; note no code value is printed here — as actually written, this project uses neither the `IRremote.h` decoding library nor `pulseIn` to measure pulse width, so **you cannot see which key was pressed**, only that "there is a signal".
*   `delay(200)`: pauses 200 ms to prevent one press from being read as several messages, acting as deduplication.

## Experiment Steps

1. Connect the module and board according to the wiring table.
2. Copy the code into the Arduino IDE and select the ESP32S3 Pro board and the correct port.
3. Click Upload and wait for it to finish.
4. Open the serial monitor and set the baud rate to 115200.
5. Point the remote at the module and press any button; observe the serial output.

## Expected Results

After a successful upload, pressing any remote button makes the serial port print `IR signal received` (6 consecutive lines in the screenshot), once per press, showing the module is receiving signals normally.

Serial Output:
![Img](../../media/arduino_serial-12.png)

## FAQ and Safety Tips

**Problem: nothing prints on the serial port**
Cause: the module's signal line is misconnected or power is not properly connected.
Solution: check whether the module's OUT is on GPIO21 and whether VCC and GND are connected to the correct colour headers.

**Problem: keeps printing "signal received"**
Cause: ambient light interference or a poor module pin contact.
Solution: move to a location away from strong light and reinsert the jumper wires firmly.
