# Project 22: Monitoring Station

## Overview

Show DHT11 temperature and humidity together with ENS160 air quality on a 1.54 inch TFT screen: two cards show temperature and humidity (a small label TEMP / HUMI on top and a large 24pt number below), and an air quality area at the bottom shows the AQI level and eCO2 / TVOC. The screen keeps the wiring from the TFT drawing experiment, the ENS160 goes on the on-board I2C bus, and the measured DHT11 values are fed back as the ENS160's temperature and humidity compensation.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `LovyanGFX.zip`, `DHT_sensor_library.zip`, and `DFRobot_ENS160.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Sensor element DHT11 temperature/humidity, RoHS x1 | ![Img](../../media/thumb_dht11.png) |
| Keyestudio module Keyestudio 1.54 inch TFT display module, black, RoHS (screen soldered by an outside supplier) x1 | ![Img](../../media/thumb_tft_1_54.png) |
| Keyestudio ENS160 air quality sensor, TVOC, eCO2, AQI, black, RoHS x1 | ![Img](../../media/thumb_ens160.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x4 (for the ENS160; the TFT plugs in directly and needs none) | ![Img](../../media/thumb_dupont_mf.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x3 (for the DHT11; the TFT plugs in directly and needs none) | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

DHT11 is a sensor that measures temperature and humidity, shaped like a small blue square with a grid, with four pins running VDD, DATA, NC, GND from left to right, the third being unused. Like the probe in a home air conditioner, it turns the surrounding temperature and humidity into an electrical signal.
The Keyestudio 1.54 inch TFT display module is the same one as in the TFT drawing experiment: 8 pins, SPI interface, 240x240 square, 5V supply, and once wired correctly it shows colour text and numbers, which we use to see the temperature and humidity data directly.
The ENS160 is a small black box shaped air quality sensor with four pins on the I2C bus, reporting AQI (levels 1-5), TVOC (total volatile organic compounds, in ppb), and eCO2 (equivalent carbon dioxide, in ppm) together. Its manner is completely different from DHT11: DHT11 talks on its own over one wire, while the ENS160 hangs on the I2C bus waiting for the board to call on it and says nothing until it is addressed.

**DHT11 Temperature & Humidity Sensor (22900027)**

|Item|Specification|
| --- | --- |
| Type | Digital temperature/humidity sensor (DHT11) |
| Pin | 4 pins, left to right VDD / DATA / NC / GND (pin 3 unused) |
|Power Supply| 3.3V |
| Interface | Single bus, DATA carries the data on one wire, open-drain output |
|Range| 0~50°C ±2°C; 20~90%RH ±5%RH |
| Common Uses | Thermometer-hygrometers, air conditioners/humidifiers, weather stations |

**1.54 inch TFT Display (KS0606)**

|Item|Specification|
| --- | --- |
| Type | 1.54 inch TFT colour LCD module (ST7789 driver) |
| Display | 240x240 pixels, RGB 65K colours, no touch |
| Pin | 8 pins; apart from power, 6 SPI lines: SCL/SDA/CS/DC/RST/BL |
| Interface | 4-wire SPI |
|Power Supply| 5V |
| Backlight | BL is the backlight control and PWM can dim it |

**ENS160 Air Quality Sensor**

|Parameter|Specification|
| --- | --- |
| Power Supply | 3.3-5.5V (this kit uses 5V) |
|Operating Current| 29mA |
| Warm-up Time | Under 3 minutes (for first use, 1 hour of continuous power is recommended to complete calibration) |
| Interface / Address | I2C; 0x53 or 0x52 (depending on the module version) |
| Operating temperature/humidity | -10~65°C; 5~95%RH |
| Measured Parameters / Range | AQI levels 1-5; TVOC 0-65000ppb; eCO2 400-65000ppm |
| Pins / Dimensions | 4-pin 2.54mm header; 30x20x7.5mm |

## How It Works

This project drives three peripherals at once, each on its own channel:

| Peripheral | Which wires | Pin | Who reads it |
|---|---|---|---|
| TFT screen | SPI (same as the TFT drawing experiment) | 20 / 21 / 38 / 40 / 41 / 42 | LovyanGFX library |
| DHT11 | Single bus (one data wire) | IO47 | DHT library |
| ENS160 | I2C (SDA + SCL) | IO8 / IO9 | DFRobot_ENS160 library |

The three channels do not interfere: the screen refreshes over SPI, DHT11 times high and low levels on one wire, and the ENS160 answers when addressed on I2C. So all three can work at the same time, and the program simply takes turns - read once, draw once.

**Why another device can hang on the I2C bus.** I2C uses only two wires: SDA for data and SCL for the beat, and many devices can share the same pair, told apart by **address** - the ENS160 is 0x53 (0x52 on some modules). This is exactly the usage explained in the ENS160 experiment; this project puts it together with an SPI screen and a single-bus sensor to experience three buses coexisting.

**The DHT11 reading also helps the ENS160 be more accurate.** The ENS160 measures gas concentration, and a gas sensor's output drifts with temperature and humidity, so the chip provides **two separate compensation registers**: one for temperature and one for humidity, and the ambient temperature and humidity must be written into each. This project happens to have a DHT11, so the measured values go straight into `setTempAndHum(t, h)`, and the library writes temperature and humidity into those two registers, which is more accurate than a fixed 25 °C / 50 %RH. (The register addresses are wrapped by the `DFRobot_ENS160` library and need no calculation in code; in the MicroPython version, where I2C is written by hand, they are temperature `0x13` and humidity `0x15`.)

**The ENS160 cannot be read right after power-up.** The chip is warming up and the first 3 minutes of data are unreliable; on first use it also needs 1 hour of continuous running to complete factory calibration. The program decides from the status register: **0 normal, 1 warming up, 2 first calibration, 3 invalid**, and during warm-up the three screen lines show WARM UP and two --, switching to real data once the status returns to 0, so that 0 is not mistaken for "very good air".

```
Power on -> init display -> DHT11 / ENS160 ready
     -> every 2 s: read temp/humidity -> draw two cards -> read ENS160 -> refresh air area
```

![Img](../../media/diagram_22_tft_weather.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. The TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires (the pins are exactly as in the TFT drawing experiment); the DHT11 data pin goes to IO47 in the top digital area, straddling the breadboard; the ENS160 is an I2C device that plugs straight into the **on-board I2C BUS** header (red V (5V), black G, white SCL, and yellow SDA) with no breadboard. Connect as in the table below:

|Component Pin|Board Pin|Description|
|----------|------------|------|
| TFT VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| TFT GND | TFT port silkscreen G | Common ground (provided by the TFT port) |
| TFT CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| TFT DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| TFT RST | TFT port silkscreen 38 (GPIO38) | Reset signal |
| TFT CLK | TFT port silkscreen 20 (GPIO20) | SPI clock |
| TFT MOSI | TFT port silkscreen 21 (GPIO21) | SPI data |
| TFT BL | TFT port silkscreen 42 (GPIO42) | Backlight control |
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | Routed through the breadboard |
| DHT11 DATA (pin 2) | Top digital area yellow S (silkscreen IO47, GPIO47) | Through the breadboard to IO47 |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Top digital area black G | Routed through the breadboard |

The module silkscreen may also read SCL and SDA, which correspond to CLK and MOSI in the table - they are the same wires. The DHT11 data pin uses IO47, which does not conflict with the 20, 21, 38, 40, 41, and 42 taken by the screen, nor with its RST. After wiring, check once more against the table and the header colours, and confirm all G points share a ground before powering up.

### ENS160 Air Quality Sensor

|Component Pin|Board Pin|Description|
|---------|-----------|------|
| Module VCC | On-board I2C BUS red V (5V) | Connect to 5V |
| Module GND | On-board I2C BUS black G | Common ground |
| Module SDA | On-board I2C BUS yellow SDA (silkscreen IO8, GPIO8) | Data line |
| Module SCL | On-board I2C BUS white SCL (silkscreen IO9, GPIO9) | Clock line |

Unlike DHT11, the ENS160 **does not use a separate data pin** and only takes the two I2C wires (IO8, IO9). There is only one such pair on the whole board, marked "I2C BUS" near the USB port, with four pins running SCL, SDA, V, G from top to bottom - exactly the same order as the ENS160 module's own pins, so the four wires plug in as one row, identical to the ENS160 experiment. Reversing SDA and SCL will not damage the module, but the device will never be found and the screen's air area shows NO SENSOR.

The overall arrangement of the three modules (TFT plugged into the top right TFT port, DHT11 straddling the breadboard, ENS160 connected to the on-board I2C BUS on the left):

![Img](../../media/fritzing_22_dht11_tft_ens160.png)

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while DHT11 and ENS160 are still wired per the figure.


## Example Code

This program reads DHT11 and ENS160 every 2 seconds: temperature and humidity go on the two cards, and the AQI level, eCO2, and TVOC are stacked as three lines at the bottom of the screen; while the ENS160 warms up the three lines show WARM UP and --, never fake data.

```cpp
/*
 * Filename    : Project22_Monitoring_Station
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#define LGFX_USE_V1
#include <LovyanGFX.hpp>
#include <Wire.h>
#include <DHT.h>
#include <DFRobot_ENS160.h>

#define DHTPIN 47
#define DHTTYPE DHT11

class LGFX : public lgfx::LGFX_Device {
  lgfx::Panel_ST7789 _panel_instance;
  lgfx::Bus_SPI _bus_instance;
  lgfx::Light_PWM _light_instance;

public:
  LGFX() {
    // 1. Configure the SPI bus
    auto cfg = _bus_instance.config();
    cfg.spi_host = SPI2_HOST;
    cfg.spi_mode = 0;
    cfg.freq_write = 40000000;
    cfg.freq_read  = 16000000;
    cfg.spi_3wire  = false;
    cfg.use_lock   = true;
    cfg.dma_channel = SPI_DMA_CH_AUTO;
    cfg.pin_sclk = 20;
    cfg.pin_mosi = 21;
    cfg.pin_miso = -1;
    cfg.pin_dc   = 40;
    _bus_instance.config(cfg);
    _panel_instance.setBus(&_bus_instance);

    // 2. Configure the display panel
    auto pcfg = _panel_instance.config();
    pcfg.pin_cs  = 41;
    pcfg.pin_rst = 38;
    pcfg.pin_busy = -1;
    pcfg.panel_width  = 240;
    pcfg.panel_height = 240;
    pcfg.offset_x     = 0;
    pcfg.offset_y     = 0;
    pcfg.readable     = false;
    pcfg.invert       = true;
    pcfg.rgb_order    = false;
    pcfg.dlen_16bit   = false;
    pcfg.bus_shared   = false;
    _panel_instance.config(pcfg);

    // 3. Configure the backlight (BLK)
    auto lcfg = _light_instance.config();
    lcfg.pin_bl = 42;
    lcfg.invert = false;
    lcfg.freq   = 44100;
    lcfg.pwm_channel = 7;
    _light_instance.config(lcfg);
    _panel_instance.setLight(&_light_instance);

    setPanel(&_panel_instance);
  }
};

LGFX tft;
DHT dht(DHTPIN, DHTTYPE);

// ENS160 modules come in two address variants, 0x53 and 0x52; try both at startup
DFRobot_ENS160_I2C ens53(&Wire, 0x53);
DFRobot_ENS160_I2C ens52(&Wire, 0x52);
DFRobot_ENS160_I2C *g_ens = nullptr; // The one that responded during detection
bool g_ensOk = false;

// ---------- Layout (screen 240 x 240) ----------
// Four blocks stacked from 0 to 240: header 24 + card 68 + card 68 + air area 68, with 4 left between blocks
#define HDR_H     24      // Header height
#define CARD_X    10      // Card left edge
#define CARD_W    220     // Card width
#define CARD_H    68      // Card height
#define CARD_R    12      // Card corner radius
#define CARD1_Y   24      // Temperature card top edge
#define CARD2_Y   96      // Humidity card top edge
#define AQI_X     10      // Air area left edge
#define AQI_W     220     // Air area width
#define AQI_Y     168     // Air area top edge
#define AQI_H     68      // Air area height
#define CARD_TXT_X 36     // Left edge of text inside a card (10 px right of the color bar)

// One item per row in the air area, three rows stacked: labels right-aligned in one column,
// values right-aligned in another, units left-aligned in a third.
// This gives every string a fixed starting point so they never crowd each other
// (EXCELLENT alone is 102 px wide; three cells side by side simply won't fit).
#define LBL_R     60      // Label right edge
#define NUM_R     118     // Value right edge
#define TXT_L     122     // Level name / unit left edge
#define ROW1_Y    178     // Vertical center of the three rows
#define ROW2_Y    201
#define ROW3_Y    224

// ---------- Colors ----------
static constexpr uint16_t C_CARD  = lgfx::color565(21, 26, 36);
static constexpr uint16_t C_EDGE  = lgfx::color565(38, 46, 60);
static constexpr uint16_t C_TITLE = lgfx::color565(111, 211, 245);
static constexpr uint16_t C_LABEL = lgfx::color565(138, 147, 163);
static constexpr uint16_t C_VAL   = lgfx::color565(232, 238, 246);
static constexpr uint16_t C_TEMP  = lgfx::color565(255, 176, 64);
static constexpr uint16_t C_HUMI  = lgfx::color565(96, 220, 160);
static constexpr uint16_t C_WARN  = lgfx::color565(255, 90, 90);

static uint32_t gLast  = 0; // Time of the last reading
static bool     gError = false; // Whether we are currently in an error state

// A card: background + outline + left color bar + label + large number + unit
// The label and number are on two separate lines, both starting at x=36. Originally both
// were crammed onto the same line: 24pt "46.4" is 90 px wide and 12pt "HUMI" is 64 px wide,
// so starting from x=36 they collided around x=88~104, which showed up as clipped text.
void drawCard(int16_t y, const char *label, float v, const char *unit,
              uint16_t color, bool degree) {
  char buf[8];
  if (isnan(v)) strcpy(buf, "--.-"); // Placeholder until the first reading after boot
  else          snprintf(buf, sizeof(buf), "%.1f", v);

  tft.startWrite(); // Draw in one transaction to avoid flicker
  tft.fillRoundRect(CARD_X, y, CARD_W, CARD_H, CARD_R, C_CARD);
  tft.drawRoundRect(CARD_X, y, CARD_W, CARD_H, CARD_R, C_EDGE);
  tft.fillRoundRect(CARD_X + 12, y + 21, 4, 26, 2, color);

  // First line: label, baseline at y+22, text top around y+5
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextSize(1);
  tft.setTextDatum(baseline_left);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString(label, CARD_TXT_X, y + 22);

  // Second line: number, baseline at y+62; 24pt digits are about 34 px tall, occupying y+29 ~ y+62
  tft.setFont(&fonts::FreeSansBold24pt7b);
  tft.setTextDatum(baseline_left);
  tft.setTextColor(color, C_CARD);
  tft.drawString(buf, CARD_TXT_X, y + 62);
  const int16_t numW = tft.textWidth(buf);

  // The unit follows right after the number, shifting automatically with its width
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(baseline_left);
  tft.setTextColor(C_LABEL, C_CARD);
  const int16_t ux = CARD_TXT_X + numW + 6 + (degree ? 7 : 0);
  tft.drawString(unit, ux, y + 60);

  // The font has no degree glyph (ASCII only), so draw a small circle ourselves
  if (degree) tft.drawCircle(ux - 4, y + 44, 3, C_LABEL);
  tft.endWrite();
}

// Level names for AQI 1~5, using the EU UBA index terminology
const char *aqiLevelName(uint8_t aqi) {
  switch (aqi) {
    case 1:  return "EXCELLENT";
    case 2:  return "GOOD";
    case 3:  return "MODERATE";
    case 4:  return "POOR";
    case 5:  return "UNHEALTHY";
    default: return "UNKNOWN";
  }
}

// Level colors: 1 green -> 5 red
uint16_t aqiLevelColor(uint8_t aqi) {
  switch (aqi) {
    case 1:  return lgfx::color565(96, 220, 160);
    case 2:  return lgfx::color565(160, 220, 90);
    case 3:  return lgfx::color565(255, 210, 70);
    case 4:  return lgfx::color565(255, 150, 60);
    case 5:  return lgfx::color565(255, 90, 90);
    default: return C_LABEL;
  }
}

// Static layer: header + two cards + air area background, drawn once
void drawStaticUI() {
  tft.fillScreen(TFT_BLACK);
  tft.fillRect(0, 0, 240, HDR_H, C_CARD);
  tft.drawFastHLine(0, HDR_H - 1, 240, C_EDGE);

  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextSize(1);
  tft.setTextDatum(top_center);
  tft.setTextColor(C_TITLE, C_CARD);
  tft.drawString("ENV MONITOR", 120, 4);

  // Cards are first drawn as placeholders; after 1.2 s the first readings redraw everything
  drawCard(CARD1_Y, "TEMP", NAN, "C", C_TEMP, true);
  drawCard(CARD2_Y, "HUMI", NAN, "%", C_HUMI, false);

  tft.fillRoundRect(AQI_X, AQI_Y, AQI_W, AQI_H, 10, C_CARD);
  tft.drawRoundRect(AQI_X, AQI_Y, AQI_W, AQI_H, 10, C_EDGE);
}

// Air area: one item per row, with label / value / unit each in its own column
// num = AQI level digit 1~5, level = level name, eco2/tvoc are preformatted strings
void drawAqi(const char *num, const char *level, uint16_t color,
             const char *eco2, const char *tvoc) {
  // Repaint the whole block, also clearing any longer previous level name (e.g. EXCELLENT)
  tft.fillRoundRect(AQI_X + 2, AQI_Y + 2, AQI_W - 4, AQI_H - 4, 9, C_CARD);

  // Three row labels, right-aligned in a column
  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("AQI", LBL_R, ROW1_Y);
  tft.drawString("eCO2", LBL_R, ROW2_Y);
  tft.drawString("TVOC", LBL_R, ROW3_Y);

  // First row: level number + level name
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(color, C_CARD);
  tft.drawString(num, NUM_R, ROW1_Y);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_left);
  tft.drawString(level, TXT_L, ROW1_Y);

  // Second row: eCO2
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(C_VAL, C_CARD);
  tft.drawString(eco2, NUM_R, ROW2_Y);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_left);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("ppm", TXT_L, ROW2_Y);

  // Third row: TVOC
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(C_VAL, C_CARD);
  tft.drawString(tvoc, NUM_R, ROW3_Y);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_left);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("ppb", TXT_L, ROW3_Y);
}

// Read the ENS160 once and refresh the air area
void updateAqi() {
  if (!g_ensOk) {
    drawAqi("-", "NO SENSOR", C_WARN, "--", "--");
    return;
  }

  // 0 normal / 1 warm-up (3 min after power-on) / 2 first-power-on calibration (first hour) / 3 invalid data
  const uint8_t st = g_ens->getENS160Status();
  if (st == 3) {
    drawAqi("-", "INVALID", C_WARN, "--", "--");
    return;
  }
  if (st == 1) {
    // During warm-up the registers read 0; show -- for all three rather than fake data
    drawAqi("-", "WARM UP", C_WARN, "--", "--");
    return;
  }

  const uint8_t aqi = g_ens->getAQI();
  char num[4], e[8], v[8];
  snprintf(num, sizeof(num), "%u", aqi);
  snprintf(e, sizeof(e), "%u", g_ens->getECO2());
  snprintf(v, sizeof(v), "%u", g_ens->getTVOC());
  drawAqi(num, aqiLevelName(aqi), aqiLevelColor(aqi), e, v);
}

// Error state: centered message + troubleshooting hints (covers only the two cards; the air area keeps refreshing)
void drawError() {
  tft.fillRoundRect(CARD_X, CARD1_Y, CARD_W, 140, CARD_R, C_CARD);
  tft.drawRoundRect(CARD_X, CARD1_Y, CARD_W, 140, CARD_R, C_WARN);

  tft.setFont(&fonts::FreeSansBold18pt7b);
  tft.setTextDatum(middle_center);
  tft.setTextColor(C_WARN, C_CARD);
  tft.drawString("DHT11 ERROR", 120, CARD1_Y + 44);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("DATA -> IO47", 120, CARD1_Y + 78);
  tft.drawString("DHT11 VDD-DATA", 120, CARD1_Y + 96);
  tft.drawString("retrying ...", 120, CARD1_Y + 114);
}

void setup() {
  // 1. Bring up both sensors first: DHT11 on a single wire, ENS160 on I2C (SDA=IO8, SCL=IO9)
  dht.begin();
  Wire.begin(8, 9);

  if (ens53.begin() == NO_ERR) {
    g_ens = &ens53;
  } else if (ens52.begin() == NO_ERR) {
    g_ens = &ens52;
  }
  if (g_ens != nullptr) {
    g_ens->setPWRMode(ENS160_STANDARD_MODE); // Must enter standard mode to measure
    g_ensOk = true;
  }

  // 2. Then initialize the screen
  tft.init();
  tft.setRotation(1);
  drawStaticUI();

  updateAqi(); // Show an initial air-area status first (most likely WARM UP)
  delay(1200); // Wait for DHT11 to stabilize after power-on to avoid a false first reading
  gLast = millis() - 2000; // Let the first frame display data immediately
}

void loop() {
  if (millis() - gLast < 2000) return; // Non-blocking tick
  gLast = millis();

  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    drawError();
    gError = true;
  } else {
    if (gError) {  // Recovering from error state: repaint the UI
      drawStaticUI();
      gError = false;
    }
    drawCard(CARD1_Y, "TEMP", t, "C", C_TEMP, true);
    drawCard(CARD2_Y, "HUMI", h, "%", C_HUMI, false);

    // Feed the measured temperature and humidity to the ENS160 for gas concentration compensation, improving accuracy
    if (g_ensOk) g_ens->setTempAndHum(t, h);
  }

  updateAqi();
}
```

## Code Explanation

The screen is drawn in two layers: one is the furniture that stops changing after boot - the title bar, the two rounded cards, and the bottom frame of the air area; the other is the temperature and humidity numbers and the three air lines, erased and rewritten every 2 seconds. Keeping them apart means only that small area changes on refresh while the title and borders stay steady. Let us go through it block by block:

**1. Four libraries and three groups of objects (global definition)**

```cpp
#define LGFX_USE_V1
#include <LovyanGFX.hpp>
#include <Wire.h>
#include <DHT.h>
#include <DFRobot_ENS160.h>
```

*   `#define LGFX_USE_V1` must come **before** `#include <LovyanGFX.hpp>`, since it selects the new LovyanGFX interface.
*   `#include <Wire.h>` is the I2C bus library that the ENS160 hangs on; `#include <DFRobot_ENS160.h>` is the driver for this chip, wrapping details such as register addresses, two-byte little-endian values, and setting the mode before reading.
*   `#include <DHT.h>` is the temperature/humidity library on the single bus, and it does not interfere with the other two, so all four can be used together.

```cpp
#define DHTPIN 47
#define DHTTYPE DHT11
```

*   `DHTPIN 47` with `DHTTYPE DHT11`: fixes the data pin to silkscreen IO47 and the probe type to DHT11, so changing either means editing only these two lines.

```cpp
LGFX tft;
DHT dht(DHTPIN, DHTTYPE);

// The ENS160 module comes in 0x53 and 0x52 versions, probe both at boot
DFRobot_ENS160_I2C ens53(&Wire, 0x53);
DFRobot_ENS160_I2C ens52(&Wire, 0x52);
DFRobot_ENS160_I2C *g_ens = nullptr; // the one that responded
bool g_ensOk = false;
```

*   `LGFX tft` is the screen object, and the `LGFX` class is defined in the block above; `DHT dht(...)` is the temperature/humidity object.
*   The ENS160 module comes in **0x53 and 0x52** address versions, so two objects are created first and the pointer `g_ens` points at whichever answers, with everything later called through `g_ens->` so no `if` is needed everywhere.
*   The `g_` prefix on variable names means "global": the screen functions and `loop()` both need them, so they sit at the outermost level to be accessible.

**2. Panel and backlight configuration (constructor)**

```cpp
    cfg.pin_sclk = 20;
    cfg.pin_mosi = 21;
    cfg.pin_miso = -1;
    cfg.pin_dc   = 40;
```

*   `pin_sclk = 20`, `pin_mosi = 21`, and `pin_dc = 40` map one to one with CLK, MOSI, and DC in the wiring table, so changing a wire means changing these too.
*   `pin_miso = -1` means not connected, since the screen only receives and never sends, so MISO is not needed.

```cpp
    pcfg.pin_cs  = 41;
    pcfg.pin_rst = 38;
    pcfg.pin_busy = -1;
```

```cpp
    lcfg.pin_bl = 42;
    lcfg.invert = false;
    lcfg.freq   = 44100;
```

*   `pin_cs = 41` for chip select, `pin_rst = 38` for reset, and `pin_bl = 42` for backlight, each doing its own job, and missing any one means it will not light.
*   Two `invert` settings share a name but mean different things: `pcfg.invert = true` for the panel (without it the whole display inverts) and `lcfg.invert = false` for the backlight (which lights on a high level and needs no inversion); `pcfg.panel_width/height = 240` follows, and wrong values give a garbled or negative image.

**3. Layout constants and colours (global definition)**

```cpp
#define HDR_H     24      // header height
#define CARD_X    10      // card left edge
#define CARD_W    220     // card width
#define CARD_H    68      // card height
#define CARD_R    12      // card corner radius
#define CARD1_Y   24      // temperature card top
#define CARD2_Y   96      // humidity card top
#define AQI_X     10      // air area left edge
#define AQI_W     220     // air area width
#define AQI_Y     168     // air area top
#define AQI_H     68      // air area height
#define CARD_TXT_X 36     // text left inside a card (10 px right of the color bar)
```

The three air lines each take a column, with their positions in another set of constants:

```cpp
#define LBL_R     60      // label right edge
#define NUM_R     118     // value right edge
#define TXT_L     122     // level name / unit left edge
#define ROW1_Y    178     // vertical center of the three rows
#define ROW2_Y    201
#define ROW3_Y    224
```

*   The 240 pixels are divided like this: title **24** + card **68** + gap 4 + card **68** + gap 4 + air area **68** + bottom edge 4. The cards need 68 (4 more than the previous version) because they stack a **12pt label and a 24pt number**: 12pt has a line height of 23 and 24pt of 47, which already exceeds 64, so forcing them in makes the two lines overlap.
*   `CARD_TXT_X` is the left edge of all text in a card: the colour bar is drawn at 22-26 and the text starts at **36**, leaving 10 pixels between them.
*   The three air lines still use the old "right-align into columns" approach (label right edge 60, value right edge 118, level name/unit left edge 122), sharing one set of positions so one-digit and three-digit values never stagger.
*   Colours use `lgfx::color565()` with human-readable RGB components; dark cards with bright text are easier on the eye indoors than black on white, and less harsh.

**4. Static layer drawing (drawStaticUI function)**

```cpp
void drawStaticUI() {
  tft.fillScreen(TFT_BLACK);
  tft.fillRect(0, 0, 240, HDR_H, C_CARD);
  tft.drawFastHLine(0, HDR_H - 1, 240, C_EDGE);

  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextSize(1);
  tft.setTextDatum(top_center);
  tft.setTextColor(C_TITLE, C_CARD);
  tft.drawString("ENV MONITOR", 120, 4);

  // cards start as placeholders; the first reading repaints everything after 1.2 s
  drawCard(CARD1_Y, "TEMP", NAN, "C", C_TEMP, true);
  drawCard(CARD2_Y, "HUMI", NAN, "%", C_HUMI, false);

  tft.fillRoundRect(AQI_X, AQI_Y, AQI_W, AQI_H, 10, C_CARD);
  tft.drawRoundRect(AQI_X, AQI_Y, AQI_W, AQI_H, 10, C_EDGE);
}
```

*   `fillScreen(TFT_BLACK)` floods the screen black first, then draws the title bar and a one-pixel divider, with `setTextDatum(top_center)` centring the title symmetrically on x = 120.
*   The cards are also drawn in this layer, but with `NAN` passed as the value so the screen shows `--.-` placeholders first; `setup` waits 1.2 seconds for the DHT11 to settle, and the screen is not blank during that time.
*   The air area's bottom frame (`AQI_Y / AQI_H`) is also drawn here, and afterwards only its contents are erased, so the border never moves and nothing flickers. The three labels are deliberately not in this layer - a full repaint would wipe them - so `drawAqi()` redraws them along with the values.
*   This layer is called once in `setup()`; it is called again when recovering from an error state, which amounts to relaying the whole desktop.

**5. Card drawing (drawCard function)**

```cpp
  // second line: number, baseline y+62; a 24 pt digit is ~34 high, fitting y+29 to y+62
  tft.setFont(&fonts::FreeSansBold24pt7b);
  tft.setTextDatum(baseline_left);
  tft.setTextColor(color, C_CARD);
  tft.drawString(buf, CARD_TXT_X, y + 62);
  const int16_t numW = tft.textWidth(buf);

  // unit follows the number, shifting left as the number grows
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(baseline_left);
  tft.setTextColor(C_LABEL, C_CARD);
  const int16_t ux = CARD_TXT_X + numW + 6 + (degree ? 7 : 0);
  tft.drawString(unit, ux, y + 60);

  // the degree sign has no glyph (ASCII-only font), so draw a small circle
  if (degree) tft.drawCircle(ux - 4, y + 44, 3, C_LABEL);
  tft.endWrite();
```

*   **Why two lines are unavoidable**: a 24pt `"46.4"` is actually **90 pixels** wide and a 12pt `"HUMI"` is **64**. On one line the label would occupy 36 to 100 and the right-aligned number would start at **88**, so the 12 pixels from 88 to 100 necessarily overlap - on real hardware the I of "HUMI" is partly covered by the 4 of the number, looking like missing text.
*   **Why baseline instead of top/middle**: with GFX bitmap fonts, `top_left` actually treats y as the **baseline** (glyphs grow upward), while `middle_left` centres on the font's largest ascent plus descent - a 24pt font reserves 12 pixels of descent for letters like g and y, so digits get pushed up 6 pixels and straight into the label. With `baseline_left`, y is the digit's foot line and positions are easy to compute: label baseline y+22, number baseline y+62, unit baseline y+60.
*   The vertical arithmetic works out too: the 12pt label tops out at y+5 and reaches its foot at y+22; the 24pt number tops out at y+29 and reaches its foot at y+62; the card bottom is y+68, leaving 5 and 6 pixels above and below.
*   The unit position is computed on the fly with `textWidth()`: however wide the number is, the unit moves that far along, so the unit sits right after `9.8` or `100.0` with no manual adjustment; the small degree circle is drawn at `ux - 4`, landing exactly at the top left of the letter C.
*   **The whole card is redrawn rather than just the number strip**: 220x68 is about 15 thousand pixels, roughly 6 milliseconds at 40MHz SPI, invisible at once every 2 seconds; the benefit is never having to work out which patch to erase and never leaving ghosts when the number goes from 100.0 to 9.9. `startWrite()` / `endWrite()` bundle the hundreds of write commands of one repaint into a single transaction, so half a card never flashes up.

**6. Air area drawing (drawAqi function)**

The previous version squeezed three items into one 44-pixel strip: `AQI`, the number, the level name, `eCO2`, and `TVOC` side by side, and the level name ended up on top of the number. It is now **three stacked lines**, one item per line, with label, value, and unit each in its own column:

```cpp
  // repaint the whole block, which also erases a longer previous level name (e.g. EXCELLENT)
  tft.fillRoundRect(AQI_X + 2, AQI_Y + 2, AQI_W - 4, AQI_H - 4, 9, C_CARD);

  // three labels, right-aligned in one column
  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("AQI", LBL_R, ROW1_Y);
  tft.drawString("eCO2", LBL_R, ROW2_Y);
  tft.drawString("TVOC", LBL_R, ROW3_Y);
```

The values and level names each use their own alignment datum, pinned to fixed edges:

```cpp
  tft.setFont(&fonts::FreeSansBold12pt7b);
  tft.setTextDatum(middle_right);
  tft.setTextColor(color, C_CARD);
  tft.drawString(num, NUM_R, ROW1_Y);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextDatum(middle_left);
  tft.drawString(level, TXT_L, ROW1_Y);
```

*   Alignment relies on three constants: `LBL_R = 60` is the label's **right edge**, `NUM_R = 118` the value's **right edge**, and `TXT_L = 122` the left edge of the level name and unit. All three lines share one set of positions, so a 1-digit or a 4-digit value never staggers on the right.
*   `setTextDatum(middle_right)` and `middle_left` are the key to this alignment: one pins the string to the right edge and one to the left, so a change in width only grows the other way and never pushes neighbouring elements.
*   Why three cells side by side will not do: a 9pt `EXCELLENT` measures **102 pixels** wide and `UNHEALTHY` 108, while three side-by-side cells give only 73 pixels each - the text must run over the cell border, which was the root of the earlier crowding. Stacked, a line has 220 pixels and the longest level name takes only half.
*   The whole block is repainted rather than just the value area: the level name changes length (`GOOD` to `UNHEALTHY`), and erasing only the value would leave the tail of the previous one. Repainting and then restoring the three labels costs only three 9pt draws, invisible to the eye.

The three states are still described separately rather than faking it with 0:

```cpp
  const uint8_t st = g_ens->getENS160Status();
  if (st == 3) {
    drawAqi("-", "INVALID", C_WARN, "--", "--");
    return;
  }
  if (st == 1) {
    // during warm-up the register reads 0, so show -- for all three instead of faking data
    drawAqi("-", "WARM UP", C_WARN, "--", "--");
    return;
  }
```

*   **0 normal / 2 first calibration**: all three lines show real data, with the AQI number and level name in the same colour (1 green through 5 red).
*   **1 warming up (3 minutes after power-up)**: the first line is `- WARM UP` and the other two are `--`. During warm-up the registers literally read 0, and drawing that would make students think the air is excellent.
*   **3 data invalid / module not found**: shown as `INVALID` and `NO SENSOR` in red, so a hardware problem is obvious at a glance.

**7. Level colours (aqiLevelColor function)**

```cpp
uint16_t aqiLevelColor(uint8_t aqi) {
  switch (aqi) {
    case 1:  return lgfx::color565(96, 220, 160);
    case 2:  return lgfx::color565(160, 220, 90);
    case 3:  return lgfx::color565(255, 210, 70);
    case 4:  return lgfx::color565(255, 150, 60);
    case 5:  return lgfx::color565(255, 90, 90);
    default: return C_LABEL;
  }
}
```

*   AQI levels 1-5 mean **excellent / good / moderate / poor / very poor** (the EU UBA index), and this project draws the number and level name in **the same colour**: 1 green, 2 yellow-green, 3 yellow, 4 orange, 5 red.
*   The colour itself carries the information: you do not need to read the word EXCELLENT, a glance at the colour tells you how the air is.
*   `lgfx::color565()` is LovyanGFX's colour function, compressing the three RGB components into one 16-bit value, easier to remember than hand-writing `0x07E0`.

**8. Temperature and humidity compensation (updateAqi function)**

```cpp
    if (g_ensOk) g_ens->setTempAndHum(t, h);
```

*   After each 2-second DHT11 read, the measured temperature and humidity are handed to `setTempAndHum(t, h)`, and the library writes them into the ENS160's **temperature compensation** and **humidity compensation** registers, two separate ones, and the chip corrects the gas concentration for temperature drift accordingly. So when explaining compensation, remember there are **two** registers - one for temperature and one for humidity, not just one.
*   The register addresses are wrapped by the `DFRobot_ENS160` library and are neither visible nor needed in code; in the MicroPython version, writing I2C by hand, temperature goes to `0x13` and humidity to `0x15` (two different addresses).
*   Internally the library encodes them as two-byte little-endian values using `(C + 273.15) x 64` and `%RH x 512`, so no shifting is needed.
*   This line sits after the values are drawn: reading DHT11, writing compensation, and reading the ENS160 are three independent actions, and none blocks.
*   If DHT11 fails (a `NaN` reading), this line does not run - better to let the ENS160 keep the previous compensation than to write an invalid number into it.

**9. Error display (drawError function)**

```cpp
void drawError() {
  tft.fillRoundRect(CARD_X, CARD1_Y, CARD_W, 140, CARD_R, C_CARD);
  tft.drawRoundRect(CARD_X, CARD1_Y, CARD_W, 140, CARD_R, C_WARN);

  tft.setFont(&fonts::FreeSansBold18pt7b);
  tft.setTextDatum(middle_center);
  tft.setTextColor(C_WARN, C_CARD);
  tft.drawString("DHT11 ERROR", 120, CARD1_Y + 44);

  tft.setFont(&fonts::FreeSans9pt7b);
  tft.setTextColor(C_LABEL, C_CARD);
  tft.drawString("DATA -> IO47", 120, CARD1_Y + 78);
  tft.drawString("DHT11 VDD-DATA", 120, CARD1_Y + 96);
  tft.drawString("retrying ...", 120, CARD1_Y + 114);
}
```

*   If a DHT11 wire is loose or DATA is on the wrong pin, the read comes back as `NaN`, and the two cards are covered by a **red-framed panel** that states plainly which wire to check and that it is retrying.
*   The panel is only **140 pixels tall, starting at 24**, exactly covering the two cards (24-164) and **not touching the air area** - the ENS160 keeps refreshing on its own, unaffected.
*   After recovery `drawStaticUI()` is called once to relay the interface, so the error panel does not linger as a ghost.

**10. Refresh cadence (loop function)**

```cpp
  if (millis() - gLast < 2000) return; // non-blocking pacing
```

*   Timing uses `millis() - gLast`, so the loop can respond to other logic instantly while idling, and adding buttons or a buzzer later needs no structural change.
*   **2 seconds** is DHT11's limit: its minimum sampling interval is about 1 second, and reading faster returns the previous cached value.
*   The ENS160 updates internally once per second, so reading every 2 seconds is just right - it keeps up with changes without reading a half-finished value.

## Experiment Steps

1. Power off, plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) (no jumper wires), and wire DHT11 (3 wires) and the ENS160 (4 wires, into the on-board I2C BUS) per the wiring table.
2. In the Arduino IDE confirm all three libraries are present: **LovyanGFX**, **DHT sensor library**, and **DFRobot_ENS160** (all imported from the library archives in the course resource package, not other versions from the library manager).
3. Select the **ESP32S3 Pro** board and the matching port, and upload the program.
4. The code has no `Serial.begin` and outputs nothing over serial, so just watch the TFT screen (see the next step).
5. Watch the screen: the "ENV MONITOR" title and the two cards appear, and after about 1 second temperature and humidity show numbers.
6. Watch the air area at the bottom: right after power-up the first line is `WARM UP` and the other two are `--`, meaning the ENS160 is still warming up; temperature and humidity keep refreshing meanwhile.
7. After 3 minutes the three lines become real data: the first line the AQI number plus level name, the second eCO2, and the third TVOC. Breathe on the ENS160 and watch eCO2 and TVOC rise and the AQI colour change; pinch the DHT11 with your fingers and watch the temperature and humidity rise.

## Expected Results

After power-up the screen goes black and shows a dark title bar reading "ENV MONITOR", two rounded cards (orange bar for temperature, green bar for humidity), and a dark rounded air area at the bottom. After about 1 second temperature and humidity show numbers, for example `24.6 C / 56.3 %` (the degree mark is a small circle drawn by the program, not a character from the font).

The air area first shows three lines: the first is `AQI - WARM UP` and the other two are `--`, with the left column of labels fixed at AQI / eCO2 / TVOC.


Interface sketch (rendered 1:1 with the same FreeSansBold font as the real hardware, using the coordinates in the program):

![Img](../../media/project21_ui_preview.png)

After about 3 minutes the three lines become real data: `AQI 1 EXCELLENT` (level name and number both green), `eCO2 400 ppm`, and `TVOC 10 ppb`, with label, value, and unit aligned in three columns that can be read at a glance.

Breathe on the sensor or bring an alcohol swab close and TVOC climbs to several hundred ppb first, eCO2 follows, and AQI may jump to 2 or 3 with the number and level name turning yellow-green, yellow, or even orange; after you move it away they fall back over tens of seconds.

If DHT11 is not connected properly, a red-framed `DHT11 ERROR` with troubleshooting hints appears where the two cards were, while the air area keeps refreshing normally.
If the ENS160 is not connected properly, the three lines become `- NO SENSOR` plus two `--`, and temperature and humidity are unaffected. (Note: the sensor readings above are measured examples that change with the environment; an improperly connected ENS160 shows NO SENSOR, and actual output follows the code.)

Demo Result:
![Img](../../media/project22_result.gif)

## FAQ and Safety Tips

**Problem: the air area always shows `NO SENSOR`**
Cause: the ENS160 is not connected properly, the two I2C wires are reversed, or the module has no power.
Fix: confirm SDA goes to **IO8**, SCL to **IO9**, and VCC to **5V** (I2C BUS red V); these four pins are on the "I2C BUS" header near the USB port, so do not plug into the neighbouring digital pins. The program tries both 0x53 and 0x52, so if both fail it is almost certainly wiring.

**Problem: the air area stays stuck at WARM UP**
Cause: warm-up really does take 3 minutes, and a cold-started board starts counting from zero.
Fix: wait the full 3 minutes patiently; if it is still on WARM UP after that, unplug and replug once and wait another 3 minutes. On its **first use** the sensor also needs 1 hour of continuous power to complete factory calibration, during which values are readable but optimistic.

**Problem: AQI stays at 1 and TVOC only reads a few tens of ppb**
Cause: indoor air really is clean, and this is a true reading.
Fix: to check the sensor responds, use an alcohol swab, perfume, or your breath, and TVOC will rise clearly; if nothing changes at all, go back to the previous item and check the wiring.

**Safety note**: both the ENS160 and the TFT are powered from 5V (the ENS160 from I2C BUS red V, the TFT from the TFT port silkscreen V); reversing the two I2C wires will not burn anything but the device will never be found; the sensor has a heating element inside, so it is normal for it to feel slightly warm in use; do not press it with your hand for a long time; power off before plugging or unplugging jumper wires or changing wiring.
