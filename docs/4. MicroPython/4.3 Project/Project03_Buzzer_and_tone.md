# Project 3: Buzzer & tone()

## Overview

Use PWM on the ESP32S3 Pro to drive a passive buzzer, sound two alternating tones, and learn how frequency maps to pitch.

## Required Components

|Component|Image|
|------|------|
| ESP32 S3 PRO Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Passive Buzzer x1 | ![Img](../../media/thumb_buzzer.png) |
| S8050 Transistor x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ Resistor x1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ Resistor x1 | ![Img](../../media/thumb_resistor_10k.png) |
| M-M Jumper Wire x6 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A passive buzzer is a component that needs an external signal to make sound. Inside are an electromagnet and a diaphragm, and when a changing current flows the diaphragm vibrates and produces sound. This project uses that kind of passive buzzer; it has two pins, usually red for positive and black for negative.
The wiring also adds an NPN transistor as an electronic switch: IO12 outputs only the PWM control signal, while the buzzer's 5V operating current is switched by the transistor. The 1kΩ resistor limits the base current, and the 10kΩ resistor pulls the base down to GND so it cannot false-trigger at power-up.

## Meet the NPN Transistor

The buzzer needs a fairly large current, which the ESP32S3 GPIO cannot supply, so an NPN transistor is used to amplify the current.

![Img](../../media/img-20240826090124.png)

A transistor is a semiconductor device that controls current. It can amplify weak signals and also act as a non-contact switch. An NPN transistor has three electrodes: base (B), collector (C), and emitter (E). The PN junction between E and B is called the "emitter junction", and the one between C and B is called the "collector junction".

- To learn more about transistors, see: [BJT Transistor Tutorial](https://www.electronics-tutorials.ws/transistor/tran_1.html)

As shown in the figure below, the arrow points in the direction of current flow.

![Img](../../media/img-20240913133904.png)

When current flows between "BE", several times that current is allowed to flow between "CE" (amplified by the transistor), and the transistor works in the active region; when the current between "BE" exceeds a certain value, the current between "CE" stops increasing and the transistor works in the saturation region.

Below is an NPN transistor:

![Img](../../media/img-20240826084842_npn.png)

**In this kit the NPN transistor is the 8050.** It is commonly used as a switch in digital circuits. Because a microcontroller can supply only a weak output current, a transistor is the ideal choice for amplifying current and driving high-current components.

Driving a buzzer with an NPN transistor: when the GPIO outputs high, current flows through the 1kΩ resistor, the transistor conducts, and the buzzer sounds; when the GPIO outputs low, the 10kΩ resistor pulls the base down to GND, no current flows through the 1kΩ resistor, the transistor does not conduct, and the buzzer is silent.

![Img](../../media/img-20240826084922_npn.png)

R2 (10kΩ) in the figure pulls the transistor base down to GND to prevent false turn-on at power-up.

- [S8050 transistor datasheet](https://datasheet4u.com/datasheet-pdf/WeitronTechnology/S8050/pdf.php?id=576670)

## How It Works

A passive buzzer has no driver circuit of its own and needs a changing electrical signal from the board to vibrate and sound. We drive it with a PWM signal (a pulse that switches rapidly); the frequency sets the pitch and the duty cycle affects the volume.
In this project the PWM signal from IO12 goes through the 1kΩ resistor to the transistor base, and as the transistor switches on and off the buzzer between 5V and the transistor vibrates with it; the 10kΩ resistor pulls the base down to GND so the transistor stays reliably off when there is no signal. The two frequencies 1000Hz and 2000Hz sound clearly different to the ear, and alternating them is like the two-tone chime of a doorbell.

![Img](../../media/thumb_buzzer.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The buzzer does not connect to the IO pin directly: IO12 controls the transistor through a 1kΩ resistor, and the transistor in turn switches the buzzer's 5V path; the 10kΩ resistor sits between the transistor base and GND as a pull-down.

| Component / Node | Board or supply | Description |
|---------|------------------|------|
| IO12 → 1kΩ resistor → transistor base | Yellow S header in the top digital area (silkscreen IO12, GPIO12) | PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base → 10kΩ resistor → GND | Black G | Base pull-down, prevents false triggering |
| Transistor emitter | Black G | Ground |
| Buzzer red wire | V in the POWER area (5V) | 5V supplies the operating current |
| Buzzer black wire → transistor collector | - | Switched on and off by the transistor |

Note that you must not connect 5V or the buzzer directly to IO12, and must not short the two buzzer terminals; push the jumper wires in firmly to avoid poor contact. Check the wiring once more before powering up.

![Img](../../media/fritzing_03_passive_buzzer.png)

## Example Code

This code makes the buzzer sound two alternating tones at 1000Hz and 2000Hz while printing the frequency being played over serial.

```python
# Filename    : Project03_Buzzer_and_tone
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

buzzer = PWM(Pin(12))

print("Buzzer tone test started")
while True:
    print("Playing 1000 Hz")
    buzzer.freq(1000)
    buzzer.duty(512)
    time.sleep(0.5)
    buzzer.duty(0)
    time.sleep(1)

    print("Playing 2000 Hz")
    buzzer.freq(2000)
    buzzer.duty(512)
    time.sleep(0.5)
    buzzer.duty(0)
    time.sleep(1)
```

## Code Explanation

This program drives the buzzer with a PWM square wave, alternating between 1000Hz and 2000Hz. Let us go through it block by block:

**1. Creating the PWM object (choosing the pin)**

```python
buzzer = PWM(Pin(12))
print("Buzzer tone test started")
```

*   `PWM(Pin(12))` sets **IO12** as the PWM output; a passive buzzer needs a square wave to sound.
*   IO12 goes through the 1kΩ resistor to the transistor base first, and the 10kΩ resistor pulls the base down to GND; the transistor switches the buzzer's 5V path, so the GPIO never drives the load directly. To change the control pin, edit only the line above.
*   `print(...)` prints a start-up message on the serial port (the Shell area of Thonny).

**2. Alternating tones (main loop)**

```python
    print("Playing 1000 Hz")
    buzzer.freq(1000)
    buzzer.duty(512)
    time.sleep(0.5)
    buzzer.duty(0)
    time.sleep(1)

    print("Playing 2000 Hz")
    buzzer.freq(2000)
    buzzer.duty(512)
    time.sleep(0.5)
    buzzer.duty(0)
    time.sleep(1)
```

*   `print("Playing 1000 Hz")` prints the current frequency before sounding, so you can compare it with the pitch you hear.
*   `freq(2000)` is sharper, and `duty(512)` at about 50% is the loudest.
*   Each tone sounds for **0.5 seconds** with **1 second** of silence, alternating between the two pitches.
*   `duty(0)` stops the oscillation rather than making it quiet; adjust volume within **100-512**. The loop has no exit.

## Experiment Steps

1. Disconnect the power and per the diagram plug the transistor, the 1kΩ and 10kΩ resistors, and the buzzer into the breadboard.
2. Connect IO12 through the 1kΩ resistor to the transistor base, then connect the 10kΩ resistor from the base to GND, and the transistor emitter to GND as well.
3. Connect the buzzer red wire to V in the POWER area (5V) and the black wire to the transistor collector; do not connect 5V or the buzzer directly to IO12.
4. Connect the board to the computer with the USB cable and open Thonny or a similar MicroPython tool.
5. Create a new file, copy the whole example program into it, save it as main.py, and upload it to the board.
6. Click the run button and listen for the buzzer alternating between 1000Hz and 2000Hz, each tone lasting 0.5 seconds; meanwhile check that the frequency printed in the Shell area matches the sound.

Pause after each step and look for anything unusual before moving on.

## Expected Results

After uploading, the buzzer alternates between two pitches: 1000Hz for 0.5 seconds, silence for 1 second, then 2000Hz for 0.5 seconds, silence for 1 second, and so on endlessly. The two sounds are clearly different in height, like a two-tone doorbell. Meanwhile the Shell area at the bottom of Thonny first prints `Buzzer tone test started`, then alternately prints `Playing 1000 Hz` and `Playing 2000 Hz`, matching the pitch you hear. If there is no sound, first check whether the IO12, 5V, GND, and transistor connections are loose or wrong.

Serial Output:

![Img](../../media/mp_serial-03.png)

## FAQ and Safety Tips

**Problem: the buzzer makes no sound at all**

Cause: the control line, 5V, or GND is wired wrong, or the PWM parameters are wrong.

Solution: check that IO12, V in the POWER area, and black G are connected correctly, confirm the 1kΩ resistor sits between IO12 and the transistor base and the 10kΩ resistor between the base and GND, then confirm `freq` and `duty` are set and upload the program again.

**Problem: the sound is intermittent or very weak**

Cause: insufficient current at the transistor control input, loose wiring, or too low a duty cycle.

Solution: confirm the 1kΩ and 10kΩ resistors are not swapped, that the buzzer red wire goes to 5V rather than 3V3, reseat the wires, and raise `duty` above 512 to test.

Safety note: power off before wiring or rewiring to prevent a short from damaging the board; do not connect 5V directly to IO12; disconnect the power after the experiment so nothing heats up from long energising.
