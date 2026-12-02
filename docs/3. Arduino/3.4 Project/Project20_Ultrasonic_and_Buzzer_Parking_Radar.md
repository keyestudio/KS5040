# Project 20: Ultrasonic & Buzzer Parking Radar

## Overview

Measure distance with an HC-SR04 and control a buzzer in stages by distance: it starts alarming within 30 centimetres, gets more urgent as you approach, and turns into a continuous tone within 5 centimetres.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Module HC-SR04 ultrasonic sensor x1 | ![Img](../../media/thumb_hc_sr04.png) |
| Buzzer, passive, 12*8.5MM, 5V, 2K x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ resistor x1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ resistor x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL x10 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The HC-SR04 ultrasonic sensor is a module that measures distance with four pins: VCC for power, GND for ground, Trig for sending the ultrasonic signal, and Echo for receiving the echo, much like a bat probing for obstacles with sound.
A passive buzzer is a component that makes sound and needs a signal at a given frequency to do so. In this project it is driven from IO11 through a 1kΩ resistor and a transistor: the red wire goes to 5V, the blue wire to the transistor collector, and the transistor switches it. Its **pitch** is set by the signal frequency, while **when it sounds, how long, and how long it pauses** are controlled by the program - this project makes the beeping urgent by changing "how long it pauses".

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

**Passive Buzzer (24900004)**

|Item|Specification|
| --- | --- |
| Type | Passive buzzer (no internal oscillator circuit) |
| Pin | 2 pins: positive (red wire) to 5V, negative (blue wire) to ground through the transistor |
|Power Supply| 3.3~5V |
| Operating Mode | Must be fed a square wave by the board to sound; a steady high level does nothing |
| Frequency | Resonance at 2kHz, loudest with a 2kHz square wave, and changing the frequency changes the pitch |
| Common Uses | Alarms, prompts, doorbells |

## How It Works

The ultrasonic module sends a burst of ultrasound from Trig, an object reflects it and Echo catches it, and the board works out the distance from the round-trip time.

The alarm rule has three stages: **silent at 30 centimetres and above** (the code tests strictly `< 30`, so exactly 30 is silent too); between **5 and 30 centimetres (30 excluded)** each beep is followed by a pause that shortens linearly with distance - at about 30 centimetres (say 29) the pause is about 386 milliseconds (roughly twice a second), and at 10 centimetres only 128 milliseconds (about 5.6 times a second), more urgent the closer it gets; **within 5 centimetres** the pause disappears and it sounds continuously, the final warning that a collision is imminent.

"How long to pause" uses `map()` to convert 5-30 centimetres linearly into 60-400 milliseconds: one function replaces a string of `if`s, and changing the alarm distances means changing four numbers. The program cycles "beep -> pause -> measure again", so the closer it is, the shorter the cycle and the faster the distance refresh.

![Img](../../media/diagram_20_radar.png)

## Wiring Guide

Power off the board first, connect the ultrasonic sensor to the breadboard with jumper wires and to the top digital area of the board; the buzzer red wire goes to 5V in the POWER area, and the blue wire goes through the transistor to IO11 in the top digital area.
Connect the pins as in the table below:

|Component Pin|Board Pin|Description|
|----------|------------|------|
| Ultrasonic VCC | Top digital area red V header | Power supply |
| Ultrasonic GND | Black G header in the top digital area | Ground |
| Ultrasonic Trig | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | Sends the ultrasonic signal |
| Ultrasonic Echo | Yellow S header in the top digital area (silkscreen IO13, GPIO13) | Receives the echo signal |
| Transistor base (through a 1kΩ resistor) | Top digital area yellow S header (silkscreen IO11, GPIO11) | PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Black G header in the top digital area | Base pull-down, prevents false triggering |
| Transistor emitter | Black G header in the top digital area | Ground |
| Buzzer red wire | V in the POWER area (5V) | 5V supplies the operating current |
| Buzzer blue wire -> transistor collector | - | Switched on and off by the transistor |

Note that the ultrasonic sensor's four pins must not be reversed, the buzzer red wire goes to 5V and the blue wire to the transistor, and the transistor's three legs must not be reversed. After wiring, check once more against the table before powering up.

![Img](../../media/fritzing_20_ultrasonic_buzzer.png)

## Example Code

This code makes the board measure distance continuously and control the buzzer in three stages by distance: silent at 30 centimetres and above, more urgent between 5 and 30 centimetres (30 excluded), and continuous within 5 centimetres.

```cpp
/*
 * Filename    : Project20_Ultrasonic_and_Buzzer_Parking_Radar
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int trigPin = 12;
const int echoPin = 13;
const int buzzerPin = 11;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;

  if (distance > 0 && distance < 30) {
    if (distance <= 5) {
      tone(buzzerPin, 2000);
      delay(80);
    } else {
      tone(buzzerPin, 2000);
      delay(50);
      noTone(buzzerPin);
      delay(map(distance, 5, 30, 60, 400));
    }
  } else {
    noTone(buzzerPin);
    delay(100);
  }
}
```

## Code Explanation

This program is like a little bat that beeps: it calls out, listens for the echo, works out how far the obstacle is, and beeps faster the closer it gets. Let us go through it block by block:

**1. Pins and constants (global definition)**

```cpp
const int trigPin = 12;
const int echoPin = 13;
const int buzzerPin = 11;
```

*   `trigPin = 12`: the ultrasonic Trig pin goes to silkscreen IO12 and is responsible for "calling out"; GPIO (general-purpose input/output pin) is what these programmable pins on the board are.
*   `echoPin = 13`: the Echo pin goes to IO13 and only listens for the echo; each GPIO does one job, so do not share it with another component.
*   `buzzerPin = 11`: IO11 goes through a 1kΩ resistor to the transistor base; the buzzer red wire goes to 5V and the blue wire to the transistor collector. All three are fixed with `const int`, so moving a wire means changing only this one place.

**2. Initialisation Setup (setup function)**

```cpp
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
```

*   `pinMode(trigPin, OUTPUT)`: Trig is set to **output** so it can actively raise the level and send a pulse.
*   `pinMode(echoPin, INPUT)`: Echo is set to **input**, ready to time how long the echo's high level lasts.
*   `pinMode(buzzerPin, OUTPUT)`: IO11 is set to output to drive the transistor and so switch the buzzer; `setup()` runs once at start-up, which is like getting into position first.

**3. Sending the pulse, timing, and converting (loop function)**

```cpp
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;
```

*   `digitalWrite(trigPin, HIGH)` with `delayMicroseconds(10)`: gives Trig a **10 microsecond** high "call" and then pulls it low, with `delayMicroseconds(2)` before it holding the low level steady.
*   `pulseIn(echoPin, HIGH)`: counts the microseconds `duration` that Echo stays high, which records the **round-trip time** of the sound.
*   `duration * 0.034 / 2`: this is the heart of the project! The speed of sound is about **340 metres per second**, that is **0.034 centimetres per microsecond**; multiply by the round-trip time and divide by **2** to get one-way centimetres.

The ultrasonic ranging experiment writes `time_us / 58`, which is mathematically equivalent: 0.034 / 2 = 0.017, and 1 / 0.017 is about 58.8.

**4. Three-stage alarm (loop function)**

```cpp
  if (distance > 0 && distance < 30) {
    if (distance <= 5) {
      tone(buzzerPin, 2000);
      delay(80);
    } else {
      tone(buzzerPin, 2000);
      delay(50);
      noTone(buzzerPin);
      delay(map(distance, 5, 30, 60, 400));
    }
  } else {
    noTone(buzzerPin);
    delay(100);
  }
```

*   The outer `distance > 0 && distance < 30`: **30 centimetres or more, or an invalid reading**, takes the `else` branch and stays silent, with `distance > 0` specifically filtering out the 0 that `pulseIn` returns on timeout.
*   The inner `distance <= 5`: **within 5 centimetres** it only calls `tone()` and never `noTone()`, so the sound is unbroken - the last long tone of a parking radar.
*   The middle stage is the "more urgent up close" one: `tone()` for **50 milliseconds**, `noTone()` to switch off, then `delay()` for a pause; how long that pause is comes from `map()` by distance, so **the closer it is the shorter the pause and the more urgent it sounds**.
*   The sounding time is fixed at 50 milliseconds and only the pause changes, so the whole rhythm is set by distance and never varies on its own.

**5. Mapping the delay with map() (loop function)**

```cpp
      delay(map(distance, 5, 30, 60, 400));
```

*   `map(value, fromLow, fromHigh, toLow, toHigh)` is Arduino's built-in **linear mapping** function, so you need not write the proportion yourself.
*   Here it means: distance **5 centimetres -> 60 millisecond pause**, distance **about 30 centimetres (say 29) -> about 386 millisecond pause**, blending proportionally in between, for example about 264 milliseconds at 20 centimetres and about 128 milliseconds at 10.
*   So the whole cycle is 50 milliseconds of sound plus the pause, shrinking from about **436 milliseconds per beep** near 30 centimetres to **123 milliseconds** at 6 centimetres - nearly a 4 times difference, so the ear can tell the distance at once.
*   `map()` **does not clamp**, and values outside 5-30 keep extrapolating (30 centimetres would compute to more than 400), so the outer `distance < 30` test must catch it first.

## Experiment Steps

1. Per the wiring table, connect the ultrasonic sensor and buzzer to the top digital area of the board.
2. Connect the ESP32S3 Pro board to the computer with the USB cable, open the Arduino IDE, and select the right board and port.
3. Copy the whole example program in and click the upload button.
4. After uploading, hold a book or your palm at **about 30 centimetres (say 29), then 20, then 10 centimetres**, listen to how the beeping speeds up, and note roughly how many beeps per second you hear.
5. Move closer to **within 5 centimetres** and confirm the sound becomes a continuous tone.
6. Move the object slowly away and confirm the buzzer stops once it reaches 30 centimetres or more.

## Expected Results

After uploading, at about 30 centimetres (say 29) it beeps roughly twice a second, at 20 centimetres about three times, and at 10 centimetres about 5-6 times, more urgent the closer you get; within 5 centimetres the sound stops breaking and becomes one long tone. Move the object back to 30 centimetres or more and the buzzer falls silent at once. The whole process feels like the "slow, fast, continuous" three-stage warning of a real parking radar.

Demo Result:
![Img](../../media/project20_result.gif)

## FAQ and Safety Tips

**Problem: the buzzer never sounds**
Cause: wrong pins, a distance that stays at 30 centimetres or more, or Echo not connected - `pulseIn` times out and returns 0, `distance=0` is filtered out by `distance > 0`, and the else branch stays silent
Fix: check whether IO11 is connected correctly and bring your hand close to the sensor to test; first check whether the Echo jumper wire on IO13 is seated (with Echo disconnected it stays silent rather than sounding continuously)

**Problem: the buzzer sounds continuously and will not stop**
Cause: the object is within 5 centimetres, so the program is in the continuous stage
Fix: move the object back to around 20 centimetres and confirm it leaves the continuous stage; if it still will not stop when moved away, check the wiring and whether the program was rewritten correctly

**Problem: the distance reading is inaccurate or jumps wildly**
Cause: interference in front of the ultrasonic sensor, or loose wiring
Fix: clear obstacles in front of it and reseat the jumper wires
