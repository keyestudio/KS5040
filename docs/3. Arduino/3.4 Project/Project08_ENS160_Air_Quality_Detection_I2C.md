# Project 8: ENS160 Air Quality Detection (I2C)

## Overview

Read TVOC, eCO2, and AQI data from the ENS160 module over the I2C bus, learning how to use the Wire library and how to address devices sharing a bus.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `DFRobot_ENS160.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio 2021 new DIY electronic building block ENS160 air quality sensor TVOC, eCO2, AQI, black, eco-friendly ×1 | ![Img](../../media/thumb_ens160.png) |
|Jumper Wire Male to Male 20 cm ×4| ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

ENS160 is an air quality sensor module that measures TVOC (total volatile organic compounds), eCO2 (equivalent carbon dioxide), and AQI (air quality index). It looks like a small black box with four pins and talks to the board over an I2C interface. This sensor is common in air purifiers and indoor environment monitors; power it and connect the I2C wires and it turns air data into a digital signal.

**ENS160 Air Quality Module (KS6083)**

|Parameter|Specification|
| --- | --- |
| Power Supply | 3.3-5.5V (this kit uses 5V) |
|Operating Current| 29mA |
| Warm-up Time | Under 3 minutes |
| Interface / Address | I2C; 0x52 or 0x53 (the program probes both) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
| Measured Parameters / Range | eCO2 400-65000ppm; TVOC 0-65000ppb; AQI levels 1-5 |
| Pins / Dimensions | 4-pin 2.54mm header; 30x20x7.5mm |

> Note: the module comes in two address versions, 0x52 and 0x53, and the program tries both; after power-up it warms up for about 3 minutes before readings settle.

## How It Works

Inside the ENS160 is a gas sensing element, and once powered it sends measurement results to the board over the I2C bus. I2C is like two shared "chat lines": one clock line (SCL) sets the pace and one data line (SDA) carries the information, and several devices can share these two lines. The board uses the Wire library to read values from the sensor registers at address 0x53, then prints TVOC, eCO2, and AQI over serial. The module runs at 5V with very little current, so it places no burden on the board.

## Wiring Guide

Power off the board first, then connect the ENS160 module to the board with jumper wires. The idea is to have the board talk to the sensor over the on-board I2C bus while supplying 5V power and ground.

|Component Pin|Board Area and Pin|Description|
|--------|------------------|------|
| Module VCC | On-board I2C BUS red V header (5V) | Connect to 5V |
| Module GND | On-board I2C BUS black G header | Ground |
| Module SDA | On-board I2C BUS yellow SDA header (GPIO8) | Data line |
| Module SCL | On-board I2C BUS white SCL header (GPIO9) | Clock line |

Note that the module pin order must not be reversed. The I2C wires plug directly into the on-board I2C BUS header; do not mix in other areas. Check once more after wiring before powering up.

![Img](../../media/fritzing_08_ens160.png)

## Example Code

This program finds the ENS160 over I2C (auto-detecting 0x53 or 0x52), puts it into standard measurement mode, and then prints AQI, TVOC, and eCO2 every 2 seconds.

```cpp
/*
 * Filename    : Project08_ENS160_Air_Quality_Detection_I2C
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <Wire.h>
#include <DFRobot_ENS160.h>

DFRobot_ENS160_I2C ens53(&Wire, 0x53); // Module variant marked 0x53
DFRobot_ENS160_I2C ens52(&Wire, 0x52); // Module variant marked 0x52
DFRobot_ENS160_I2C *ens = nullptr; // The one that responded during detection

void setup() {
  Serial.begin(115200);
  Wire.begin(8, 9); // SDA=GPIO8, SCL=GPIO9
  delay(1000);

  // begin() reads PART_ID to verify the chip and sets OPMODE to standard mode
  if (ens53.begin() == NO_ERR) {
    ens = &ens53;
  } else if (ens52.begin() == NO_ERR) {
    ens = &ens52;
  }

  if (ens == nullptr) {
    Serial.println("ENS160 not found: check SDA=IO8 SCL=IO9 and 5V");
    return;
  }

  ens->setPWRMode(ENS160_STANDARD_MODE); // Enter standard measurement mode; otherwise data stays at 0
  ens->setTempAndHum(25.0, 50.0); // Without a temp/humidity sensor, compensate with 25 C / 50%RH as a default
  Serial.println("ENS160 ready, warm-up about 3 min");
}

void loop() {
  if (ens == nullptr) {  // If no chip was found, don't spin and print
    delay(1000);
    return;
  }

  // 0 normal / 1 warm-up (3 min after power-on) / 2 first-power-on calibration (first hour) / 3 invalid data
  const uint8_t st = ens->getENS160Status();
  if (st == 1) {
    Serial.println("warm-up ... readings not stable yet");
  } else if (st == 3) {
    Serial.println("invalid output, check the sensor");
  } else {
    Serial.print("AQI: ");
    Serial.print(ens->getAQI());
    Serial.print("   TVOC: ");
    Serial.print(ens->getTVOC());
    Serial.print(" ppb   eCO2: ");
    Serial.print(ens->getECO2());
    Serial.println(" ppm");
  }
  delay(2000);
}
```

## Code Explanation

This program initialises the ENS160 first and then reads three values in a loop. Let us go through it block by block:

**1. Two I2C addresses (global definition)**

```cpp
DFRobot_ENS160_I2C ens53(&Wire, 0x53); // the 0x53 silk-screen version
DFRobot_ENS160_I2C ens52(&Wire, 0x52); // the 0x52 silk-screen version
DFRobot_ENS160_I2C *ens = nullptr; // the one that responded
```

*   `#include <Wire.h>` is the I2C bus library: SDA carries data and SCL sets the beat, and many devices can hang on one bus, told apart by **address**.
*   This module comes in **0x53 and 0x52** address versions (check the silkscreen; some become 0x52 when the SDO pin is grounded), so the program creates two objects first and then uses the pointer `ens` to point at whichever one actually answers, calling everything later through `ens->`.
*   The reason for using the library instead of raw `Wire` is that this chip has details such as little-endian two-byte registers and the need to write the mode register before data appears, and the library wraps all of that for us.

**2. What begin() does (setup function)**

```cpp
  if (ens53.begin() == NO_ERR) {
    ens = &ens53;
  } else if (ens52.begin() == NO_ERR) {
    ens = &ens52;
  }
```

*   `begin()` does two things internally: first it reads `PART_ID` (register 0x00) to confirm the chip really is an ENS160, then it sets the operating mode to standard mode.
*   When no address answers it returns `-1` (`ERR_DATA_BUS`), so this one call also serves as "find the device" and saves separate scanning code.
*   Only a return of `NO_ERR` (that is, 0) counts as success; if both fail the wiring is bad, and the program prints a message and stops.

**3. Standard mode and compensation (setup function)**

```cpp
  ens->setPWRMode(ENS160_STANDARD_MODE); // enter standard mode, otherwise the data stays 0
  ens->setTempAndHum(25.0, 50.0); // with no temp/humidity sensor, compensate at 25 C / 50 %RH for now
```

*   At power-up the chip stays in **DEEP SLEEP** and does not measure. Write `0x02` (STANDARD) to the OPMODE register (0x10) to start periodic sampling - **this is the step most easily missed in this project**, and skipping it leaves the data at 0 forever.
*   `setTempAndHum()` writes the ambient temperature and humidity into 0x13/0x14, and the chip uses those values to correct the gas concentration for temperature drift. This project has no temperature/humidity sensor yet, so typical indoor values of 25 °C and 50 %RH are used; once DHT11 is added, the measured values replace them.

**4. Reading the status bits (loop function)**

```cpp
  const uint8_t st = ens->getENS160Status();
```

*   The status register is 0x20 (`DATA_STATUS`), and bits 2-3 are called `VALIDITY_FLAG`: **0 normal, 1 warming up (3 minutes after power-up), 2 first-time calibration (the first hour), 3 output invalid**.
*   During warm-up the registers hold 0 or jump around at random, so check the status before reading, or that "0" will fool you into thinking the module is broken.
*   Status 2 appears only during the sensor's first hour of power (factory calibration); the data is readable then but optimistic, and it switches to 0 automatically after an hour.

**5. Reading the three values (loop function)**

```cpp
    Serial.print("AQI: ");
    Serial.print(ens->getAQI());
    Serial.print("   TVOC: ");
    Serial.print(ens->getTVOC());
    Serial.print(" ppb   eCO2: ");
    Serial.print(ens->getECO2());
    Serial.println(" ppm");
```

*   AQI is at **0x21** (1 byte, levels 1-5), TVOC at **0x22** (2 bytes, unit ppb), and eCO2 at **0x24** (2 bytes, unit ppm).
*   Both two-byte registers are **little-endian** (low byte first), and the library already assembles them, so you do not need to combine `(hi << 8) | lo` yourself.
*   AQI levels 1-5 mean **excellent / good / moderate / poor / very poor** (the EU UBA index), so in a project you can use the number to explain "how the air is today".

## Experiment Steps

1. Connect the ENS160 module to the board according to the wiring table (VCC to red V (5V), GND to G, SDA to IO8, SCL to IO9).
2. Copy the code into the Arduino IDE, select the ESP32S3 Pro board and port, and upload.
3. Open the serial monitor at 115200 baud.
4. First check whether the opening lines print `ENS160 ready, warm-up about 3 min`, then wait 3 minutes.
5. After 3 minutes watch the three values; breathe on the module or bring an alcohol swab near it and see whether TVOC and eCO2 rise.

## Expected Results

After uploading, the serial port outputs one line of three values every 2 seconds, for example `AQI: 1   TVOC: 28 ppb   eCO2: 410 ppm` (in the screenshot AQI stays at `1`, TVOC moves between `23` and `33` ppb, and eCO2 between `400` and `421` ppm).
Breathe on the module or bring an alcohol swab close and TVOC climbs first (hundreds of ppb), eCO2 follows, and AQI jumps from 1 to 2 or 3; after you move it away everything slowly falls back.
If it keeps printing `invalid output`, the module has not entered measurement mode or is underpowered.

Serial Output:
![Img](../../media/arduino_serial-08.png)

## FAQ and Safety Tips

**Problem: it keeps printing `ENS160 not found`**
Cause: the I2C wires are wrong, the module has no power, or the address version does not match the program.
Fix: confirm SDA goes to **IO8** and SCL to **IO9** (reversed means no answer at all), and VCC to 5V (I2C BUS red V); the program tries both addresses, so if both fail it is almost certainly wiring. The on-board I2C BUS header has four pins in a group, so do not plug into the neighbouring wrong pins.

**Problem: the module is found, but the data is 0 all day**
Cause: `setPWRMode(ENS160_STANDARD_MODE)` was missed and the chip is still in DEEP SLEEP; or the code reads status register 0x20 instead of AQI at 0x21.
Fix: confirm both lines are present; if you cannot see why, print the value of `getENS160Status()` first - it should be 1 within 3 minutes and 0 afterwards.

**Problem: values slowly improve but are never accurate**
Cause: warm-up has not finished, or the temperature/humidity compensation uses default values.
Fix: wait at least 3 minutes after power-up; a sensor used for the first time needs 1 hour of continuous power to finish factory calibration; if possible, replace the values in `setTempAndHum()` with measured room temperature and humidity (which is what happens once DHT11 is connected).

**Safety note**: the module runs at 5V (I2C BUS red V); do not reverse the SDA/SCL wires; the sensor contains a heating element, so it is normal for it to feel slightly warm in use; do not press it with your hand for a long time; power off before plugging or unplugging jumper wires.
