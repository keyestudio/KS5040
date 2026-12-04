# Project 17: Bluetooth BLE Communication

## Overview

Talk to a phone over the board's built-in BLE, receive ON/OFF commands from a phone app to control an LED and send the state back, and get to know BLE read and write characteristics.

## Required Components

|Component|Image|
|------|------|
|ESP32 S3 PRO Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard ×1 | ![Img](../../media/thumb_breadboard.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| 220Ω Resistor ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| M-M Jumper Wire x3 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The chip on the ESP32S3 Pro board has Bluetooth Low Energy (BLE) built in, with the antenna made right on the board, so no external Bluetooth module is needed and no IO pin is taken. It supports BLE 5.0 with a theoretical line-of-sight range of a dozen metres, and indoors it still connects through a wall.

A red LED has just two pins, the long one positive and the short one negative, and it lights only when powered; the current-limiting resistor keeps the current in a safe range, and this project uses 220 ohms. The LED anode goes through the resistor to **IO12** and the cathode to G, so IO12 high lights it and IO12 low turns it off.

The phone side needs only a BLE-capable serial debugging app (this tutorial uses **LightBlue** throughout, which is easy to find in the app store; other similar apps work too). It can scan for devices, connect, write strings to a given characteristic, and show notifications pushed back by the board.

## How It Works

BLE communication has two roles: the **peripheral** (here the board) and the **central** (here the phone). The peripheral keeps advertising its name, the central scans and initiates a connection, and once connected the two exchange data through a structure of service -> characteristic, with each layer uniquely marked by a UUID.

This project uses the Nordic UART service common in Bluetooth serial links: the service UUID is `6e400001`, and inside it are two characteristics - `6e400002` for receiving (the phone writes in) and `6e400003` for sending (the board pushes out, that is, Notify). The board registers both and starts advertising, and the name the phone sees is **ESP32-BLE-Control** as written in the code.

The command flow is like this: the phone writes `ON` into the receive characteristic, the library fires the `on_write` callback, `on_rx` decodes the bytes into a string and compares it, and on a match it drives IO12 high to light the LED. In the other direction the main loop checks the connection every 2 seconds and pushes `LED:ON` or `LED:OFF` into the send characteristic, so the phone can see the current state. As soon as the phone disconnects, the library restarts advertising by itself, so the board can be reconnected without a reset.

![Img](../../media/diagram_17_ble.png)

## Wiring Guide

Power off the board first, then connect the LED and resistor to the breadboard with jumper wires. The idea is to have the board switch the LED through GPIO12, with the resistor protecting the LED from burning out.

|Component Pin|Board Pin|Description|
|----------|------------|------|
| LED anode | Yellow S header below the top digital area (silkscreen IO12, GPIO12) | Connect through a 220 ohm resistor |
| LED cathode | Black G | Ground |
| Other end of the resistor | Yellow S header below the top digital area (silkscreen IO12, GPIO12) | Signal output |

Note that GPIO12 outputs a 3.3V level and must not drive 5V devices. After wiring, check once more against the hardware to make sure nothing is loose or shorted before powering up.

![Img](../../media/shared_led_wiring.png)

## Example Code

This code starts the BLE service on the board; once a phone app connects it can send ON or OFF commands to control the LED, and the board pushes its current state to the phone every two seconds.
```cpp
/*
 * Filename    : Project17_Bluetooth_BLE_Communication
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

#define SERVICE_UUID        "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"
#define CHARACTERISTIC_UUID_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"
#define CHARACTERISTIC_UUID_TX "6E400003-B5A3-F393-E0A9-E50E24DCCA9E"

const int ledPin = 12;
bool deviceConnected = false;

BLECharacteristic* pTxCharacteristic;

class MyServerCallbacks : public BLEServerCallbacks {
  void onConnect(BLEServer* pServer) {
    deviceConnected = true;
    Serial.println("Bluetooth device connected!");
  }
  void onDisconnect(BLEServer* pServer) {
    deviceConnected = false;
    Serial.println("Bluetooth device disconnected, restarting advertising...");
    pServer->startAdvertising();
  }
};

class MyCallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic* pCharacteristic) {
    String rxValue = String(pCharacteristic->getValue().c_str());
    if (rxValue.length() > 0) {
      Serial.println("Command received: " + rxValue);
      if (rxValue.equalsIgnoreCase("ON")) {
        digitalWrite(ledPin, HIGH);
        Serial.println("LED turned on");
      } else if (rxValue.equalsIgnoreCase("OFF")) {
        digitalWrite(ledPin, LOW);
        Serial.println("LED turned off");
      }
    }
  }
};

void setup() {
  Serial.begin(115200);
  pinMode(ledPin, OUTPUT);

  BLEDevice::init("ESP32-BLE-Control");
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
  Serial.println("BLE service started. Use a phone app to search for 'ESP32-BLE-Control' and connect");
  Serial.println("Recommended app: LightBlue (Android/iOS)");
}

void loop() {
  if (deviceConnected) {
    String status = "LED:" + String(digitalRead(ledPin) ? "ON" : "OFF");
    pTxCharacteristic->setValue(status.c_str());
    pTxCharacteristic->notify();
    delay(2000);
  }
}
```

## Code Explanation

This program is like fitting the board with a wireless walkie-talkie: the phone calls out ON or OFF to switch the light, and the board reports the light state back every two seconds. Let us go through it block by block:

**1. Bluetooth library and UUIDs (global definition)**

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
```

*   Four `#include` lines bring in the BLE (Bluetooth Low Energy) libraries built into the ESP32, so nothing extra needs installing. The program uses `#define` to set **three 128-bit UUIDs** (UUID means universally unique identifier): the service is `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`, the receive characteristic RX is `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`, and the push characteristic TX is `6E400003-B5A3-F393-E0A9-E50E24DCCA9E`. The phone app must enter them exactly, character for character.
*   In addition, `ledPin = 12` is the LED pin, `bool deviceConnected = false` remembers whether a connection is currently up, and `pTxCharacteristic` is a pointer to the push characteristic.

**2. Creating the notify characteristic (setup function)**

```cpp
  pTxCharacteristic = pService->createCharacteristic(
    CHARACTERISTIC_UUID_TX,
    BLECharacteristic::PROPERTY_NOTIFY
  );
  pTxCharacteristic->addDescriptor(new BLE2902());
```

*   `pService->createCharacteristic(...)`: creates a characteristic inside the service; `BLECharacteristic::PROPERTY_NOTIFY` marks this TX characteristic as one that **pushes state** (NOTIFY means notification).
*   `addDescriptor(new BLE2902())`: attaches the `BLE2902` descriptor to the characteristic. It works as the notification switch, and only with it can a phone subscribe.
*   The other path, the RX characteristic with `PROPERTY_WRITE` (WRITE means write), is dedicated to **receiving commands**; `BLEDevice::init("ESP32-BLE-Control")` names the device, `createServer` creates the server, `createService(SERVICE_UUID)` creates the service, and `getAdvertising()->start()` begins **advertising** so a phone can find it.

**3. Pushing state (loop function)**

```cpp
  if (deviceConnected) {
    String status = "LED:" + String(digitalRead(ledPin) ? "ON" : "OFF");
    pTxCharacteristic->setValue(status.c_str());
    pTxCharacteristic->notify();
    delay(2000);
  }
```

*   `if (deviceConnected)`: pushes only when connected; this flag is set by the connection callbacks.
*   `setValue(status.c_str())` plus `notify()`: first `setValue()` writes a state such as "LED:ON" into the characteristic, then `notify()` pushes it to the phone; both steps together complete one report.
*   `delay(2000)`: pushes once every **2 seconds**; `Serial.begin(115200)` is there so you can watch connection and command logs over serial.

**4. The callback for incoming commands (MyCallbacks function)**

```cpp
      if (rxValue.equalsIgnoreCase("ON")) {
        digitalWrite(ledPin, HIGH);
        Serial.println("LED turned on");
      } else if (rxValue.equalsIgnoreCase("OFF")) {
        digitalWrite(ledPin, LOW);
        Serial.println("LED turned off");
      }
```

*   A **callback** is a function that runs automatically when an event happens: when the phone writes to the RX characteristic, `onWrite` in `MyCallbacks` runs on its own. It first turns `getValue().c_str()` into `String rxValue`, then uses `rxValue.length() > 0` to confirm there is content.
*   `rxValue.equalsIgnoreCase("ON")` and `rxValue.equalsIgnoreCase("OFF")`: letter case is ignored, so `ON`, `on`, and `On` all work. This project has no `trim()`, so leading or trailing spaces or newlines will not match; on a successful match it calls `digitalWrite(ledPin, HIGH/LOW)` to switch the LED.
*   In the connection callback class `MyServerCallbacks`, `onConnect` sets `deviceConnected` to `true`, and `onDisconnect` sets it to `false` and calls `pServer->startAdvertising()` to **restart advertising after a disconnect**, so the phone can connect again.

## Experiment Steps

1. Power off, then per the wiring table connect the LED in series with 220 ohms to `IO12`, with the short leg to `G`.
2. Connect the board with the USB cable and open the project `Project17_Bluetooth_BLE_Communication` to upload.
3. Open the serial monitor (`115200`) and look for "BLE service started".

Below we use a phone BLE debugging app (LightBlue as the example) to connect and read/write. **Just search for LightBlue (by developer Punch Through) in your phone's app store and install it** - it is free. Each step screenshot has a red box; simply tap as shown (the screenshots are the Android version; the iOS version has the same features and button names, only slightly different layout):

**1. Scan and connect**: open the app and it scans automatically; find `ESP32-BLE-Control` (signal -33 dBm) in the `Peripherals Nearby` list and tap **Connect** on the right.

![Img](../../media/ble_config_01.jpg)

**2. Find the two characteristics**: you land on the Peripheral page. `Device Name` is `ESP32-BLE-Control`, and under the service `6e400001` two characteristics are circled in red: `6e400003` marked receive (property Notify, the board pushes outward) and `6e400002` marked send (property Write, the phone writes inward).

![Img](../../media/ble_config_02.jpg)

**3. Subscribe to the TX characteristic**: tap the circled `6e400003` to enter it; this is the TX channel. Tap **Subscribe** (red box) to subscribe to notifications; the descriptor `00002902` below is the notification switch. At this point the top right still shows the `Hex` format and the log area says `No value read recently`.

![Img](../../media/ble_config_03.jpg)

**4. Switch to UTF-8 format**: tap `Hex` in the top right to open the format dialog, select `UTF-8 String` (red box 1), then tap **Save** in the top right (red box 2). The dialog also offers Binary, Hex, and Octal; we only need UTF-8 here.

![Img](../../media/ble_config_04.jpg)

Back on the TX characteristic page the top right now shows `UTF-8 String` (red box) and the button has become **Unsubscribe** (which means the subscription worked); the log area (red box) starts receiving a `LED:OFF` line every 2 seconds, with millisecond timestamps.

![Img](../../media/ble_config_05.jpg)

After subscribing successfully, the TX page looks as below, with `LED:OFF` arriving repeatedly in the log area:

![Img](../../media/ble_config_06.jpg)

**5. Open the RX characteristic ready to write**: go back to the characteristic list and tap `6e400002` (send) to enter it; this is the RX channel. **Write New Value** in the red box is the write button, and the note below says `No value written recently`.

![Img](../../media/ble_config_07.jpg)

Tap **Write New Value** to open the edit page and do three things in order (red box numbers): (1) type `on` in the input box, (2) confirm the top right shows `UTF-8 String`, (3) tap **Write** to send.

![Img](../../media/ble_config_08.jpg)

**6. See the result**: after writing, switch back to the TX page; right after a few `LED:OFF` lines the log area (red box) shows `LED:ON` (three lines in a row from 10:36:54), which means the board received the command and the LED is on. Sending `OFF` returns it to `LED:OFF`.

![Img](../../media/ble_config_09.jpg)

## Expected Results

The serial monitor prints `BLE service started. Use a phone app to search for 'ESP32-BLE-Control' and connect` plus a suggested-app line. The phone app can find the `ESP32-BLE-Control` device and connect successfully, and `Bluetooth device connected!` appears on the serial monitor.

After connecting, send `on` and the serial monitor prints `Command received: on` and `LED turned on`, and the LED lights; send `off` and it prints `Command received: off` and `LED turned off`, and the LED goes dark. On disconnect the serial monitor prints `Bluetooth device disconnected, restarting advertising...`. The phone app receives the LED state text pushed by the board every two seconds. (Note: the commands and serial text in the figures below are measured examples; actual output follows the BLE commands received and the code.)

Demo Result:

![Img](../../media/project17_result.gif)

Serial Output:

![Img](../../media/arduino_serial-17.png)

## FAQ and Safety Tips

**Problem: the phone cannot find the device**

Cause: phone Bluetooth is off, the phone is too far away, or the board is not advertising.

Solution: turn on Bluetooth and bring the phone within 2 metres, then restart the app and scan again; if it still fails, press RST once.

**Problem: it connects and then disconnects quickly**

Cause: insufficient USB power or an unstable supply.

Solution: use a better quality USB cable or power source and avoid USB hubs.

**Problem: the LED does not respond after sending a command**

Cause: the UUIDs do not match, or the command has leading or trailing spaces or newlines (this project does no `trim()`).

Solution: check the three UUIDs and make sure the sent content has no extra spaces.

Safety note: power off before wiring or plugging anything in; GPIO12 outputs 3.3V and must not drive 5V devices.
