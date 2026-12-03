# Project 3: Buzzer & tone()

## Overview

Use a passive buzzer and the `tone()` function to generate tones of different frequencies, understand the relationship between frequency and pitch, and produce a continuous sequence of alert sounds.

## Required Components

| Component | Image |
|------|------|
| ESP32 S3 PRO Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard ×1 | ![Img](../../media/thumb_breadboard.png) |
| Passive Buzzer ×1 | ![Img](../../media/thumb_buzzer.png) |
| S8050 Transistor ×1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ Resistor ×1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ Resistor ×1 | ![Img](../../media/thumb_resistor_10k.png) |
| M-M Jumper Wire ×6 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A passive buzzer has no built-in driver circuit; it needs an externally supplied varying electrical signal to make sound. It looks like a small cylinder with two pins — usually the red lead is positive and the black lead negative. In this project's wiring, the red lead connects to 5 V and the black lead to the transistor.

This kind of buzzer is common in home doorbells, alarm clocks, and electronic toys; signals of different frequencies produce sounds of different pitches.

The wiring also uses an NPN transistor as an electronic switch: IO12 only outputs the PWM control signal, while the buzzer's 5 V operating current is switched by the transistor. The 1kΩ resistor limits base current, and the 10kΩ resistor pulls the base down to GND to prevent false turn-on at power-up.

**Passive Buzzer (24900004)**

| Item | Specification |
| --- | --- |
| Type | Passive buzzer (no internal oscillator circuit) |
| Pins | 2 pins; in this project the red lead goes to 5 V and the black lead to the transistor's collector |
| Power supply | 3.3–5 V |
| Operating mode | Sounds only when driven by a PWM square wave; a steady high level produces no sound |
| Frequency | Resonant frequency 2 kHz; a 2 kHz square wave is loudest; changing the frequency changes the pitch |
| Common uses | Alarms, alert tones, doorbells |

## Getting to Know the Transistor (NPN)

A buzzer needs a relatively large current, which the ESP32S3's GPIO output cannot supply on its own, so an NPN transistor is used to amplify the current.

![Img](../../media/img-20240826090124.png)

A transistor is a semiconductor device that controls current. It can amplify a weak signal or act as a contactless switch. An NPN transistor has three terminals: base (B), collector (C), and emitter (E). The PN junction between E and B is called the emitter junction, and the one between C and B the collector junction.

- To learn more about transistors, see [BJT Transistor Tutorial](https://www.electronics-tutorials.ws/transistor/tran_1.html)

In the figure below, the arrow points in the direction of current flow.

![Img](../../media/img-20240913133904.png)

When current flows between "BE", several times that current is allowed to flow between "CE" (amplified by the transistor); the transistor is then operating in its active region. When the current between "BE" exceeds a certain value, the current between "CE" no longer increases; the transistor is then in saturation.

Below is an NPN transistor:

![Img](../../media/img-20240826084842_npn.png)

**In this kit, the NPN transistor model is 8050.** It is commonly used as a switch in digital circuits. Since a microcontroller's output current capability is weak, a transistor is ideal for amplifying current to drive high-current components.

NPN transistor driving a buzzer: when the GPIO outputs a high level, current flows through the 1kΩ resistor and the transistor turns on, making the buzzer sound; when the GPIO outputs a low level, the 10kΩ resistor pulls the base down to GND, no current flows through the 1kΩ resistor, the transistor stays off, and the buzzer is silent.

![Img](../../media/img-20240826084922_npn.png)

R2 (10kΩ) in the figure pulls the transistor base down to GND to prevent false turn-on at power-up.

- [S8050 transistor datasheet](https://datasheet4u.com/datasheet-pdf/WeitronTechnology/S8050/pdf.php?id=576670)

## How It Works

A passive buzzer makes sound by vibrating a diaphragm. When the board outputs rapidly changing high and low levels (a PWM signal) from a digital pin, the diaphragm is set vibrating.

`tone()` makes IO12 output a PWM signal, which first goes through a 1kΩ resistor to the transistor's base. As the transistor switches on and off, the buzzer connected between 5 V and the transistor vibrates and sounds. The 10kΩ resistor pulls the base down to GND so the transistor is reliably off when there is no signal.

A higher frequency gives a higher-pitched sound and a lower frequency a deeper one, much like changing your lip shape when whistling.

## Wiring Guide

Disconnect power from the board first, then insert the components as shown. The buzzer is not connected directly to an IO pin: IO12 controls the transistor through a 1kΩ resistor, and the transistor switches the buzzer's 5 V circuit. A 10kΩ resistor between the transistor's base and GND provides the pull-down.

| Component / node | Board or power supply | Description |
|---------|------------------|------|
| IO12 → 1kΩ resistor → transistor base | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | PWM control signal, current-limited by 1kΩ |
| Transistor base → 10kΩ resistor → GND | Black G | Base pull-down to prevent false turn-on |
| Transistor emitter | Black G | Ground |
| Buzzer red lead | POWER area V (5 V) | Operating current supplied by 5 V |
| Buzzer black lead → transistor collector | — | Switched by the transistor |

Once wired, check that 5 V, GND, and IO12 are all correct before powering the board.

![Img](../../media/fritzing_03_passive_buzzer.png)

## Example Code

This code makes the buzzer sound at 1000 Hz for half a second, then at 2000 Hz for half a second, repeating, while printing the current frequency to the serial monitor.

```cpp
/*
 * Filename    : Project03_Buzzer_and_tone
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int buzzerPin = 12;

void setup() {
  Serial.begin(115200);
  pinMode(buzzerPin, OUTPUT);
  Serial.println("Buzzer tone test started");
}

void loop() {
  Serial.println("Playing 1000 Hz");
  tone(buzzerPin, 1000, 500);
  delay(1000);
  Serial.println("Playing 2000 Hz");
  tone(buzzerPin, 2000, 500);
  delay(1000);
}
```

## Code Explanation

This program makes the buzzer alternate between low and high tones. Let's look at it block by block:

**1. Define the Pin (Global Definitions)**

```cpp
const int buzzerPin = 12;
```

* `buzzerPin`: stores the control pin number **12** in a constant, corresponding to GPIO12 (general-purpose input/output). To change pins, edit only this line.
* GPIO12 outputs a PWM control signal that first passes through a 1kΩ resistor to the transistor's base; the buzzer's 5 V current is switched by the transistor, not supplied directly by GPIO12.
* The 10kΩ resistor pulls the base down to GND so the transistor stays off without a signal. The number of vibrations per second determines the pitch; a faster square wave gives a higher sound.

**2. Initialisation (setup Function)**

```cpp
  Serial.begin(115200);
  pinMode(buzzerPin, OUTPUT);
  Serial.println("Buzzer tone test started");
```

* `Serial.begin(115200)` opens the serial port at **115200** baud, so running information can be viewed in the serial monitor.
* `pinMode(buzzerPin, OUTPUT)` sets the pin to **output mode** so it can send the square wave that drives the diaphragm.
* `setup` runs only once and handles this kind of one-time configuration.

**3. Two-Tone Loop (loop Function)**

```cpp
  Serial.println("Playing 1000 Hz");
  tone(buzzerPin, 1000, 500);
  delay(1000);
  Serial.println("Playing 2000 Hz");
  tone(buzzerPin, 2000, 500);
  delay(1000);
```

* `Serial.println("Playing 1000 Hz")` prints the current frequency to the serial port before sounding, so you can match what you hear.
* `tone(buzzerPin, 1000, 500)`: the three arguments are pin, frequency, and duration. This is the heart of the project! It makes the pin automatically output a **1000 Hz** square wave, vibrating the diaphragm 1000 times per second, and stops automatically after **500 ms**.
* `Hz (hertz)` is the unit of frequency: a higher value means faster vibration and a higher pitch, a lower value a deeper sound. The `duration` argument is in milliseconds.
* `tone(buzzerPin, 2000, 500)` changes to **2000 Hz** for the same half-second, sounding noticeably higher.
* `delay(1000)` blocks for 1 second, but `tone(pin, freq, duration)` with a duration is **non-blocking** — the low tone sounds from t=0 to 500 ms and then stops on its own, while the delay blocks until t=1000 ms before starting the high tone, so there is actually 0.5 s of silence between the two sounds. If you use the form without a duration, the sound continues and you must call `noTone()` to turn it off explicitly.

## Experiment Steps

1. Disconnect power, then insert the transistor, 1kΩ and 10kΩ resistors, and buzzer into the breadboard as shown.
2. Connect IO12 through the 1kΩ resistor to the transistor's base, then connect the 10kΩ resistor from the base to GND, and connect the transistor's emitter to GND as well.
3. Connect the buzzer's red lead to POWER area V (5 V) and its black lead to the transistor's collector; do not connect 5 V or the buzzer directly to IO12.
4. Connect the board to the computer with a USB cable and open Arduino IDE.
5. Copy in the example code, select the correct board and port, and click Upload.
6. Open the serial monitor at 115200 baud and compare the printed frequencies with the pitches you hear.
Check that every connection is firm after each step to avoid silence caused by a loose wire.

## Expected Results

After uploading, you will hear the buzzer alternate in 0.5-second segments: the 1000 Hz low tone sounds for 0.5 s, silence for 0.5 s, then the 2000 Hz high tone sounds for 0.5 s, silence for 0.5 s, and the cycle repeats. There are actually only 0.5 s between the two sounds (because `tone()` with a duration stops itself after 0.5 s, and the remaining 0.5 s of `delay(1000)` is the silence). The sound is clear and stable, with no random noise. Meanwhile the serial monitor first shows `Buzzer tone test started`, then prints `Playing 1000 Hz` and `Playing 2000 Hz` in alternation each round, matching the pitches you hear. If there is no sound, first check the wiring, then confirm the program was uploaded successfully.

Serial output:

![Img](../../media/arduino_serial-03.png)

## FAQ and Safety Tips

**Problem: The buzzer makes no sound at all**

Cause: the control line, 5 V, or GND is connected incorrectly, or the program was not uploaded successfully.

Solution: check IO12, POWER area V, and the black G; confirm the 1kΩ is between IO12 and the transistor's base and the 10kΩ is between the base and GND, then re-upload the program.

**Problem: The sound is very quiet or intermittent**

Cause: insufficient current at the transistor's control terminal, or a loose connection.

Solution: confirm the 1kΩ and 10kΩ are not swapped, the buzzer's red lead connects to 5 V rather than 3V3, and reseat the jumper wires firmly.

**Problem: The sound frequency is wrong**

Cause: incorrect `tone()` arguments.

Solution: check that the frequency numbers in the code are correct and re-upload to test.

Safety note: disconnect power before wiring or rewiring. Never connect 5 V directly to IO12, and do not short the buzzer's two terminals.
