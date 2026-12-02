# Project 6: Analog Input & Photoresistor

## Overview

First use a potentiometer to get familiar with voltage dividers and how analogRead readings change, then switch to a voltage divider made of a photoresistor and a 10kΩ resistor to detect ambient light, with the serial monitor showing the light intensity in real time.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board Keyestudio ESP32 S3 PRO ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard type 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Trimmer potentiometer 3386 MU 103, 3-pin inline, 10kΩ ×1 | ![Img](../../media/thumb_potentiometer.png) |
| Photoresistor 5516 ×1 | ![Img](../../media/thumb_ldr.png) |
| Resistor metal film colour-band 10kΩ ×1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wires male-to-male 20CM/40P ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

*   **Trimmer potentiometer (3386, 10kΩ)**: three pins in a row, the **middle one is the wiper**. The two ends connect to 3V3 and G, and the wiper outputs a continuously adjustable voltage between 0 and 3.3V — like a "voltage divider resistor you turn by hand".
*   **Photoresistor (5516)**: a component whose resistance changes with light. **The brighter the light, the lower the resistance; the dimmer the light, the higher the resistance**. It has no polarity and can be inserted either way. Widely used in automatic lighting, night lights, and light-controlled switches.
*   **10kΩ resistor**: paired with the photoresistor to form a "voltage divider circuit", converting a change in resistance into a change in voltage.

**3386 Trimmer Potentiometer 10kΩ (22100007)**

|Item|Specification|
| --- | --- |
|Type| 3386 single-turn trimmer potentiometer |
|Resistance| 10kΩ (marked 103) |
|Pin| 3 pins inline, middle is the wiper |
|Connection| Ends to 3V3 and G, wiper outputs 0~3.3V |
|Common Uses| Dimming, volume adjustment, threshold adjustment |

**5516 Photoresistor (22900047)**

|Item|Specification|
| --- | --- |
|Type| Photoresistor GL5516 |
|Polarity| No polarity, either end can be inserted |
| Characteristic | Resistance decreases with stronger light, increases with weaker light |
| Light resistance | 5~10kΩ (10Lux) |
| Dark resistance | 0.5MΩ (0Lux) |
|Connection| In series with a 10kΩ resistor as a voltage divider, midpoint to analog input to read voltage |

**Metal Film Resistor 10kΩ (24200176)**

|Item|Specification|
| --- | --- |
|Type| Metal film colour-band resistor |
|Resistance| 10kΩ |
|Power / Tolerance| 1/4W, ±1% |
|Polarity|Non-polarized|
|Common Uses| DHT11 data line pull-up; in series with a photoresistor as a voltage divider |
|Mounting| Through-hole / breadboard |

## How It Works

Start with a potentiometer as a voltage-divider warm-up: connect the two ends to 3.3V and GND and the wiper to IO2; turning the knob shows the `analogRead` value changing continuously between **0–4095**. Once you understand this, replace the potentiometer with the photoresistor — only "who changes the resistance" changes: the hand turning becomes light shining.

We connect the photoresistor and 10kΩ resistor in series to form a **voltage divider circuit**: one end to 3.3V, one end to GND, and the middle junction to the board's analog pin (IO2).

*   **Light gets brighter**: the photoresistor's resistance decreases, its share of voltage decreases, and the midpoint voltage **rises**.
*   **Light gets darker**: the photoresistor's resistance increases, its share of voltage increases, and the midpoint voltage **falls**.

The board reads this voltage through the `analogRead` function and converts it to a number from **0 to 4095**. **A larger number means a brighter environment; a smaller number means a darker environment (more shading).** Note that with the ESP32's ADC at the default 11dB attenuation, 4095 corresponds to about **3.1V** measured (nominal 3.3V), and it saturates at 4095 as it approaches 3.3V; a voltage-divider experiment need not reach full scale.

## Wiring Guide

**⚠️ Be sure to unplug the USB cable and disconnect power before working.**
Overall plan: first use the potentiometer as a voltage-divider warm-up, feeding the changing wiper voltage to IO2; then replace it with the photoresistor + 10kΩ divider circuit.

### Step 1: Potentiometer Warm-Up

|Component Pin| Board area and silkscreen |Description|
| :--- | :--- | :--- |
| Potentiometer pin 1 (one end) | Bottom ANALOG area red **3V3** | Connected to supply positive |
| Potentiometer pin 3 (other end) | Bottom ANALOG area black **G** |Ground|
| Potentiometer pin 2 (middle wiper) | Bottom ANALOG area **IO2** | Output voltage varies continuously with the knob |

> With the three pins facing down and the knob up, the middle one is the wiper; swapping pins 1 and 3 does not affect the result. After wiring, power on and turn the knob — the serial value should change continuously between `0` and `4095`.

![Img](../../media/fritzing_06_potentiometer.png)

### Step 2: Switch to the Photoresistor

With power off, unplug the potentiometer and replace it with the photoresistor and 10kΩ resistor as in the table below:

|Component Pin| Board area and silkscreen |Description|
| :--- | :--- | :--- |
| Photoresistor one end | Bottom ANALOG area red **3V3** | Connected to supply positive |
| Photoresistor other end + 10kΩ resistor one end | Same column in the middle of the breadboard | Forms the **divider node** |
| 10kΩ resistor other end | Bottom ANALOG area black **G** |Ground|
| Divider node | Bottom ANALOG area **IO2** | Connected to analog input signal |

> **⚠️ Common mistake**: the photoresistor has no polarity and can be inserted either way, but you must ensure the photoresistor and 10kΩ resistor are **inserted in the same vertical column** of the breadboard so they connect to form the divider node, and that node must be wired to `IO2`.

![Img](../../media/fritzing_06_ldr.png)

## Example Code

This code makes the board continuously read the photoresistor's analog value and print it to the serial port.

```cpp
/*
 * Filename    : Project06_Analog_Input_and_Photoresistor
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int sensorPin = 2;

void setup() {
  Serial.begin(115200);
  pinMode(sensorPin, INPUT);
}

void loop() {
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  delay(500);
}
```

## Code Explanation

This small program turns light intensity into a number and reads it out to the computer every half second. Let's look at it in sections:

**1. Define pins (global definitions)**

```cpp
const int sensorPin = 2;
```

*   `sensorPin`: stores the pin number **2** in a constant, corresponding to silkscreen IO2 in the bottom ANALOG area; to change pins, edit only this one place.
*   The photoresistor and **10kΩ** resistor are in series between 3.3V and ground to form a **voltage divider**: stronger light lowers the photoresistor's resistance and raises the midpoint voltage; weaker light lowers it. This node connects to the analog pin.

**2. Initialisation Setup (setup function)**

```cpp
  Serial.begin(115200);
  pinMode(sensorPin, INPUT);
```

*   `Serial.begin(115200)`: opens serial communication at baud rate **115200** so the board can send data to the computer.
*   `pinMode(sensorPin, INPUT)`: sets IO2 to **input mode**, ready to receive the voltage signal; reading a voltage does not require setting it as output.

**3. Core reading logic (loop function)**

```cpp
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  delay(500);
```

*   `analogRead(sensorPin)`: the core of this project! It reads the voltage on IO2 and the ADC (analog-to-digital converter) quantizes it into a number from **0 to 4095** — the ESP32 has a **12-bit** ADC, and 2 to the 12th power is exactly 4096 levels; larger means brighter, smaller means darker.
*   `Serial.println(sensorValue)`: prints the number to the serial monitor, changing noticeably when shading or shining light.
*   `delay(500)`: measures every **500 milliseconds** so the output is not too fast to read.

## Experiment Steps

1. Following "Step 1", insert the potentiometer on the breadboard: ends to 3V3 and G, middle wiper to IO2.
2. Connect the ESP32S3 Pro board to the computer with a USB cable, open the Arduino IDE, select the correct board and port, and upload the sample program.
3. Open the serial monitor, set baud rate to **115200**, turn the knob, and confirm the value changes continuously between `0` and `4095`.
4. Power off, unplug the potentiometer, and replace it with the photoresistor and 10kΩ resistor following "Step 2" (insert both components in the same vertical column of the breadboard).
5. Power on again; a number appears in the serial monitor every 0.5 seconds. Cover the sensor with your hand or shine a flashlight on it to observe the change.

## Expected Results

After a successful upload, the serial monitor prints a number every 0.5 seconds. First with the potentiometer, then with the photoresistor, the patterns differ:

*   **With the potentiometer**: turning the knob changes the value continuously between `0`–`4095`; the screenshot shows `0`, `0`, `1389`, `1951`, `2589`, `4095`, approaching 0 and 4095 at the two extremes, confirming the ADC path works.
*   **Under normal indoor light**: the value is roughly between `1000 - 2000`.
*   **Covering the photoresistor completely** (light decreases): the value drops noticeably, reaching as low as `511` in the screenshot.
*   **Shining a phone flashlight close up** (light increases): the value rises sharply, reaching `3115`, `3288` in the screenshot.

If the value stays stuck at 0 or 4095, the wiring may be wrong — power off and check.

Serial Output:
![Img](../../media/arduino_serial-06.png)

Under a different lighting condition, the same program prints different values:

![Img](../../media/arduino_serial-06_light.png)

## FAQ and Safety Tips

**Problem: turning the potentiometer does not change the value, or it jumps erratically**
Cause: the wiper was connected to one of the end pins, or 3V3 / G is not properly connected.
Solution: confirm the middle pin (pin 2) connects to `IO2` and the two ends to 3V3 and G; power off and reinsert once.

**Problem: serial monitor shows no numbers**
Cause: wrong baud rate, or the program was not successfully uploaded.
Solution: confirm the serial monitor's bottom-right baud rate is `115200` and upload the program again.

**Problem: value stays fixed at 0 or 4095**
Cause: the divider node is not connected to `IO2`, or the supply is reversed or shorted.
Solution: after powering off, recheck the wiring, confirm the middle node connects to `IO2`, and that 3V3 and G are not reversed.

Safety note: disconnect power before wiring and plugging/unplugging; confirm 3V3 and G are not reversed to avoid a short circuit that could burn the board.
