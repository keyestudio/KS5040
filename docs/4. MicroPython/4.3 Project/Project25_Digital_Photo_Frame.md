# Project 25: Digital Photo Frame

> Note: the resource package has no file named after this page - the program is `Project25_Photo_Frame.py` in `MicroPython.7z`. (The Arduino version of this project also has a music variant, `Project25_Photo_Frame_Music`; the MicroPython version does not.)

## Overview

Read BMP images from the on-board TF card slot with the ESP32S3 Pro and show a new one on the TFT screen over SPI every five seconds, learning pixel format conversion and screen refreshing.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| 1.54 inch TFT screen x1 | ![Img](../../media/thumb_tft_1_54.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |

## Getting to Know the Components

The TFT colour screen is a 240x240 SPI display. Besides power and ground it has six signal pins: clock, data, chip select, data/command, reset, and backlight. Once the screen is plugged directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), these pins are already connected and no jumper wires are needed.

The SD card holds the photos. The back of the board has its own TF card slot wired to SPI2 on IO37/IO36/IO35/IO39, so no extra wiring is needed.

![Img](../../media/board_tf_slot.png)

BMP is the "dumbest" image format: the file header states width, height, and bit depth, and what follows is raw colour data pixel by pixel. Precisely because it is dumb, no decoder is needed.

## How It Works

At power-up the program mounts the SD card, scans the root directory, and picks out the `.bmp` files. Showing one image takes three steps: read the 54-byte file header to get width, height, bit depth, and the data start; read the pixels row by row and convert BGR order into the RGB565 the screen wants; then rotate each row 90 degrees counter-clockwise and push it to the screen as one vertical strip with `blit()`.

After rotation the source width becomes the screen height and the source height becomes the screen width (`draw_w = min(width, 240)`, `draw_h = min(h, 240)`). BMP rows are stored bottom-up, so the source row index `src_y` must be reversed. On a 240x240 screen, pushing one vertical strip at a time is far faster than drawing point by point.

![Img](../../media/diagram_25_photo_mpy.png)

## Wiring Guide

Power off and set it up: plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) (no jumper wires), and insert the SD card into the slot on the back of the board. The matching pins are:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| TFT CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| TFT DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| TFT RST | TFT port silkscreen 38 (GPIO38) | Reset signal |
| TFT CLK | TFT port silkscreen 20 (GPIO20) | SPI clock |
| TFT MOSI | TFT port silkscreen 21 (GPIO21) | Data output |
| TFT BL | TFT port silkscreen 42 (GPIO42) | Backlight control |
| SD SCK / MISO / MOSI / CS | IO37 / IO36 / IO35 / IO39 | Onboard TF slot (SPI2, wired internally) |
| TFT VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| TFT GND | TFT port silkscreen G | Ground (provided by the TFT port) |
![Img](../../media/shared_tft_1_54_wiring.png)

The figure shows a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), with no jumper wires.

**Preparation**: the `st7789` and `sdcard` libraries are already frozen into the firmware, so nothing needs uploading; format the SD card as FAT32; convert photos on a computer to **24-bit BMP, no larger than 240x240**, and put them in the root directory; flash `NO_PSRAM.bin` (IO35-IO37 are taken by PSRAM, so PSRAM must be turned off).

## Example Code

This code scans the root directory for images at power-up, shows the first one, then changes to the next every 5 seconds.

```python
# Filename    : Project25_Photo_Frame
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import os
import time
import struct
from machine import Pin, SPI
import st7789
import sdcard

SD_SCK, SD_MISO, SD_MOSI, SD_CS = 37, 36, 35, 39
SLIDE_MS = 5000

# ---------- SD card ----------
sd = None
for freq in (10000000, 4000000, 1000000):
    try:
        sd_spi = SPI(2, baudrate=freq, sck=Pin(SD_SCK),
                     miso=Pin(SD_MISO), mosi=Pin(SD_MOSI))
        sd = sdcard.SDCard(sd_spi, Pin(SD_CS), baudrate=freq)
        os.mount(sd, '/sd')
        print('SD mounted at', freq, 'Hz')
        break
    except Exception as e:
        print('SD mount', freq, 'Hz failed:', e)
        sd = None

if sd is None:
    print('SD mount failed: use NO_PSRAM.bin, FAT32 card,')
    print('and the onboard TF slot pins 37/36/35/39.')

# ---------- TFT ----------
tft = st7789.ST7789()
tft.init()


def list_photos():
    if sd is None:
        return [], []
    try:
        names = os.listdir('/sd')
    except OSError:
        return [], []
    all_photos = ['/sd/' + n for n in names
                  if n.lower().endswith(('.bmp', '.jpg', '.jpeg', '.png'))]
    bmp = [p for p in all_photos if p.lower().endswith('.bmp')]
    return bmp, all_photos


# Fast BGR (BMP) -> big-endian RGB565 (ST7789).
try:
    import micropython

    @micropython.viper
    def _bgr_to_rgb565(src: ptr8, dst: ptr8, w: int):
        for x in range(w):
            b = src[3 * x]
            g = src[3 * x + 1]
            r = src[3 * x + 2]
            c = ((r & 0xF8) << 8) | ((g & 0xFC) << 3) | (b >> 3)
            dst[2 * x] = c >> 8
            dst[2 * x + 1] = c & 0xFF
    print('image conversion: viper')
except Exception as e:
    def _bgr_to_rgb565(src, dst, w):
        for x in range(w):
            b = src[3 * x]
            g = src[3 * x + 1]
            r = src[3 * x + 2]
            c = ((r & 0xF8) << 8) | ((g & 0xFC) << 3) | (b >> 3)
            dst[2 * x] = c >> 8
            dst[2 * x + 1] = c & 0xFF
    print('image conversion: python fallback:', e)


def show_message(line):
    tft.fill(0)
    tft.text(line, 8, 110, st7789.WHITE, st7789.BLACK, scale=2)


def show_bmp(path):
    """Draw a 24-bit BMP rotated 90° CCW onto the TFT."""
    f = None
    try:
        f = open(path, 'rb')
        header = f.read(54)
        if len(header) < 54 or header[:2] != b'BM':
            return False
        offset = struct.unpack_from('<I', header, 10)[0]
        width  = struct.unpack_from('<i', header, 18)[0]
        height = struct.unpack_from('<i', header, 22)[0]
        bpp    = struct.unpack_from('<H', header, 28)[0]
        if bpp != 24:
            print('only 24-bit BMP supported:', path, 'bpp=', bpp)
            return False
        f.seek(offset)

        top_down = height < 0
        h = abs(height)
        row_bytes = ((width * 3 + 3) // 4) * 4
        draw_w = min(width, 240)    # becomes the target height after rotation
        draw_h = min(h, 240)        # becomes the target width after rotation

        colbuf = bytearray(draw_w * 2)
        for y in range(draw_h):
            row = f.read(row_bytes)
            if len(row) < row_bytes:
                break

            # convert this source row to RGB565 first (still in original x order in line)
            line = bytearray(draw_w * 2)
            _bgr_to_rgb565(row, line, draw_w)

            # 90 deg CCW: source x -> target row (W-1-x)
            #             source row y -> target column y
            src_y = y if top_down else (h - 1 - y)
            for x in range(draw_w):
                dst_row = draw_w - 1 - x
                colbuf[2 * dst_row]     = line[2 * x]
                colbuf[2 * dst_row + 1] = line[2 * x + 1]

            if 0 <= src_y < 240:
                if hasattr(tft, 'blit'):
                    tft.blit(src_y, 0, 1, draw_w, colbuf)   # write one vertical strip
                else:
                    for k in range(draw_w):
                        c = (colbuf[2 * k] << 8) | colbuf[2 * k + 1]
                        tft.pixel(src_y, k, c)
        return True
    except Exception as e:
        print('image decode failed:', path, e)
        return False
    finally:
        if f is not None:
            try:
                f.close()
            except Exception:
                pass

images, all_photos = list_photos()
print('found', len(images), 'bmp,', len(all_photos) - len(images), 'jpg/png')

if sd is None:
    show_message('SD mount failed')
elif not images:
    if all_photos:
        show_message('BMP only')
        print('Found JPG/PNG but no BMP. Convert photos to 24-bit BMP.')
    else:
        show_message('no image found')
    while True:
        time.sleep(1)

image_index = 0
_t0 = time.ticks_ms()
show_bmp(images[0])
print('first image draw:', time.ticks_diff(time.ticks_ms(), _t0), 'ms')
last_slide = time.ticks_ms()
print('Slideshow every', SLIDE_MS, 'ms')

while True:
    if time.ticks_diff(time.ticks_ms(), last_slide) >= SLIDE_MS:
        last_slide = time.ticks_ms()
        image_index = (image_index + 1) % len(images)
        _t0 = time.ticks_ms()
        show_bmp(images[image_index])
        print('slide', image_index, 'draw:',
              time.ticks_diff(time.ticks_ms(), _t0), 'ms')
    time.sleep(0.05)
```

## Code Explanation

Let us go through it block by block:

**1. Mounting the SD card and initialising the screen**

```python
tft = st7789.ST7789()
tft.init()
```

*   Mounting also tries three levels from 10MHz downward.
*   `ST7789()` uses the default pins, which happen to match the wiring table.
*   The screen and the card use two separate SPI buses and do not interfere.

**2. Picking out only BMP files (`list_photos`)**

```python
    bmp = [p for p in all_photos if p.lower().endswith('.bmp')]
    return bmp, all_photos
```

*   Two lists: the BMP files that can be shown, and all images.
*   When everything is JPG it prints `BMP only` instead of leaving a black screen waiting.
*   It returns two values, so the caller must unpack two.

**3. Reading the BMP file header**

```python
        offset = struct.unpack_from('<I', header, 10)[0]
        width = struct.unpack_from('<i', header, 18)[0]
        height = struct.unpack_from('<i', header, 22)[0]
        bpp = struct.unpack_from('<H', header, 28)[0]
```

*   In the 54-byte header, offset 10 is the pixel start, 18/22 are width and height, and 28 is the bit depth.
*   Any bit depth other than 24 skips that file.
*   A negative height means the file is stored top-down and must be drawn in reverse.

**4. Converting to RGB565 and rotating 90 degrees counter-clockwise**

```python
            # convert this source row to RGB565 first (still in original x order in line)
            line = bytearray(draw_w * 2)
            _bgr_to_rgb565(row, line, draw_w)

            # 90 deg CCW: source x -> target row (W-1-x)
            #             source row y -> target column y
            src_y = y if top_down else (h - 1 - y)
            for x in range(draw_w):
                dst_row = draw_w - 1 - x
                colbuf[2 * dst_row]     = line[2 * x]
                colbuf[2 * dst_row + 1] = line[2 * x + 1]
```

*   BMP is BGR and the screen wants RGB565, so the order must be swapped; the `viper` version is an order of magnitude faster than pure Python.
*   Rotation rule: source `x` maps to target row `draw_w - 1 - x` (reverse order) and source row `y` maps to target column, so a row of pixels is written backwards into the vertical strip `colbuf`.
*   Source rows are taken with `src_y` going up or down, then `blit(src_y, 0, 1, draw_w, colbuf)` pushes a whole vertical strip at once instead of drawing point by point.

**5. Changing image every 5 seconds**

```python
    if time.ticks_diff(time.ticks_ms(), last_slide) >= SLIDE_MS:
```

*   `ticks_diff` handles counter wraparound and is safer than a direct subtraction.
*   The index wraps modulo the count, so the last image returns to the first.
*   While waiting, `sleep(0.05)` keeps the CPU from being saturated.

## Experiment Steps

1. Prepare per the preparation steps: a FAT32 card, 24-bit BMP, and `NO_PSRAM.bin` (the `st7789` and `sdcard` libraries are built in and need no upload).
2. Power off, plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) - VCC is 5V from the port's silkscreen V - and insert the SD card into the back slot; no jumper wires are needed.
3. Paste the code into Thonny and run it, then open the serial area.
4. After `found 3 bmp, 0 jpg/png` appears, the first photo should show on the screen.
5. Wait 5 seconds and the photo changes to the next one automatically, with the timing printed over serial.

## Expected Results

The serial port prints `SD mounted at 10000000 Hz`, `image conversion: viper`, `found 3 bmp, 0 jpg/png`; the screen goes black briefly and then shows the first photo, after which it prints `first image draw: 120 ms` and `Slideshow every 5000 ms`. After that it changes image every 5 seconds and prints `slide 1 draw: 110 ms` for each change; drawing one image takes a bit over a hundred milliseconds, so the change feels crisp.

Demo Result:
![Img](../../media/project25_result.gif)

## FAQ and Safety Tips

**Problem: SD mount failed, or the card is not detected and works only sometimes**
Cause: firmware with PSRAM, a card that is not FAT32, oxidised contacts, or the card not pushed all the way in.
Fix: flash `NO_PSRAM.bin`; reformat the card as FAT32; **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, and power up to retry; inserting and removing two or three times usually gets stable detection. Always power off before inserting or removing the card.

**Problem: the screen says BMP only, or there is no image at all**
Cause: the root directory holds only JPG/PNG, and the firmware has no matching decoder.
Fix: save the photos as 24-bit BMP on a computer; anything larger than 240x240 is cropped, so scale it down before copying.

**Problem: the picture is garbled, colours are wrong, or the screen is black**
Cause: the TFT screen is not aligned and seated in the TFT port, or the photos are not 24-bit.
Fix: check IO41 / IO40 / IO38 / IO20 / IO21 / IO42 against the wiring table; confirm the backlight BL lands on IO42; re-export the photos as 24-bit BMP.

Safety note: always power off before wiring; TFT VCC is 5V from the TFT port silkscreen V; power off before inserting or removing the TF card; do not bend the screen flat cable sharply.
