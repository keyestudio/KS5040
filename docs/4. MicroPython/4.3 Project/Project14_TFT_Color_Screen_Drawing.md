# Project 14: TFT Color Screen Drawing

## Overview

Drive a 1.54 inch TFT screen over SPI and draw rectangles, circles, and text with the `st7789` library, getting comfortable with screen coordinates and basic drawing functions.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |

## Getting to Know the Components

The TFT display module is a component that can show colour images. It usually has power, ground, and several signal pins, which receive data and show content on the screen.
This module suits simple graphics practice: its operating voltage matches the board, and once wired it can be controlled directly to display content.

## How It Works

The TFT module receives commands over the signal lines and draws colour blocks or text on the screen.
The board uses MicroPython's Pin and SPI features to send data so the module displays content as commanded.
The whole process is like sending drawing commands to the screen; send the right commands and you see colour.

![Img](../../media/thumb_tft_1_54.png)

## Wiring Guide

Power off the board first so no pin is plugged in wrong. The TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), so no jumper wires are needed. The matching pins are:
Connect as in the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| GND | TFT port silkscreen G | Ground (provided by the TFT port) |
| VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| SCL | TFT port silkscreen 20 (GPIO20) | Clock signal line |
| SDA | TFT port silkscreen 21 (GPIO21) | Data signal line |
| DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| RES | TFT port silkscreen 38 (GPIO38) | Reset signal |
| CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| BL | TFT port silkscreen 42 (GPIO42) | Backlight control |

Note the module pin polarity: line up the screen GND with the TFT port silkscreen G and VCC with the silkscreen V, then plug the whole row straight in the order of the table - do not reverse it; all signal pins must be in the 3.3V level area. It is a good idea to check against the table once more after seating it before powering up.

**Note**: GPIO20 is also USB D+. Connecting to the computer through the **USB PROG port** (CH340) at the top left of the board is unaffected; if you switch to the **OTG port** for REPL debugging, the serial link may drop or the screen may misbehave, so always use the USB PROG port (see section 2-1-4 of the main tutorial).

![Img](../../media/shared_tft_1_54_wiring.png)

The figure shows a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), with no jumper wires.

## Example Code

This code fills the screen blue, then draws a rectangle, circle, horizontal line, outline box, and triangle on top, and finally writes a line of Hello.

Section 2-1-8 of the main tutorial is only an upload demonstration; the example for this project runs directly and does not need `lib/st7789.py` uploaded separately.

```python
# Filename    : Project14_TFT_Color_Screen_Drawing
import time
import st7789

tft = st7789.ST7789()   # Default pins / SPI(1) / 40MHz / inverted colors
tft.init()
tft.set_rotation(1)

tft.fill(st7789.BLUE)                                        # Blue background
tft.fill_rect(20, 20, 100, 60, st7789.WHITE)                 # White filled rectangle
tft.fill_circle(180, 60, 35, st7789.YELLOW)                  # Yellow filled circle
tft.line(0, 110, 239, 110, st7789.GREEN)                     # Green horizontal line
tft.rect(20, 130, 80, 80, st7789.WHITE)                      # White outline rectangle
tft.fill_triangle(130, 210, 180, 130, 230, 210, st7789.RED)  # Red triangle
tft.text("Hello", 30, 35, st7789.BLACK, st7789.WHITE, 2)     # Black text on white background

while True:
    time.sleep(0.1)
```

## Code Explanation

This program initialises the TFT and draws rectangles, circles, lines, and text. Let us go through it block by block:

**1. Importing the library and creating the screen object**

```python
import time
import st7789

tft = st7789.ST7789()   # Default pins / SPI(1) / 40MHz / inverted colors
tft.init()
tft.set_rotation(1)
```

*   `import st7789` imports the kit driver, which contains both the initialisation and the drawing routines.
*   `ST7789()` comes preconfigured for **SPI(1), 40MHz**, with the pins from the wiring table and colour inversion enabled.
*   Without `init()` the screen stays white; `set_rotation(1)` turns it to landscape.

**2. Clearing the screen and laying the base colour**

```python
tft.fill(st7789.BLUE)                                        # Blue background
```

*   `fill(color)` floods the whole **240x240** screen with one colour.
*   The library provides constants such as `BLUE` and `WHITE`, and you can also write a **16-bit** colour value directly.
*   Lay the base colour first and then draw, so the edges do not keep power-up noise.

**3. Drawing basic shapes**

```python
tft.fill_rect(20, 20, 100, 60, st7789.WHITE)                 # White filled rectangle
tft.fill_circle(180, 60, 35, st7789.YELLOW)                  # Yellow filled circle
tft.line(0, 110, 239, 110, st7789.GREEN)                     # Green horizontal line
tft.rect(20, 130, 80, 80, st7789.WHITE)                      # White outline rectangle
tft.fill_triangle(130, 210, 180, 130, 230, 210, st7789.RED)  # Red triangle
```

*   The origin is the **top left**; the bottom right is `(239, 239)`.
*   `fill_` prefixes draw solid shapes while `rect` only outlines; `fill_circle(x, y, r, ...)` takes the centre and radius.
*   Later drawings cover earlier ones, so draw large shapes first and small ones last, backgrounds before foregrounds.

**4. Writing a line of text**

```python
tft.text("Hello", 30, 35, st7789.BLACK, st7789.WHITE, 2)     # Black text on white background
```

*   The arguments are, in order: text, x, y, text colour, background colour, and size multiplier.
*   Passing a background colour paints that block behind the text white; omit it and the text blends into the background.
*   The trailing `2` scales the 8x8 font twice, making `Hello` about **80 pixels** wide.

**5. Keeping the display alive**

```python
while True:
    time.sleep(0.1)
```

*   The screen has its own display memory, and `while True` simply stops the program from exiting.
*   When the code finishes running the board soft-resets and the picture disappears; `sleep(0.1)` does not affect the display.

## Experiment Steps

First plug the TFT screen straight into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) per the wiring table, and power up the board once you have confirmed it is correct.
Copy the example program onto the board, run it, and watch the screen change.
If the picture looks right, try changing the text and running it again.

## Expected Results

First the screen floods blue, then at once you see: a solid white rectangle, a solid yellow circle, a green horizontal line, a white outline box, a red triangle, and finally a line of `Hello` in black on white (scaled twice). The picture then stays unchanged.
If you see all of this, the experiment worked; if the screen is completely black or unresponsive, check the wiring and power.

Demo Result:
![Img](../../media/project14_result.jpeg)

## FAQ and Safety Tips

**Problem: the screen is completely black with nothing shown**
Cause: the TFT connector is not pushed all the way in, or G / V are reversed.
Fix: power off and check whether VCC, GND, and the signal pins are aligned and seated per the table, then push it in again.

**Problem: the picture is incomplete or garbled**
Cause: wrong pin numbers, or wrong initialisation parameters.
Fix: check the GPIO numbers, confirm the SPI pins are right, then upload the code again.

Safety note: always power off before wiring to avoid a short damaging the module; the TFT VCC is 5V supplied by the TFT port silkscreen V (the TFT port provides it); avoid touching the module pins directly while handling, to prevent ESD damage.
