# Project 22: Monitoring Station

## Overview

Connect DHT11, ENS160, and a TFT to the ESP32S3 Pro at the same time, read one round of data every two seconds and refresh a weather page, getting comfortable with several buses working together.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| DHT11 temperature and humidity, eco-friendly ×1 | ![Img](../../media/thumb_dht11.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| ENS160 air quality sensor x1 | ![Img](../../media/thumb_ens160.png) |
| Jumper wire, male-to-female 20CM x4 (for the ENS160; the TFT plugs in directly and needs none) | ![Img](../../media/thumb_dupont_mf.png) |
| Jumper wire, male-to-male 20CM x3 (for the DHT11; the TFT plugs in directly and needs none) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

DHT11 is a sensor that measures air temperature and humidity, shaped like a small blue square with a grid pattern. Inside are a temperature-sensing element and a humidity-sensing element, and it outputs a digital signal over a single data line, much like the thermometer-hygrometer hanging on a wall at home. A TFT display is a colour LCD module that shows text and numbers, well suited to presenting measurements in real time. ENS160 is a digital air quality sensor module that measures total volatile organic compounds (TVOC), equivalent carbon dioxide (eCO2), and the air quality index (AQI). It talks to the board over an I2C interface and has four pins, VCC, GND, SDA, and SCL, so it is easy to connect directly.

Main ENS160 parameters:

|Parameter|Specification|
| --- | --- |
| Power Supply | 3.3-5.5V (this kit uses 5V) |
|Operating Current| 29mA |
| Warm-up Time | Under 3 minutes (for first use, 1 hour of continuous power is recommended to complete calibration) |
| Interface / Address | I2C; 0x53 or 0x52 (the program probes both) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
| Measured Parameters / Range | AQI levels 1-5; TVOC 0-65000ppb; eCO2 400-65000ppm |
| Pins / Dimensions | 4-pin 2.54mm header; 30x20x7.5mm |

## How It Works

This project connects three kinds of device at once: DHT11 reads temperature and humidity over a single bus (IO47); ENS160 hangs on I2C (SDA=IO8, SCL=IO9) to read AQI/eCO2/TVOC; and the TFT screen uses SPI. The three paths do not interfere. The program reads one round every 2 seconds, feeds the measured temperature and humidity to the ENS160 for gas concentration compensation, then refreshes the screen: the `ENV MONITOR` title bar at the top, two cards for TEMP/HUMI, and an air quality area below showing the AQI level, eCO2, and TVOC.

![Img](../../media/diagram_22_tft_weather.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. DHT11 connects to the board with jumper wires, while the TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires; make sure all grounds share a common ground. The matching pins are:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | Connect to 3.3V |
| DHT11 DATA (pin 2) | Top digital area yellow S (silkscreen IO47, GPIO47) | Signal input |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Black G header in the top digital area | Ground |
| TFT VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| TFT GND | TFT port silkscreen G | Ground (provided by the TFT port) |
| TFT CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| TFT DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| TFT RES | TFT port silkscreen 38 (GPIO38) | Reset signal |
| TFT SCL | TFT port silkscreen 20 (GPIO20) | SPI clock |
| TFT SDA | TFT port silkscreen 21 (GPIO21) | SPI data |
| TFT BL | TFT port silkscreen 42 (GPIO42) | Backlight control |
| ENS160 VCC | On-board I2C BUS red V (5V) | Connect to 5V |
| ENS160 GND | On-board I2C BUS black G | Common ground |
| ENS160 SDA | On-board I2C BUS yellow SDA (silkscreen IO8, GPIO8) | I2C data line |
| ENS160 SCL | On-board I2C BUS white SCL (silkscreen IO9, GPIO9) | I2C clock line |

Note that the order of the DHT11's four pins must not be reversed, and pin 3 is left unconnected; every black G must share a common ground. After wiring, check once more against the hardware before powering up.

**Note**: GPIO20 is also USB D+. Connecting to the computer through the **USB PROG port** (CH340) at the top left of the board is unaffected; if you switch to the **OTG port** for REPL debugging, the serial link may drop or the screen may misbehave, so always use the USB PROG port (see section 2-1-4 of the main tutorial).

![Img](../../media/fritzing_22_dht11_tft_ens160.png)

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while DHT11 and ENS160 are still wired per the figure.

## Example Code

This code reads temperature and humidity from DHT11 and displays them on the TFT screen.

The st7789 library is already frozen into the firmware, so there is no need to upload `lib/st7789.py` - just `import st7789` and it works.

```python
# Filename    : Project22_Monitoring_Station
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import dht
import time
from machine import Pin, I2C
import st7789

DHTPIN = 47
sensor = dht.DHT11(Pin(DHTPIN))

# ENS160: SDA=IO8, SCL=IO9; two address variants
i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)
ens = None
for candidate in (0x53, 0x52):
    try:
        i2c.readfrom(candidate, 1)
        ens = candidate
        break
    except OSError:
        pass
if ens is not None:
    i2c.writeto_mem(ens, 0x10, b'\x02')   # Standard mode, otherwise data stays 0
ens_boot = time.ticks_ms()

tft = st7789.ST7789()      # Library creates SPI(1)/40MHz/SCK=GPIO20 per Arduino config
tft.init()

# ---------- Colors ----------
C_CARD  = st7789.color565(21, 26, 36)
C_EDGE  = st7789.color565(38, 46, 60)
C_TITLE = st7789.color565(111, 211, 245)
C_LABEL = st7789.color565(138, 147, 163)
C_VAL   = st7789.color565(232, 238, 246)
C_TEMP  = st7789.color565(255, 176, 64)
C_HUMI  = st7789.color565(96, 220, 160)
C_WARN  = st7789.color565(255, 90, 90)

# ---------- Layout (240 x 240) ----------
CARD_X, CARD_W, CARD_H = 10, 220, 68
CARD1_Y, CARD2_Y = 24, 96
AQI_X, AQI_W, AQI_Y, AQI_H = 10, 220, 168, 68
LBL_R, NUM_R, TXT_L = 60, 118, 122
ROW1_Y, ROW2_Y, ROW3_Y = 178, 201, 224

AQI_NAMES = {1: "EXCELLENT", 2: "GOOD", 3: "MODERATE", 4: "POOR", 5: "UNHEALTHY"}
AQI_COLORS = {
    1: st7789.color565(96, 220, 160),
    2: st7789.color565(160, 220, 90),
    3: st7789.color565(255, 210, 70),
    4: st7789.color565(255, 150, 60),
    5: st7789.color565(255, 90, 90),
}


def draw_card(y, label, value, unit, color, degree):
    """Card: background + outline + color bar + label + large number + unit."""
    tft.fill_rect(CARD_X, y, CARD_W, CARD_H, C_CARD)
    tft.rect(CARD_X, y, CARD_W, CARD_H, C_EDGE)
    tft.fill_rect(CARD_X + 12, y + 21, 4, 26, color)
    tft.text(label, 36, y + 6, C_LABEL, C_CARD, scale=2)
    text = "--.-" if value is None else "%.1f" % value
    tft.text(text, 36, y + 30, color, C_CARD, scale=3)
    text_w = tft.text_width(text, scale=3)
    ux = 36 + text_w + 10
    tft.text(unit, ux, y + 32, C_LABEL, C_CARD, scale=2)
    if degree:
        tft.circle(ux - 3, y + 36, 3, C_LABEL)


def draw_static_ui():
    tft.fill(0)
    tft.fill_rect(0, 0, 240, 24, C_CARD)
    tft.hline(0, 23, 240, C_EDGE)
    tft.text("ENV MONITOR", 52, 4, C_TITLE, C_CARD, scale=2)
    draw_card(CARD1_Y, "TEMP", None, "C", C_TEMP, True)
    draw_card(CARD2_Y, "HUMI", None, "%", C_HUMI, False)
    tft.fill_rect(AQI_X, AQI_Y, AQI_W, AQI_H, C_CARD)
    tft.rect(AQI_X, AQI_Y, AQI_W, AQI_H, C_EDGE)


def draw_aqi(num, level, color, eco2, tvoc):
    tft.fill_rect(AQI_X + 2, AQI_Y + 2, AQI_W - 4, AQI_H - 4, C_CARD)
    # Row labels in one left column; values start at a fixed x, units follow the value
    LBL_X, VAL_X = 10, 78
    tft.text("AQI", LBL_X, ROW1_Y - 8, C_LABEL, C_CARD, scale=2)
    tft.text("eCO2", LBL_X, ROW2_Y - 8, C_LABEL, C_CARD, scale=2)
    tft.text("TVOC", LBL_X, ROW3_Y - 8, C_LABEL, C_CARD, scale=2)

    # Row 1: level digit + level name. The name uses scale=1 so EXCELLENT / UNHEALTHY fits
    tft.text(num, VAL_X, ROW1_Y - 8, color, C_CARD, scale=2)
    lv_x = VAL_X + tft.text_width(num, scale=2) + 6
    tft.text(level, lv_x, ROW1_Y - 4, color, C_CARD, scale=1)

    # Row 2: eCO2 + unit right after the value
    tft.text(eco2, VAL_X, ROW2_Y - 8, C_VAL, C_CARD, scale=2)
    tft.text("ppm", VAL_X + tft.text_width(eco2, scale=2) + 4, ROW2_Y - 8, C_LABEL, C_CARD, scale=2)

    # Row 3: TVOC + unit right after the value
    tft.text(tvoc, VAL_X, ROW3_Y - 8, C_VAL, C_CARD, scale=2)
    tft.text("ppb", VAL_X + tft.text_width(tvoc, scale=2) + 4, ROW3_Y - 8, C_LABEL, C_CARD, scale=2)


def draw_error():
    tft.fill_rect(CARD_X, CARD1_Y, CARD_W, 140, C_CARD)
    tft.rect(CARD_X, CARD1_Y, CARD_W, 140, C_WARN)
    tft.text("DHT11 ERROR", 52, CARD1_Y + 34, C_WARN, C_CARD, scale=3)
    tft.text("DATA -> IO47", 54, CARD1_Y + 72, C_LABEL, C_CARD, scale=2)
    tft.text("DHT11 VDD-DATA", 22, CARD1_Y + 96, C_LABEL, C_CARD, scale=2)
    tft.text("retrying ...", 62, CARD1_Y + 118, C_LABEL, C_CARD, scale=2)


def update_aqi(temp, hum):
    if ens is None:
        draw_aqi("-", "NO SENSOR", C_WARN, "--", "--")
        return
    if temp is not None:
        raw_t = int((temp + 273.15) * 64)
        raw_h = int(hum * 512)
        i2c.writeto_mem(ens, 0x13, bytes((raw_t & 0xFF, raw_t >> 8)))
        i2c.writeto_mem(ens, 0x15, bytes((raw_h & 0xFF, raw_h >> 8)))
    if time.ticks_diff(time.ticks_ms(), ens_boot) < 180000:
        draw_aqi("-", "WARM UP", C_WARN, "--", "--")
        return
    status = i2c.readfrom_mem(ens, 0x20, 1)[0] & 0x03
    if status == 3:
        draw_aqi("-", "INVALID", C_WARN, "--", "--")
        return
    aqi = i2c.readfrom_mem(ens, 0x21, 1)[0]
    eco2 = int.from_bytes(i2c.readfrom_mem(ens, 0x24, 2), "little")
    tvoc = int.from_bytes(i2c.readfrom_mem(ens, 0x22, 2), "little")
    draw_aqi(str(aqi), AQI_NAMES.get(aqi, "UNKNOWN"),
             AQI_COLORS.get(aqi, C_LABEL), str(eco2), str(tvoc))


draw_static_ui()
update_aqi(None, None)
time.sleep(1.2)   # Wait for DHT11 to stabilize after power-on
last = time.ticks_ms() - 2000
error = False

while True:
    if time.ticks_diff(time.ticks_ms(), last) < 2000:
        time.sleep(0.05)
        continue
    last = time.ticks_add(last, 2000)

    t = h = None
    try:
        sensor.measure()
        t, h = sensor.temperature(), sensor.humidity()
    except OSError:
        pass

    if t is None or h is None:
        draw_error()
        error = True
    else:
        if error:
            draw_static_ui()
            error = False
        draw_card(CARD1_Y, "TEMP", t, "C", C_TEMP, True)
        draw_card(CARD2_Y, "HUMI", h, "%", C_HUMI, False)

    update_aqi(t, h)
```

## Code Explanation

The program has three layers: initialise the two sensors and the screen, draw the interface, and refresh the data every 2 seconds. Let us go through it block by block:

**1. Initialising the two sensors and the screen**

```python
sensor = dht.DHT11(Pin(47))

i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)
for candidate in (0x53, 0x52):
    ...
        i2c.writeto_mem(ens, 0x10, bytes((0x02,)))   # Standard mode, otherwise data stays 0

tft = st7789.ST7789()
tft.init()
```

*   DHT11 connects to **IO47**; the ENS160 is tried at both addresses and woken by writing `0x02`.
*   The TFT's SPI and backlight are handled by the `st7789` library (SCK=IO20), and `init()` is all that is needed.

**2. Drawing the cards and the air quality area**

```python
def draw_card(y, label, value, unit, color, degree):
    ...
def draw_aqi(num, level, color, eco2, tvoc):
    ...
```

*   `draw_card()` draws a card: background, outline, colour bar, label, and a large value.
*   `draw_aqi()` has three rows for AQI, eCO2, and TVOC, with colours running from green to red.
*   `draw_static_ui()` draws the title bar; `draw_error()` shows a hint when a read fails.

**3. Refreshing once every 2 seconds (main loop)**

```python
    try:
        sensor.measure()
        t, h = sensor.temperature(), sensor.humidity()
    except OSError:
        pass

    if t is None or h is None:
        draw_error()
    else:
        draw_card(CARD1_Y, "TEMP", t, "C", C_TEMP, True)
        draw_card(CARD2_Y, "HUMI", h, "%", C_HUMI, False)

    update_aqi(t, h)
```

*   If the DHT11 read fails, only the error area is redrawn and the air quality area keeps refreshing, so the two paths do not interfere.
*   `update_aqi()` uses two `i2c.writeto_mem()` calls to write temperature and humidity into **two separate compensation registers**: temperature `0x13` and humidity `0x15` (two different addresses - do not write only one); before the 3-minute warm-up finishes it shows `WARM UP`.

## Experiment Steps

1. Plug the TFT screen straight into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) per the wiring table, wire DHT11 and ENS160 per the wiring table, and power up the board once everything checks out.
2. Copy the complete code onto the board with Thonny or a similar tool and run it.
3. Wait 2 seconds and watch the screen; the data updates automatically every 2 seconds.
4. Blow on the sensors gently or bring your hand close and see whether the values change.

## Expected Results

After power-up the screen goes black and shows the `ENV MONITOR` title bar, the TEMP and HUMI cards, and the air quality area; after about 1 second the temperature and humidity appear (for example 24.6C/56.3%), with the air area showing `AQI - WARM UP`. After about 3 minutes it refreshes to the AQI level, eCO2, and real TVOC values. Breathe on the sensors or bring an alcohol swab close and TVOC, eCO2, and AQI values and colours rise, then slowly fall back over tens of seconds after you move it away. If DHT11 or the ENS160 is not connected properly, the matching area shows an error hint and the rest keeps working.

Interface sketch (rendered 1:1 from the coordinates and font in the program):

![Img](../../media/project21_ui_preview.png)

Demo Result:
![Img](../../media/project22_result.gif)

## FAQ and Safety Tips

**Problem: the DHT11 read fails or shows wrong values**
Cause: a loose signal wire, or too short an interval between reads.
Fix: reseat the signal wire and set the delay to 2 seconds or more.

Safety note: always power off before wiring to prevent a short damaging the board. Do not reverse the module pins, especially the power wires. During the experiment, do not let metal wires touch other pins on the board and cause an accidental short.
