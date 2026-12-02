# Project 25: Digital Photo Frame

> Note: the resource package has no folder named after this page. The project is split into two folders - `Project25_Photo_Frame` (basic photo frame) and `Project25_Photo_Frame_Music` (adds music playback) - so search for those names in `Arduino.7z`.

## Overview

Put a few photos on a FAT32 SD card and the screen shows a new one every 5 seconds in a loop at power-up - that is a photo frame that needs no network. In this project we use the ESP32S3 Pro board, a 1.54 inch TFT screen, and the on-board TF card slot, combining the screen drawing and SD card reading already learned into a frame that keeps changing pictures.

The difference from the screen drawing experiment: that one drew shapes and text computed by the program, while this project draws real photos from the SD card; the photo is not read into memory whole but pushed to the screen as it is read.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `LovyanGFX.zip` and `SD.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |

> The TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires (corresponding to V/G and 20/21/38/40/41/42, that is VCC / GND / SCL / SDA / CS / DC / RESET / BL). The SD card uses the on-board TF slot with the card inserted in the back, taking no jumper wires.

## Getting to Know the Components

The **TFT display** handles the picture. Inside is an ST7789 driver chip, 240x240 pixels, 65K colours, and apart from power its 6 pins are all SPI: SCL (clock), SDA (data), CS (chip select), DC (data/command), RST (reset), and BL (backlight).

The **Micro SD/TF card** holds the photos. The back of the board has its own TF card slot, with the socket and level-shifting circuit already soldered on, and internally the card's SDIO interface is converted to SPI (37/36/35/39), so inserting a card is all it takes - no external module or wiring.

![Img](../../media/board_tf_slot.png)

As for **image formats**, BMP is "uncompressed": the header states width, height, and bit depth, and what follows is raw colour data pixel by pixel, which the board can write straight to the screen. PNG and JPG are compressed formats that must be decoded before going to the screen, so the same picture is slower, but LovyanGFX has the decoders built in and they are used just like BMP.

**1.54 inch TFT Display (KS0606)**

|Item|Specification|
| --- | --- |
| Type | 1.54 inch TFT colour LCD module (ST7789 driver) |
| Display | 240x240 pixels, RGB 65K colours, no touch |
| Pin | 8 pins; apart from power, 6 SPI lines: SCL/SDA/CS/DC/RST/BL |
| Interface | 4-wire SPI |
|Power Supply| 5V |
| Backlight | BL is the backlight control and PWM can dim it |

**Micro SD/TF Card (69520048) + on-board TF slot**

|Item|Specification|
| --- | --- |
| Type | Micro SD (TF) card with SD adapter |
| Capacity | 2GB |
| Format | FAT32; images as BMP/PNG/JPG |
|Interface| SPI / SDIO |
| Common Uses | Storing photos |

> Note: this kit supplies a TF card that plugs straight into the slot on the back of the board; the socket is already soldered on and needs no extra wiring.

## How It Works

### Layer One: The Screen Owns SPI3, the Card Stays on SPI2

The ESP32-S3 has several SPI controllers inside. The screen is pinned to **SPI3_HOST** by the `LGFX` class with a 40MHz write clock, and the SD card keeps using Arduino's global `SPI` (SPI2). The two buses are unrelated, so the screen refreshes while the card is read and the card is read while the screen refreshes.

| Peripheral | Bus | Pin |
|---|---|---|
| TFT screen | SPI3_HOST (GPSPI) | SCLK=20, MOSI=21, DC=40, CS=41, RST=38, BL=42 |
| SD card (on-board TF slot) | SPI2_HOST (FSPI, Arduino's global SPI) | SCK=37, MISO=36, MOSI=35, CS=39 |

> PSRAM must be off: the SD card's 35/36/37 are shared with eight-line PSRAM, so in the Arduino IDE set **Tools -> PSRAM -> Disabled**, or the card will not mount.

### Layer Two: The Image Does Not Go into Memory, It Is Decoded and Drawn as It Goes

A 240x240 24-bit BMP is about 172KB of raw pixels, and reading a whole one into memory is wasteful. Interfaces such as `drawPngFile(SD, path)` work as "read a small block of compressed data -> decode a small band of pixels -> write it to the screen at once -> read the next block", so only one band of pixels exists in memory at a time.

BMP is even simpler, needing no decoding at all since it is literally pixels, which makes it the fastest of the three formats in this project.

### Layer Three: Changing Picture by Timestamp, Not by Delay

You cannot write `delay(5000)` in `loop()` - the screen would sit idle for 5 seconds and nothing else could happen. The program records the time of the last picture change, compares on every loop, and switches only once 5 seconds have passed. The waiting in between uses `delay(10)` to yield the CPU, which does not skew the timing.

![Img](../../media/diagram_25_photo_arduino.png)

## Wiring Guide

Power off the board first. The TFT screen plugs directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) (no jumper wires), and the SD card goes into the back slot. The matching pins are:

### TFT Display

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| Module VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| Module GND | TFT port silkscreen G | Ground (provided by the TFT port) |
| Module SCL | TFT port silkscreen 20 (GPIO20) | SPI3 clock |
| Module SDA | TFT port silkscreen 21 (GPIO21) | SPI3 data |
| Module CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| Module DC | TFT port silkscreen 40 (GPIO40) | Data/command |
| Module RESET | TFT port silkscreen 38 (GPIO38) | Reset |
| Module BL | TFT port silkscreen 42 (GPIO42) | Backlight, PWM dimming |
![Img](../../media/shared_tft_1_54_wiring.png)

The figure shows a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42), with no jumper wires.

### SD Card (On-Board TF Slot)

The back of the board has its own TF card slot, with SCK=37, MISO=36, MOSI=35, and CS=39 already wired to SPI2 in hardware, and power and ground already connected. Just insert a FAT32-formatted TF card into the back slot - **no external module and no jumper wires needed**.

After wiring, self-check in this order:

1. Is the screen connected to 20/21/40/41/38/42 (**not** mixed up with the on-board TF slot's 37/36/35, which are already wired inside the board);
2. Is the TF card inserted into the back slot, and is it FAT32;
3. Is the backlight BL connected - without it the screen is black but the program still runs.

## Preparing the Material

1. Put the SD card in a reader and connect it to a computer, then format it as **FAT32** (phone cards over 64GB default to exFAT and may not be recognised).
2. Prepare the photos: BMP, PNG, and JPG all work, and **240x240** is the best size; larger images are partly cropped and are slower.
3. Put all images in the **root directory**, with file names using **plain English letters and digits** (such as `p1.jpg`, `p2.bmp`).
4. If there are many photos, scaling them to 240x240 before copying makes the changes noticeably faster.

## Example Code

This program does three things: initialise the screen -> mount the SD card and scan for images -> show the first one, then change every 5 seconds.

```cpp
/*
 * Filename    : Project25_Photo_Frame
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#define LGFX_USE_V1

// FS.h / SD.h must come before LovyanGFX.hpp, otherwise drawJpgFile(SD,...) reports an abstract-class error
#include <FS.h>
#include <SD.h>
#include <SPI.h>

#include <vector>

#include <LovyanGFX.hpp>

// ==================== Display ====================
class LGFX : public lgfx::LGFX_Device {
  lgfx::Panel_ST7789 _panel_instance;
  lgfx::Bus_SPI _bus_instance;
  lgfx::Light_PWM _light_instance;

 public:
  LGFX() {
    {
      auto cfg = _bus_instance.config();
      cfg.spi_host = SPI3_HOST; // The display exclusively uses SPI3, leaving SPI2 for the SD card
      cfg.spi_mode = 0;
      cfg.freq_write = 40000000;
      cfg.freq_read = 16000000;
      cfg.spi_3wire = false;
      cfg.use_lock = true;
      cfg.dma_channel = SPI_DMA_CH_AUTO;
      cfg.pin_sclk = 20;
      cfg.pin_mosi = 21;
      cfg.pin_miso = -1;
      cfg.pin_dc = 40;
      _bus_instance.config(cfg);
      _panel_instance.setBus(&_bus_instance);
    }
    {
      auto pcfg = _panel_instance.config();
      pcfg.pin_cs = 41;
      pcfg.pin_rst = 38;
      pcfg.pin_busy = -1;
      pcfg.panel_width = 240;
      pcfg.panel_height = 240;
      pcfg.offset_x = 0;
      pcfg.offset_y = 0;
      pcfg.readable = false;
      pcfg.invert = true;
      pcfg.rgb_order = false;
      pcfg.dlen_16bit = false;
      pcfg.bus_shared = false;
      _panel_instance.config(pcfg);
    }
    {
      auto lcfg = _light_instance.config();
      lcfg.pin_bl = 42;
      lcfg.invert = false;
      lcfg.freq = 44100;
      lcfg.pwm_channel = 7;
      _light_instance.config(lcfg);
      _panel_instance.setLight(&_light_instance);
    }
    setPanel(&_panel_instance);
  }
};

LGFX tft;

// ==================== Pins ====================
constexpr int kSdSck = 37;
constexpr int kSdMiso = 36;
constexpr int kSdMosi = 35;
constexpr int kSdCs = 39;

// ==================== Parameters ====================
constexpr unsigned long kSlideMs = 5000; // How long each photo is displayed

std::vector<String> g_images; // All images in the root directory
size_t g_index = 0;
unsigned long g_lastSlide = 0;

// ==================== Display helpers ====================
void showMessage(const char *line1, const char *line2);

void showMessage(const char *line1) { showMessage(line1, nullptr); }

void showMessage(const char *line1, const char *line2) {
  tft.fillScreen(TFT_BLACK);
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.setTextSize(2);
  tft.setCursor(8, 90);
  tft.print(line1);
  if (line2 != nullptr) {
    tft.setCursor(8, 120);
    tft.setTextSize(1);
    tft.print(line2);
  }
}

bool drawImage(const String &path) {
  String lower = path;
  lower.toLowerCase();

  // Full-screen, no filename label (same as the MicroPython version).
  return lower.endsWith(".png")   ? tft.drawPngFile(SD, path.c_str(), 0, 0)
       : lower.endsWith(".bmp") ? tft.drawBmpFile(SD, path.c_str(), 0, 0)
                                : tft.drawJpgFile(SD, path.c_str(), 0, 0);
}

void showImage(size_t i) {
  if (g_images.empty()) return;
  Serial.printf("show %s\n", g_images[i].c_str());
  if (!drawImage(g_images[i])) showMessage("decode failed", g_images[i].c_str());
}

// ==================== Directory scan ====================
void scanSd() {
  g_images.clear();

  File root = SD.open("/");
  if (root) {
    File entry = root.openNextFile();
    while (entry) {
      if (!entry.isDirectory()) {
        String name = entry.name();
        String lower = name;
        lower.toLowerCase();
        if (lower.endsWith(".png") || lower.endsWith(".jpg") ||
            lower.endsWith(".jpeg") || lower.endsWith(".bmp")) {
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_images.push_back(full);
        }
      }
      entry = root.openNextFile();
    }
    root.close();
  }

  Serial.printf("found %u image(s)\n", static_cast<unsigned>(g_images.size()));
  for (const auto &p : g_images) Serial.printf("  %s\n", p.c_str());
}

bool mountSd() {
  SPI.begin(kSdSck, kSdMiso, kSdMosi, kSdCs);
  const uint32_t freqs[] = {10000000, 4000000, 1000000};
  for (uint8_t i = 0; i < 3; i++) {
    Serial.printf("mount at %u Hz ... ", freqs[i]);
    if (SD.begin(kSdCs, SPI, freqs[i])) {
      Serial.println("OK");
      return true;
    }
    Serial.println("fail");
    SD.end();
    delay(200);
  }
  return false;
}

// ==================== setup / loop ====================
void setup() {
  Serial.begin(115200);
  delay(1200);
  Serial.println();
  Serial.println("=== TFT PHOTO FRAME ===");
  Serial.printf("PSRAM found = %d (must be 0)\n", psramFound());

  tft.init();
  tft.setRotation(0); // Rotate 90° counter-clockwise to match the MicroPython version
  tft.fillScreen(TFT_BLACK);
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.setTextSize(2);
  tft.setCursor(4, 90);
  tft.print("SD mounting...");

  if (!mountSd()) {
    Serial.println("SD mount failed (PSRAM must be Disabled)");
    showMessage("mount failed", "onboard TF card + PSRAM=Disabled");
    return;
  }
  Serial.printf("card: %llu MB\n", SD.cardSize() / (1024 * 1024));

  scanSd();
  if (g_images.empty()) {
    showMessage("no image found", "put .jpg .png .bmp in root");
    return;
  }
  showImage(0);
  g_lastSlide = millis();
  Serial.printf("slideshow every %lu ms\n", kSlideMs);
}

void loop() {
  if (g_images.empty()) {
    delay(50);
    return;
  }
  if (millis() - g_lastSlide < kSlideMs) {
    delay(10);
    return;
  }
  g_lastSlide = millis();
  g_index = (g_index + 1) % g_images.size();
  showImage(g_index);
}
```

## Code Explanation

Let us go through it block by block:

**1. Pinning the screen to SPI3 (LGFX constructor)**

```cpp
      cfg.spi_host = SPI3_HOST; // The display exclusively uses SPI3, leaving SPI2 for the SD card
      cfg.spi_mode = 0;
      cfg.freq_write = 40000000;
```

*   The screen owns SPI3, leaving SPI2 entirely to the SD card.
*   A 40MHz write clock is this screen's stable limit.
*   `use_lock` is enabled so multi-task refreshing cannot interleave.

**2. Panel and backlight (in the same constructor)**

```cpp
      pcfg.panel_width = 240;
      pcfg.panel_height = 240;
```

*   240x240 is the native resolution; do not change it.
*   `invert` must be true, or the colours look like a negative.
*   BL goes to IO42, with PWM channel 7 for dimming.

**3. Screen orientation (setRotation in setup)**

```cpp
  tft.setRotation(0); // rotate 90 deg CCW, same direction as the MicroPython version
```

*   Rotation 0 is exactly 90 degrees counter-clockwise from the previous 1, so photos are the right way up.
*   Only the screen orientation changes here; the photo is still drawn full screen from (0,0).

**4. Mounting the SD card (mountSd function)**

```cpp
  const uint32_t freqs[] = {10000000, 4000000, 1000000};
```

*   It tries from 10MHz downward, so a slow card drops a level automatically.
*   After a failure it must call `SD.end` before retrying, otherwise it still will not mount.
*   Only when all three levels fail is the card declared unmounted, and the screen shows a hint.

**5. Scanning the root for images (scanSd function)**

```cpp
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_images.push_back(full);
```

*   All four suffixes are accepted, converted to lower case before comparing.
*   Paths get a leading slash so opening needs no extra check.
*   File names are printed after the scan so the serial port can confirm nothing is missing.

**6. Drawing one image (drawImage function)**

```cpp
  return lower.endsWith(".png")   ? tft.drawPngFile(SD, path.c_str(), 0, 0)
       : lower.endsWith(".bmp") ? tft.drawBmpFile(SD, path.c_str(), 0, 0)
                                : tft.drawJpgFile(SD, path.c_str(), 0, 0);
```

*   The decoder is chosen by suffix, each of the three formats taking its own path.
*   The image is shown full screen, with no file name in the bottom left (consistent with the MicroPython version).
*   Failure returns false and the main program shows decode failed.

**7. Changing every 5 seconds (main loop)**

```cpp
  g_lastSlide = millis();
  g_index = (g_index + 1) % g_images.size();
  showImage(g_index);
```

*   A timestamp is better than `delay`, so the screen never sits idle.
*   `millis` subtraction handles overflow, so long runs stay correct.
*   The index wraps modulo the count, so the last image returns to the first.

## Step-by-Step Self-Check

Before looking at the picture, work through this table step by step:

| Step | Serial / screen behaviour | Normal value |
|---|---|---|
| 1 Power up | Prints `=== TFT PHOTO FRAME ===` | Output means serial works |
| 2 PSRAM | Prints `PSRAM found = 0` | Must be 0; if not, disable PSRAM |
| 3 Mount | `mount at 10000000 Hz ... OK` | Three failures mean a card or firmware problem |
| 4 Count files | `found N image(s)` | 0 means the images are not in the root |
| 5 First image | The first photo appears | For a black screen check BL and RST |
| 6 Change | Prints `show /p2.jpg` every 5 seconds | The picture following along means success |

## Experiment Steps

1. Prepare the FAT32 card per "Preparing the material" and put the photos in the root directory.
2. Power off, plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) - VCC is 5V from the port's silkscreen V, and GND / SCL / SDA / CS / DC / RESET / BL map to G / IO20 / IO21 / IO41 / IO40 / IO38 / IO42 - with no jumper wires.
3. Open `Project25_Photo_Frame` from the downloaded resource package in the Arduino IDE, set **Tools -> PSRAM -> Disabled**, select the right board and port, and upload.
4. After uploading, open the serial monitor (115200) and first check the mount and the image count.
5. Once the first photo appears, no action is needed; wait 5 seconds and watch it change automatically.

## Expected Results

The serial port prints in order:

```text
=== TFT PHOTO FRAME ===
PSRAM found = 0 (must be 0)
mount at 10000000 Hz ... OK
card: 1907 MB
found 3 image(s)
  /p1.jpg
  /p2.bmp
  /p3.png
show /p1.jpg
slideshow every 5000 ms
```

The screen first shows `SD mounting...` briefly, then the first photo covers it full screen with no text at the bottom. After that it changes every 5 seconds and the serial port prints `show /p2.bmp` each time; drawing one image usually takes tens to two hundred milliseconds, so the change feels crisp. After the three finish it returns to the first and continues. (Note: the change interval and serial file names above are measured examples; actual timing follows the code settings and the SD card contents.)

Demo Result:
![Img](../../media/project25_result.gif)

## FAQ and Safety Tips

**Problem: the card will not mount, or is not detected and works only sometimes**
Cause: PSRAM not disabled (35/36/37 taken), the card is not FAT32, or it is not fully inserted and the contacts are oxidised.
Fix: set **Tools -> PSRAM -> Disabled** in the Arduino IDE, recompile and upload; reformat the card as FAT32; **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, power up and retry, two or three times usually giving stable detection. Always power off before inserting or removing the card.

**Problem: the card mounts, but `found 0 image(s)`**
Cause: the images are not in the root directory, the suffix is wrong, or the file names contain non-English characters.
Fix: put the images at the outermost level of the card, use the suffixes `.bmp` `.jpg` `.png` `.jpeg`, and rename them to plain English letters and digits. This project supports BMP, PNG, and JPG, so no conversion is needed.

**Problem: the screen is black or garbled, or the colours look like a negative**
Cause: the TFT screen is not aligned and fully seated in the TFT port, the backlight pin is not connected, or the panel parameters do not match.
Fix: check IO20 / IO21 / IO41 / IO40 / IO38 / IO42 against the wiring table; confirm BL is on IO42; if the colours are inverted, check whether `invert` is `true`.

Safety note: always power off before wiring; the screen VCC is 5V from the TFT port silkscreen V; power off before inserting or removing the TF card; do not bend the screen flat cable sharply.


## Advanced: A Music Photo Frame (Photos Cycling While Music Plays)

The basic frame only shows photos. This section adds background music on top: the screen still changes image every 5 seconds while the I2S amplifier plays WAV files from the SD card - two things genuinely in parallel on one ESP32-S3. Playback runs in a **separate task on core 0**, while the drawing stays on core 1 in the main loop; both tasks read the same card, so they queue up behind a **mutex**.

This section brings together several capabilities already learned: TFT drawing, I2S playback, and SD card file access. The difficulty is not any single peripheral but "three peripherals working at once" - how the buses are divided, how the tasks are split, and when the lock is taken. Get these three right and picture and sound do not interfere. This section uses only the I2S **playback (TX)** direction; the kit's microphone is not connected.

### Added Hardware (Advanced)

On top of the basic frame wiring (TFT screen + on-board TF slot), add an I2S amplifier and a speaker:

|Component|Image|
|------|------|
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x5 | ![Img](../../media/thumb_dupont_mf.png) |

> The TF card still goes into the slot on the back of the board, already soldered on and taking no jumper wires; these 5 jumper wires are all for the amplifier (VCC / GND / BCK / WS / DATA). The speaker's two red and black wires come with it and connect to the amplifier's speaker terminals.

How the amplifier's five wires are connected:

| Amplifier pin | ESP32S3 Pro board | Description |
|---------|-------------------|------|
| VCC |Left blue header (3V3)|Connect to 3.3V|
| GND |Left blue header (G)|Ground|
| BCK | Left blue header (silkscreen IO15, GPIO15) | I2S bit clock |
| WS | Left blue header (silkscreen IO16, GPIO16) | I2S channel select |
| DATA | Left blue header (silkscreen IO7, GPIO7) | I2S audio data |
| Speaker's two wires | Amplifier speaker terminals (SPK / + −) | Do not use the headphone jack |

![Img](../../media/fritzing_25_music_frame.png)

> Wiring notes: the TFT's V goes to 5V (silkscreen V on the top right TFT screen port); the amplifier VCC only needs 3V3 (left blue header), GND to G, BCK / WS / DATA to IO15 / IO16 / IO7 in that order, and the speaker to the SPK terminals.

In the figure the TFT wiring is shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while the amplifier and speaker are still wired per the figure.

### Working Principle (Advanced)

The three peripherals run on three separate buses and do not contend in hardware:

| Peripheral | Bus | Pin |
|---|---|---|
| TFT screen | SPI3_HOST (GPSPI) | SCLK=20, MOSI=21, DC=40, CS=41, RST=38, BL=42 |
| SD card (on-board TF slot) | SPI2_HOST (FSPI, Arduino's global SPI) | SCK=37, MISO=36, MOSI=35, CS=39 |
| I2S amplifier | I2S0 | BCK=15, WS=16, DATA=7 |

> PSRAM must be off: 35/36/37 are shared with eight-line PSRAM, so set **Tools -> PSRAM -> Disabled**, or the card will not mount.

Neither music nor images go into memory whole; each is read a block, used, and then the next block is read, at the cost of constantly going back to the SD card for data. The three concurrency difficulties each have an answer:

1. **Task separation**: playback is bound to a separate task on core 0 and the image changing stays in the main loop on core 1, each running its own way.
2. **Queued access**: both tasks read the card, so a mutex wraps only the small section that actually reads it.
3. **Buffer for time**: the I2S DMA is opened to 24x1024 frames, about 98KB, so during an image change the queued stock keeps the sound going without a break.

The two parallel paths are shown in the figure below: the two blue boxes on top are the loops running independently, and the five steps below execute only in the core 0 music task.

![Img](../../media/diagram_25_music_frame_arduino.png)

### Preparing the Material (Advanced)

1. Format the TF card as **FAT32** (phone cards over 64GB default to exFAT and may not be recognised).
2. The music must be **16-bit PCM WAV**. Renaming an MP3 to `.wav` does not work; it must really be converted (Format Factory and Audacity both work, exporting as WAV / PCM 16bit).
3. Photos can be BMP / PNG / JPG, and **240x240** is the best size; larger ones display too, but decode more slowly and use more bandwidth.
4. Put all files in the **root directory** with **plain English letters and digits** in the names (such as `music1.wav`, `music2.wav`, `p1.jpg`); you can add several WAV files and the program scans and plays them in turn.
5. Choosing the sample rate:

| WAV format | Bandwidth per second | Description |
|---|---|---|
| 16kHz mono 16-bit | 32KB/s | The most reliable, recommended for projects |
| 22.05kHz mono 16-bit | 44KB/s | Clear speech with plenty of headroom |
| 44.1kHz stereo 16-bit (CD) | **176KB/s** | Best quality, but the 10MHz clock must be reachable |

### Full Program (Advanced)

The advanced project lives in `Project25_Photo_Frame_Music`, with the file names matching the project name. Before uploading, again set **Tools -> PSRAM -> Disabled**.

```cpp
/*
 * Filename    : Project25_Photo_Frame_Music
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#define LGFX_USE_V1

// FS.h / SD.h must come before LovyanGFX.hpp, otherwise drawJpgFile(SD,...) reports an abstract-class error
#include <FS.h>
#include <SD.h>
#include <SPI.h>

#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/semphr.h"
#include "driver/i2s.h"

#include <vector>

#include <LovyanGFX.hpp>

// ==================== Display ====================
class LGFX : public lgfx::LGFX_Device {
  lgfx::Panel_ST7789 _panel_instance;
  lgfx::Bus_SPI _bus_instance;
  lgfx::Light_PWM _light_instance;

 public:
  LGFX() {
    {
      auto cfg = _bus_instance.config();
      cfg.spi_host = SPI3_HOST; // The display exclusively uses SPI3, leaving SPI2 for the SD card
      cfg.spi_mode = 0;
      cfg.freq_write = 40000000;
      cfg.freq_read = 16000000;
      cfg.spi_3wire = false;
      cfg.use_lock = true;
      cfg.dma_channel = SPI_DMA_CH_AUTO;
      cfg.pin_sclk = 20;
      cfg.pin_mosi = 21;
      cfg.pin_miso = -1;
      cfg.pin_dc = 40;
      _bus_instance.config(cfg);
      _panel_instance.setBus(&_bus_instance);
    }
    {
      auto pcfg = _panel_instance.config();
      pcfg.pin_cs = 41;
      pcfg.pin_rst = 38;
      pcfg.pin_busy = -1;
      pcfg.panel_width = 240;
      pcfg.panel_height = 240;
      pcfg.offset_x = 0;
      pcfg.offset_y = 0;
      pcfg.readable = false;
      pcfg.invert = true;
      pcfg.rgb_order = false;
      pcfg.dlen_16bit = false;
      pcfg.bus_shared = false;
      _panel_instance.config(pcfg);
    }
    {
      auto lcfg = _light_instance.config();
      lcfg.pin_bl = 42;
      lcfg.invert = false;
      lcfg.freq = 44100;
      lcfg.pwm_channel = 7;
      _light_instance.config(lcfg);
      _panel_instance.setLight(&_light_instance);
    }
    setPanel(&_panel_instance);
  }
};

LGFX tft;

// ==================== Pins ====================
constexpr int kSdSck = 37;
constexpr int kSdMiso = 36;
constexpr int kSdMosi = 35;
constexpr int kSdCs = 39;

constexpr int kI2sBck = 15;
constexpr int kI2sWs = 16;
constexpr int kI2sData = 7;

// ==================== Parameters ====================
constexpr unsigned long kSlideMs = 5000; // How long each photo is displayed

// I2S DMA buffer: 24 descriptors x 1024 frames. A deep queue absorbs the card
// stall while an image is decoded, so the music does not stutter on a slide change.
constexpr int kDmaDesc = 24;
constexpr int kDmaFrames = 1024;

std::vector<String> g_images; // All images in the root directory
size_t g_index = 0;
unsigned long g_lastSlide = 0;

std::vector<String> g_tracks; // All .wav files in the root directory
size_t g_trackIndex = 0;
uint8_t g_volume = 70; // Volume 0~100
volatile bool g_stopTrack = false;

SemaphoreHandle_t g_sdMutex = NULL; // The two tasks must not use the card at the same time

// Note: this struct must be declared before the first function.
// Arduino inserts prototypes for all functions at the point of the "first function definition";
// if the struct were placed after a function, those prototypes would reference an undeclared
// type and compilation would fail.
struct WavInfo {
  uint32_t sample_rate = 0;
  uint16_t channels = 0;
  uint16_t bits = 0;
  uint32_t data_offset = 0;
  uint32_t data_size = 0;
};

// ==================== Display helpers ====================
void showMessage(const char *line1, const char *line2);

void showMessage(const char *line1) { showMessage(line1, nullptr); }

void showMessage(const char *line1, const char *line2) {
  tft.fillScreen(TFT_BLACK);
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.setTextSize(2);
  tft.setCursor(8, 90);
  tft.print(line1);
  if (line2 != nullptr) {
    tft.setCursor(8, 120);
    tft.setTextSize(1);
    tft.print(line2);
  }
}

bool drawImage(const String &path) {
  String lower = path;
  lower.toLowerCase();

  // drawXxxFile reads from the card while decoding, so hold the mutex for the whole call.
  xSemaphoreTake(g_sdMutex, portMAX_DELAY);
  bool ok = lower.endsWith(".png")   ? tft.drawPngFile(SD, path.c_str(), 0, 0)
            : lower.endsWith(".bmp") ? tft.drawBmpFile(SD, path.c_str(), 0, 0)
                                     : tft.drawJpgFile(SD, path.c_str(), 0, 0);
  xSemaphoreGive(g_sdMutex);
  return ok;
}

void showImage(size_t i) {
  if (g_images.empty()) return;
  Serial.printf("show %s\n", g_images[i].c_str());
  if (!drawImage(g_images[i])) showMessage("decode failed", g_images[i].c_str());
}

// ==================== WAV parsing ====================
bool parseWav(File &f, WavInfo &info) {
  uint8_t hdr[12];
  if (f.read(hdr, 12) != 12) return false;
  if (memcmp(hdr, "RIFF", 4) != 0 || memcmp(hdr + 8, "WAVE", 4) != 0) return false;

  bool have_fmt = false;
  while (f.available()) {
    uint8_t ch[8];
    if (f.read(ch, 8) != 8) return false;
    const uint32_t size = static_cast<uint32_t>(ch[4]) | (static_cast<uint32_t>(ch[5]) << 8) |
                          (static_cast<uint32_t>(ch[6]) << 16) |
                          (static_cast<uint32_t>(ch[7]) << 24);

    if (memcmp(ch, "fmt ", 4) == 0) {
      uint8_t fmt[16];
      if (f.read(fmt, 16) != 16) return false;
      info.channels = static_cast<uint16_t>(fmt[2] | (fmt[3] << 8));
      info.sample_rate = static_cast<uint32_t>(fmt[4]) | (static_cast<uint32_t>(fmt[5]) << 8) |
                         (static_cast<uint32_t>(fmt[6]) << 16) |
                         (static_cast<uint32_t>(fmt[7]) << 24);
      info.bits = static_cast<uint16_t>(fmt[14] | (fmt[15] << 8));
      have_fmt = true;
      if (size > 16) f.seek(f.position() + (size - 16) + (size & 1));
    } else if (memcmp(ch, "data", 4) == 0) {
      info.data_offset = f.position();
      info.data_size = size;
      if (have_fmt) return true;
      f.seek(f.position() + size + (size & 1));
    } else {
      f.seek(f.position() + size + (size & 1));
    }
  }
  return false;
}

bool i2sSetup(uint32_t sample_rate) {
  i2s_config_t cfg = {
      .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_TX),
      .sample_rate = sample_rate,
      .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
      .channel_format = I2S_CHANNEL_FMT_RIGHT_LEFT,
      .communication_format = I2S_COMM_FORMAT_STAND_I2S,
      .intr_alloc_flags = 0,
      .dma_desc_num = kDmaDesc,
      .dma_frame_num = kDmaFrames,
      .use_apll = false,
  };
  i2s_pin_config_t pin_cfg = {
      .bck_io_num = kI2sBck,
      .ws_io_num = kI2sWs,
      .data_out_num = kI2sData,
      .data_in_num = I2S_PIN_NO_CHANGE,
  };

  i2s_driver_uninstall(I2S_NUM_0); // Uninstall before reinstalling when changing tracks or sample rates
  const esp_err_t e1 = i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
  const esp_err_t e2 = i2s_set_pin(I2S_NUM_0, &pin_cfg);
  return e1 == ESP_OK && e2 == ESP_OK;
}

// ==================== Serial command (polled inside the play loop, never blocks) ====================
void pollSerial() {
  static String buf;
  while (Serial.available()) {
    const int c = Serial.read();
    if (c < 0) break;
    if (c == '\r') continue;
    if (c != '\n') {
      buf += static_cast<char>(c);
      if (buf.length() > 16) buf = ""; // Drop a runaway line instead of growing forever
      continue;
    }
    String line = buf;
    buf = "";
    line.trim();
    if (line.isEmpty()) continue;
    if (line.equalsIgnoreCase("n")) {
      g_stopTrack = true;
      Serial.println("skip current track");
    } else {
      const int v = line.toInt();
      if (v >= 0 && v <= 100) {
        g_volume = static_cast<uint8_t>(v);
        Serial.printf("volume = %u%% (next chunk)\n", g_volume);
      } else {
        Serial.println("volume must be 0~100");
      }
    }
  }
}

// ==================== Play one track (blocks the music task until the file ends) ====================
bool playWav(const char *path) {
  WavInfo info;

  xSemaphoreTake(g_sdMutex, portMAX_DELAY);
  File file = SD.open(path);
  if (!file) {
    xSemaphoreGive(g_sdMutex);
    Serial.printf("open failed: %s\n", path);
    return false;
  }
  bool valid = parseWav(file, info);
  if (valid && info.bits != 16) {
    Serial.printf("only 16-bit PCM supported, got %u bit\n", info.bits);
    valid = false;
  }
  if (valid && (info.data_size == 0 || info.data_size > file.size())) {
    info.data_size = file.size() - info.data_offset;
  }
  if (valid) file.seek(info.data_offset);
  xSemaphoreGive(g_sdMutex);

  if (!valid) {
    xSemaphoreTake(g_sdMutex, portMAX_DELAY);
    file.close();
    xSemaphoreGive(g_sdMutex);
    Serial.printf("not a valid WAV: %s\n", path);
    return false;
  }
  if (!i2sSetup(info.sample_rate)) {
    xSemaphoreTake(g_sdMutex, portMAX_DELAY);
    file.close();
    xSemaphoreGive(g_sdMutex);
    Serial.println("i2s init failed");
    return false;
  }

  Serial.printf("playing %s\n  %u Hz, %u ch, %u bit, vol %u%%\n", path,
                info.sample_rate, info.channels, info.bits, g_volume);

  // Keep buffers in static storage: 4 KB + 8 KB does not fit comfortably on the Arduino loop stack
  static int16_t g_in[2048]; // Reads 2048 samples (4 KB) at a time
  static int16_t g_out[4096]; // Exactly enough when mono is expanded to stereo
  int16_t *in = g_in;
  int16_t *out = g_out;
  uint32_t remaining = info.data_size;

  while (remaining > 0 && !g_stopTrack) {
    pollSerial(); // Volume and skip work while the track is playing
    const size_t want = remaining < sizeof(g_in) ? remaining : sizeof(g_in);

    xSemaphoreTake(g_sdMutex, portMAX_DELAY);
    const size_t got = file.read(reinterpret_cast<uint8_t *>(in), want);
    xSemaphoreGive(g_sdMutex);
    if (got == 0) break;
    remaining -= got;

    const size_t samples = got / 2;
    const uint8_t *payload;
    size_t payload_bytes;
    if (info.channels == 1) {  // Duplicate mono into left and right channels
      for (size_t i = 0; i < samples; i++) {
        const int32_t v = static_cast<int32_t>(in[i]) * g_volume / 100;
        out[i * 2] = static_cast<int16_t>(v);
        out[i * 2 + 1] = static_cast<int16_t>(v);
      }
      payload = reinterpret_cast<const uint8_t *>(out);
      payload_bytes = samples * 4;
    } else {
      for (size_t i = 0; i < samples; i++) {
        out[i] = static_cast<int16_t>(static_cast<int32_t>(in[i]) * g_volume / 100);
      }
      payload = reinterpret_cast<const uint8_t *>(out);
      payload_bytes = samples * 2;
    }

    // When the DMA is full it automatically waits here, naturally feeding data at playback speed
    size_t off = 0;
    while (off < payload_bytes && !g_stopTrack) {
      size_t written = 0;
      if (i2s_write(I2S_NUM_0, payload + off, payload_bytes - off, &written, portMAX_DELAY) != ESP_OK) break;
      if (written == 0) break;
      off += written;
    }
  }

  // Up to kDmaDesc x kDmaFrames frames may still be queued in DMA; let them finish
  const uint32_t drain_ms =
      static_cast<uint32_t>(static_cast<uint64_t>(kDmaDesc) * kDmaFrames * 1000 / info.sample_rate) + 40;
  delay(drain_ms);
  i2s_zero_dma_buffer(I2S_NUM_0);
  i2s_driver_uninstall(I2S_NUM_0);
  xSemaphoreTake(g_sdMutex, portMAX_DELAY);
  file.close();
  xSemaphoreGive(g_sdMutex);
  return true;
}

// ==================== Directory scan ====================
void scanSd() {
  g_images.clear();
  g_tracks.clear();

  xSemaphoreTake(g_sdMutex, portMAX_DELAY);
  File root = SD.open("/");
  if (root) {
    File entry = root.openNextFile();
    while (entry) {
      if (!entry.isDirectory()) {
        String name = entry.name();
        String lower = name;
        lower.toLowerCase();
        if (lower.endsWith(".png") || lower.endsWith(".jpg") ||
            lower.endsWith(".jpeg") || lower.endsWith(".bmp")) {
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_images.push_back(full);
        } else if (lower.endsWith(".wav")) {
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_tracks.push_back(full);
        }
      }
      entry = root.openNextFile();
    }
    root.close();
  }
  xSemaphoreGive(g_sdMutex);

  Serial.printf("found %u image(s), %u wav\n", static_cast<unsigned>(g_images.size()),
                static_cast<unsigned>(g_tracks.size()));
  for (const auto &p : g_images) Serial.printf("  img %s\n", p.c_str());
  for (const auto &p : g_tracks) Serial.printf("  wav %s\n", p.c_str());
}

bool mountSd() {
  SPI.begin(kSdSck, kSdMiso, kSdMosi, kSdCs);
  const uint32_t freqs[] = {10000000, 4000000, 1000000};
  for (uint8_t i = 0; i < 3; i++) {
    Serial.printf("mount at %u Hz ... ", freqs[i]);
    if (SD.begin(kSdCs, SPI, freqs[i])) {
      Serial.println("OK");
      return true;
    }
    Serial.println("fail");
    SD.end();
    delay(200);
  }
  return false;
}

// ==================== Music task ====================
void musicTask(void *param) {
  while (true) {
    if (g_tracks.empty()) {
      vTaskDelay(500 / portTICK_PERIOD_MS);
      continue;
    }
    g_stopTrack = false;
    playWav(g_tracks[g_trackIndex].c_str());
    g_trackIndex = (g_trackIndex + 1) % g_tracks.size();
    vTaskDelay(150 / portTICK_PERIOD_MS); // Short gap between tracks
  }
}

// ==================== setup / loop ====================
void setup() {
  Serial.begin(115200);
  delay(1200);
  Serial.println();
  Serial.println("=== PHOTO FRAME + MUSIC ===");
  Serial.printf("PSRAM found = %d (must be 0)\n", psramFound());

  g_sdMutex = xSemaphoreCreateMutex();

  tft.init();
  tft.setRotation(0); // Rotate 90° counter-clockwise to match the basic photo frame
  tft.fillScreen(TFT_BLACK);
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.setTextSize(2);
  tft.setCursor(4, 90);
  tft.print("SD mounting...");

  if (!mountSd()) {
    Serial.println("SD mount failed (PSRAM must be Disabled)");
    showMessage("mount failed", "onboard TF card + PSRAM=Disabled");
    return;
  }
  Serial.printf("card: %llu MB\n", SD.cardSize() / (1024 * 1024));

  scanSd();
  if (!g_images.empty()) {
    showImage(0);
    g_lastSlide = millis();
    Serial.printf("slideshow every %lu ms\n", kSlideMs);
  } else {
    showMessage("no image found", "put .jpg .png .bmp in root");
  }
  if (g_tracks.empty()) {
    Serial.println("no WAV found, put 16-bit PCM .wav in root");
  } else {
    Serial.println("serial: 0~100 = volume, n = next track");
    xTaskCreatePinnedToCore(musicTask, "music", 8192, NULL, 1, NULL, 0);
  }
}

void loop() {
  if (!g_images.empty() && millis() - g_lastSlide >= kSlideMs) {
    g_lastSlide = millis();
    g_index = (g_index + 1) % g_images.size();
    showImage(g_index);
  }
  delay(10);
}
```

### Code Explanation (Advanced)

Let us go through it block by block:

**1. Pinning the screen to SPI3 (LGFX constructor)**

```cpp
      cfg.spi_host = SPI3_HOST; // The display exclusively uses SPI3, leaving SPI2 for the SD card
      cfg.spi_mode = 0;
      cfg.freq_write = 40000000;
```

*   The screen owns SPI3, leaving SPI2 entirely to the SD card.
*   40MHz is this screen's stable write clock.
*   `tft.setRotation(0)` rotates 90 degrees counter-clockwise for full-screen display with no file name in the bottom left.

**2. Locking the SD card (g_sdMutex)**

```cpp
  xSemaphoreTake(g_sdMutex, portMAX_DELAY);
  bool ok = lower.endsWith(".png")   ? tft.drawPngFile(SD, path.c_str(), 0, 0)
            : lower.endsWith(".bmp") ? tft.drawBmpFile(SD, path.c_str(), 0, 0)
                                     : tft.drawJpgFile(SD, path.c_str(), 0, 0);
  xSemaphoreGive(g_sdMutex);
```

*   `xSemaphoreCreateMutex()` in `setup()` creates the lock, and a task waits until it gets it.
*   The card is read throughout decoding, so all of `drawImage` holds the lock.
*   No `delay` is allowed while holding the lock, or the other task would be blocked.

**3. Enlarging the DMA queue (kDmaDesc / kDmaFrames)**

```cpp
constexpr int kDmaDesc = 24;
constexpr int kDmaFrames = 1024;
```

*   24x1024 frames is about 98KB, over half a second at 44.1kHz stereo.
*   The hundred-odd milliseconds of an image change are covered by the queued stock, so the audio does not break.
*   With PSRAM off, internal RAM is tight, so do not double these two values again.

**4. Parsing the WAV header (parseWav)**

```cpp
  if (f.read(hdr, 12) != 12) return false;
  if (memcmp(hdr, "RIFF", 4) != 0 || memcmp(hdr + 8, "WAVE", 4) != 0) return false;
```

*   The first 12 bytes confirm `RIFF....WAVE`.
*   It loops over 8-byte chunk headers: `fmt ` gives the channel count, sample rate, and bit depth; `data` records the start and length.
*   Odd chunk lengths need one padding byte, and extension fields must be skipped.

**5. Rebuilding I2S per sample rate (i2sSetup)**

```cpp
  i2s_driver_uninstall(I2S_NUM_0); // Uninstall before reinstalling when changing tracks or sample rates
  const esp_err_t e1 = i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
```

*   Each new track reinstalls the driver at the file's sample rate, otherwise 44.1kHz would play slowly as 16kHz.
*   Mono is duplicated to left and right in the playback loop.
*   The bit depth is fixed at 16, and other formats are rejected as invalid.

**6. Volume scaling and looping DMA writes (playWav)**

```cpp
  static int16_t g_in[2048]; // Reads 2048 samples (4 KB) at a time
  static int16_t g_out[4096]; // Exactly enough when mono is expanded to stereo
```

*   The buffer lives in static memory because the music task stack is only 8KB and would overflow and restart.
*   Each mono sample is multiplied by the volume and written twice; stereo is multiplied one by one.
*   `i2s_write` must be looped until everything is written, or the lost tail becomes a pop.

**7. Handing playback to a separate task (musicTask)**

```cpp
  xTaskCreatePinnedToCore(musicTask, "music", 8192, NULL, 1, NULL, 0);
```

*   The last parameter 0 pins the playback task to core 0, leaving the main loop on core 1.
*   The task takes a track -> `playWav` -> next track, with 150ms in between.
*   `g_stopTrack` lets serial `n` skip a track; with no WAV it checks every 500ms.

**8. Stepping down the mount frequency on failure (mountSd)**

```cpp
  const uint32_t freqs[] = {10000000, 4000000, 1000000};
```

*   It must try from 10MHz downward.
*   1MHz gives only about 125KB/s, which cannot feed 44.1kHz stereo's 176KB/s.
*   If 1MHz succeeded first, the sound would be all noise.

**9. One scan separating images and music (scanSd)**

```cpp
        if (lower.endsWith(".png") || lower.endsWith(".jpg") ||
            lower.endsWith(".jpeg") || lower.endsWith(".bmp")) {
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_images.push_back(full);
        } else if (lower.endsWith(".wav")) {
```

*   Convert to lower case before testing the suffix: `.wav` goes to `g_tracks` and images to `g_images`.
*   Paths get a leading slash so opening needs no extra check.
*   The serial port prints the counts and names of both kinds for easy checking.

**10. Main loop cadence and serial commands (pollSerial / loop)**

```cpp
  if (!g_images.empty() && millis() - g_lastSlide >= kSlideMs) {
    g_lastSlide = millis();
    g_index = (g_index + 1) % g_images.size();
    showImage(g_index);
  }
```

*   `kSlideMs = 5000`, with `millis()` deciding the image change rather than `delay`.
*   Typing `n` skips a track and typing 0-100 changes the volume, effective from the next 4KB block.
*   With no images it stays on a hint, and with no music it only shows photos.

### Step-by-Step Self-Check (Advanced)

With all three wire groups connected, work through these six steps in order when something is wrong:

| Step | What you should see | What to check when it is wrong |
|---|---|---|
| 1 Power up | The screen shows `SD mounting...` | All black -> screen on 20/21/40/41/38/42, and whether PSRAM got enabled |
| 2 Mount | Serial `mount at 10000000 Hz ... OK` | All three `fail` -> PSRAM not off, card not FAT32, card not fully inserted |
| 3 Count files | Serial `found N image(s), M wav` | 0 -> files not in the root, fake suffix, non-English file names |
| 4 First image | The first photo fills the screen the right way up | Garbled/negative -> panel `invert`, `rgb_order`; upside down -> change `setRotation` |
| 5 Sound | Serial `playing /xxx.wav` and music from the speaker | Silent -> speaker in the headphone jack, amplifier VCC not on 3V3, 15/16/7 misaligned |
| 6 Together | Music continues through an image change | A click at the change -> scale images to 240x240, use 16k mono WAV, do not reduce the DMA |

If step 4 is fine and step 5 has sound but no recognisable melody, it is probably insufficient card bandwidth - convert the WAV to 16kHz mono and try again.

### Experiment Steps (Advanced)

1. Power off, plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) (no jumper wires), insert the TF card into the back slot, and connect the amplifier and speaker per the table above; the speaker connects to the amplifier's SPK terminals.
2. Put 1-2 16-bit PCM WAV files (`music1.wav`, `music2.wav`...) and 2-3 240x240 images (`p1.jpg`, `p2.jpg`...) in the FAT32 card's root directory.
3. Open `Project25_Photo_Frame_Music` from the downloaded resource package in the Arduino IDE, set **Tools -> PSRAM -> Disabled**, select the right board and port, and upload.
4. Open the serial monitor (115200) and first follow "Step-by-step self-check" to confirm mount, file count, first image, and sound.
5. Once the screen starts cycling and the speaker loops the music, type `30` and press Enter in the serial port to hear the volume change, and type `n` and press Enter to skip to the next track, noting that the picture is unaffected and keeps changing.

### Experiment Behaviour (Advanced)

After power-up the screen shows `SD mounting...` and the serial port (115200) prints in order (file names change with the card's actual contents):

```text
=== PHOTO FRAME + MUSIC ===
PSRAM found = 0 (must be 0)
mount at 10000000 Hz ... OK
card: 1907 MB
found 3 image(s), 2 wav
  img /p1.jpg
  img /p2.bmp
  img /p3.png
  wav /music1.wav
  wav /music2.wav
show /p1.jpg
slideshow every 5000 ms
serial: 0~100 = volume, n = next track
E (4701) i2s(legacy): i2s_driver_uninstall(1562): I2S port 0 has not installed
playing /music1.wav
  16000 Hz, 1 ch, 16 bit, vol 70%
```

> That line `E (...) i2s(legacy): i2s_driver_uninstall(...): I2S port 0 has not installed` is a normal log, not a fault: `i2sSetup()` always calls `i2s_driver_uninstall()` before installing the driver, and on the first boot and at the end of each track the driver is not installed, so it returns this error; the sound is unaffected.

Then three things happen at once: the first photo fills the screen and **every 5 seconds** the next one appears in a loop (the serial port printing `show /xxx` each time); after about 1 second the speaker starts playing, and the audio **does not break** at an image change - the DMA queue is configured at 24x1024 frames, giving about 0.56 seconds of buffer at 44.1kHz to cover the card reading time taken by decoding.

Serial commands work at any time during playback without blocking it:

- Typing `30` and Enter -> echoes `volume = 30% (next chunk)`, and the volume is 30% from the next 4KB block, with no need to wait for the next track; out of range echoes `volume must be 0~100`.
- Typing `n` and Enter -> echoes `skip current track`, stops feeding data and waits for the remaining audio in the DMA to play out (`drain_ms`, about 0.6 seconds at 44.1kHz and 1.6 seconds at 16kHz), then plays the next track after 150ms; with only one track it simply replays it.

Edge cases:

- No images on the card: the screen shows `no image found` and the serial port prints only `found 0 image(s), N wav`, while music keeps playing.
- No WAV on the card: the serial port prints `no WAV found, put 16-bit PCM .wav in root`, and pictures keep cycling every 5 seconds with no sound.
- An image fails to decode: the screen shows `decode failed` and the file name.

Serial output (measured with 44.1kHz stereo WAV and 7 photos): the sample rate, channel count, and bit depth on the `playing` line are read straight from the WAV header, so they match the file on the card, and both `44100 Hz, 2 ch` and `16000 Hz, 1 ch` are normal.

![Img](../../media/arduino_serial-25_advanced.png)

### Why This Feature Is Not Done on the MicroPython Side

MicroPython can do a photo frame and a music player separately, but not both smoothly in parallel: it has a single interpreter and no dual-core tasks like Arduino; `I2S.write()` needs a Python loop feeding it continuously, so as soon as the code turns to decoding an image the sound breaks; and `/sd` has no Python-level mutex either. So use this section's Arduino project for the feature, and keep the two separate experiments on the MicroPython side.

### Troubleshooting and Safety Notes (Advanced)

**Problem: the card will not mount, or is not detected and works only sometimes**
Cause: PSRAM not disabled, the card is not FAT32, or the card is not fully inserted and oxidised contacts cause poor contact.
Fix: set **Tools -> PSRAM -> Disabled** in the Arduino IDE, recompile and upload; reformat the card as FAT32; **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, power up and retry, two or three times usually giving stable detection. Always power off before inserting or removing the card.

**Problem: the picture is fine but there is no sound, there is noise, or `found 0 wav`**
Cause: the speaker is in the headphone jack and the amplifier wiring is misaligned; the WAV is not in the root or is not 16-bit PCM; the card is too slow to feed the audio.
Fix: connect the speaker to the **SPK terminals** (`+ -`), not the headphone jack; check the amplifier VCC on 3V3 (left blue header) and IO15 (BCK), IO16 (WS), IO7 (DATA); re-export a 16-bit PCM WAV with Audacity and put it in the card root with a plain English name; switch the music to 16kHz mono, confirm the mount frequency is 10MHz, and use a genuine Class 10 card.

**Problem: the music clicks at the moment the image changes**
Cause: an image that is too large or decodes slowly, so card reading takes longer than the DMA queue's stock.
Fix: scale photos to 240x240 and prefer BMP; change the music to 16kHz mono; confirm `kDmaDesc = 24` and `kDmaFrames = 1024` have not been reduced.

Safety note: always power off before wiring; the screen VCC is 5V from the TFT port silkscreen V, the SD card is powered from inside the board, and the amplifier VCC goes to 3V3 (left blue header); SD cards do not tolerate 5V, so never connect one to a 5V header; start at volume 30 rather than maxing it out at once; power off before inserting or removing the TF card, since hot-plugging can corrupt its data; power off before removing the card after the experiment.
