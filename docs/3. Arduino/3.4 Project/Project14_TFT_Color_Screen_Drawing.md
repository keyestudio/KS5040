# Project 14: TFT Color Screen Drawing

## Overview

Drive a 1.54 inch TFT display over SPI and draw lines, rectangles, and text with the LovyanGFX graphics library, getting comfortable with screen coordinates and basic drawing functions.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `LovyanGFX.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |

## Getting to Know the Components

The Keyestudio 1.54 inch TFT display module is a small screen that shows colour images. It looks like a small rectangular board with several pins for power, ground, clock, data, and control signals. This module is common in phones, tablets, and portable devices; power it and send the right signals and it shows text and graphics.

**1.54 inch TFT Display (KS0606)**

|Item|Specification|
| --- | --- |
| Type | 1.54 inch TFT colour LCD module (ST7789 driver) |
| Display | 240x240 pixels, RGB 65K colours, no touch |
| Pin | 8 pins; apart from power, 6 SPI lines: SCL/SDA/CS/DC/RST/BL |
| Interface | 4-wire SPI |
|Power Supply| 5V |
| Backlight | BL is the backlight control and PWM can dim it |

## How It Works

The TFT screen receives commands over the SPI interface: the board turns what should be drawn into data and sends it, and the chip inside the screen lights the matching pixels. We use digital pins for signals such as CS, DC, and RST, and the program calls graphics library functions to draw lines, rectangles, or text directly. The screen keeps receiving new data when it refreshes, so the picture stays stable.

## Wiring Guide

Power off the board first. The TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), so no jumper wires are needed. The matching pins are as follows: the 8 pins of the TFT port line up exactly with the screen's power, ground, and 6 SPI signals, and the whole row plugs straight in.

| Component Pin | ESP32S3 Pro board area and pin | Description |
|---------|-----------------------------|------|
| GND | TFT port silkscreen G | Ground (provided by the TFT port) |
| VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| CLK | TFT port silkscreen 20 (GPIO20) | SPI clock |
| MOSI | TFT port silkscreen 21 (GPIO21) | Data output |
| RST | TFT port silkscreen 38 (GPIO38) | Reset signal |
| DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| BL | TFT port silkscreen 42 (GPIO42) | Backlight control |

Line up the screen GND with the TFT port silkscreen G and VCC with the silkscreen V, then plug the whole row straight in the order of the table above; check again after seating it so power and ground are not reversed.

![Img](../../media/shared_tft_1_54_wiring.png)

The figure shows a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), with no jumper wires.

## Example Code

This code makes the TFT screen show a blue background, a white rectangle, and some text.
```cpp
/*
 * Filename    : Project14_TFT_Color_Screen_Drawing
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#define LGFX_USE_V1
#include <LovyanGFX.hpp>

class LGFX : public lgfx::LGFX_Device {
  lgfx::Panel_ST7789 _panel_instance;
  lgfx::Bus_SPI _bus_instance;
  lgfx::Light_PWM _light_instance; // Added backlight control

public:
  LGFX() {
    // 1. Configure the SPI bus
    auto cfg = _bus_instance.config();
    cfg.spi_host = SPI2_HOST; // ESP32-S3 uses SPI2_HOST
    cfg.spi_mode = 0;
    cfg.freq_write = 40000000; // SPI frequency; if you see screen artifacts, try lowering to 27000000
    cfg.freq_read  = 16000000;
    cfg.spi_3wire  = false;
    cfg.use_lock   = true;
    cfg.dma_channel = SPI_DMA_CH_AUTO;

    // Modify the pins to match your wiring
    cfg.pin_sclk = 20; // SCL
    cfg.pin_mosi = 21; // SDA
    cfg.pin_miso = -1; // Leave as -1 if not connected
    cfg.pin_dc   = 40; // DC
    _bus_instance.config(cfg);
    _panel_instance.setBus(&_bus_instance);

    // 2. Configure the display panel
    auto pcfg = _panel_instance.config();
    pcfg.pin_cs  = 41; // CS
    pcfg.pin_rst = 38; // RES
    pcfg.pin_busy = -1;

    // Screen resolution; adjust these if you use a different size
    pcfg.panel_width  = 240;
    pcfg.panel_height = 240;
    pcfg.offset_x     = 0;
    pcfg.offset_y     = 0;
    pcfg.readable     = false;
    pcfg.invert       = true; // This panel is inverted; keep true for correct colors
    pcfg.rgb_order    = false; // If red and blue are swapped, change to true
    pcfg.dlen_16bit   = false;
    pcfg.bus_shared   = false;
    _panel_instance.config(pcfg);

    // 3. Configure the backlight (BLK)
    auto lcfg = _light_instance.config();
    lcfg.pin_bl = 42; // BLK pin
    lcfg.invert = false; // If the backlight is active low, change to true
    lcfg.freq   = 44100; // PWM frequency
    lcfg.pwm_channel = 7; // Pick any channel
    _light_instance.config(lcfg);
    _panel_instance.setLight(&_light_instance);

    setPanel(&_panel_instance);
  }
};

LGFX tft; // Instantiate

void setup() {
  tft.init();
  tft.setRotation(1); // Screen rotation 0-3

  // If the backlight is too bright or too dim, adjust the brightness here (0-255)
  // tft.setBrightness(128);

  tft.fillScreen(TFT_BLUE);
  tft.fillRect(20, 20, 100, 60, TFT_WHITE);
  tft.fillCircle(180, 60, 35, TFT_YELLOW);
  tft.drawLine(0, 110, 239, 110, TFT_GREEN);
  tft.drawRect(20, 130, 80, 80, TFT_WHITE);
  tft.fillTriangle(130, 210, 180, 130, 230, 210, TFT_RED);

  tft.setTextColor(TFT_BLACK, TFT_WHITE);
  tft.setTextSize(2);
  tft.drawString("Hello", 30, 35);
}

void loop() {
}
```

## Code Explanation

This program first sets up the screen's data path and backlight, then draws a blue background, white square, yellow circle, green line, outlined box, red triangle, and text in one go. Let us go through it block by block:

**1. Configuring the SPI bus (constructor)**

```cpp
    auto cfg = _bus_instance.config();
    cfg.spi_host = SPI2_HOST; // ESP32-S3 uses SPI2_HOST
    cfg.spi_mode = 0;
    cfg.freq_write = 40000000; // SPI clock; drop to 27000000 if the screen shows garbage
    cfg.freq_read  = 16000000;
```

*   `auto cfg = _bus_instance.config()`: takes out the SPI (serial peripheral interface) bus configuration, which is written back with `_bus_instance.config(cfg)` once filled in.
*   `cfg.freq_write = 40000000`: write frequency **40000000**; the comment notes it can drop to `27000000` if the picture is garbled; `freq_read = 16000000` is the read frequency, `spi_mode = 0` is the mode, and `spi_host = SPI2_HOST` selects the controller.
*   The pins are set separately: `cfg.pin_sclk = 20`, `pin_mosi = 21`, `pin_dc = 40`, `pin_miso = -1`, where `-1` means not connected.

**2. Configuring the panel (constructor)**

```cpp
    auto pcfg = _panel_instance.config();
    pcfg.pin_cs  = 41; // CS
    pcfg.pin_rst = 38; // RES
    pcfg.pin_busy = -1;
```

*   `pcfg.pin_cs = 41`, `pin_rst = 38`: chip select and reset go to **41** and **38**, and `pin_busy = -1` means not connected.
*   The same block sets `panel_width = 240` and `panel_height = 240`, that is **240x240**; `invert = true` must stay on for this screen, or the whole display inverts (blue becomes yellow, white becomes black, the red triangle becomes cyan); change `rgb_order` to **`true`** only when red and blue are swapped.

**3. Configuring the backlight PWM (constructor)**

```cpp
    auto lcfg = _light_instance.config();
    lcfg.pin_bl = 42; // BLK pin
    lcfg.invert = false; // set true if the backlight is active low
    lcfg.freq   = 44100; // PWM frequency
    lcfg.pwm_channel = 7; // any channel will do
```

*   `lcfg.pin_bl = 42`: backlight pin **42**; `lcfg.freq = 44100` is the PWM (pulse width modulation) frequency and `pwm_channel = 7` is the channel, to be changed if it collides.
*   `lcfg.invert = false` has a comment saying to change it to `true` if the backlight lights on a low level. With the three layers configured, they are attached to the `LGFX` class, and `LGFX tft;` instantiates `tft`.

**4. Lighting up and drawing (setup function)**

```cpp
  tft.fillScreen(TFT_BLUE);
  tft.fillRect(20, 20, 100, 60, TFT_WHITE);
  tft.fillCircle(180, 60, 35, TFT_YELLOW);
  tft.drawLine(0, 110, 239, 110, TFT_GREEN);
  tft.drawRect(20, 130, 80, 80, TFT_WHITE);
  tft.fillTriangle(130, 210, 180, 130, 230, 210, TFT_RED);
```

*   `tft.init()` and `tft.setRotation(1)`: initialise with the parameters first, then rotate to landscape, with valid directions **0-3**; `tft.setBrightness()` accepts **0-255**, and the commented `tft.setBrightness(128);` can be uncommented to use.
*   `tft.fillScreen(TFT_BLUE)`: fills the whole screen blue, which also wipes the previous frame; colour macros such as `TFT_BLUE` are passed directly as arguments.
*   `tft.fillRect(20, 20, 100, 60, TFT_WHITE)`: draws a white **filled** rectangle; the five arguments are left x, y, width, height, and colour.
*   `tft.fillCircle(180, 60, 35, TFT_YELLOW)`: a yellow circle centred at (180, 60) with radius 35; `tft.drawLine(0, 110, 239, 110, TFT_GREEN)`: draws from (0, 110) to (239, 110), a green line across the whole screen.
*   `tft.drawRect(20, 130, 80, 80, TFT_WHITE)`: a white outline box with no fill; `tft.fillTriangle(130, 210, 180, 130, 230, 210, TFT_RED)`: draws a red triangle from three vertices, and reversing the vertex order flips the fill.
*   The text trio: `setTextColor(TFT_BLACK, TFT_WHITE)` for black text on white, `setTextSize(2)` to enlarge, `drawString("Hello", 30, 35)` to write starting at (30, 35); `loop()` is left empty, because once the picture is drawn into display memory it needs no refresh.

## Experiment Steps

1. Per the wiring table, plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) (SCK, MOSI, DC, RST, CS, BLK map to IO20 / IO21 / IO40 / IO38 / IO41 / IO42), with no jumper wires, and confirm BL lands on IO42.
2. Connect the board with the USB cable and open the project `Project14_TFT_Color_Screen_Drawing`.
3. Select the ESP32S3 Pro board and the matching port, compile, and upload.
4. Once the screen lights up, check the picture: blue background, white-boxed Hello, yellow circle, green line, white outline box, red triangle.
5. If the screen is white, first check whether BL is aligned with IO42, then whether SCK / MOSI are aligned with IO20 / IO21.

## Expected Results

After uploading, the screen flashes once and then shows a blue background: a white rectangle at the top left with "Hello" written in black inside it, a solid yellow circle at the top right, a green line across the middle of the screen, an outlined white box at the bottom left, and a solid red triangle at the bottom right. You can clearly see the picture holding steady with no flicker or garbling, which proves the drawing worked.

Demo Result:
![Img](../../media/project14_result.jpeg)

## FAQ and Safety Tips

**Problem: the screen is black with nothing shown**
Cause: the TFT connector is not pushed all the way in, G / V are reversed, or the library is configured with the wrong pins.
Fix: power off and check whether the TFT screen is aligned with the TFT port silkscreen (G to G, V to V, BL on IO42), then confirm the pin numbers in the code match the real pins.

**Problem: the picture is garbled or the colours are wrong**
Cause: the 6 SPI signal pins of the TFT port are not fully seated, or the initialisation order is wrong.
Fix: recheck whether CS, DC, CLK, and MOSI are aligned, and upload the code again.

**Problem: the screen lights up but shows no content**
Cause: the RST reset pin is not aligned, or the library version does not match.
Fix: confirm RST is aligned with IO38 (GPIO38), then try restarting the board.

Safety note: while handling the TFT module, do not let metal wires touch other pins on the board and cause an accidental short.
