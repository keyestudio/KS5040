# Project 10: PIR Human Body Sensing

## Overview

Use a PIR pyroelectric human infrared sensor to detect human activity, decide whether someone is present through a digital pin, and print detection messages over serial.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block human infrared motion sensor, black, eco-friendly ×1 | ![Img](../../media/thumb_pir.png) |
| Jumper wires male-to-female 20CM ×3 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The PIR human infrared pyroelectric sensor is a module that detects human activity. It looks like a small black box with three pins for power, ground, and the output signal. This sensor is common in automatic home lights, doorbells, and security devices. Power it and it senses the infrared emitted by a human body and outputs a high-level signal.

**Human Infrared PIR Sensor Module (KS6018)**

|Item|Specification|
| --- | --- |
| Type | Human infrared pyroelectric (PIR) sensor module |
| Pin | 3 pins: VCC / OUT / GND |
| Power Supply | 5V (the module supports 3.3-5V) |
| Output | High level (about 3V) when someone moves, low level when nobody is there |
| Delay | After triggering, the high level holds for about 2.3-3 seconds |
| Detection | 100 degree angle, 7 metre range |
| Warm-up | Needs 30-60 seconds to settle after power-up; the output may false-trigger during this time |
| Common Uses | Automatic lights, doorbells, security |

## How It Works

Inside the PIR sensor is a pyroelectric element that keeps watching for changes in surrounding infrared once powered. When a person comes near, the element senses a temperature difference and the output pin goes high; with nobody there it stays low. The board reads that high or low level on a digital pin and prints it over serial, which tells us whether someone is nearby. Right after power-up the internal circuit is still settling and needs a 30-60 second warm-up, during which the output may stay high.

## Wiring Guide

Power off the board first, then connect the PIR sensor to the header in the top digital area with three jumper wires. The idea is to have the board read the sensor output on one digital pin while supplying 5V power and ground to the sensor.

|Component Pin|Board Area and Pin|Description|
|----------|------------------|------|
| Module OUT | Yellow S header below the top digital area (silkscreen IO48, GPIO48) | Reads the sensor output signal |
| Module VCC | Red V | Connects to the 5V supply |
| Module GND | Black G | Connects to ground |

After wiring, check once more against the table and make sure nothing is reversed before powering up.

![Img](../../media/fritzing_10_PIR.png)

## Example Code

This code makes the board keep reading the PIR output and print a message over serial when human activity is detected.

```cpp
/*
 * Filename    : Project10_PIR_Human_Body_Sensing
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int pirPin = 48;

void setup() {
  Serial.begin(115200);
  pinMode(pirPin, INPUT);
  Serial.println("PIR motion detection started");
}

void loop() {
  int pirState = digitalRead(pirPin);
  if (pirState == HIGH) {
    Serial.println("Motion detected!");
  } else {
    Serial.println("No motion detected");
  }
  delay(500);
}
```

## Code Explanation

This program makes the board act like a watchdog that is only startled by "movement", barking once when someone walks by. Let us go through it block by block:

**1. Defining the pins (global definition)**

```cpp
const int pirPin = 48;
```

*   `pirPin`: stores the OUT pin number **48** in a constant, matching the silkscreen IO48 below the top digital area (GPIO means general-purpose input/output pin).
*   PIR is a pyroelectric infrared sensor; its internal element responds only to **changes** in infrared radiation, and its output is **digital**, with just two states: `HIGH` and `LOW`.
*   The module has three pins, VCC, GND, and OUT; after wiring, check against the wiring table before powering up.

**2. Initialisation Setup (setup function)**

```cpp
  Serial.begin(115200);
  pinMode(pirPin, INPUT);
  Serial.println("PIR motion detection started");
```

*   `Serial.begin(115200)`: opens the serial port at baud rate **115200**.
*   `pinMode(pirPin, INPUT)`: set to **input mode** to read the high or low level; `digitalRead` reads "changed / not changed", not a voltage value.
*   `Serial.println("PIR motion detection started")`: prints a start-up message so you can confirm the program is running.

**3. Deciding and printing (loop function)**

```cpp
  int pirState = digitalRead(pirPin);
  if (pirState == HIGH) {
    Serial.println("Motion detected!");
  } else {
    Serial.println("No motion detected");
  }
```

*   `digitalRead(pirPin)`: reads the current level into `pirState`. This is the heart of the project! When a person walks past, the two halves of the element sense heat changing one after the other and the output jumps to `HIGH`; when the person is **still** the infrared distribution is stable and the output returns to `LOW`, so a motionless person is not treated as continuously present.
*   `if (pirState == HIGH)` chooses one of two messages: high level prints "Motion detected!", otherwise it prints "No motion detected".
*   loop keeps reading, deciding, and printing, with `delay(500)` waiting half a second each round.

## Experiment Steps

1. With power off, wire according to the table: VCC to the top red V (5V), GND to black G, OUT to yellow S (IO48).
2. Plug the USB cable into the board and open the serial monitor on your computer with the baud rate set to 115200.
3. Copy the example program into the Arduino IDE and click the upload button.
4. After uploading, do not test right away - let the module sit and warm up for 30-60 seconds. During warm-up the serial monitor may keep printing `Motion detected!`, which is normal.
5. Once warm-up is done, wave your hand in front of the sensor and watch the serial output change.

## Expected Results

During the first 30-60 seconds after power-up the module is warming up, and the serial monitor may keep printing `Motion detected!` even with nobody in front of it; this is normal. Stable detection begins only after warm-up.

After uploading, the serial monitor keeps printing `No motion detected` (the screenshot shows five lines in a row). When you bring your hand near the PIR sensor the output changes to `Motion detected!` (three lines in the screenshot), and it returns to `No motion detected` once your hand moves away. The value refreshes every 500 milliseconds.

Serial Output:
![Img](../../media/arduino_serial-10.png)

## FAQ and Safety Tips

**Problem: it shows "Motion detected!" right after power-up, triggering with nobody there**
Cause: the PIR module needs a 30-60 second warm-up after power-up, during which the internal circuit is not yet stable and the output false-triggers.
Fix: power it and let it sit for 30-60 seconds before testing; if it still keeps triggering after warm-up, power off and check whether OUT goes to IO48 and VCC to red V, and keep it away from air-conditioner vents and heat sources.

**Problem: the serial monitor always shows "No motion detected", even with a hand nearby**
Cause: wrong pin wiring, or the sensor is underpowered.
Fix: check whether OUT goes to GPIO48 and VCC to red V, then restart the board after confirming the wiring.

**Problem: nothing at all appears on the serial monitor**
Cause: wrong serial baud rate, or an unstable USB connection.
Fix: set the serial monitor baud rate to 115200, unplug and replug the USB cable, and try again.

**Problem: the sensor output is unstable and jumps frequently**
Cause: drafts or heat sources near where the sensor is mounted.
Fix: place the sensor somewhere quiet and free of drafts, away from air conditioning or heating.

Safety note: the sensor VCC goes to 5V (red V in the top digital area); OUT is a 3.3V level signal.
