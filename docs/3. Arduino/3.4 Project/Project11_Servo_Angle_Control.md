# Project 11: Servo Angle Control

## Overview

Use the Servo library to output PWM and drive a 9G servo to a given angle, understand how pulse width maps to angle, and make the servo arm sweep back and forth between angles.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `ESP32Servo.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32 S3 PRO Board ×1| ![Img](../../media/thumb_dev_board.png) |
| 9G Servo x1 | ![Img](../../media/thumb_servo_9g.png) |

## Getting to Know the Components

The Keyestudio 9G servo is a motor module that turns to a precise angle. It looks like a small box with a cross-shaped arm and three wires for power, ground, and the control signal. This kind of servo is common in robot joints, automatic locks, and pan-tilt mounts. Give it the right pulse signal and it stops at the angle you ask for.

**9G Servo (KS0209)**

|Item|Specification|
| --- | --- |
| Type | 9G micro servo (small motor + reduction gears + potentiometer + control chip) |
| Pin | 3 wires: brown = GND, red = VCC, orange = signal |
| Power Supply | 4.8-6V. A single unloaded 9G servo can be plugged into the board's red V (5 V) for a demo; with a load, at stall, or during long runs, use an external supply and connect the grounds together. |
| Operating Mode | 50Hz PWM (20ms period); pulse width sets the angle |
| Angle | 500 µs to 0 degrees, 2500 µs to 180 degrees |
| Current | About 200mA unloaded, 600-750mA when stalled |
| Common Uses | Pan-tilt mounts, robot joints, automatic doors |

> Note: this 9G servo (same class as the SG90) actually travels **0-180 degrees**, matching a pulse width of **500-2500 µs**, which agrees with the library default used by `attach()` in the program below. It is normal for an individual servo not to quite reach the extremes.

## How It Works

A servo decides its angle from the width of the pulse it receives: a wider pulse means a larger angle. We use the Servo library to make the board send these pulses at a fixed rate, with 0 degrees as a short pulse and 180 degrees as a long pulse. The board updates the pulse width every so often, and the servo slowly moves to the new position. The serial port can print the current angle so you can watch it.

## Wiring Guide

Power off the board first, then plug the servo's own three-wire connector straight into the S/V/G header in the top digital area; no jumper wires are needed. The idea is to have the board send the control signal on one digital pin while also supplying power and ground to the servo.

| Component Pin | Board area and header | Description |
|---------|------------------|------|
| Servo signal wire (usually orange or white) | Yellow S header below the top digital area (silkscreen IO12, GPIO12) | Sends the angle control pulse |
| Servo power wire (red) | Red V header in the top digital area | Connect to 5V |
| Servo ground wire (black or brown) | Black G header in the top digital area | Ground |

The three servo wires are usually brown, red, and orange; reversing the power will damage it. After wiring, check the polarity before powering up.

![Img](../../media/fritzing_11_servo.png)

## Example Code

This code makes the servo turn from 0 to 180 degrees and back again, over and over.

```cpp
/*
 * Filename    : Project11_Servo_Angle_Control
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <ESP32Servo.h>

Servo myServo;
int servoPin = 12;

void setup() {
  Serial.begin(115200);
  myServo.attach(servoPin);
}

void loop() {
  for (int angle = 0; angle <= 180; angle += 10) {
    myServo.write(angle);
    Serial.print("Current angle: ");
    Serial.println(angle);
    delay(500);
  }
  for (int angle = 180; angle >= 0; angle -= 10) {
    myServo.write(angle);
    Serial.print("Current angle: ");
    Serial.println(angle);
    delay(500);
  }
}
```

## Code Explanation

This program is like calling out the hours to the servo: the arm steps from 0 degrees to 180 degrees, then slowly swings back to 0, again and again. Let us go through it block by block:

**1. Servo object and control pin (global definition)**

```cpp
Servo myServo;
int servoPin = 12;
```

*   `Servo myServo;`: creates a servo object called `myServo` using the library's `Servo` type; from then on every angle change goes through it. The very first line `#include <ESP32Servo.h>` is what brings in the servo library - without it the types and functions below are unknown.
*   `int servoPin = 12;`: records which pin carries the control signal as the variable **12**. If you move the plug later, change only this number instead of hunting through the program.

**2. Binding the pin (setup function)**

```cpp
void setup() {
  Serial.begin(115200);
  myServo.attach(servoPin);
}
```

*   `Serial.begin(115200)`: opens serial communication with the baud rate set to **115200**, so the serial monitor on the computer can receive the angle values from the board. Both sides must use the same setting.
*   `myServo.attach(servoPin)`: formally binds the servo object to **GPIO12** (GPIO stands for general-purpose input/output pin). From then on this pin sends control pulses at a fixed rhythm. This is the heart of the project! When `attach()` is called without a pulse range, the library defaults to **500-2500 µs** for **0-180 degrees**, exactly matching the parameter table above.

**3. Sweeping the angle back and forth (loop function)**

```cpp
  for (int angle = 0; angle <= 180; angle += 10) {
    myServo.write(angle);
    Serial.print("Current angle: ");
    Serial.println(angle);
    delay(500);
  }
```

*   `for (int angle = 0; angle <= 180; angle += 10)`: starts the angle at **0**, adds **10** each time until it reaches **180**; the reverse loop right after counts back down from 180 to 0, so the arm swings both ways.
*   `myServo.write(angle)`: just tell it the target angle and the library converts it into a pulse of the right width and sends it out. We never compute the timing ourselves - that is the best part of using a library.
*   `Serial.print("Current angle: ")` and `Serial.println(angle)`: print the current degree value to the serial port, so the numbers on screen line up with the arm in your hand.
*   `delay(500)`: waits half a second after each angle command, giving the servo time to reach position. If this value is too small the arm cannot keep up with the commands and appears to jitter.

## Experiment Steps

1. Following the wiring table, plug the servo's three-wire connector straight into the S/V/G header in the top digital area.
2. Open the Arduino IDE, select the ESP32S3 Pro board and the matching port.
3. Copy the example program in, paste it, and click Upload.
4. After uploading, open the serial monitor and set the baud rate to 115200.
5. Watch whether the servo arm starts to turn, and read the angle values printed over serial.

## Expected Results

After uploading, the servo arm turns according to the angles printed over serial; in the screenshot `Current angle:` counts down from `100` to `40` (`100`, `90`, `80`, `70`, `60`, `50`, `40`), one step every 0.5 seconds. If you touch the arm lightly you can feel it holding its angle. (Note: the angle sequence in the figures below is a measured example; the actual angles and timing follow the code.)

Demo Result:

![Img](../../media/project11_result.gif)

Serial Output:

![Img](../../media/arduino_serial-11.png)

## FAQ and Safety Tips

**Problem: the servo does not turn at all**

Cause: the power wires are reversed, or the signal wire is not seated.

Solution: power off and check that the three wire colours match red V, black G, and yellow S, then push the connector in firmly.

**Problem: the servo jitters or makes a strange noise**

Cause: unstable supply voltage, or a pulse interval that is too short.

Solution: raise the delay to 1000 milliseconds, or confirm the V header outputs 5V.

**Problem: no angle values on the serial monitor**

Cause: wrong baud rate, or `Serial.begin` missing.

Solution: set the serial monitor baud rate to 115200 and confirm the code contains `Serial.begin`.

Safety note: do not force the arm by hand while the servo is powered, or you may strip the gears. A single unloaded 9G servo can be plugged into the board's red V (5 V) for a demo; with a load, at stall, or during long runs, use an external supply and connect the grounds together.
