# Project 24: Music Player

## Overview

Put a few WAV files on a FAT32 SD card and they play one after another automatically at power-up, with volume and track skipping adjustable over serial in real time. In this project we use the ESP32S3 Pro board, its on-board TF card slot, an I2S amplifier, and a speaker to build a small speaker box that needs no network.

The recording and playback experiment has just been done, with the focus on microphone capture; this project only plays back, taking the chain of "read PCM from a file -> send to I2S -> make sound" through on its own. The speaker experiment already made a speaker sound, and the difference here is that the audio is no longer a square wave computed by the program but real music read from the SD card.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `SD.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x5 | ![Img](../../media/thumb_dupont_mf.png) |

> All 5 jumper wires go to the amplifier (VCC / GND / BCK / WS / DATA). The SD card uses the on-board TF slot with the card inserted in the back and takes no jumper wires; the speaker's two red and black wires come with the speaker and connect to the amplifier's speaker terminals.

## Getting to Know the Components

The **Micro SD/TF card** holds the songs. The back of the board has its own TF card slot, with the socket and level-shifting circuit already soldered on, and internally the card's SDIO interface is converted to SPI (37/36/35/39), so inserting a card is all it takes - no external module or wiring.

![Img](../../media/board_tf_slot.png)

The **I2S amplifier module** amplifies digital audio and drives the speaker. Only three signal wires (bit clock, channel, data) run between it and the board, and the audio data is moved by DMA without involving the CPU.

**WAV** is an "uncompressed" audio format: the file holds the raw sample values, preceded by a header stating the sample rate, channel count, and bit depth. Precisely because it is uncompressed, the board needs no decoder and can pour the data straight into I2S, making it the easiest format for a microcontroller to play. MP3 is far more involved because it must be decoded first, and this project does not cover it.

**Micro SD/TF Card (69520048) + on-board TF slot**

|Item|Specification|
| --- | --- |
| Type | Micro SD (TF) card with SD adapter |
| Capacity | 2GB |
| Format | FAT32; audio as 16-bit PCM WAV |
|Interface| SPI / SDIO |
| Common Uses | Storing WAV music |

> Note: this kit supplies a TF card that plugs straight into the slot on the back of the board; the socket is already soldered on and needs no extra wiring.

**I2S Audio Amplifier Module (KS6091)**

|Item|Specification|
| --- | --- |
| Type | I2S digital audio amplifier (NS4168, class D) |
| Pin | 5 pins: VCC / GND / BCK / WS / DATA |
| Power Supply | 3.3V (module range 3.0-5.5V) |
| Interface | I2S digital input, sample rate 8k-96kHz |
| Output | 2.5W (5V, 4 ohm); speaker terminals and a 3.5mm headphone jack |
| Common Uses | Audio playback, voice prompts, music playback |

**3080 Cavity Speaker 8 ohm 2W (60720460)**

|Item|Specification|
| --- | --- |
| Type | 3080 cavity speaker |
| Impedance / Power | 8 ohm, 2W |
| Interface | XH2.54-2P, 40cm red and black wires |
| Connection | Connect to the amplifier's speaker terminals (SPK / + -), not the headphone jack |
|Dimensions| 80 × 30 × 17mm |
| Common Uses | Audio playback, voice prompts, music playback |

## How It Works

### Layer One: Only Two Channels, with No Interference

This project has no screen, only two peripheral groups:

| Peripheral | Bus | Pin |
|---|---|---|
| SD card (on-board TF slot) | SPI2_HOST (FSPI, Arduino's global SPI) | SCK=37, MISO=36, MOSI=35, CS=39 |
| I2S amplifier | I2S0 | BCK=15, WS=16, DATA=7 |

The two channels are completely independent: reading the card uses SPI and making sound uses I2S, and they only meet in memory, so there is no bus contention.

> PSRAM must be off: the SD card's 35/36/37 are shared with eight-line PSRAM, so in the Arduino IDE set **Tools -> PSRAM -> Disabled**, or the card will not mount.

### Layer Two: A Song Does Not Go into Memory, It Is Read and Played as It Goes

A 3-minute song at 44.1kHz/16-bit/stereo is about 30MB, which the ESP32-S3 cannot hold. The program loops with a very small buffer: read 4KB -> scale the volume -> expand mono to stereo -> push into the I2S DMA -> read the next block.

DMA is a hardware buffer, 16 segments x 512 frames, about 32KB, which at 44.1kHz buffers roughly 8192/44100 = 186ms of audio (the lower the sample rate the longer, for example about 512ms at 16kHz). It feeds the amplifier on its own sample clock, and the CPU only has to keep the supply from running dry. Note that this is a different quantity from "each 4KB read (2048 frames) is about 46ms" - do not confuse the two.

### Layer Three: Why the Write Is a Loop, Not One Call

After writing a block you must **call `i2s_write` in a loop** to finish the whole block - a single `i2s_write` may consume only part of the data and the rest must follow, or audio is lost; the code uses `while (off < payload_bytes)` to keep writing until `off` catches up with the total length. When the DMA is full, `i2s_write` **blocks by itself** and returns only when there is room - that wait is exactly the playback pace, so no `delay()` is needed in the loop. A whole song is read a block and write a block, repeated thousands of times, each taking only a few milliseconds.

The price is that the main loop is occupied, so serial has to be looked after too: `pollSerial()` is called before each block is read, so typing a number while the music plays still changes the volume and typing `n` jumps to the next track at once.

![Img](../../media/diagram_24_music_arduino.png)

## Wiring Guide

Power off the board first. The SD card uses the on-board slot, and only the amplifier needs wiring.

### SD Card (On-Board TF Slot)

The back of the board has its own TF card slot, with SCK=37, MISO=36, MOSI=35, and CS=39 already wired to SPI2 in hardware, and power and ground already connected. Just insert a FAT32-formatted TF card into the back slot - **no external module and no jumper wires needed**. Note that 35/36/37 are shared with eight-line PSRAM, so in the Arduino IDE set **Tools -> PSRAM -> Disabled** (see the working principle above).

### I2S Amplifier and Speaker

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| Module VCC | Left blue header (3V3) | Connect to 3.3V |
| Module GND | Left blue header (G) | Ground |
| Module BCK | Left blue header (silkscreen IO15, GPIO15) | Bit clock |
| Module WS | Left blue header (silkscreen IO16, GPIO16) | Channel select |
| Module DATA | Left blue header (silkscreen IO7, GPIO7) | Audio data |
| Speaker's two wires | Amplifier speaker terminals (SPK / + −) | Do not use the headphone jack |
![Img](../../media/shared_speaker_wiring.png)

> Wiring note: connect the amplifier's VCC to 3V3 (left blue header), GND to G, BCK / WS / DATA to IO15 / IO16 / IO7 in order, and the speaker to the SPK terminal.

There are 5 external jumper wires; after wiring, self-check in this order:

1. Is the amplifier on 15/16/7, and not connected to the on-board TF slot pins (37/36/35 are already wired inside the board);
2. Is the TF card inserted into the back slot, and is it FAT32;
3. Is the speaker plugged into the SPK terminals rather than the headphone jack.

## Preparing the Material

1. Put the SD card in a reader and connect it to a computer, then format it as **FAT32** (phone cards over 64GB default to exFAT and may not be recognised).
2. Prepare the music: it **must be 16-bit PCM WAV**. Renaming an MP3 to `.wav` does not work; it must really be converted. The easiest way is an online converter: [mp3towavconvert.com](https://mp3towavconvert.com/) - drag the MP3 into the page, choose **16-bit** for Bit depth (for extra reliability also choose 16kHz + Mono), click **Download WAV**, then copy it to the card root. Format Factory, Audacity, or other converters also work, as long as the export is WAV / PCM 16bit.
3. Put all files in the **root directory**, with file names using **plain English letters and digits** (such as `song1.wav`).
4. Choosing the sample rate:

| WAV format | Bandwidth per second | Description |
|---|---|---|
| 16kHz mono 16-bit | 32KB/s | The most reliable, recommended for projects |
| 22.05kHz mono 16-bit | 44KB/s | Clear speech with plenty of headroom |
| 44.1kHz stereo 16-bit (CD) | **176KB/s** | Best quality, but the 10MHz clock must be reachable |

## Example Code

This program does three things: mount the SD card -> scan the root directory for WAV files -> play them one after another, with real-time volume and track skipping over serial.

```cpp
/*
 * Filename    : Project24_Music_Player
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <FS.h>
#include <SD.h>
#include <SPI.h>

#include "driver/i2s.h"

#include <vector>

// ==================== Pins ====================
constexpr int kSdSck = 37;
constexpr int kSdMiso = 36;
constexpr int kSdMosi = 35;
constexpr int kSdCs = 39;

constexpr int kI2sBck = 15;
constexpr int kI2sWs = 16;
constexpr int kI2sData = 7;

// ==================== Parameters ====================
uint8_t g_volume = 70; // Volume 0~100

// I2S DMA buffer: 16 descriptors x 512 frames = 8192 frames ~= 32KB, about 186 ms at 44.1kHz (varies with sample rate)
constexpr int kDmaDesc = 16;
constexpr int kDmaFrames = 512;

std::vector<String> g_tracks; // All .wav files in the root directory
size_t g_trackIndex = 0;
volatile bool g_stopTrack = false; // When 'n' is entered on serial, end the current track early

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

// ==================== Play one track (blocks until the file ends) ====================
bool playWav(const char *path) {
  WavInfo info;
  File file = SD.open(path);
  if (!file) {
    Serial.printf("open failed: %s\n", path);
    return false;
  }
  if (!parseWav(file, info)) {
    Serial.printf("not a valid WAV: %s\n", path);
    file.close();
    return false;
  }
  if (info.bits != 16) {
    Serial.printf("only 16-bit PCM supported, got %u bit\n", info.bits);
    file.close();
    return false;
  }
  if (info.data_size == 0 || info.data_size > file.size()) {
    info.data_size = file.size() - info.data_offset;
  }
  file.seek(info.data_offset);
  if (!i2sSetup(info.sample_rate)) {
    Serial.println("i2s init failed");
    file.close();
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
    const size_t got = file.read(reinterpret_cast<uint8_t *>(in), want);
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
    // Must write in a loop: one i2s_write may consume only part of the data; dropping the rest causes pops
    size_t off = 0;
    while (off < payload_bytes && !g_stopTrack) {
      size_t written = 0;
      if (i2s_write(I2S_NUM_0, payload + off, payload_bytes - off, &written, portMAX_DELAY) != ESP_OK) break;
      if (written == 0) break;
      off += written;
    }
  }

  // Up to 16x512 frames may still be queued in DMA; wait for them before uninstalling, or the tail is cut off
  const uint32_t drain_ms =
      static_cast<uint32_t>(static_cast<uint64_t>(kDmaDesc) * kDmaFrames * 1000 / info.sample_rate) + 40;
  delay(drain_ms);
  i2s_zero_dma_buffer(I2S_NUM_0);
  i2s_driver_uninstall(I2S_NUM_0);
  file.close();
  return true;
}

// ==================== Directory scan ====================
void scanSd() {
  g_tracks.clear();

  File root = SD.open("/");
  if (root) {
    File entry = root.openNextFile();
    while (entry) {
      if (!entry.isDirectory()) {
        String name = entry.name();
        String lower = name;
        lower.toLowerCase();
        if (lower.endsWith(".wav")) {
          const String full = name.startsWith("/") ? name : String("/") + name;
          g_tracks.push_back(full);
        }
      }
      entry = root.openNextFile();
    }
    root.close();
  }

  Serial.printf("found %u wav\n", static_cast<unsigned>(g_tracks.size()));
  for (const auto &p : g_tracks) Serial.printf("  %s\n", p.c_str());
}

// Measured read speed: 44.1 kHz stereo needs 176 KB/s; below that you hear noise instead of music
void printReadSpeed() {
  if (g_tracks.empty()) return;

  File f = SD.open(g_tracks[0].c_str());
  if (!f) return;
  static uint8_t buf[1024];
  uint32_t got = 0;
  const unsigned long t0 = millis();
  while (got < 65536) {
    const size_t n = f.read(buf, sizeof(buf));
    if (n == 0) break;
    got += n;
  }
  const unsigned long dt = millis() - t0;
  f.close();

  const float kbs = dt ? got * 1000.0f / 1024.0f / dt : 0.0f;
  Serial.printf("SD read %.0f KB/s (44.1k stereo needs 176)\n", kbs);
  if (kbs < 200) Serial.println("  !! card too slow: convert WAV to 16k mono, or check card/slot");
}

bool mountSd() {
  SPI.begin(kSdSck, kSdMiso, kSdMosi, kSdCs);
  // Must try from high to low: the 1 MHz ceiling is only about 125 KB/s while 44.1 kHz stereo needs 176 KB/s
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
  Serial.println("=== SD MUSIC PLAYER ===");
  Serial.printf("PSRAM found = %d (must be 0)\n", psramFound());

  if (!mountSd()) {
    Serial.println("SD mount failed (PSRAM must be Disabled)");
    Serial.println("check card + onboard TF slot + PSRAM=Disabled");
    return;
  }
  Serial.printf("card: %llu MB\n", SD.cardSize() / (1024 * 1024));

  scanSd();
  if (g_tracks.empty()) {
    Serial.println("no WAV found, put 16-bit PCM .wav in the card root");
    return;
  }
  printReadSpeed();
  Serial.println("serial: 0~100 = volume, n = next track");
}

void loop() {
  pollSerial();
  if (g_tracks.empty()) {
    delay(200);
    return;
  }

  g_stopTrack = false;
  playWav(g_tracks[g_trackIndex].c_str());
  g_trackIndex = (g_trackIndex + 1) % g_tracks.size();
  delay(150); // Leave a short gap between tracks
}
```

## Code Explanation

Let us go through it block by block:

**1. Pins and parameters (top of the file)**

```cpp
constexpr int kI2sBck = 15;
constexpr int kI2sWs = 16;
constexpr int kI2sData = 7;
```

*   The three I2S wires are fixed at 15/16/7, consistent with the speaker experiment.
*   The SD card uses the on-board slot at 37/36/35/39 and needs no wiring.
*   PSRAM must be Disabled, or the card will not mount.

**2. Parsing the WAV header (parseWav function)**

```cpp
    } else if (memcmp(ch, "data", 4) == 0) {
      info.data_offset = f.position();
      info.data_size = size;
```

*   Find the fmt and data chunks one by one instead of hard-coding offsets.
*   Once the start is known, seek there before playing, since more chunks may precede it.
*   Any bit depth other than 16 is skipped rather than guessed at.

**3. Configuring I2S (i2sSetup function)**

```cpp
  const esp_err_t e1 = i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
```

*   Change track means uninstalling the driver first, otherwise the sample rate cannot be changed.
*   DMA 16 segments x 512 frames = 8192 frames, about 32KB, about 186ms at 44.1kHz (longer at lower sample rates).
*   The format is RIGHT_LEFT, consistent with the Arduino examples.

**4. Expanding mono to stereo and scaling the volume (inside playWav)**

```cpp
      for (size_t i = 0; i < samples; i++) {
        const int32_t v = static_cast<int32_t>(in[i]) * g_volume / 100;
        out[i * 2] = static_cast<int16_t>(v);
        out[i * 2 + 1] = static_cast<int16_t>(v);
      }
```

*   Each mono sample is written twice, so left equals right.
*   Volume uses integer multiplication, because floating point is too slow here.
*   The buffer is `static` rather than sitting on the task stack.

**5. Writing the DMA and polling serial**

```cpp
      size_t written = 0;
      if (i2s_write(I2S_NUM_0, payload + off, payload_bytes - off, &written, portMAX_DELAY) != ESP_OK) break;
      if (written == 0) break;
      off += written;
```

*   One `i2s_write` may take only half, so it must be written in a loop.
*   When the DMA is full it waits automatically, and that is the playback beat.
*   `pollSerial` is called before each block, so tracks can be skipped while the music plays.

**6. The main loop, one track after another**

```cpp
  g_stopTrack = false;
  playWav(g_tracks[g_trackIndex].c_str());
  g_trackIndex = (g_trackIndex + 1) % g_tracks.size();
  delay(150); // Leave a short gap between tracks
```

*   After a track finishes the index increments and wraps modulo the count to the first.
*   A 150ms gap between tracks keeps two from running together.
*   With no tracks it only delays 200ms rather than spinning and burning CPU.

## Step-by-Step Self-Check

Before looking at the behaviour, work through this table step by step:

| Step | Serial / speaker behaviour | Normal value |
|---|---|---|
| 1 Power up | Prints `=== SD MUSIC PLAYER ===` | Output means serial works |
| 2 PSRAM | Prints `PSRAM found = 0` | Must be 0; if not, disable PSRAM |
| 3 Mount | `mount at 10000000 Hz ... OK` | Three failures mean a card or firmware problem |
| 4 Speed test | `SD read XXX KB/s` | Below 200 warns that the card is too slow |
| 5 Count files | `found N wav` | 0 means the files are not in the root or are not WAV |
| 6 Sound | `playing /song1.wav` | Sound without stuttering means success |

## Experiment Steps

1. Prepare the FAT32 card per "Preparing the material" and put the WAV files in the root directory.
2. Power off and wire up: amplifier VCC to 3V3 on the left blue header, GND to G, BCK / WS / DATA to IO15 / IO16 / IO7, and the speaker to the SPK terminals.
3. Open `Project24_Music_Player` from the downloaded resource package in the Arduino IDE, set **Tools -> PSRAM -> Disabled**, select the right board and port, and upload.
4. After uploading, open the serial monitor (115200) and first check the mount and the file count.
5. Once you hear music, type `30` and press Enter in the serial port to lower the volume; type `n` and press Enter to skip to the next track.

## Expected Results


After the serial port prints `playing /mixkit-a-very-happy-christmas-897.wav` and `44100 Hz, 2 ch, 16 bit, vol 70%`, the speaker starts playing and the volume follows what you type. Typing `n` prints `skip current track` and switches to the next track at once (the screenshot then plays `/mixkit-driving-ambition-32.wav` at volume `10%`); a line of I2S warning such as `E (7250) i2s(legacy): i2s_driver_uninstall(1562): I2S port 0 has not installed` may appear in between and does not affect playback. Typing a number prints `volume = 10% (next chunk)` and takes effect from the next block; after the two tracks finish it loops back to the first. Setting the volume to 0 only mutes it and playback continues.

Serial Output:
![Img](../../media/arduino_serial-24.png)

## FAQ and Safety Tips

**Problem: the card will not mount (`mount at ... fail`), or is not detected and works only sometimes**
Cause: PSRAM not disabled (35/36/37 taken), the card is not FAT32, it is not pushed all the way in, or the contacts are oxidised or dusty.
Fix: set **Tools -> PSRAM -> Disabled** in the Arduino IDE, then recompile and upload; reformat the card as FAT32; **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, and power up to retry; inserting and removing two or three times usually gets stable detection. Always power off before inserting or removing the card.

**Problem: the card mounts, but `found 0 wav`**
Cause: the files are not in the root directory, the extension is not `.wav`, or the file names contain non-English characters.
Fix: put all music in the outermost level of the card, not in a folder; confirm on a computer that the files really are WAV; rename them to plain English letters and digits.

**Problem: no sound at all, or nothing but hiss and stuttering**
Cause: the amplifier's three wires are wrong or there is no common ground; the WAV is not 16-bit; the card is too slow to supply 176KB/s.
Fix: check IO15 / IO16 / IO7 and GND; re-export as 16-bit PCM with Audacity; check whether `SD read` over serial is below 200KB/s, and if so switch to 16kHz mono.

Safety note: always power off before wiring; amplifier module VCC goes to 3.3V (3V3 on the left blue header); start at volume 30 rather than maxing it out immediately; power off before inserting or removing the TF card or the speaker wires.
