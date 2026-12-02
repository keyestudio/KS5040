# Project 26: BLE Temperature & Humidity and Air Quality Alarm

## Overview

Read DHT11 and ENS160 on the ESP32S3 Pro, distinguish alarms by buzzer pitch and RGB colour when thresholds are exceeded, and arm, disarm, and change thresholds from a phone over BLE, learning multi-sensor alarms.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| DHT11 temperature/humidity x1 | ![Img](../../media/thumb_dht11.png) |
| Passive buzzer 12*8.5MM 5V 2K x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| Full-colour RGB LED F5, common cathode x1 | ![Img](../../media/thumb_led_rgb.png) |
| Resistor 220Ω x3 | ![Img](../../media/thumb_resistor_220r.png) |
| Resistor 1kΩ x1 | ![Img](../../media/thumb_resistor_1k.png) |
| Resistor 10kΩ x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Module ENS160 air quality sensor (I2C, 5V) x1 | ![Img](../../media/thumb_ens160.png) |
| Jumper wire, male-to-female 20CM x13 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

DHT11 turns temperature and humidity into digital values over a single data line with open-drain output. The board sends a start signal first, then reads a string of data bit by bit containing humidity, temperature, and a checksum; one measurement takes tens of milliseconds, so reads must be spaced far enough apart or you get the old value.

The ENS160 hangs on the I2C bus using only two wires and reports three numbers, AQI, TVOC, and eCO2 (AQI is levels 1-5, 1 being best). The module has only four pins (SCL, SDA, V, G) and no address-select pin, so the I2C address is fixed at the factory: usually **0x53**, occasionally **0x52** in some batches; the program scans the bus at start-up and finds either. At power-up it stays in **DEEP SLEEP (0x00)** and **measures no gas at all**, so you must write `0x02` to the OPMODE register `0x10` to switch to STANDARD before sampling begins; it also needs about 3 minutes of warm-up, during which abnormal readings are normal.

Main ENS160 parameters:

|Parameter|Specification|
| --- | --- |
| Power Supply | 3.3-5.5V (this kit uses 5V) |
|Operating Current| 29mA |
| Warm-up Time | Under 3 minutes |
| Interface / Address | I2C; 0x53 (some batches marked 0x52, and the program tries both addresses) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
| Measured Parameters / Range | AQI levels 1-5; TVOC 0-65000ppb; eCO2 400-65000ppm |
| Pins / Dimensions | 4-pin 2.54mm header; 30x20x7.5mm |

A passive buzzer has no oscillator inside and makes no sound on plain DC, so the board must drive it with a square wave of around 2kHz; change the square wave frequency and the pitch you hear changes with it. The GPIO only provides the control signal and never drives the buzzer directly: IO10 controls the base of an NPN transistor through a 1kΩ resistor, the 10kΩ resistor pulls the base down to prevent false triggering, and the buzzer sits between 5V and the transistor collector, with its operating current switched by the transistor. A full-colour RGB LED is really three differently coloured LEDs in one package; the common-cathode package joins the three cathodes into one longest leg connected to ground, and the other three each have a 220 ohm series resistor for current limiting, so PWM duty cycles can mix any colour.

## How It Works

Bluetooth works the same way as the basic BLE experiment: the ESP32S3 Pro has BLE built in and organises data into "services" and "characteristics" uniquely marked by UUIDs. The phone writing text to the WRITE characteristic sends a command (`ON` to arm, `OFF` to disarm, `T30` to change the threshold), and the board pushing text to the NOTIFY characteristic reports status.

The main loop runs one round every **2 seconds**: it reads DHT11 temperature and humidity, then the ENS160's AQI, TVOC, and eCO2, and compares temperature and AQI with their thresholds to produce **four states** - just look at the light to know what the board is saying:

| Order | State | When it occurs | RGB light colour | Buzzer | End of the phone status string |
|:--:|------|----------------|-----------|--------|----------------|
| (1) | Disarmed OFF | The phone has sent `OFF` and the alarm is switched off - after that, no matter how hot or how bad the air, nothing happens | **Blue** `(0, 0, 255)` | No sound | `OFF` |
| (2) | Over-temperature HOT | Armed, and temperature >= `temp_limit` (default 28 °C) | **Red** `(700, 0, 0)` | 2000 Hz continuous | `HOT` |
| (3) | Bad air AIR | Armed and temperature normal, but AQI >= `aqi_limit` (default 3) | **Orange-yellow** `(700, 300, 0)` | 1500 Hz continuous | `AIR` |
| (4) | Normal ARM | Armed, with both temperature and air in range | **Green** `(0, 700, 0)` | No sound | `ARM` |

The decision asks (1) -> (2) -> (3) in order and **the first one that holds wins**: when disarmed it shows blue even if limits are exceeded; when temperature and air are both out of range it stops at (2) showing red (over-temperature takes priority). The colour is mixed from three PWM channels, red, green, and blue, with `duty()` taking 0-1023, so red 700 with green 300 is orange-yellow and all three at once give white, which is why normal only lights green.

The same round also pushes `T:26 H:57 AQI:1 ARM` to the phone: each field is "label:value", with `T:` temperature, `H:` humidity, and `AQI:` the air level, and the last field's state matches the light colour one to one (seeing `HOT` always means a red light, `AIR` always an orange light). A BLE notification is 20 bytes and this line is 19, so five values plus the state will not fit in one; TVOC and eCO2 go in a second line `TVOC:49 eCO2:455` (49 ppb and 455 ppm), and together they form one complete round.

![Img](../../media/diagram_26_ble_alarm.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The plan: DHT11 goes over a single bus into IO47; the buzzer does not connect to IO10 directly - IO10 controls an NPN transistor through a 1kΩ resistor, the 10kΩ resistor pulls the base down to GND, and the buzzer's 5V operating current is switched by the transistor; the RGB LED's three colour pins each go through a 220 ohm resistor to IO12, IO13, and IO11; the ENS160 uses the on-board I2C BUS header group; ENS160, buzzer, and RGB LED take power from red V and black G, while DHT11's VDD goes separately to 3V3 in the bottom POWER area.
Connect as in the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | Connect to 3.3V |
| DHT11 DATA (pin 2) | Top digital area yellow S (silkscreen IO47, GPIO47) | Single-bus data |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Black G header in the top digital area | Ground |
| IO10 -> 1kΩ resistor -> transistor base | Top digital area yellow S (silkscreen IO10, GPIO10) | Buzzer PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Black G header in the top digital area | Base pull-down, prevents false triggering |
| Transistor emitter | Black G header in the top digital area | Ground |
| Buzzer positive (long leg) | V in the POWER area (5V) | 5V supplies the operating current |
| Buzzer negative (short leg) -> transistor collector | - | Switched on and off by the transistor |
| RGB LED longest leg (common cathode) | Black G header in the top digital area | Common negative |
| RGB LED R pin | Through a 220 ohm resistor to yellow S (silkscreen IO12, GPIO12) | Red channel |
| RGB LED G pin | Through a 220 ohm resistor to yellow S (silkscreen IO13, GPIO13) | Green channel |
| RGB LED B pin | Through a 220 ohm resistor to yellow S (silkscreen IO11, GPIO11) | Blue channel |
| ENS160 VCC | On-board I2C BUS red V | Connect to 5V |
| ENS160 GND | On-board I2C BUS black G | Ground |
| ENS160 SDA | On-board I2C BUS yellow SDA (silkscreen IO8, GPIO8) | I2C data line |
| ENS160 SCL | On-board I2C BUS white SCL (silkscreen IO9, GPIO9) | I2C clock line |

The longest leg of a common-cathode RGB LED is the common negative and goes to black G; the other three, counting from the side nearest the longest leg, are usually red, green, and blue. The order may differ between batches, so first touch 3.3V through a 220 ohm resistor to each in turn and note which colour lights, then wire them properly. The buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO10; the buzzer's long leg goes to 5V and the short leg to the transistor collector, and reversing it makes it silent without damage. ENS160 VCC goes to 5V (on-board I2C BUS red V), and the pull-up resistors are already soldered on the module, so none need adding; the address is on the module silkscreen (0x53 or 0x52) and the program scans and recognises it automatically with no manual configuration. All signals are 3.3V level, so after wiring check power and signals once more against the table before finally powering up.
This code reads temperature, humidity, and air quality every 2 seconds, controls the buzzer and RGB LED by threshold, and at the same time receives arm, disarm, and threshold-change commands from the phone over BLE and pushes the state back.

![Img](../../media/fritzing_26_BLE_alarm_wiring.png)

## Example Code

This program measures temperature, humidity, and air quality every **2 seconds**, alarms by light colour and pitch when limits are exceeded, and sends and receives commands over BLE. Let us go through it block by block:

```python
# Filename    : Project26_BLE_Temperature_and_Humidity_and_Air_Quality_Alarm
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import bluetooth
from ble_simple_peripheral import BLESimplePeripheral
from machine import Pin, PWM, I2C
import dht
import time

dht_pin = Pin(47)
sensor = dht.DHT11(dht_pin)

buzzer = PWM(Pin(10), freq=2000, duty=0)

red = PWM(Pin(12), freq=1000)
green = PWM(Pin(13), freq=1000)
blue = PWM(Pin(11), freq=1000)

i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)
# ENS160 ships as 0x53 or 0x52 depending on the module batch; probe both.
devices = i2c.scan()
if 0x53 in devices:
    ENS = 0x53
elif 0x52 in devices:
    ENS = 0x52
else:
    ENS = 0x53
ens_ok = False
try:
    i2c.writeto_mem(ENS, 0x10, b'\x02')   # OPMODE -> standard mode
    ens_ok = True
    print("ENS160 found at", hex(ENS))
except OSError:
    print("ENS160 not found at", hex(ENS), "- check IO8/IO9 wiring and 5V power")

alarm_enabled = True
temp_limit = 28.0
aqi_limit = 3
last_temp = 0.0
last_hum = 0
last_aqi = 0
last_tvoc = 0
last_eco2 = 0


def ens_set_temphum(t, h):
    raw_t = int((t + 273.15) * 64)
    raw_h = int(h * 512)
    i2c.writeto_mem(ENS, 0x13, bytes((raw_t & 0xFF, raw_t >> 8)))
    i2c.writeto_mem(ENS, 0x15, bytes((raw_h & 0xFF, raw_h >> 8)))


def read_air():
    aqi = i2c.readfrom_mem(ENS, 0x21, 1)[0]
    tvoc = int.from_bytes(i2c.readfrom_mem(ENS, 0x22, 2), "little")
    eco2 = int.from_bytes(i2c.readfrom_mem(ENS, 0x24, 2), "little")
    return aqi, tvoc, eco2


# One colour per state, so the LED alone tells you what happened:
#   blue   = disarmed (alarm off)      green = armed and all normal
#   red    = too hot                   orange/yellow = bad air
def show_color(r, g, b):
    red.duty(r)
    green.duty(g)
    blue.duty(b)


def on_rx(data):
    global alarm_enabled, temp_limit
    text = data.decode().strip()
    print("Command received:", text)
    if text.upper() == "ON":
        alarm_enabled = True
        print("Alarm armed")
    elif text.upper() == "OFF":
        alarm_enabled = False
        print("Alarm disarmed")
    elif text.upper().startswith("T"):
        try:
            # "T30" and "T:30" both work, so the command can be copied
            # straight from the status line shown on the phone.
            value = float(text[1:].replace(":", "").replace("：", "").strip())
            if 0 < value < 60:
                temp_limit = value
                print("Temperature limit changed to", temp_limit)
                sp.send("LIM=%d" % int(temp_limit))
        except:
            print("Invalid limit format, use T30")


ble = bluetooth.BLE()
sp = BLESimplePeripheral(ble, "ESP32-BLE-Alarm")
sp.on_write(on_rx)

show_color(0, 0, 80)

while True:
    try:
        sensor.measure()
        t, h = sensor.temperature(), sensor.humidity()
        last_temp, last_hum = t, h
    except Exception as e:
        print("Read failed, keeping the last valid values:", e)

    if ens_ok:
        try:
            ens_set_temphum(last_temp, last_hum)
            last_aqi, last_tvoc, last_eco2 = read_air()
        except OSError:
            pass

    print("Temperature:", last_temp, "C  Humidity:", last_hum,
          "%  AQI:", last_aqi, " TVOC:", last_tvoc, " ppb  eCO2:", last_eco2, " ppm")

    temp_alarm = last_temp >= temp_limit
    air_alarm = last_aqi >= aqi_limit
    if not alarm_enabled:
        show_color(0, 0, 255)          # blue: disarmed
        buzzer.duty(0)
        state = "OFF"
    elif temp_alarm:
        show_color(700, 0, 0)          # red: too hot
        buzzer.freq(2000)
        buzzer.duty(512)
        state = "HOT"
    elif air_alarm:
        show_color(700, 300, 0)        # orange: bad air (red + a bit of green)
        buzzer.freq(1500)
        buzzer.duty(512)
        state = "AIR"
    else:
        show_color(0, 700, 0)          # green: armed, all normal
        buzzer.duty(0)
        state = "ARM"

    if sp.is_connected():
        # Default ATT MTU is 23, so ONE notification carries only 20 bytes.
        # So the five numbers go out as two lines:
        #   "T:26 H:57 AQI:1 ARM"  -> 19 bytes
        #   "TVOC:49 eCO2:455"     -> 17 bytes
        sp.send("T:%d H:%d AQI:%d %s" % (int(last_temp), int(last_hum),
                                         last_aqi, state))
        sp.send("TVOC:%d eCO2:%d" % (last_tvoc, last_eco2))

    time.sleep(2)
```

## Code Explanation

This program measures temperature, humidity, and air quality every **2 seconds**, alarms by light colour and pitch when limits are exceeded, and also exchanges commands over BLE. Let us go through it block by block:

**1. Sensors and the three outputs (creating objects)**

*   `PWM(Pin(10), freq=2000, duty=0)`: **IO10** outputs a 2kHz square wave and `duty=0` at power-up keeps it silent; this square wave is only the control signal for the NPN transistor base, while the buzzer's operating current runs 5V -> buzzer -> transistor -> GND and is not supplied by the GPIO.

```python
buzzer = PWM(Pin(10), freq=2000, duty=0)

red = PWM(Pin(12), freq=1000)
green = PWM(Pin(13), freq=1000)
blue = PWM(Pin(11), freq=1000)
```

*   Each of the three RGB pins gets its own 1kHz PWM; B is **IO11**, so do not swap it with **IO10**.
*   `dht.DHT11(Pin(47))` uses **IO47**; changing `temp_limit` inside a callback requires `global`.
**2. I2C and the ENS160 (wake it up first)**

*   `I2C(0, scl=Pin(9), sda=Pin(8))` uses the on-board I2C BUS at 100kHz.

```python
i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)
devices = i2c.scan()
if 0x53 in devices:
    ENS = 0x53
elif 0x52 in devices:
    ENS = 0x52
else:
    ENS = 0x53
try:
    i2c.writeto_mem(ENS, 0x10, b'\x02')   # Write 0x02 to OPMODE to start gas measurement
    print("ENS160 found at", hex(ENS))
except OSError:
    print("ENS160 not found at", hex(ENS), "- check IO8/IO9 wiring and 5V power")
```

*   It probes with `i2c.scan()` first: a module marked 0x53 answers at **0x53** and one marked 0x52 answers at **0x52**; if neither is found it tries 0x53 first and then `try/except` reports a wiring error. This way modules from different batches need no code change.
*   Writing `0x02` to **0x10** is what moves it from DEEP SLEEP into STANDARD mode; skip it and AQI stays at 1 while TVOC and eCO2 stay at 0. The whole thing is wrapped in `try/except`.
**3. Reading the air: three registers**

*   `readfrom_mem(addr, reg, nbytes)` writes the address and reads the data in one step.

```python
        aqi = i2c.readfrom_mem(ENS, 0x21, 1)[0]
        tvoc = int.from_bytes(i2c.readfrom_mem(ENS, 0x22, 2), "little")
        eco2 = int.from_bytes(i2c.readfrom_mem(ENS, 0x24, 2), "little")
```

*   AQI occupies 1 byte (1-5), and `[0]` turns the `bytes` into an integer.
*   TVOC and eCO2 are 2 bytes each, combined as **little-endian**; combining them the other way gives absurdly large values.
**4. The BLE peripheral and callbacks (ble / BLESimplePeripheral)**

*   `bluetooth.BLE()` starts the stack, and `BLESimplePeripheral` creates **two** characteristics in one go: one Write (commands from the phone) and one Notify (status pushed by the board).

```python
ble = bluetooth.BLE()
sp = BLESimplePeripheral(ble, "ESP32-BLE-Alarm")
sp.on_write(on_rx)
```

*   `sp.on_write(on_rx)` registers the callback, so the main loop need not sit waiting for commands.
**5. Parsing commands (on_rx callback)**

*   `decode()` turns it into a string and `strip()` removes whitespace, otherwise `b"ON\n"` is not equal to `"ON"`.

```python
    global alarm_enabled, temp_limit
    text = data.decode().strip()
    print("Command received:", text)
    if text.upper() == "ON":
        alarm_enabled = True
        print("Alarm armed")
    elif text.upper() == "OFF":
        alarm_enabled = False
        print("Alarm disarmed")
    elif text.upper().startswith("T"):
        try:
            # "T30" and "T:30" both work, so the command can be copied
            # straight from the status line shown on the phone.
            value = float(text[1:].replace(":", "").replace("：", "").strip())
            if 0 < value < 60:
                temp_limit = value
                print("Temperature limit changed to", temp_limit)
```

*   The comparison uses `text.upper()`, so `ON`/`OFF` and `on`/`off` both work; `T35`, `t35`, `T:35`, and a full-width colon are all accepted.
*   `0 < value < 60` filters out 0, negatives, and `Tabc`, and `try/except` catches conversion failures.
**6. Sampling every two seconds and lighting by state (main loop)**

*   `measure()` measures first and then takes the value, keeping the old one if the read fails; the four branches set **blue/green/red/orange**.

```python
        sensor.measure()
        t, h = sensor.temperature(), sensor.humidity()
        last_temp, last_hum = t, h
```

*   `duty()` takes **0-1023**, and orange is `(700,300,0)`; the first branch that holds counts.
*   `buzzer.freq()` changes the pitch, and `duty(512)` at about 50% is the loudest.
**7. Status reporting and parameter tuning**

*   The MTU is only **20 bytes**, so the five values go in two lines: 19 + 17 bytes.

```python
        if sp.is_connected():
            # Default ATT MTU is 23, so ONE notification carries only 20 bytes.
            # So the five numbers go out as two lines:
            #   "T:26 H:57 AQI:1 ARM"  -> 19 bytes
            #   "TVOC:49 eCO2:455"     -> 17 bytes
            sp.send("T:%d H:%d AQI:%d %s" % (int(last_temp), int(last_hum),
                                             last_aqi, state))
            sp.send("TVOC:%d eCO2:%d" % (last_tvoc, last_eco2))
```

*   `state` is assigned in the lighting branches, and the last field is always 3 letters: `OFF`/`ARM`/`HOT`/`AIR`.
*   `T:35` changes the threshold and `aqi_limit=2` makes it more sensitive; `on` / `t35` also work.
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

1. Per the wiring table, connect DHT11, ENS160, the RGB LED, and the buzzer (IO10 through 1kΩ to the NPN transistor, 10kΩ base pull-down, buzzer between 5V and the collector).
2. Connect the board to the computer with the USB cable, select the right port in Thonny, and connect.
3. `ble_simple_peripheral` is frozen into the firmware, so nothing needs uploading - just `import` it.
4. Copy the code above, save it as `main.py`, and run it; first watch the Thonny Shell area for one line of data every 2 seconds. It prints `ENS160 found at 0x53` (or `0x52`) at the start, and prints `ENS160 not found at ...` if it fails.
5. Connect the phone's **LightBlue** to **ESP32-BLE-Alarm**, subscribe to the TX characteristic to watch the state first, then write `ON` / `OFF` / `T35` to the RX characteristic (any case; see the "Phone-side steps" section above for exactly how).
6. Cover the DHT11 with your hand until the temperature passes 28 °C, then bring something close to the ENS160 until AQI rises to 3 or more, and watch the three light colours (green to red, green to orange) and the two pitches.

## Expected Results

The Thonny Shell area prints one line of temperature, humidity, AQI, TVOC, and eCO2 every 2 seconds (the threshold prints only once when changed in the app); once the phone app connects to **ESP32-BLE-Alarm** and subscribes to TX, it receives **two** notifications every 2 seconds: a status string such as `T:26 H:57 AQI:1 ARM` and a `TVOC:49 eCO2:455` line. Work through the table below and you will see all four light colours (commands in the table are case-insensitive, so `on` / `off` / `t35` work the same):

| What you do | RGB light | Buzzer | Phone status string |
|---|---|---|---|
| Power up (armed by default) | A brief **dim blue** `(0, 0, 80)`, then **green** after the first round of sampling | No sound | `T:26 H:57 AQI:1 ARM` |
| Cover the DHT11 or breathe on it until the temperature is 28 °C or more | Green -> **red**, returning to green once it cools | 2000 Hz continuous | Last field becomes `HOT` |
| Breathe on the ENS160, or bring an alcohol swab close, until AQI is 3 or more | Green -> **orange-yellow**, returning to green after a few seconds | 1500 Hz continuous | Last field becomes `AIR` |
| Write `OFF` in the app | Any colour -> **blue** | Silent at once | Last field becomes `OFF`, and the serial port prints `Command received: OFF` |
| Write `ON` in the app | Back to green (or straight to red/orange if the environment is bad) | Depends on the current state | Last field restored |
| Write `T:35` in the app (`T35` also works) | Red -> **green**, alarm cleared | Stops | An `LIM=35` first, then `ARM` |

On the phone there are **two** lines every 2 seconds: first `T:25 H:56 AQI:1 ARM`, immediately followed by `TVOC:56 eCO2:470`.

The first two or three minutes are the warm-up period, when readings are **invalid** and do not represent real air quality; the light stays green throughout, so the sensor is not broken (consistent with the Arduino version): what you see is mostly AQI=1 and TVOC and eCO2=0 (the ENS160 register defaults), and some modules show **AQI:0** directly (data not yet valid during warm-up). Both are normal during warm-up, so do not rush to judge the sensor; readings only become valid once warm-up finishes and the status bits turn normal. Also note the difference: if the Shell prints `ENS160 not found at ...` at the start, the bus scan found neither 0x53 nor 0x52, and `last_aqi` keeps the initial value **0** from the code - in that case the `AQI:0` you see means "no data was read", not a warm-up reading, so check the IO8/IO9 wiring and the 5V supply first.

Signs of success are that both alarms can be triggered (red light at 2000 Hz, orange light at 1500 Hz), the phone receives complete state notifications, and sending `OFF` immediately turns it blue and silent.

Demo Result:
![Img](../../media/project26_result.gif)

## FAQ and Safety Tips

**Problem: the phone cannot find the device, or writing ON / OFF / T35 does nothing**

Cause: the program is not running, phone Bluetooth is off; or you wrote to TX (read-only) or sent in HEX; or the write type was Write without response (RX requires Write with response).
Fix: first check whether the Shell area has a temperature line every 2 seconds, and run it again if not. Once connected, write commands to `400002` (any case, choosing Write with response). After sending, watch the Shell area: `Command received: ON` means the board got it, and if that line is missing you wrote to the wrong characteristic, used the wrong write type, or never really connected.
**Problem: the Shell prints `ENS160 not found at 0x53` and AQI stays at 0**

Cause: `i2c.scan()` found no ENS160 at 0x53 or 0x52, usually because IO8/IO9 are reversed, VCC is not on 5V, or the module's four pins are not fully inserted or are misaligned.
Fix: check SDA=IO8, SCL=IO9, and VCC=red V against the wiring table; either 0x53 or 0x52 on the module silkscreen is fine, since the program recognises both. Once readings return to normal, AQI shows 1 during warm-up.
**Problem: the light colour is wrong and orange and red are hard to tell apart**

Cause: the common-cathode RGB longest leg is not connected to G, or the three colour pins are in the wrong order; orange is red plus green, so too little green looks reddish.
Fix: connect the longest leg to G and test each colour with 3.3V through 220 ohms; if it looks too red, raise green to 500 (`show_color(700, 500, 0)`).
Safety note: always power off before wiring so the supply positive and negative cannot touch; the board's GPIOs are 3.3V level, so do not connect 5V directly to signal pins; ENS160 VCC goes to 5V (on-board I2C BUS red V); the buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO10; do not hold the buzzer against your ear while it sounds, since 2kHz close up for long periods is uncomfortable; disconnect power and the Bluetooth link promptly after the experiment.

