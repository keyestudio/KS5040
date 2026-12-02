# Project 5: Flame Detection Alarm

## Overview

Use an ESP32S3 Pro to read the divided voltage of an infrared receiving diode and resistor, display the flame-detection value on the serial port, and light an LED as an alarm when flame is detected, mastering analog input and threshold decisions.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Infrared receiving diode (flame sensor) ×1 | ![Img](../../media/thumb_flame_sensor_h.png) |
| 10kΩ resistor ×1 (voltage divider) | ![Img](../../media/thumb_resistor_10k.png) |
| 220Ω resistor ×1 (LED current limiting) | ![Img](../../media/thumb_resistor_220r.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| Jumper wires male-to-male 20CM ×5 (red 1, black 2, blue 2) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The infrared receiving diode looks like a black round-head LED with two pins. It is sensitive to infrared light from flames and lighters: with no light it barely conducts, only a tiny dark current; when illuminated, conduction increases markedly. Connecting it in series with a 10kΩ resistor as a voltage divider turns firelight intensity into a voltage change, read by the board's analog input; another 220Ω resistor is in series in the LED circuit to limit current. The kit list calls this component "IR receiver / flame sensor"; it is a photodiode, not an integrated receiver head that only decodes 38kHz remote codes, so it can be used for this project's light-intensity detection.

## How It Works

The diode's **cathode** (short leg, the side with a white mark on the body) connects through a red wire to **3.3V**, the **anode** (long leg) and the 10kΩ resistor's junction (midpoint) connects to analog pin **IO2**, and the resistor's other end to **GND**. The board reads the midpoint voltage with `ADC`, giving a value from **0–4095**.

This diode works under **reverse bias**, outputting a **photocurrent** that varies with light intensity:

*   With no flame there is only a tiny dark current (below microamps); the midpoint is pulled toward GND by the 10kΩ resistor and the reading is close to 0, measured around 130.
*   With a flame, infrared light excites photocarriers in the PN junction; the reverse current grows with light intensity, producing a voltage drop across the 10kΩ, raising the midpoint voltage and the reading noticeably — measured above 3700, with strong light hitting 4095.

So the rule is "small in dark, large in light": without firelight the diode is off and the reading stays near 0; the closer the flame, the higher the reading.

**Why the cathode connects to 3.3V**: a photodiode's photocurrent is proportional to light intensity only under reverse bias. With cathode at 3.3V and anode to ground through 10kΩ, the PN junction is reverse biased. If the anode instead connects to 3.3V (forward bias), the diode conducts directly, the reading stays above 3000 and barely changes with firelight, making flame detection impossible.

The program compares the reading with a threshold of **1500**: above it the LED lights and an alarm is printed; otherwise the LED is off. The threshold must be adjusted based on measured readings, which differ with ambient light.

![Img](../../media/thumb_flame_sensor_h.png)

## Wiring Guide

First power off the board. Wire according to the table: the diode's cathode (short leg) to 3.3V, the midpoint where the anode (long leg) meets the 10kΩ resistor to IO2, the resistor's other end to ground, and the LED through 220Ω to IO12.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Diode cathode (short leg, red wire) | Bottom POWER area **3V3** (3.3V) | Reverse-bias supply, must connect here |
| Diode anode (long leg) and 10kΩ junction (blue wire) | Bottom ANALOG area **IO2** | Divider midpoint, to analog input |
| Other end of 10kΩ resistor (black wire) | Top digital area **G** header |Ground|
| LED anode (blue wire) |Yellow S header in the top number area (silkscreened IO12, GPIO12)| To output via 220Ω resistor |
| LED cathode (black wire) | Top digital area G header |Ground|

Pay attention to the diode's orientation: **cathode (short leg) to 3.3V, anode (long leg) to the divider midpoint** for reverse bias. When the legs are hard to tell apart, look at the body — the end with a white mark or flat edge is the cathode, usually the short leg. Reversing it (anode to 3.3V) forward biases the diode, keeping the reading high and unresponsive as firelight approaches. Confirm there is no short circuit before powering on.

![Img](../../media/fritzing_05_flame_detection.png)

## Example Code

This code continuously reads the analog value on IO2, compares it with the threshold to control the LED, and prints the result.

```python
# Filename    : Project05_Flame_Detection_Alarm
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, ADC
import time

flame = ADC(Pin(2))
flame.atten(ADC.ATTN_11DB)
led = Pin(12, Pin.OUT)

print("Flame detection started")
while True:
    value = flame.read()
    if value > 1500:
        led.on()
        print("Flame detected! Sensor value:", value)
    else:
        led.off()
        print("No flame. Sensor value:", value)
    time.sleep_ms(200)
```

## Code Explanation

This program uses analog input to read the voltage change caused by firelight and then controls the alarm. Let's look at it in sections:

**1. Create the analog input and LED objects (global definitions)**

```python
from machine import Pin, ADC
import time

flame = ADC(Pin(2))
flame.atten(ADC.ATTN_11DB)
led = Pin(12, Pin.OUT)
```

*   `ADC(Pin(2))` sets **IO2** as analog input, connected to the divider midpoint.
*   `atten(ADC.ATTN_11DB)` widens the range to about **0–3.1V** (11dB attenuation measured full scale, slightly below nominal 3.3V), with a full-scale reading of **4095**.
*   `led = Pin(12, Pin.OUT)` controls the alarm LED.

**2. Read the value and decide (main loop)**

```python
    value = flame.read()
    if value > 1500:
        led.on()
        print("Flame detected! Sensor value:", value)
    else:
        led.off()
        print("No flame. Sensor value:", value)
```

*   `flame.read()` returns **0–4095**; a larger value means stronger infrared light.
*   `1500` is the threshold: above it the LED lights and alarms; otherwise it is off.
*   First observe the no-flame reading on the serial port, then adjust the threshold accordingly.

**3. Delay and refresh (main loop)**

```python
    time.sleep_ms(200)
```

*   Wait **200 milliseconds** at the end of each round, refreshing the serial port about 5 times per second to avoid flooding the screen.
*   To respond faster, reduce this value.

## Experiment Steps

1. Connect the diode, resistor, LED, and board according to the wiring table.
2. Open `Project05_Flame_Detection_Alarm.py` in the project package, copy the code into Thonny, save as main.py, and upload to the board to run.
3. Open Thonny's Shell area and observe the reading with no flame (Thonny automatically shows print output; no baud rate needed).
4. Briefly bring a flame in front of the diode and observe the reading and LED change.
5. If it falsely alarms or misses, adjust the threshold 1500 according to measured readings and upload again.

## Expected Results

After running, the serial port continuously prints `No flame. Sensor value:` followed by a small value — in the screenshot `147`, `119`, `137`, about 0.1V, with the LED off. Bring a flame near the diode and the reading jumps to `3748` (about 3.0V), hitting full scale `4095` when the flame is very close; the LED lights and the serial port switches to `Flame detected! Sensor value:`. When the flame is removed the reading falls back to `136` and the LED goes off. It refreshes about every 200 ms. (Note: the ADC values above are measured examples, affected by ambient light and flame distance; actual output follows the code's threshold.)
Demo Result:
![Img](../../media/project05_result.gif)

Serial Output:
![Img](../../media/mp_serial-05.png)

## FAQ and Safety Tips

**Problem: serial value stays small, no reaction as flame approaches**
Cause: diode inserted backwards (cathode not connected to 3.3V), or the signal line is not on IO2.
Solution: after powering off, confirm cathode (short leg, white-marked side) connects to 3.3V and anode (long leg) to the divider midpoint leading to IO2, then power on and test again.

**Problem: reading stays large, LED always on**
Cause: diode inserted backwards, ambient light too strong, or the threshold too low.
Solution: record the no-flame reading and raise the 1500 in the code above that value before running again.

**Problem: LED off but serial shows flame detected**
Cause: LED pin wired incorrectly or the 220Ω resistor missing.
Solution: confirm the LED anode connects through 220Ω to IO12 and the cathode to ground.

Safety note: always disconnect power before wiring; the LED must have a 220Ω resistor in series; never let a flame touch components or the circuit board directly — keep a safe distance during the experiment and conduct it under adult supervision.
