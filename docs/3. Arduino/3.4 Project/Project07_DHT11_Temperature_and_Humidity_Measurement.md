# Project 7: DHT11 Temperature & Humidity Measurement

## Overview

Use library functions to read the DHT11 temperature and humidity sensor, understand single-bus communication, and display temperature and humidity in the serial monitor.

> <span style="color: rgb(255, 76, 65);">**Import the libraries needed for this project**: this project uses `DHT_sensor_library.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you don't know how to import a library, see the [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| DHT11 temperature and humidity, eco-friendly ×1 | ![Img](../../media/thumb_dht11.png) |
| Jumper wires male-to-male 20CM ×3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The DHT11 is a sensor that measures temperature and humidity at the same time. It looks like a small blue square with a grid; its four pins from left to right are VDD, DATA, NC, GND, with pin 3 unconnected — it does not matter whether you connect it. This sensor is common in household digital thermometers/hygrometers, air conditioners, and humidifiers: just supply power and it converts the surrounding temperature and humidity into electrical signals and sends them out.

**DHT11 Temperature & Humidity Sensor (22900027)**

|Item|Specification|
| --- | --- |
|Type| Digital temperature and humidity sensor (DHT11) |
|Pin| 4 pins, left to right VDD / DATA / NC / GND (pin 3 unconnected) |
|Power Supply| 3.3V |
|Interface| Single bus, DATA carries data on one wire, open-drain output |
|Range| 0~50°C ±2°C; 20~90%RH ±5%RH |
|Common Uses| Thermometer/hygrometer, air conditioner/humidifier, weather station |

## How It Works

Inside the DHT11 are a humidity-sensing element and a temperature-sensing element; once powered, it sends the measured values out through the data pin. Calling library functions in the program gives you the temperature and humidity directly, without parsing the complex signal yourself. Printing these values on the serial port lets you see changes in the current environment intuitively.

## Wiring Guide

First power off the board, then straddle the DHT11 across the middle gap of the breadboard with each pin on a separate row. The overall idea is for the board to receive the sensor's data through one digital pin while supplying the sensor with 3.3V power and ground (the DHT11 uses 3.3V, taken from 3V3 in the bottom POWER area).

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| DHT11 VDD (pin 1) | Bottom POWER area **3V3** (3.3V) |Connect to 3.3V|
| DHT11 DATA (pin 2) | Yellow S header in the top digital area (silkscreened IO47, GPIO47) | Data signal line |
| DHT11 NC (pin 3) | — |NC pin, leave unconnected|
| DHT11 GND (pin 4) | Black G header in the top digital area (silkscreened G) |Ground|

Be careful not to reverse the order of the DHT11's four pins: pin 1 VDD to 3V3 in the bottom POWER area, pin 2 DATA to IO47, pin 3 left unconnected, pin 4 GND to black G. The DHT11 is powered only by 3.3V — do not connect VDD to 5V (red V in the top digital area), which can easily burn out the module. After wiring, check once more against the table and confirm there is no short circuit before powering on.

![Img](../../media/fritzing_07_dht11.png)

## Example Code

This code makes the board read the DHT11's temperature and humidity every 2 seconds and print them to the serial port.

```cpp
/*
 * Filename    : Project07_DHT11_Temperature_and_Humidity_Measurement
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <DHT.h>

#define DHTPIN 47
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  if (isnan(h) || isnan(t)) {
    Serial.println("Read failed, check wiring");
    return;
  }
  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.print(" %\t");
  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.println(" °C");
  delay(2000);
}
```

## Code Explanation

This program calls in a "translator" library to understand the sensor's signals for us, then reports temperature and humidity every two seconds. Let's look at it in sections:

**1. Import the library and macro definitions (global definitions)**

```cpp
#include <DHT.h>

#define DHTPIN 47
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);
```

*   At the top, `#include <DHT.h>` imports the library; the DHT11 sends data over a single DATA line by pulse length, and measuring this strict **single-bus timing** yourself is troublesome, so the library wraps it into ready-made functions.
*   `#define DHTPIN 47`: the data pin is 47, corresponding to IO47 (GPIO means general-purpose input/output pin); `#define DHTTYPE DHT11` specifies the model so the library communicates with the correct timing.
*   `DHT dht(DHTPIN, DHTTYPE);` creates a sensor object named `dht`, through which all later reads and writes are done.

**2. Initialisation Setup (setup function)**

```cpp
  Serial.begin(115200);
  dht.begin();
```

*   `Serial.begin(115200)`: opens the serial port at baud rate **115200**.
*   `dht.begin()`: initialises the sensor so the board knows which pin and which model to talk to; it must run first, and only then can you read — the order cannot be reversed.

**3. Read and check validity (loop function)**

```cpp
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  if (isnan(h) || isnan(t)) {
    Serial.println("Read failed, check wiring");
    return;
  }
```

*   `dht.readHumidity()` and `dht.readTemperature()` read humidity and temperature directly into `float` variables `h` and `t`, with all timing details handled by the library. This is the core of the project!
*   `isnan(h) || isnan(t)`: the readings may be invalid; `isnan()` catches them and prints "read failed, check wiring" instead of printing garbage as a real temperature.
*   `return` ends the current loop round immediately, skipping the later prints and trying again next round.

**4. Print values and control the interval (loop function)**

```cpp
  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.print(" %\t");
  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.println(" °C");
  delay(2000);
```

*   `Serial.print` and `Serial.println` assemble the label, value, and unit into one line, e.g. "Temperature: 26 °C"; `println` also handles the newline.
*   `delay(2000)`: the sensor samples slowly, so two reads must be separated by **at least 2 seconds**; waiting **2000 milliseconds** here ensures a fresh value.

## Experiment Steps

1. Disconnect board power, insert the DHT11 on the breadboard, and connect VDD, DATA, and GND according to the wiring table.
2. Plug the USB cable into the board and open the Arduino IDE.
3. Select the correct board and port, copy the sample program, and upload.
4. After a successful upload, open the serial monitor and set the baud rate to 115200.

## Expected Results

After uploading, the serial monitor refreshes every 2 seconds, showing content like `Humidity: 54 %` and `Temperature: 24 °C`. The DHT11's resolution is 1% (temperature 1°C), so readings show only integers, no decimals. Cover the sensor with your hand or blow on it and the values change noticeably, indicating a successful read.

Serial Output:
![Img](../../media/arduino_serial-07.png)

## FAQ and Safety Tips

**Problem: serial keeps showing read failed**
Cause: pin wired incorrectly, a loose connection, or insufficient DHT11 power.
Solution: check that DATA is on IO47, VDD is on 3V3 in the bottom POWER area, and the jumper wires are firmly inserted, then upload the program again.

**Problem: values never change or jump a lot**
Cause: poor sensor contact or environmental interference.
Solution: reinsert the jumper wires firmly and place the sensor in a well-ventilated spot, then try again.
