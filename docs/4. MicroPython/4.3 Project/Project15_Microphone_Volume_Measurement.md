# Project 15: Microphone Volume Measurement

## Overview

Use the ESP32S3 Pro's I2S bus to read data from a digital microphone, take the maximum amplitude as the volume, and print it to the serial port, mastering I2S audio reception and volume measurement.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| Jumper wires male-to-female 20CM ×5 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The ICS microphone module is a small board that converts sound directly into digital signals. It has five pins: VCC and GND for power, SCK provides the serial clock, WS selects left/right channel, and DIN sends the measured data to the board. Phones, voice recorders, and smart speakers all use this kind of digital microphone — the sound is already converted to 0s and 1s inside the module, with no analog-to-digital conversion needed on the board.

## How It Works

Sound is vibration of air; the MEMS diaphragm in the module vibrates with it, converting sound pressure into a weak electrical signal, which an internal chip samples at a fixed rhythm and converts to a digital value. The board reads the measurement back over the I2S bus: SCK provides the clock beats, WS marks the left/right channel of each sample, and DIN sends data bit by bit in time with the clock. The program reads a batch of values at once, takes the largest amplitude as the volume at that instant, and prints it to the serial port — the louder the sound, the larger the number.

![Img](../../media/thumb_ics_mic.png)

## Wiring Guide

First power off the board, then connect the I2S microphone module's pins directly to the board's left blue header with jumper wires. Connect power to 3V3, ground to G, and the three signal lines to the matching silkscreened pins.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Module VCC |Left blue header (3V3)|Connect to 3.3V|
| Module GND |Left blue header (G)|Ground|
| Module DIN | Left blue header (silkscreened IO6, GPIO6) | Audio data into the board |
| Module WS | Left blue header (silkscreened IO4, GPIO4) | Left/right channel select clock |
| Module SCK | Left blue header (silkscreened IO5, GPIO5) | Serial clock |

![Img](../../media/fritzing_15_mic.png)

Note that if any of the three signal lines SCK, WS, DIN is misconnected, the serial port will print only 0.

## Example Code

This code uses the I2S bus to read data from the microphone and prints the largest amplitude in each batch of readings to the serial port.

```python
# Filename    : Project15_Microphone_Volume_Measurement
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import I2S, Pin
import struct
import time

I2S_SCK = 5
I2S_WS = 4
I2S_DIN = 6

mic = I2S(0,
          sck=Pin(I2S_SCK),
          ws=Pin(I2S_WS),
          sd=Pin(I2S_DIN),
          mode=I2S.RX,
          bits=32,
          format=I2S.MONO,
          rate=16000,
          ibuf=4096)

buf = bytearray(512)

while True:
    n = mic.readinto(buf)
    peak = 0
    for i in range(0, n, 4):
        value = struct.unpack('<i', buf[i:i + 4])[0] >> 14
        if value < 0:
            value = -value
        if value > peak:
            peak = value
    print("Sound value:", peak)
    time.sleep_ms(200)
```

## Code Explanation

This program reads a digital microphone over I2S and takes the peak of each batch as the volume. Let's look at it in sections:

**1. Three signal pins (global definitions)**

```python
I2S_SCK = 5
I2S_WS = 4
I2S_DIN = 6
```

*   `I2S_SCK=5`, `WS=4`, `DIN=6` connect to **IO5/IO4/IO6**; to change wires, edit these three numbers.
*   SCK is the clock, WS selects the channel, DIN is the data; a wrong connection means either no reading or a constant 0.

**2. Create the I2S receive channel**

```python
mic = I2S(0,
          sck=Pin(I2S_SCK),
          ws=Pin(I2S_WS),
          sd=Pin(I2S_DIN),
          mode=I2S.RX,
          bits=32,
          format=I2S.MONO,
          rate=16000,
          ibuf=4096)
```

*   `mode=I2S.RX` acts as master receiver; writing `TX` will not read a single value.
*   `rate=16000` samples **16000** times per second, enough for the human voice below **4kHz**.
*   Do not lower `bits=32`; `ibuf=4096` is **4KB** — too small makes readings jump erratically.

**3. Read a batch at once and take the peak**

```python
n = mic.readinto(buf)
peak = 0
for i in range(0, n, 4):
    value = struct.unpack('<i', buf[i:i + 4])[0] >> 14
    if value < 0:
        value = -value
    if value > peak:
        peak = value
```

*   `readinto(buf)` returns the actual count `n`; iterate by `n` to avoid reading stale data.
*   `struct.unpack('<i', …)` restores the value as **little-endian signed 32-bit**; `>> 14` reduces its magnitude.
*   Taking the absolute value and then the maximum gives the volume at that instant; the recording/playback experiment uses `>> 16` to align with WAV.

## Experiment Steps

1. Connect the module and board according to the wiring table.
2. Connect the board to the computer with a USB cable.
3. Create a new project in Thonny, copy and paste the sample program, and save it as main.py.
4. Select the correct board port and click Run.
5. Open Thonny's Shell area (Thonny automatically shows print output; no baud rate needed).

## Expected Results

After a successful run, open Thonny's Shell area and you will see `Sound value:` followed by a number printed every 0.2 seconds. In quiet conditions the value fluctuates slightly between `96`~`207`; speaking into the module or clapping raises it noticeably (`74795`~`76703` in the screenshot), and after the sound stops it falls back to `6943`, `876`, `128`.

Serial Output:
![Img](../../media/mp_serial-15.png)

## FAQ and Safety Tips

**Problem: values fluctuate greatly but not due to sound**
Cause: power-supply ripple interference or a poor pin contact.
Solution: keep the module away from power wires and speakers, and reinsert the jumper wires firmly.

Safety note: always disconnect board power before wiring to avoid a short circuit that could damage the module; connect the module's VCC to 3.3V (3V3 in the left blue header); do not touch module pins with bare hands to avoid static damage to the chip.
