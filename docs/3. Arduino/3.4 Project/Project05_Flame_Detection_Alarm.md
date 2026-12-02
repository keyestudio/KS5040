# Project 5: Flame Detection Alarm

## Overview

Use an infrared receiving diode (photodiode) and a resistor as a voltage divider to detect flame, read the voltage change through an analog pin, display the value on the serial monitor in real time, and light an LED as an alarm when flame is detected.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board Keyestudio ESP32 S3 PRO ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard type 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Infrared receiving diode (flame sensor) ×1 | ![Img](../../media/thumb_flame_sensor_h.png) |
| Resistor metal film colour-band 10kΩ ×1 (voltage divider) | ![Img](../../media/thumb_resistor_10k.png) |
| Resistor metal film colour-band 220Ω ×1 (LED current limiting) | ![Img](../../media/thumb_resistor_220r.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| Jumper wires male-to-male 20CM ×5 (red 1, black 2, blue 2) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

*   **Infrared receiving diode**: looks like a black round-head LED, with two pins. It is sensitive to infrared emitted by sources such as flames and lighters: with no light it barely conducts, only a tiny dark current; under infrared illumination conduction increases markedly, so it can be treated as a "resistor controlled by firelight".
*   **10kΩ resistor**: connected in series with the diode to form a voltage divider, converting the diode's change into a measurable voltage.
*   **220Ω resistor**: in series in the LED circuit to limit current and protect the LED from burning out.
*   **Material note**: the kit list calls this component "IR receiver / flame sensor". It is a photodiode, not an integrated receiver head that only decodes 38kHz remote-control signals, so it can be used for this project's light-intensity (firelight) detection.

**Infrared Receiving Diode (Flame Sensor)**

|Item|Specification|
| --- | --- |
|Type| 2-pin infrared receiving / photodiode |
|Polarity| Polarized; **cathode** (short leg, the side with a white mark or flat edge on the body) connects to 3.3V, **anode** (long leg) connects to the divider midpoint |
| Detection band | Infrared light (flames, lighters, candlelight) |
|Connection| In series with a resistor as a voltage divider, midpoint to analog input |
|Common Uses| Flame alarm, light-intensity detection |

## How It Works

Connect the diode and 10kΩ resistor in series as a voltage divider: the **cathode** (short leg, side with the white mark) goes through a red wire to **3.3V**, the **anode** (long leg) goes to the divider midpoint, which connects to the board's analog pin **IO2**, and the other end of the 10kΩ resistor goes to **GND**. The board reads the midpoint voltage through `analogRead`, with a range of **0–4095**.

This diode works under **reverse bias**, outputting a **photocurrent** that varies with light intensity:

*   **No flame**: only a tiny dark current (below microamps), the midpoint is pulled toward GND by the 10kΩ resistor, and the reading is close to 0, measured around 250.
*   **Flame present**: infrared light excites photocarriers in the PN junction, the reverse current grows with light intensity, current through the 10kΩ produces a voltage drop, the midpoint voltage rises, and the reading increases markedly, measured around 2000, with strong light reaching 4095.

So the rule is "small in dark, large in light": without firelight the diode is off and the reading stays near 0; the closer the flame, the higher the reading.

**Why the cathode connects to 3.3V**: a photodiode's photocurrent is proportional to light intensity only under reverse bias. With cathode at 3.3V and anode to ground through 10kΩ, the PN junction is reverse biased. If the anode is instead connected to 3.3V (forward bias), the diode conducts directly, the reading stays above 3000 and barely changes with firelight, making flame detection impossible.

The program compares the reading with a threshold of **1500**: if the reading exceeds it, the LED lights and an alarm message is printed; otherwise the LED is off. The threshold is not a fixed answer — in practice, first observe the serial values, then adjust according to ambient light.

## Wiring Guide

**⚠️ Be sure to unplug the USB cable and disconnect power before working.**

|Component Pin| Board area and silkscreen |Description|
| :--- | :--- | :--- |
| Diode cathode (short leg, red wire) | Bottom POWER area **3V3** (3.3V) | Reverse-bias supply, must connect here |
| Diode anode (long leg) and 10kΩ junction (blue wire) | Bottom ANALOG area **IO2** | Divider midpoint, to analog input |
| Other end of 10kΩ resistor (black wire) | Top digital area **G** header |Ground|
| LED anode (blue wire) | Yellow S header in the top digital area (silkscreened **IO12**, GPIO12) | Connected to output via 220Ω resistor |
| LED cathode (black wire) | Top digital area **G** header |Ground|

Pay attention to the diode's orientation when wiring: **cathode (short leg) to 3.3V, anode (long leg) to the divider midpoint** for reverse bias. When the legs are hard to tell apart, look at the body — the end with a white mark or flat edge is the cathode, usually the short leg. Reversing it (anode to 3.3V) forward biases the diode, so the reading stays high and does not change as firelight approaches. After wiring, check once more against the table and confirm there is no short circuit before powering on.

![Img](../../media/fritzing_05_flame_detection.png)

## Example Code

This program continuously reads the analog value on IO2, compares it with the threshold to control the LED, and prints the value to the serial port.

```cpp
/*
 * Filename    : Project05_Flame_Detection_Alarm
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

const int flamePin = 2;
const int ledPin = 12;

void setup() {
  Serial.begin(115200);
  pinMode(flamePin, INPUT);
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);
  Serial.println("Flame detection started");
}

void loop() {
  int flameValue = analogRead(flamePin);

  if (flameValue > 1500) {
    digitalWrite(ledPin, HIGH);
    Serial.print("Flame detected! Sensor value: ");
    Serial.println(flameValue);
  } else {
    digitalWrite(ledPin, LOW);
    Serial.print("No flame. Sensor value: ");
    Serial.println(flameValue);
  }
  delay(200);
}
```

## Code Explanation

This program converts the voltage change caused by firelight into an alarm action. Let's look at it in sections:

**1. Define pins (global definitions)**

```cpp
const int flamePin = 2;
const int ledPin = 12;
```

*   `flamePin`: the analog input pin **IO2**, connected to the diode/resistor divider midpoint.
*   `ledPin`: the LED output pin **IO12**, lit when flame is detected.

**2. Initialisation Setup (setup function)**

```cpp
  Serial.begin(115200);
  pinMode(flamePin, INPUT);
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);
  Serial.println("Flame detection started");
```

*   `Serial.begin(115200)`: opens the serial port at baud rate **115200**.
*   `pinMode(flamePin, INPUT)`: sets it as input. `digitalWrite(ledPin, LOW)`: turns the LED off at startup.

**3. Read analog value and decide (loop function)**

```cpp
  int flameValue = analogRead(flamePin);

  if (flameValue > 1500) {
    digitalWrite(ledPin, HIGH);
    Serial.print("Flame detected! Sensor value: ");
    Serial.println(flameValue);
  } else {
    digitalWrite(ledPin, LOW);
    Serial.print("No flame. Sensor value: ");
    Serial.println(flameValue);
  }
  delay(200);
```

*   `analogRead(flamePin)` reads back the **0–4095** voltage value — the core of this project!
*   `1500` is the threshold: above it the LED lights and "Flame detected!" is printed; otherwise the LED is off.
*   `delay(200)` refreshes the serial output every **200 milliseconds** to avoid flooding the screen.

## Experiment Steps

1. Connect the diode, resistor, LED, and board according to the wiring table.
2. Connect the development board to the computer with the USB cable, open the Arduino IDE, and select the corresponding port and board type.
3. Copy and paste the sample program, then click the "Upload" button.
4. Open the serial monitor, set baud rate to 115200, and observe the reading with no flame present.
5. Briefly bring a lighter or candle in front of the diode and watch the reading and LED change.
6. If ambient light causes false alarms, adjust the threshold 1500 in the program according to the measured readings and upload again.

## Expected Results

After uploading, the serial port continuously prints `No flame. Sensor value:` followed by a small value — in the screenshot `253`, `255`, `261`, `331`, rising to `875` in slightly brighter ambient light, about 0.2–0.7V, with the LED off. Bring a lighter or candle near the diode and the reading jumps immediately to `1975`, `2553`, `2571` (about 1.6–2.1V); exceeding the threshold `1500`, the LED lights and the serial port switches to printing `Flame detected! Sensor value:`. When the flame is removed the reading falls back to around 250 and the LED goes off. It refreshes every 200 ms. (Note: the sensor values above are measured examples, affected by ambient light and flame distance; the threshold is as set in the code.)
Demo Result:
![Img](../../media/project05_result.gif)

Serial Output:
![Img](../../media/arduino_serial-05.png)

## FAQ and Safety Tips

**Problem: serial value stays small, no change as flame approaches**
Cause: diode inserted backwards (cathode not connected to 3.3V), or the signal wire is not on IO2.
Solution: after powering off, confirm the cathode (short leg, white-marked side) connects to 3.3V and the anode (long leg) to the divider midpoint, with the blue wire on IO2, then power on and test again.

**Problem: serial value stays large, LED always on**
Cause: diode inserted backwards, ambient light too strong, or the threshold set too low.
Solution: record the reading with no flame, raise the threshold 1500 in the program above that value, and upload to test again.

**Problem: LED off but serial shows flame detected**
Cause: LED pin wired incorrectly or no current-limiting resistor in series.
Solution: confirm the LED anode connects through 220Ω to IO12 and the cathode to ground, then test again.

Safety note: always disconnect power before wiring; the LED must have a 220Ω resistor in series; never let a lit flame touch components or the circuit board directly — keep a safe distance during the experiment and conduct it under adult supervision.
