# Project 26: BLE Temperature & Humidity and Air Quality Alarm

## Overview

Monitor temperature, humidity, and air quality every 2 seconds with DHT11 and ENS160 and sound the buzzer when limits are exceeded: a **red light** for over-temperature and an **orange light** for worsening air, green when normal and blue when disarmed; a phone can arm, disarm, and change the thresholds over BLE.

> <span style="color: rgb(255, 76, 65);">**Import the libraries needed for this project**: this project uses `DHT_sensor_library.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you don't know how to import a library, see the [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| DHT11 temperature and humidity, eco-friendly ×1 | ![Img](../../media/thumb_dht11.png) |
| Module ENS160 air quality sensor (I2C, 5V) x1 | ![Img](../../media/thumb_ens160.png) |
| Buzzer, passive, 12*8.5MM, 5V, 2K, separate type, RoHS x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| LED F5 full-colour RGB, transparent, common cathode, RoHS x1 | ![Img](../../media/thumb_led_rgb.png) |
| Resistor, metal film colour band, 1/4W 1%, 220Ω x3 | ![Img](../../media/thumb_resistor_220r.png) |
| Resistor 1kΩ x1 | ![Img](../../media/thumb_resistor_1k.png) |
| Resistor 10kΩ x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/12-strand copper, 24AWG x13 | ![Img](../../media/thumb_dupont_mf.png) |

## How It Works

The new part in this project is the **ENS160**; everything else chains together the DHT11, BLE, breathing-light PWM, and buzzer already learned.

The **ENS160** is a metal-oxide gas sensor on the I2C bus (only SDA and SCL) at address `0x53`, reporting AQI (levels 1-5, 1 being best), TVOC (ppb), and eCO2 (ppm), with the registers at `0x21`, `0x22`, and `0x24` respectively. Two things matter: at power-up it stays in DEEP SLEEP (`0x00`) and **does not measure gas**, so you must write `0x02` to OPMODE (`0x10`) to switch to STANDARD before sampling starts - skip that and AQI stays at 1 while TVOC and eCO2 stay at 0; and it warms up for about 3 minutes after power-up, during which readings of 1 and 0 are normal.

Main ENS160 parameters:

|Parameter|Specification|
| --- | --- |
| Power Supply | 3.3-5.5V (this kit uses 5V) |
|Operating Current| 29mA |
| Warm-up Time | Under 3 minutes |
| Interface / Address | I2C; 0x53 (some batches are marked 0x52, and the program tries both addresses) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
| Measured Parameters / Range | AQI levels 1-5; TVOC 0-65000ppb; eCO2 400-65000ppm |
| Pins / Dimensions | 4-pin 2.54mm header; 30x20x7.5mm |

The DHT11 reading is displayed and also fed to the ENS160 for compensation, and then temperature and AQI are each compared with their threshold to produce **four states** - just look at the light to know what the board is saying:

| Order | State | When it occurs | RGB light colour | Buzzer | End of the phone status string |
|:--:|------|----------------|-----------|--------|----------------|
| (1) | Disarmed OFF | The phone has sent `OFF` and the alarm is switched off - after that, no matter how hot or how bad the air, nothing happens | **Blue** `(0, 0, 255)` | No sound | `OFF` |
| (2) | Over-temperature HOT | Armed, and temperature >= `tempLimit` (default 28 °C) | **Red** `(255, 0, 0)` | 2000 Hz continuous | `HOT` |
| (3) | Bad air AIR | Armed and temperature normal, but AQI >= `AQI_LIMIT` (default 3) | **Orange** `(255, 110, 0)` | 1500 Hz continuous | `AIR` |
| (4) | Normal ARM | Armed, with both temperature and air in range | **Green** `(0, 255, 0)` | No sound | `ARM` |

The decision asks (1) -> (2) -> (3) in order and **the first one that holds wins**: when disarmed it shows blue even if limits are exceeded; when temperature and air are both out of range it stops at (2) showing red (over-temperature takes priority), never "half red, half orange". The colour is mixed from three PWM channels, red, green, and blue, with `analogWrite()` taking 0-255, so red 255 with green 110 gives orange and all three at once give white, which is why normal only lights green.

BLE handles arming, disarming, and changing thresholds, and pushes the same round's state to the phone. The status string `T:26 H:57 AQI:1 ARM` has each field as "label:value": `T:` temperature, `H:` humidity, `AQI:` the air level, and the last field is the state (one to one with the light colour); a BLE notification carries 20 bytes and this line is 19, so TVOC and eCO2 go in a second line `TVOC:49 eCO2:455` (49 ppb and 455 ppm), and both lines together make one complete round of data.

![Img](../../media/diagram_26_ble_alarm.png)

## Wiring Guide

Power off first, insert DHT11, ENS160, the buzzer, and the RGB LED into the breadboard, then connect the three 220 ohm resistors and the buzzer's transistor drive resistors. ENS160, the buzzer, and the RGB LED take power from red V and black G, while DHT11's VDD goes separately to 3V3 in the bottom POWER area and its signal wire to yellow S. The ENS160 uses the on-board I2C BUS header group, and the module already has pull-up resistors soldered on, so none need adding. The buzzer does not connect to IO10 directly: IO10 controls an NPN transistor through a 1kΩ resistor, the 10kΩ resistor pulls the base down to GND, and the buzzer's 5V operating current is switched by the transistor, with the GPIO only providing the control signal.

|Component Pin|Board Pin|Description|
|----------|------------|------|
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | Connect to 3.3V |
| DHT11 DATA (pin 2) | Top digital area yellow S header (silkscreen IO47, GPIO47) | Single-bus data |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Black G header in the top digital area | Ground |
| IO10 -> 1kΩ resistor -> transistor base | Top digital area yellow S header (silkscreen IO10, GPIO10) | Buzzer PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Black G header in the top digital area | Base pull-down, prevents false triggering |
| Transistor emitter | Black G header in the top digital area | Ground |
| Buzzer positive (long leg) | V in the POWER area (5V) | 5V supplies the operating current |
| Buzzer negative (short leg) -> transistor collector | - | Switched on and off by the transistor |
| RGB LED longest leg (common cathode) | Black G header in the top digital area | Common negative |
| RGB LED R pin | Through a 220 ohm resistor to yellow S header (silkscreen IO12, GPIO12) | Red channel |
| RGB LED G pin | Through a 220 ohm resistor to yellow S header (silkscreen IO13, GPIO13) | Green channel |
| RGB LED B pin | Through a 220 ohm resistor to yellow S header (silkscreen IO11, GPIO11) | Blue channel |
| ENS160 VCC | On-board I2C BUS red V | Connect to 5V |
| ENS160 GND | On-board I2C BUS black G | Ground |
| ENS160 SDA | On-board I2C BUS yellow SDA header (silkscreen IO8, GPIO8) | I2C data line |
| ENS160 SCL | On-board I2C BUS white SCL header (silkscreen IO9, GPIO9) | I2C clock line |

Points to watch: on a common-cathode RGB LED the longest leg is the common negative and goes to G, and the other three, counting from the side nearest the longest leg, are usually red, green, and blue, though batches differ, so try them one at a time through 220 ohms first. The buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO10; the buzzer is polarised, and reversing it makes it silent without damage. ENS160 VCC goes to 5V (on-board I2C BUS red V), and reversing SDA/SCL likewise gives no data.

![Img](../../media/fritzing_26_BLE_alarm_wiring.png)

## Example Code

Read temperature, humidity, and air quality every 2 seconds, control the buzzer and RGB LED by threshold, and at the same time receive arm, disarm, and threshold-change commands over BLE and push the state back to the phone.

```cpp
/*
 * Filename    : Project26_BLE_Temperature_and_Humidity_and_Air_Quality_Alarm
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
#include <DHT.h>
#include <Wire.h>

#define SERVICE_UUID           "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"
#define CHARACTERISTIC_UUID_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"
#define CHARACTERISTIC_UUID_TX "6E400003-B5A3-F393-E0A9-E50E24DCCA9E"

#define DHTPIN 47
#define DHTTYPE DHT11
#define BUZZER_PIN 10
#define RGB_R 12
#define RGB_G 13
#define RGB_B 11

#define I2C_SDA 8
#define I2C_SCL 9
#define ENS160_ADDR 0x53
#define AQI_LIMIT 3

DHT dht(DHTPIN, DHTTYPE);
bool deviceConnected = false;
bool alarmEnabled = true;
float tempLimit = 28.0;
float lastTemp = 0;
float lastHum = 0;
int lastAqi = 0;
unsigned int lastTvoc = 0;
unsigned int lastEco2 = 0;
bool ensOk = false;
BLECharacteristic* pTxCharacteristic;

class MyServerCallbacks : public BLEServerCallbacks {
  void onConnect(BLEServer* pServer) {
    deviceConnected = true;
    Serial.println("BLE device connected!");
  }
  void onDisconnect(BLEServer* pServer) {
    deviceConnected = false;
    Serial.println("BLE device disconnected, restarting advertising...");
    pServer->startAdvertising();
  }
};

class MyCallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic* pCharacteristic) {
    String rxValue = String(pCharacteristic->getValue().c_str());
    rxValue.trim();
    if (rxValue.length() == 0) {
      return;
    }
    Serial.println("Command received: " + rxValue);

    // String::toUpperCase() works in place and returns void, so the upper-case
    // copy has to be built first - chaining ".toUpperCase().startsWith()" will
    // not compile.
    String cmd = rxValue;
    cmd.toUpperCase();

    if (cmd == "ON") {
      alarmEnabled = true;
      Serial.println("Alarm armed");
    } else if (cmd == "OFF") {
      alarmEnabled = false;
      Serial.println("Alarm disarmed");
    } else if (cmd.startsWith("T")) {
      // "T30" and "T:30" both work, so the command can be copied
      // straight from the status line shown on the phone.
      String arg = cmd.substring(1);
      arg.replace(":", "");
      arg.replace("：", ""); // full-width colon typed by a Chinese IME
      float value = arg.toFloat();
      if (value > 0 && value < 60) {
        tempLimit = value;
        Serial.print("Temperature limit set to ");
        Serial.println(tempLimit);
        if (deviceConnected) {
          String ack = "LIM=" + String((int)tempLimit);
          pTxCharacteristic->setValue(ack.c_str());
          pTxCharacteristic->notify();
        }
      }
    }
  }
};

void ensWriteReg(uint8_t reg, uint8_t val) {
  Wire.beginTransmission(ENS160_ADDR);
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission();
}

uint8_t ensReadByte(uint8_t reg) {
  Wire.beginTransmission(ENS160_ADDR);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(ENS160_ADDR, (uint8_t)1);
  if (Wire.available()) {
    return Wire.read();
  }
  return 0;
}

unsigned int ensReadWord(uint8_t reg) {
  Wire.beginTransmission(ENS160_ADDR);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(ENS160_ADDR, (uint8_t)2);
  if (Wire.available() >= 2) {
    uint8_t lo = Wire.read();
    uint8_t hi = Wire.read();
    return (unsigned int)lo | ((unsigned int)hi << 8);
  }
  return 0;
}

bool ensBegin() {
  // PART_ID is 0x0160 (little-endian); power-on default is DEEP SLEEP (0x00),
  // so write 0x02 to OPMODE to switch straight to STANDARD mode.
  unsigned int partId = ensReadWord(0x00);
  if (partId != 0x0160) {
    return false;
  }
  ensWriteReg(0x10, 0x02);
  return true;
}

void ensSetTempHum(float t, float h) {
  // Compensation units: 1/64 K and 1/512 %RH.
  unsigned int rawT = (unsigned int)((t + 273.15) * 64.0);
  unsigned int rawH = (unsigned int)(h * 512.0);
  ensWriteReg(0x13, (uint8_t)(rawT & 0xFF));
  ensWriteReg(0x14, (uint8_t)(rawT >> 8));
  ensWriteReg(0x15, (uint8_t)(rawH & 0xFF));
  ensWriteReg(0x16, (uint8_t)(rawH >> 8));
}

void showColor(int r, int g, int b) {
  analogWrite(RGB_R, r);
  analogWrite(RGB_G, g);
  analogWrite(RGB_B, b);
}

void setup() {
  Serial.begin(115200);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(RGB_R, OUTPUT);
  pinMode(RGB_G, OUTPUT);
  pinMode(RGB_B, OUTPUT);
  showColor(0, 0, 80);

  dht.begin();
  Wire.begin(I2C_SDA, I2C_SCL);
  ensOk = ensBegin();

  BLEDevice::init("ESP32-BLE-Alarm");
  BLEServer* pServer = BLEDevice::createServer();
  pServer->setCallbacks(new MyServerCallbacks());

  BLEService* pService = pServer->createService(SERVICE_UUID);

  pTxCharacteristic = pService->createCharacteristic(
    CHARACTERISTIC_UUID_TX,
    BLECharacteristic::PROPERTY_NOTIFY
  );
  pTxCharacteristic->addDescriptor(new BLE2902());

  BLECharacteristic* pRxCharacteristic = pService->createCharacteristic(
    CHARACTERISTIC_UUID_RX,
    BLECharacteristic::PROPERTY_WRITE
  );
  pRxCharacteristic->setCallbacks(new MyCallbacks());

  pService->start();
  pServer->getAdvertising()->start();
  Serial.println("BLE service started; search for 'ESP32-BLE-Alarm' in a phone app and connect");
  Serial.println("Commands: ON = arm / OFF = disarm / T30 = set limit to 30 C");
}

void loop() {
  static unsigned long lastRead = 0;
  if (millis() - lastRead < 2000) {
    return;
  }
  lastRead = millis();

  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (isnan(t) || isnan(h)) {
    Serial.println("Read failed, keeping the last valid values");
  } else {
    lastTemp = t;
    lastHum = h;
  }

  if (ensOk) {
    ensSetTempHum(lastTemp, lastHum);
    lastAqi = ensReadByte(0x21);
    lastTvoc = ensReadWord(0x22);
    lastEco2 = ensReadWord(0x24);
  }

  Serial.print("Temperature: ");
  Serial.print(lastTemp);
  Serial.print(" C  Humidity: ");
  Serial.print(lastHum);
  Serial.print(" %  AQI: ");
  Serial.print(lastAqi);
  Serial.print("  TVOC: ");
  Serial.print(lastTvoc);
  Serial.print(" ppb  eCO2: ");
  Serial.print(lastEco2);
  Serial.println(" ppm");

  bool tempAlarm = lastTemp >= tempLimit;
  bool airAlarm = lastAqi >= AQI_LIMIT;
  // One colour per state: blue = disarmed, green = armed and normal,
  // red = too hot, orange = bad air.
  const char* state;
  if (!alarmEnabled) {
    showColor(0, 0, 255); // blue
    noTone(BUZZER_PIN);
    state = "OFF";
  } else if (tempAlarm) {
    showColor(255, 0, 0); // red
    tone(BUZZER_PIN, 2000);
    state = "HOT";
  } else if (airAlarm) {
    showColor(255, 110, 0); // orange: red plus a little green
    tone(BUZZER_PIN, 1500);
    state = "AIR";
  } else {
    showColor(0, 255, 0); // green
    noTone(BUZZER_PIN);
    state = "ARM";
  }

  if (deviceConnected) {
    // Default ATT MTU is 23, so ONE notification carries only 20 bytes.
    // The five numbers therefore go out as two lines:
    //   "T:26 H:57 AQI:1 ARM"  -> 19 bytes
    //   "TVOC:49 eCO2:455"     -> 16 bytes
    String status = "T:" + String((int)lastTemp) + " H:" + String((int)lastHum) +
                    " AQI:" + String(lastAqi) + " " + String(state);
    pTxCharacteristic->setValue(status.c_str());
    pTxCharacteristic->notify();

    String air = "TVOC:" + String(lastTvoc) + " eCO2:" + String(lastEco2);
    pTxCharacteristic->setValue(air.c_str());
    pTxCharacteristic->notify();
  }
}
```

## Code Explanation

This program is like assigning a duty officer to the room: it measures every 2 seconds, shows red for over-temperature and orange for bad air, and the phone can remotely tell it to "start work" or "clock off". The pin numbers are all in the wiring table; let us go through it block by block:

**1. ENS160 initialisation (setup function)**

```cpp
  Wire.begin(I2C_SDA, I2C_SCL);
  ensOk = ensBegin();
```

*   `Wire.begin(I2C_SDA, I2C_SCL)` opens the bus on IO8 and IO9. **Without this line every `Wire.xxx` call afterwards reads nothing**.
*   It first reads two bytes at `0x00` and only considers the chip found if they combine to `0x0160`; the combination is `low_byte | (high_byte << 8)` because the chip stores little-endian.
*   AQI is one byte, read with `ensReadByte`, while TVOC and eCO2 are two bytes, read with `ensReadWord`. The `false` in `endTransmission(false)` means **no stop bit is sent**, so "write the register number + read the data" form one transaction; writing `true` gives no data.
*   Compensation units are `1/64 kelvin` and `1/512 %RH`: 21.5C becomes 18857 and 55% becomes 28160; passing degrees Celsius makes the chip compute wrongly.

**2. Command parsing and reporting (MyCallbacks function)**

```cpp
    String rxValue = String(pCharacteristic->getValue().c_str());
    rxValue.trim();
    if (rxValue.length() == 0) {
      return;
    }
```

*   `trim()` removes the spaces and newlines the app adds, otherwise `"ON\n"` does not match `"ON"`; `equalsIgnoreCase()` makes `ON` / `OFF` case-insensitive. Note that **`String::toUpperCase()` modifies in place and returns `void`**, so you cannot write a chained call like `rxValue.toUpperCase().startsWith("T")` (that is a compile error, `invalid use of 'void'`); instead copy first with `String cmd = rxValue;`, then call `cmd.toUpperCase();`, and test with `cmd` throughout, which also recognises `t35` and `t:35`; `substring(1)` takes the number after `T`, and `if (value > 0 && value < 60)` filters out garbage.
*   In `arg`, `replace` first deletes the colon and then `toFloat()` is applied - both `T35` and `T:35` copied from the screen work, and a full-width colon typed with a Chinese input method is removed too; `replace` modifies `arg` in place, so no return value needs storing.
*   Reporting goes through the TX characteristic's `PROPERTY_NOTIFY` (with `BLE2902`, or the phone cannot subscribe), and commands come through the RX characteristic's `PROPERTY_WRITE`; writing to the wrong characteristic does nothing.
*   Why send two lines: **the default BLE MTU is 23 bytes, leaving only 20 bytes per notification**; cramming five values into one line reaches 42 bytes and is truncated in apps that do not negotiate the MTU. Split into 19 + 16 bytes, neither exceeds the limit.

**3. Sampling and the four-state lighting (loop function)**

```cpp
  static unsigned long lastRead = 0;
  if (millis() - lastRead < 2000) {
    return;
  }
  lastRead = millis();
```

*   A `static` variable is initialised once and remembers the last reading time; the subtraction continues only at 2000, which both keeps the DHT11 interval and avoids `delay()` blocking the Bluetooth callbacks.
*   `isnan(t)` catches invalid readings, in which case the previous value is kept so garbage is not compared.
*   **Four colours for four states**: disarmed is **blue** `showColor(0, 0, 255)`, normal is **green** `(0, 255, 0)`, over-temperature is **red** `(255, 0, 0)`, and bad air is **orange** `(255, 110, 0)`; orange is red plus a little green, with more green turning it yellow and less turning it reddish.
*   The four branches are `if / else if / else if / else`, and **the first one that holds from the top decides**: when not armed it shows only blue no matter how hot; when temperature and air are both out of range it stops at the over-temperature branch and shows red.
*   Each branch assigns `state` (`OFF/HOT/AIR/ARM`) on the way through, and the report below uses it directly - **the decision is made only once per round**, so the light colour and the phone text can never disagree.
*   The two alarms also differ in pitch - **2kHz** for temperature and **1500Hz** for bad air - so you can tell which limit was exceeded with your eyes closed.

## Phone-Side Steps (LightBlue as the Example)

Use **LightBlue** (the same app as project 17): **just search for LightBlue (by developer Punch Through) in your phone's app store and install it**, free, available for iPhone/iPad and Android (Android 8.0 or later). It lists every service and characteristic, and can both subscribe to notifications and write commands.

> The screenshots below are from project 17 (the same app, Android version). The device name there is `ESP32-BLE-Control` and the pushed content is `LED:OFF`; for this project look for **ESP32-BLE-Alarm**, with `T:26 H:57 AQI:1 ARM` and `TVOC:49 eCO2:455` as the pushed content. The button positions and taps are exactly the same.

**1. Scan and connect**: open the app and it scans automatically; find **ESP32-BLE-Alarm** in the `Peripherals Nearby` list and tap **Connect** on the right to enter the Peripheral page.

![Img](../../media/ble_config_01.jpg)

**2. Find the two characteristics**: under the service `6e400001` there are only two characteristics, identified by the tail number:

| Tail number | Property | Function |
|---|---|---|
| `6e400003` TX | receive / Notify | The board pushes text out -> watch the state |
| `6e400002` RX | send / Write | The phone writes text in -> send commands |

![Img](../../media/ble_config_02.jpg)

**3. Subscribe to TX**: tap `6e400003` to enter it and tap **Subscribe**; the top right still shows `Hex`, so tap it to change the format.

![Img](../../media/ble_config_03.jpg)

In the list that appears tap **UTF-8 String**, then tap **Save** in the top right. When the button becomes **Unsubscribe** the subscription worked, and the log area receives **two** lines every 2 seconds: one `T:26 H:57 AQI:1 ARM` immediately followed by `TVOC:49 eCO2:455`. Without subscribing you receive nothing at all, and this is the step most often missed.

![Img](../../media/ble_config_04.jpg)

**4. Write to RX**: go back to the characteristic list, tap `6e400002`, tap **Write New Value**, enter `ON`, `OFF`, or `T35` (writing `T:35` also works, in any case), confirm the top right shows **UTF-8 String**, and tap **Write** to send. If the app asks **Write with response** or **Write without response**, choose **with response** - the RX in the program is registered as `PROPERTY_WRITE`, and some phones do not receive writes made without response.

![Img](../../media/ble_config_08.jpg)

**5. See the result**: `OFF` turns the light blue and mutes the buzzer; `ON` restores green/red/orange; `T35` changes the temperature threshold, the serial port prints the new threshold, and the phone immediately receives an extra `LIM=35`. Switching back to the TX page shows the last field of the status string following along.

**6. The value shows as `0x5432352E...`**: this means the app is still in hexadecimal mode; tap `Hex` in the top right and switch to **UTF-8 String** to read it directly. The rule is two hex digits per character: `54 32 35 2E 31 20` is `T 2 5 . 1 space`, that is `T25.1 `.

**Remember three things**: commands are case-insensitive (`ON`/`on`, `OFF`/`off`, `T35`/`t35` all work); no leading or trailing spaces or newlines; write only to `6e400002`, since writing to `6e400003` does nothing.

## Experiment Steps

1. Power off, then per the wiring table connect DHT11 (DATA to `IO47`, VDD to 3V3 in the bottom POWER area), ENS160 (on-board I2C, V to 5V), the buzzer (IO10 through 1kΩ to the NPN transistor, 10kΩ base pull-down, buzzer between 5V and the transistor collector), and the RGB LED (`IO12`/`IO13`/`IO11`, each through 220 ohm).
2. Connect the board over USB and open the project `Project26_BLE_Temperature_and_Humidity_and_Air_Quality_Alarm` to upload.
3. Open the serial monitor (`115200`), look for "BLE service started", and within 2 seconds the RGB LED goes from blue to green.
4. On the phone, use **LightBlue** to find `ESP32-BLE-Alarm`, subscribe to the TX characteristic first and confirm **two** notifications arrive every 2 seconds (one status string and one TVOC/eCO2), then follow the "Phone-side steps" section above to write commands to the RX characteristic.
5. Write `T35` to the RX characteristic to change the threshold, `OFF` to disarm, and `ON` to arm (any case), and watch the RGB LED and buzzer.
6. Cover the DHT11 and breathe on it, or breathe on the ENS160, to trigger the temperature alarm (red light, 2kHz) and the air alarm (orange light, 1500Hz) respectively.

## Expected Results

The serial port prints temperature, humidity, AQI, TVOC, and eCO2 every 2 seconds; once the phone connects to **ESP32-BLE-Alarm** and subscribes to TX, it receives **two** notifications every 2 seconds: the status string `T:26 H:57 AQI:1 ARM` and a `TVOC:49 eCO2:455` line (plus an extra `LIM=35` when a threshold changes). Work through the table below and you will see all four light colours (commands in the table are case-insensitive, so `on` / `off` / `t35` work the same):

| What you do | RGB light | Buzzer | Phone status string |
|---|---|---|---|
| Power up (armed by default) | Dim blue `showColor(0, 0, 80)` first, then **green** after the first round of sampling | No sound | `T:26 H:57 AQI:1 ARM` |
| Cover the DHT11 and breathe on it until the temperature is 28 degrees or more | Green -> **red**, returning to green once it cools | 2000 Hz continuous | Last field becomes `HOT` |
| Breathe on the ENS160, or bring an alcohol swab close, until AQI is 3 or more | Green -> **orange**, returning to green after a few seconds | 1500 Hz continuous | Last field becomes `AIR` |
| Write `OFF` in the app | Any colour -> **blue** | Completely silent | Last field becomes `OFF` |
| Write `ON` in the app | Back to green (or straight to red/orange if the environment is bad) | Depends on the current state | Last field restored |
| Write `T35` in the app (`T:35` also works) | Red -> **green**, alarm cleared | Stops | An `LIM=35` first, then `ARM` |

On the phone there are **two** lines every 2 seconds: first `T:25 H:56 AQI:1 ARM`, immediately followed by `TVOC:56 eCO2:470`.

For the first two or three minutes AQI stays at 1 and TVOC and eCO2 are 0; that is warm-up, and the light stays green throughout - the sensor is not broken.

**Signs of success**: both alarms can be triggered (red light at 2000 Hz, orange light at 1500 Hz), the phone receives complete state notifications, and sending `OFF` immediately turns it blue and silent.

Demo Result:
![Img](../../media/project26_result.gif)

## FAQ and Safety Tips

**Problem: the phone cannot find the device, or writing ON / OFF / T35 does nothing**
Cause: the program is not running, phone Bluetooth is off; or you wrote to TX (read-only) or sent in HEX.
Fix: first check whether the serial port shows `BLE service started` and a temperature line every 2 seconds; if not, reflash. Once connected, write commands to `400002` (any case). After sending, watch the serial port: `Command received: ON` means the board got it, and if that line is missing you wrote to the wrong characteristic or never really connected.

**Problem: the light colour is wrong and orange and red are hard to tell apart**
Cause: the common-cathode RGB longest leg is not connected to G, or the three colour pins are in the wrong order; orange is red plus green, so too little green looks reddish.
Fix: connect the longest leg to G and test each colour with 3.3V through 220 ohms; if it looks too red, raise green to 160 (`showColor(255, 160, 0)`).

Safety note: ENS160 VCC goes to 5V (on-board I2C BUS red V); the buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO10; do not hold it against your ear while it sounds, since 2kHz close up for long periods is uncomfortable.
