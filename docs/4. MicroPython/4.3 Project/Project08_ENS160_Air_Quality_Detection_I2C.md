# Project 8: ENS160 Air Quality Detection (I2C)

## Overview

Read the ENS160's TVOC, eCO2, and AQI over the I2C bus, switch to standard mode and output air quality on the serial port, mastering device addressing on a shared bus.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block ENS160 air quality sensor TVOC, eCO2, AQI, black, eco-friendly ×1 | ![Img](../../media/thumb_ens160.png) |
|Jumper Wire Male to Male 20 cm ×4| ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The ENS160 is a digital air quality sensor module that measures total volatile organic compounds (TVOC), equivalent carbon dioxide (eCO2), and the air quality index (AQI). It communicates with the board over the I2C interface and has four pins — VCC, GND, SDA, SCL — suitable for direct connection.

|Parameter|Specification|
| --- | --- |
|Power Supply| 3.3~5.5V (this kit connects 5V) |
|Operating Current| 29mA |
|Warm-up Time| <3 minutes |
|Interface / Address| I2C; 0x52 or 0x53 (auto-detected by the program) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
|Measured Parameters / Range| eCO2 400~65000ppm; TVOC 0~65000ppb; AQI levels 1~5 |
|Pins / Dimensions| 4P 2.54mm header; 30×20×7.5mm |

## How It Works

The ENS160 is in deep sleep by default at power-up; **you must write OPMODE=0x02 to switch to standard mode before it starts measuring**, otherwise readings stay at 0. The module has two possible addresses, 0x53 and 0x52, and the program probes them one by one. The board reads AQI, TVOC, and eCO2 over the I2C bus, using 25°C/50%RH as the default temperature/humidity compensation. In status register 0x20, bits 3:2 are the validity flag: 0 = normal / 1 = warm-up / 2 = first calibration / 3 = invalid; warm-up takes about 3 minutes, during which readings are unstable.

![Img](../../media/thumb_ens160.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. The overall idea is to connect the ENS160 module's VCC to the board's 5V power, GND to ground, and SDA and SCL to the I2C bus pins. Prefer the onboard I2C BUS header.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Module VCC | Onboard I2C BUS red V |Connect to 5V|
| Module GND | Onboard I2C BUS black G |Ground|
| Module SDA | Onboard I2C BUS yellow SDA (GPIO8) | Data line |
| Module SCL | Onboard I2C BUS white SCL (GPIO9) | Clock line |

![Img](../../media/fritzing_08_ens160.png)

## Example Code

This code initialises the I2C interface, reads the ENS160's air quality data, and prints it to the serial port.

```python
# Filename    : Project08_ENS160_Air_Quality_Detection_I2C
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import I2C, Pin
import time

i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)

# ENS160 has two address variants; try 0x53 then 0x52
addr = None
for candidate in (0x53, 0x52):
    try:
        i2c.readfrom(candidate, 1)
        addr = candidate
        break
    except OSError:
        pass

if addr is None:
    print("ENS160 not found: check SDA=IO8 SCL=IO9)
else:
    # The chip boots in deep sleep; write OPMODE (0x10) = 0x02 to start measuring
    i2c.writeto_mem(addr, 0x10, b'\x02')
    time.sleep(0.02)  # give the chip time to switch mode
    # Compensate with 25 C / 50%RH (no temp/humidity sensor in this project)
    # TEMP_IN is 0x13, RH_IN is 0x15, 2 bytes each, LSB first
    raw_t = int((25.0 + 273.15) * 64)
    raw_h = int(50.0 * 512)
    i2c.writeto_mem(addr, 0x13, bytes((raw_t & 0xFF, raw_t >> 8)))
    i2c.writeto_mem(addr, 0x15, bytes((raw_h & 0xFF, raw_h >> 8)))
    print("ENS160 ready at 0x%02X, warm-up about 3 min" % addr)

    while True:
        # DATA_STATUS (0x20): bit1:0 data-ready flags, bit3:2 validity
        # 0 normal / 1 warm-up / 2 first calibration / 3 invalid
        status = (i2c.readfrom_mem(addr, 0x20, 1)[0] >> 2) & 0x03
        if status == 1:
            print("warm-up ... readings not stable yet")
        elif status == 3:
            print("invalid output, check the sensor")
        else:
            aqi = i2c.readfrom_mem(addr, 0x21, 1)[0]
            tvoc = int.from_bytes(i2c.readfrom_mem(addr, 0x22, 2), "little")
            eco2 = int.from_bytes(i2c.readfrom_mem(addr, 0x24, 2), "little")
            print("AQI:", aqi, "  TVOC:", tvoc, "ppb   eCO2:", eco2, "ppm")
        time.sleep(2)
```

## Code Explanation

This program first probes the ENS160 address, wakes it and applies compensation, then loops reading AQI/TVOC/eCO2. Let's look at it in sections:

**1. Probe the address (0x53 / 0x52)**

```python
i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)

addr = None
for candidate in (0x53, 0x52):
    try:
        i2c.readfrom(candidate, 1)
        addr = candidate
        break
    except OSError:
        pass
```

*   SDA connects to **IO8**, SCL to **IO9**; try both addresses one by one — the one that returns data is the correct one.
*   `freq=100000` is the **100kHz** standard rate, more stable with long jumper wires.

**2. Wake up and apply temperature/humidity compensation (critical)**

```python
    i2c.writeto_mem(addr, 0x10, b'\x02')
    time.sleep(0.02)
    raw_t = int((25.0 + 273.15) * 64)
    raw_h = int(50.0 * 512)
    i2c.writeto_mem(addr, 0x13, bytes((raw_t & 0xFF, raw_t >> 8)))
    i2c.writeto_mem(addr, 0x15, bytes((raw_h & 0xFF, raw_h >> 8)))
```

*   Write `0x02` to OPMODE **0x10** to switch to standard mode; without this, data stays 0; wait 20 ms after writing for the chip to actually switch.
*   Write temperature to **0x13** and humidity to **0x15**, each 2 bytes with the low byte first; use 25°C/50%RH as default compensation, temperature in 1/64K units, humidity in 1/512%RH.

**3. Check status and read data (main loop)**

```python
        status = (i2c.readfrom_mem(addr, 0x20, 1)[0] >> 2) & 0x03
        if status == 1:
            print("warm-up ... readings not stable yet")
        elif status == 3:
            print("invalid output, check the sensor")
        else:
            aqi = i2c.readfrom_mem(addr, 0x21, 1)[0]
            tvoc = int.from_bytes(i2c.readfrom_mem(addr, 0x22, 2), "little")
            eco2 = int.from_bytes(i2c.readfrom_mem(addr, 0x24, 2), "little")
            print("AQI:", aqi, "  TVOC:", tvoc, "ppb   eCO2:", eco2, "ppm")
        time.sleep(2)
```

*   DATA_STATUS **bits 1:0** are the "data ready" flag, and **bits 3:2** are the validity flag, so shift right by 2 then take two bits (`>> 2 & 0x03`). Writing only `& 0x03` gets the ready bit, which is always 3 in normal operation, causing a constant false "invalid output".
*   Validity: 0 = normal, 1 = warm-up, 2 = first calibration, 3 = invalid; do not print fake data during warm-up.
*   Print order is the same as Arduino: **AQI → TVOC → eCO2**, one round every 2 seconds.

## Experiment Steps

1. Connect the ENS160 module and board according to the wiring table.
2. Copy the code into Thonny or a similar tool, connect the board, upload, and run.
3. Open Thonny's Shell area and observe the output (Thonny automatically shows print output; no baud rate needed).
4. After the first 3 minutes of warm-up finish and status returns to normal, breathe onto the sensor (or bring an alcohol swab near it) and observe whether TVOC, eCO2, and AQI rise; move away and later watch the values fall back.

## Expected Results

After power-on, the serial port outputs a line of three values every 2 seconds, e.g. `AQI: 1  TVOC: 22 ppb   eCO2: 400 ppm` (in the screenshot AQI is constantly `1`, TVOC between `18`~`35` ppb, eCO2 between `400`~`425` ppm). Values are low with fresh air; near alcohol or perfume, TVOC, eCO2, and AQI rise noticeably.

Serial Output:
![Img](../../media/mp_serial-08.png)

## FAQ and Safety Tips

**Problem: no data at all on the serial port**
Cause: wrong I2C address or pins, so the module is not recognised.
Solution: check SDA is on GPIO8 and SCL on GPIO9, confirm the module is powered, and upload the code again.

**Problem: values stay at 0**
Cause: OPMODE=0x02 was not written, so the module stays in deep sleep without measuring.
Solution: confirm the code writes 0x02 to register 0x10; if still 0, check SDA=IO8, SCL=IO9 wiring and the 5V supply.

**Problem: keeps printing `invalid output, check the sensor`, no data no matter how long you wait**
Cause: wrong status bit or temperature/humidity written to the wrong register. In `DATA_STATUS`, bits 1:0 are the ready flag (always 3 in normal operation), while the validity flag is in bits 3:2 and requires `>> 2 & 0x03`; temperature must be written to 0x13 and humidity to 0x15 — writing the wrong registers leaves readings permanently invalid.
Solution: check `(reg >> 2) & 0x03` and the `0x13`/`0x15` writes against this project's code; after fixing, upload again — the first 3 minutes will print `warm-up ... readings not stable yet`, then data appears normally.

**Problem: values jump a lot or are unstable**
Cause: the module has not warmed up or there is environmental interference.
Solution: wait for the 3-minute warm-up to complete after power-on before observing, and stay away from strong airflow.

Safety note: connect the ENS160 module to 5V power (red V on the onboard I2C BUS); disconnect power before wiring to avoid a short circuit; do not touch the sensor surface with bare hands and keep the module clean.
