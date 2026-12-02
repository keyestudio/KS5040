# Project 7: DHT11 Temperature & Humidity Measurement

## Overview

Use an ESP32S3 Pro to read DHT11 temperature and humidity over a single bus, sampling periodically with the `dht` library and printing to the serial port, mastering single-bus timing and library calls.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| DHT11 temperature and humidity sensor ×1 | ![Img](../../media/thumb_dht11.png) |
| Jumper wires male-to-male 20CM ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The DHT11 is a digital temperature and humidity sensor with built-in temperature and humidity sensing elements, converting ambient conditions into digital values. It has a single data line using the single-bus protocol: the board first sends a start signal, then reads back 40 bits of data including humidity, temperature, and a checksum.

DHT11 measurement takes time; leave at least a 2-second interval between readings. Reading too fast returns stale data.

## How It Works

The DHT11 communicates with the board over a single bus: the board pulls the data line low for about 18ms to send a start signal, the DHT11 responds with an acknowledgment pulse, then sends 40 bits of data continuously. After calling the `dht.DHT11` library, all this timing is handled at a low level — we only call `measure()` and then read `temperature()` and `humidity()`. The data line connects to **IO47**.

![Img](../../media/thumb_dht11.png)

## Wiring Guide

First power off the board. The overall idea: connect the DHT11's VDD to 3.3V, GND to ground, and DATA to IO47. Connect according to the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| DHT11 VDD | Red 3V3 |Connect to 3.3V|
| DHT11 GND |Black G|Ground|
| DHT11 DATA | Yellow S in the top digital area (silkscreened IO47, GPIO47) | Single-bus data |

After wiring, check against the physical setup once more, then power on to test.

![Img](../../media/fritzing_07_dht11.png)

## Example Code

This code reads the DHT11's temperature and humidity every 2 seconds and prints them to the serial port.

```python
# Filename    : Project07_DHT11_Temperature_and_Humidity_Measurement
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import dht
from machine import Pin
import time

DHTPIN = 47
sensor = dht.DHT11(Pin(DHTPIN))

while True:
    try:
        sensor.measure()
        h = sensor.humidity()
        t = sensor.temperature()
        print("Humidity:", h, " %\tTemperature:", t, " C")
    except OSError:
        print("Read failed, check wiring")
    time.sleep(2)
```

## Code Explanation

**1. Create the sensor object**

```python
import dht
from machine import Pin

DHTPIN = 47
sensor = dht.DHT11(Pin(DHTPIN))
```

*   `dht` is a built-in MicroPython library, frozen into the firmware, so no upload is needed — just `import dht`.
*   `dht.DHT11(Pin(47))` tells the library the data line is on **IO47**; single-bus timing is handled at a low level.

**2. Read and print (main loop)**

```python
    try:
        sensor.measure()
        h = sensor.humidity()
        t = sensor.temperature()
        print("Humidity:", h, " %\tTemperature:", t, " C")
    except OSError:
        print("Read failed, check wiring")
    time.sleep(2)
```

*   `measure()` triggers one measurement; `humidity()` and `temperature()` retrieve the results.
*   Reads may fail, so wrap them in `try/except OSError` to print a message rather than crash.
*   `sleep(2)` ensures a **2-second** interval; reading too fast returns stale values.

## Experiment Steps

1. Connect the DHT11 according to the wiring table, confirming VDD to 3V3 and DATA to IO47.
2. Copy the code into Thonny, connect the board, upload, and run.
3. Open the serial area and check whether a line of temperature and humidity is output every 2 seconds.
4. Cover the DHT11 with your hand for a few seconds and observe whether temperature and humidity readings rise.

## Expected Results

After running, the serial port prints a line `Humidity: 53 % Temperature: 24 C` every 2 seconds (in the screenshot humidity is between `53`~`54` and temperature is constantly `24`). Cover the sensor with your hand for a few seconds and the temperature reading rises slowly while humidity increases markedly; after releasing, they gradually return to ambient values over tens of seconds. If it keeps printing `Read failed, check wiring`, there is a problem with the DATA connection.

Serial Output:
![Img](../../media/mp_serial-07.png)

## FAQ and Safety Tips

**Problem: keeps printing Read failed**
Cause: DATA connected to the wrong pin or a poor contact.
Solution: confirm DATA is on IO47 and check that the jumper wire is firmly inserted.

**Problem: readings do not change for a long time**
Cause: interval between reads too short, returning cached values.
Solution: keep `time.sleep(2)` and do not reduce it below 2 seconds.

**Problem: temperature noticeably too high**
Cause: finger held against the sensor for a long time or near a heat source.
Solution: move the sensor to a ventilated area and wait for readings to stabilize before observing.

Safety note: always disconnect power before wiring; the DHT11 must be connected to 3.3V only — 5V will damage it; do not touch sensor pins with bare hands to avoid electrostatic damage.
