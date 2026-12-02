# Project 19: Desk Lamp

## Overview

Use a photoresistor divider to sense ambient brightness and light the LED automatically when it gets dark and switch it off when it is bright (lamp on at nightfall), making a light-sensing automatic desk lamp.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Photoresistor 5516 ×1 | ![Img](../../media/thumb_ldr.png) |
| LED F5-red-red-short ×1 | ![Img](../../media/thumb_led_red.png) |
| Resistor metal film colour-band 1/4W 1% 220Ω ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| Resistor metal film colour-band 1/4W 1% 10kΩ ×1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x6 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A photoresistor is a component that senses light, shaped like a small cylinder with two pins; its resistance falls when the light gets stronger and rises when the light gets dimmer. We use it to sense how bright the surroundings are, like the eye inside an automatic light at home. The LED is the light-emitting diode we used before, with the long leg positive and the short leg negative, and it lights when powered.

**5516 Photoresistor (22900047)**

|Item|Specification|
| --- | --- |
| Type | Photoresistor GL5516 |
| Polarity | Non-polarised, either end can be inserted |
| Characteristic | Resistance decreases with stronger light, increases with weaker light |
| Light resistance | 5~10kΩ (10Lux) |
| Dark resistance | 0.5MΩ (0Lux) |
| Connection | In series with a 10kΩ resistor as a divider, the midpoint goes to an analog input to read voltage |

**F5 Red LED (22400032)**

|Item|Specification|
| --- | --- |
| Type | 5mm (F5) through-hole LED, red |
| Polarity | Long leg positive, short leg negative |
| Forward voltage | 1.8-2.2V |
| Current Limiting | 220 ohm in series to 3.3V |
| Operating Mode | Lit by a high level; PWM can dim it |
| Common Uses | Indicators, breathing lights, automatic lights |

## How It Works

The photoresistor and the 10kΩ resistor sit in series between 3.3V and ground as a voltage divider, and light changes make the voltage at the middle point change too. Reading that voltage lets the ESP32S3 Pro know how bright it is and decide whether to light the LED. The LED connects to a board pin through a 220 ohm current-limiting resistor, and the program only has to compare the voltage value to switch the LED.

![Img](../../media/diagram_19_ldr_lamp.png)

## Wiring Guide

Power off the board first, then insert the components into the breadboard. This project uses **two resistors**: **10kΩ** together with the photoresistor forms one divider, sending the voltage at their midpoint to IO2 to read brightness; **220Ω** sits only between IO12 and the LED for current limiting. Do not mix the two up.

|Component Pin|Board Area and Pin|Description|
|----------|------------------|------|
| One end of the 10kΩ resistor | **3V3** (red) in the bottom POWER area | Pull-up to the supply positive, power (red jumper) |
| Other end of the 10kΩ resistor + one end of the photoresistor | Same vertical column on the breadboard | That column is the **divider node** |
| Other end of the photoresistor | Blue **GND power rail** at the bottom of the breadboard | Ground, the lower arm of the divider (black jumper) |
| Divider node | Bottom ANALOG yellow **S (silkscreen IO2, GPIO2)** | Analog input, reads brightness (blue jumper) |
| One end of the 220Ω resistor | Top digital area yellow **S (silkscreen IO12, GPIO12)** | Powered from IO12 (blue jumper) |
| Other end of the 220Ω resistor + LED long leg (anode) | Same vertical column on the breadboard | Series current limiting, protects the LED |
| LED Short Pin (Negative) | Black **G** on the left of the top digital area | Ground, completes the circuit (black jumper) |

![Img](../../media/fritzing_19_led_ldr_labeled.png)

In the figure, the one next to the photoresistor is the **10kΩ** (marked 10k, bands brown-black-orange), which forms the divider; the one in series between IO12 and the LED is the **220Ω** (marked 220, bands red-red-brown), for current limiting only. Do not swap their positions; the wiring table is authoritative and the figure only shows where parts are inserted. The other end of the photoresistor lands on the blue GND rail at the bottom of the breadboard - remember to run one more wire from that rail to the board's G on the board, or the ground loop is incomplete.

> **Two most common mistakes**: first, do not swap the two resistors - the upper arm of the divider is the **10kΩ** (bands brown-black-orange, to 3V3) and the LED branch uses the **220Ω** (bands red-red-brown); swapping them either loses the brightness response or burns out the LED. Second, the photoresistor and the 10kΩ must be in the **same vertical column**, because that column is the divider node routed to IO2 (the other end of the photoresistor goes to ground). With this arrangement the reading rises as it gets darker, so `value > 1500` lights the LED - lamp on at nightfall.

After wiring, check once against the breadboard before powering up.

## Example Code

This code implements the automatic desk lamp: it reads the photoresistor voltage and prints it over serial, and when it gets dark (a larger reading) it lights the LED - lamp on at nightfall. The threshold is kept separately in `THRESHOLD`, so to tune it for your own classroom light you change only that line.

```cpp
/*
 * Filename    : Project19_Desk_Lamp
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int sensorPin = 2;
const int ledPin = 12;
const int THRESHOLD = 1500; // Light threshold, adjust based on serial monitor readings

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  if (sensorValue > THRESHOLD) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
  delay(200);
}
```

## Code Explanation

This program is like a desk lamp that watches the sky: it lights the LED as darkness falls and switches it off again at daybreak. Let us go through it block by block:

**1. Pins and threshold (global definition)**

```cpp
const int sensorPin = 2;
const int ledPin = 12;
const int THRESHOLD = 1500; // Light threshold, adjust based on serial monitor readings
```

*   `const int sensorPin = 2;`: the photoresistor divider signal goes to **GPIO2** in the bottom ANALOG area to read brightness.
*   `const int ledPin = 12;`: the LED connects to **GPIO12** and is switched on and off from there. Both numbers are stored as constants, so moving a plug means changing only this.
*   `const int THRESHOLD = 1500;`: the decision line is pulled out into its own **constant** at the top of the program. To change sensitivity, edit only this line and **never hunt for the number inside the `if`** - that is the key to "being able to change the light threshold". The 1500 comes from measured values in dim light (bright about 300, dark about 1500); set it from the readings your own classroom prints over serial.

**2. Power-on initialisation (setup function)**

```cpp
void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(115200);
}
```

*   `pinMode(ledPin, OUTPUT)`: sets the LED pin to **output mode**, so it can actively drive high and low to light it or turn it off.
*   `Serial.begin(115200)`: opens the serial port at baud rate **115200** and prints the brightness reading, which helps in setting the threshold.

**3. Reading light, comparing, switching (loop function)**

```cpp
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  if (sensorValue > THRESHOLD) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
```

*   Principle: the 10kΩ pull-up to 3V3 and the photoresistor to ground form a **divider**; the stronger the light the lower the photoresistor resistance and the lower the midpoint voltage, so the darker it is the larger the reading; `analogRead(sensorPin)` turns the voltage into an integer from **0 to 4095**.
*   `Serial.println(sensorValue)`: prints the value over serial; cover the photoresistor (darker) to see how far it rises and uncover it to see how far it falls - that is the basis for the **measured threshold**.
*   `if (sensorValue > THRESHOLD)`: compares the value against `THRESHOLD`, and anything above it counts as "dark" (nightfall); to change sensitivity, edit that constant at the top.
*   `digitalWrite(ledPin, HIGH)` and `LOW`: lights the LED when dark and turns it off when bright (lamp on at nightfall); the trailing `delay(200)` makes it check only every 200 milliseconds, slowing the pace.

## Experiment Steps

1. Connect all components according to the wiring table.
2. Connect the ESP32S3 Pro board to the computer with the USB cable.
3. Create a new project in the Arduino IDE and paste the complete code in.
4. Select the board and port, and click Upload.
5. After uploading, open the serial monitor: cover the photoresistor and note the value when dark, then uncover it and note the value in normal light.
6. Put a value between those two numbers into `THRESHOLD` at the top, then upload and run again.
7. Cover and uncover it again and watch whether the LED lights when dark and clears when bright; if it is not right, fine-tune `THRESHOLD` and try again.

## Expected Results

After uploading, the serial port keeps showing the photoresistor value (0-4095). Cover the photoresistor with your hand to darken it and the value rises clearly, lighting the LED once it passes `THRESHOLD`; move your hand away and the light returns, and when the value drops below `THRESHOLD` the LED goes dark - lamp on at nightfall, off at daybreak. The default `THRESHOLD` is 1500 (dark is about 1500), and since real classroom light differs, changing this one line according to the two numbers printed over serial tunes the sensitivity.

Demo Result:
![Img](../../media/project19_result.gif)

## FAQ and Safety Tips

**Problem: the LED is always on or always off**
Cause: the photoresistor is wired wrong, or `THRESHOLD` does not suit the current environment.
Fix: look at the readings printed over serial first - note one covered and one lit, set `THRESHOLD` between the two, and upload again; also check whether GPIO2 and GPIO12 are reversed.

**Problem: no values on the serial monitor**
Cause: wrong pin selected, or the program was not uploaded properly.
Fix: confirm you are using GPIO2, upload again, and open the serial monitor.

**Problem: the board gets hot or stops working**
Cause: a short circuit, or the wrong supply connected.
Fix: cut the power immediately, check whether all connections are correct, then power up again.

Safety note: the LED and resistor must be oriented correctly, with the long leg to the signal side and the short leg to ground.
