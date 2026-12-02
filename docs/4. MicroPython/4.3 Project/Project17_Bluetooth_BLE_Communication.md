# Project 17: Bluetooth BLE Communication

## Overview

Use the built-in BLE of the ESP32S3 Pro to set up a Nordic UART service, have a phone write ON/OFF to control an LED, and learn how services and characteristics exchange data.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| LED F5-red-red-short ×1 | ![Img](../../media/thumb_led_red.png) |
| Resistor metal film colour-band 1/4W 1% 220Ω ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL x3 | ![Img](../../media/thumb_dupont_mm.png) |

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

Power off the board first so nothing goes wrong while wiring. The idea is to connect the LED and resistor in series to the yellow signal pins in the top digital area of the board, using the breadboard to hold the polarity.
Connect as in the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| LED anode | Yellow S header below the top digital area (silkscreen IO12, GPIO12) | Connect through a 220 ohm resistor |
| LED cathode | Black G | Ground |
| Other end of the resistor | Yellow S header below the top digital area (silkscreen IO12, GPIO12) | Signal output |

After wiring, check once more against the hardware and make sure nothing is shorted before powering up.

![Img](../../media/shared_led_wiring.png)

## Example Code

This code controls the board's LED from a phone Bluetooth app, with no Wi-Fi needed.
```python
# Filename    : Project17_Bluetooth_BLE_Communication
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import bluetooth
from ble_simple_peripheral import BLESimplePeripheral
from machine import Pin
import time

led = Pin(12, Pin.OUT)
led.value(0)


def on_rx(data):
    text = data.decode().strip()
    print("Command received:", text)
    if text.upper() == "ON":
        led.value(1)
        print("LED turned on")
    elif text.upper() == "OFF":
        led.value(0)
        print("LED turned off")


ble = bluetooth.BLE()
sp = BLESimplePeripheral(ble, "ESP32-BLE-Control")
sp.on_write(on_rx)

while True:
    if sp.is_connected():
        if led.value() == 1:
            sp.send("LED:ON")
        else:
            sp.send("LED:OFF")
        time.sleep(2)
    else:
        time.sleep(0.5)
```

## Code Explanation

This program makes the board a BLE peripheral: it advertises a device name, and when the phone writes ON/OFF it switches the light. Let us go through it block by block:

**1. Importing libraries and the LED output pin**

```python
import bluetooth
from ble_simple_peripheral import BLESimplePeripheral
from machine import Pin
import time

led = Pin(12, Pin.OUT)
led.value(0)
```

*   `bluetooth` is the low-level module, and `ble_simple_peripheral` is a small wrapper that packages services and characteristics.
*   `Pin(12, Pin.OUT)` drives **IO12**, and `value(0)` turns the light off at start-up.
*   `ble_simple_peripheral` is frozen into the firmware, so nothing needs uploading - just `import` it.

**2. The callback when data arrives**

```python
def on_rx(data):
    text = data.decode().strip()
    print("Command received:", text)
    if text.upper() == "ON":
        led.value(1)
        print("LED turned on")
    elif text.upper() == "OFF":
        led.value(0)
        print("LED turned off")
```

*   `data` is **bytes**, so it must be `decode()`d before comparing.
*   `strip()` removes newlines and spaces, otherwise `"ON\n"` is not equal to `"ON"`.
*   The comparison uses `text.upper()`, so `on`, `On`, and `ON` all work; `strip()` still trims leading and trailing whitespace.

**3. Creating the BLE object and starting advertising**

```python
ble = bluetooth.BLE()
sp = BLESimplePeripheral(ble, "ESP32-BLE-Control")
sp.on_write(on_rx)
```

*   `bluetooth.BLE()` can only be created **once** per program; creating it twice raises an error.
*   The second argument `"ESP32-BLE-Control"` is the device name the phone finds.
*   `on_write(on_rx)` attaches the callback, which fires when the phone writes.

**4. Main loop: pushing state while connected**

```python
while True:
    if sp.is_connected():
        if led.value() == 1:
            sp.send("LED:ON")
        else:
            sp.send("LED:OFF")
        time.sleep(2)
    else:
        time.sleep(0.5)
```

*   `is_connected()` tells whether a link is up; sending while disconnected loses the data.
*   `sp.send()` is a **notification**, the board pushing to the phone on its own; it pushes once every 2 seconds while connected.

## Experiment Steps

1. Per the wiring table, connect the LED, the 220 ohm resistor, and the board, with the long leg through the resistor to IO12 and the short leg to G.
2. Connect the board to the computer with the USB cable, select the right port in Thonny, and connect.
3. `ble_simple_peripheral` is frozen into the firmware, so nothing needs uploading - just `import` it.
4. Copy the code above, save it as `main.py`, and run it.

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

After power-up the serial port stays quiet (the program prints only when a command arrives), and the phone app can find the `ESP32-BLE-Control` device and connect successfully.
After sending `on` the LED lights and the serial port prints `Command received: on` and `LED turned on`; after sending `off` the LED goes dark and it prints `Command received: off` and `LED turned off` (the screenshot uses lowercase `on` / `off`).
The phone app receives the LED state pushed by the board every 2 seconds.
Signs of success: the LED follows the lowercase `on` / `off` commands, and the serial port prints the four lines above in step. (Note: the commands and serial output above are measured examples; actual output follows the BLE commands received and the code.)
Demo Result:
![Img](../../media/project17_result.gif)

Serial Output:
![Img](../../media/mp_serial-17.png)

## FAQ and Safety Tips

**Problem: the phone cannot find the device**
Cause: phone Bluetooth is off, the board is not advertising, or the two are too far apart.
Fix: turn on phone Bluetooth and power-cycle the board, then scan again from within 2 metres.

**Problem: it connects and then disconnects quickly**
Cause: an unstable supply, a loose USB cable, or strong 2.4GHz interference nearby.
Fix: use another data cable and seat it firmly, keep away from routers and microwaves, and power-cycle and reconnect if needed.

**Problem: sending a command does nothing**
Cause: writing to the wrong characteristic, or a misspelled command (case no longer matters, so `on` / `off` also work).
Fix: confirm you are writing to the receive characteristic `6e400002`, check the spelling and resend (any case), and see whether the serial port prints `Command received:`.

Safety note: always power off before wiring to prevent a short damaging the board; use 3.3V level signals and do not connect 5V to GPIO pins; disconnect power promptly after the experiment so nothing overheats during long runs.
