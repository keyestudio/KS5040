# Project 9: Ultrasonic Distance Measurement (HC-SR04)

## Overview

Use the HC-SR04 Trig/Echo timing with pulseIn to measure the echo time, convert it to distance, and display it over serial, so the number changes clearly when you move your hand closer.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Module HC-SR04 ultrasonic sensor, straight soldered header, RoHS x1 | ![Img](../../media/thumb_hc_sr04.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x4 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The HC-SR04 ultrasonic sensor is a module that measures distance. It looks like a small rectangle with four pins for power, ground, the trigger signal, and the echo signal. This sensor is common in parking radar, robot obstacle avoidance, and automatic water-level detection. Power it and send a short pulse, and it emits ultrasound and turns the echo time into distance information.

**HC-SR04 Ultrasonic Module (MD0487)**

|Item|Specification|
| --- | --- |
| Type | HC-SR04 ultrasonic distance module |
| Pin | 4 pins: VCC / Trig / Echo / GND |
| Power Supply | 5V (4.5-5.5V); at 3.3V it cannot measure distance |
| Operating Mode | Hold Trig high for 10 µs and the module sends eight 40kHz pulses itself |
| Echo | The length of the high on Echo equals the round-trip time; distance (cm) = time (us) / 58 |
| Range | 2-450cm, 0.3cm accuracy, sensing angle 15 degrees or less |
| Common Uses | Parking radar, robot obstacle avoidance, water-level detection |

> Note: VCC must go to 5V (red V in the top digital area); at 3.3V it cannot measure distance. Trig/Echo are 3.3V signal pins - do not connect them to 5V.

## How It Works

We send a 10-microsecond high pulse to the sensor through the Trig pin, and the sensor emits ultrasound. The ultrasound reflects off an object and comes back, and the Echo pin outputs a high level whose duration is the round-trip time. The board measures that high time with the pulseIn function and divides by 58 to get centimetres. Printing the distance over serial shows the object's distance changing clearly.

## Wiring Guide

Power off the board first, then connect the HC-SR04 to the header in the top digital area with four jumper wires. The idea is to have the board control triggering and echo reception through two digital pins while also supplying power and ground to the sensor.

|Component Pin|Board Area and Pin|Description|
|----------|------------------|------|
| VCC | Red V header in the top digital area | Power supply |
| Trig | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | Sends the trigger pulse |
| Echo | Yellow S header in the top digital area (silkscreen IO13, GPIO13) | Receives the echo signal |
| GND | Black G header in the top digital area | Ground |

Note that HC-SR04 VCC goes to red V, GND to black G, and the signal wires to the yellow S pins of the matching GPIO. After wiring, check once more against the table before powering up.

![Img](../../media/fritzing_09_ultrasonic.png)

## Example Code

This code makes the board measure distance continuously and print the result over serial.

```cpp
/*
 * Filename    : Project09_Ultrasonic_Distance_Measurement_HC-SR04
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int trigPin = 12;
const int echoPin = 13;

void setup() {
  Serial.begin(115200);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  float distance = duration / 58.0;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");
  delay(500);
}
```

## Code Explanation

This program "shouts" an ultrasonic pulse forward, times the round trip, and converts it to centimetres. Let us go through it block by block:

**1. Defining the pins (global definition)**

```cpp
const int trigPin = 12;
const int echoPin = 13;
```

*   `trigPin = 12`, `echoPin = 13`: the Trig trigger pin goes to GPIO12 and the Echo pin to GPIO13 (GPIO means general-purpose input/output pin). Changing pins means changing only these two lines.
*   HC-SR04 has four pins: VCC to red V, GND to black G, and the two signal wires to yellow S headers.

**2. Initialisation Setup (setup function)**

```cpp
  Serial.begin(115200);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
```

*   `pinMode(trigPin, OUTPUT)`: Trig is driven by the board, so it is set to **output mode**.
*   `pinMode(echoPin, INPUT)`: Echo is the signal the module sends back, so it is set to **input mode** for reading; `Serial.begin(115200)` opens the serial port ready to print distance.

**3. Trigger pulse (loop function)**

```cpp
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
```

*   First pull Trig `LOW` and hold for **2 microseconds**, then pull it `HIGH` for **10 microseconds**, then back to `LOW` - that makes one trigger pulse.
*   The **10 µs** high time in `delayMicroseconds(10)` is what the module requires; too short and it may not respond. On receiving it, the module emits **eight 40kHz** ultrasonic pulses.
*   The sound hits an object and reflects back, and the module pulls Echo high; the **width of that high level is the time for one round trip**.

**4. Timing and conversion (loop function)**

```cpp
  long duration = pulseIn(echoPin, HIGH);
  float distance = duration / 58.0;
```

*   `pulseIn(echoPin, HIGH)`: measures the **microseconds** that Echo stays high, that is, the round-trip time, and stores it in `duration`. This is the heart of the project!
*   Here is the derivation: the speed of sound is about **340 m/s**, or **0.034 cm/us**; Echo records the round trip, so a one-way distance needs a **division by 2**, giving 0.017 cm/us; the reciprocal 1 / 0.017 is about **58.8**, which in practice is written as `distance_cm = time_us / 58`.
*   This project uses `duration / 58.0` with 58.0 to force decimal arithmetic. The parking-radar project writes `duration * 0.034 / 2`, which is mathematically equivalent to `/58` here, because 1 / (0.034 / 2) is about 58.8.

## Experiment Steps

1. Following the wiring table, connect the HC-SR04 sensor to the ESP32S3 Pro board.
2. Copy the code into the Arduino IDE, select the correct board and port, and click Upload.
3. After uploading, open the serial monitor and set the baud rate to 115200.
4. Move your hand within 10-200 centimetres in front of the sensor and watch the serial values change.

## Expected Results

After uploading and opening the serial monitor you will see distance values refreshing continuously, in a format like `Distance: 4.62 cm` (the screenshot varies between `3.64 cm` and `23.29 cm`). Moving your hand closer makes the value smaller and moving away makes it larger, updating every half second. If the value stays at 0 or looks wrong, first check the Trig and Echo wiring.

Serial Output:
![Img](../../media/arduino_serial-09.png)

## FAQ and Safety Tips

**Problem: the distance stays at 0 on the serial monitor**
Cause: the Trig or Echo pin is wired wrong, or the sensor is underpowered.
Fix: check the yellow S header connections at IO12 and IO13 in the top digital area, confirm VCC goes to red V and GND to black G, then upload again.

**Problem: the distance value jumps around or is unstable**
Cause: an obstacle in front of the sensor, or poor pin contact.
Fix: put the sensor in an open area, move your hand slowly directly in front of it to test, and check that the jumper wires are seated firmly.

**Problem: the board does not work after uploading**
Cause: a wrong pin number, or a serial baud-rate mismatch.
Fix: confirm that `trigPin` and `echoPin` in the code map to GPIO12 and GPIO13, and set the serial monitor baud rate to 115200.

Safety note: HC-SR04 VCC must go to 5V (red V in the top digital area); at 3.3V it cannot measure distance. Trig/Echo are 3.3V signal pins - do not connect them to 5V. Do not point the sensor directly at your eyes while measuring; ultrasound is harmless to human eyes, but avoid long, close exposure.
