# Project 27: Voice Repeater

## Overview

This project brings a microphone, an SD card, and a speaker together: press BOOT to record 5 seconds of WAV onto the card and play it back automatically, with the focus on the timing problem where slow SD writes drop frames while I2S keeps streaming.

> <span style="color: rgb(255, 76, 65);">**Import the library this project needs**: this project uses `SD.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x10 (5 for microphone VCC/GND/SCK/WS/DIN and 5 for amplifier VCC/GND/BCK/WS/DATA; the TF card slot and speaker wires need none) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The **ICS microphone module** is an I2S digital microphone (used in project 15, "microphone volume measurement"); it does the analog-to-digital conversion internally and outputs a 0/1 data stream directly.
The **I2S amplifier module** turns digital audio back into sound (used in project 16, "speaker audio playback").
The **Micro SD/TF card** sits in the slot on the back of the board and holds the files (used in project 24, "music player", and project 25, "digital photo frame").
This project strings the three together into a complete "input -> storage -> output" loop, which is also the basic structure of every recording device.

![Img](../../media/board_tf_slot.png)

**ICS Microphone Module (KS6089)**

|Item|Specification|
| --- | --- |
| Type | I2S digital MEMS microphone (ICS-43432) |
| Pin | 5 pins: VCC / GND / SCK / WS / DIN |
|Power Supply| 5V |
| Interface | I2S digital output, 24 bit, omnidirectional |
| Specs | 65dBA signal-to-noise ratio, -26dBFS sensitivity |
| Common Uses | Recording, volume detection, speech recognition |

> Note: VCC goes to 3.3V (the 3V3 pin on the left blue header).

**I2S Audio Amplifier Module (KS6091)**

|Item|Specification|
| --- | --- |
| Type | I2S digital audio amplifier (NS4168, class D) |
| Pin | 5 pins: VCC / GND / BCK / WS / DATA |
| Power Supply | 3.3V (module range 3.0-5.5V) |
| Interface | I2S digital input, sample rate 8k-96kHz |
| Output | 2.5W (5V, 4 ohm); speaker terminals and a 3.5mm headphone jack |
| Common Uses | Audio playback, voice prompts, music playback |

**Micro SD/TF Card (69520048)**

|Item|Specification|
| --- | --- |
| Type | Micro SD (TF) card with SD adapter |
| Capacity | 2GB |
| Format | FAT32; audio as 16-bit PCM WAV |
|Interface| SPI / SDIO |
| Common Uses | Storing WAV music and BMP images |

> Note: this kit supplies a TF card that plugs straight into the slot on the back of the board; the socket is already soldered on and needs no extra wiring.

## How It Works

Recording and playback have three stages, each using different hardware resources:

**Stage one, recording (microphone -> memory)**: I2S0's receive channel takes in audio. The microphone outputs 32-bit data with the useful information in the high 16 bits, so the code shifts right with `raw[i] >> MIC_SHIFT` to compress it to 16 bits - without the shift, truncating to the low bits leaves nothing but noise and the sound becomes silence. The raw data also carries a DC offset (wobbling around about 12000), and storing it directly makes playback go "pop" and then hum continuously; the code tracks it with a moving average and subtracts it:

```
sDc += (s - sDc) >> 10; // slowly track the DC component
s -= sDc; // subtract the offset so the waveform centers on 0
```

**Stage two, storage (memory -> WAV on the SD card)**: 2 bytes per sample, so 5 seconds at 16kHz is 160000 bytes. Before writing, it "reserves" those 160KB at the end of the file (`f.seek(44 + PCM_BYTES - 1); f.write(0);`) and then seeks back to byte 44 to write - without the reservation the file system keeps allocating new clusters while writing, taking tens of milliseconds each time, and the I2S buffer overflows so the audio is cut short; with the reservation it becomes one steady continuous write. The 44-byte WAV header is written by hand and is a fixed format, so it is written once.

**Stage three, playback (SD card -> amplifier)**: 16-bit **mono** is expanded to **stereo** by writing the same sample value twice, once for each channel; `I2S_SLOT_MODE_STEREO` requires frame-based sending, and writing only mono misaligns left and right and sounds like fast-forward.

The three buses and their roles:

| Peripheral | Bus | Pin | Direction |
|---|---|---|---|
| Microphone | I2S0 RX | SCK=5, WS=4, SD=6 | Receive only |
| Speaker | I2S0 TX | SCK=15, WS=16, SD=7 | Transmit only |
| SD card (on-board TF slot) | SPI2 | SCK=37, MISO=36, MOSI=35, CS=39 | Read and write |

The microphone and speaker share the I2S0 controller, but on separate pins and at separate times: recording enables only RX, playback enables only TX, and `i2s.end()` releases it in between, so they do not clash.

![Img](../../media/diagram_27_record_flow.png)

## Wiring Guide

Power off the board first, and connect the three peripheral groups separately. Both the microphone and amplifier VCC go to 3V3 on the left blue header.

### Microphone (I2S Receive)

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| VCC |Left blue header (3V3)|Connect to 3.3V|
| GND |Left blue header (G)|Ground|
| SCK | Left blue header (silkscreen IO5, GPIO5) | Serial clock |
| WS | Left blue header (silkscreen IO4, GPIO4) | Channel select |
| DIN | Left blue header (silkscreen IO6, GPIO6) | Audio data into the board |

### Amplifier (I2S Transmit)

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| VCC |Left blue header (3V3)|Connect to 3.3V|
| GND |Left blue header (G)|Ground|
| BCK | Left blue header (silkscreen IO15, GPIO15) | Bit clock |
| WS | Left blue header (silkscreen IO16, GPIO16) | Channel select |
| DATA | Left blue header (silkscreen IO7, GPIO7) | Audio data |
| Speaker's two wires | Amplifier speaker terminals (SPK / + −) | Do not use the headphone jack |

### SD Card (On-Board TF Slot)

The back of the board has its own TF card slot, with SCK=37, MISO=36, MOSI=35, and CS=39 already wired to SPI2 in hardware, and power and ground already connected. Just insert a FAT32-formatted TF card into the back slot - **no external module and no jumper wires needed**. Note that 35/36/37 are shared with eight-line PSRAM, so in the Arduino IDE set **Tools -> PSRAM -> Disabled**.

The two external pin groups are completely separate: microphone on 5/4/6 and amplifier on 15/16/7; the SD card's 37/36/35/39 are already connected inside the on-board socket and need no external wiring. **The microphone's SCK and the amplifier's BCK must never share a wire** - although both are called clocks, they belong to different directions, and joining them interferes with each other, which shows up as recording that is all noise.

![Img](../../media/fritzing_27_speaker_mic.png)

> Wiring note: connect both the microphone's and amplifier's VCC to 3V3 (left blue header), GND to G; connect mic SCK / WS / SD to IO5 / IO4 / IO6 in order, and amp BCK / WS / DATA to IO15 / IO16 / IO7 in order.

All three wiring groups are shown in one figure for easier checking: mic SCK5/WS4/SD6, amp BCK15/WS16/DATA7, and the TF card uses the onboard SPI2 slot; the three groups share no clock pins.

![Img](../../media/diagram_27_wiring_nospeaker.png)

## Example Code

This program automatically records 5 seconds at power-up and plays it back, then records another segment each time BOOT is pressed. Without an SD card it falls back to "record into internal RAM and play from there".

```cpp
/*
 * Filename    : Project27_Voice_Repeater
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include "ESP_I2S.h"
#include "FS.h"
#include "SD.h"
#include "SPI.h"
#include "esp_heap_caps.h"

// ================= SD (SPI) pins =================
static const int SD_SPI_SCK  = 37;
static const int SD_SPI_MISO = 36;
static const int SD_SPI_MOSI = 35;
static const int SD_SPI_CS   = 39;

// Mount retries: 1 MHz is the most reliable; no speed increase after success
static const uint32_t SD_FREQS[] = {1000000, 4000000, 10000000};

// ================= I2S pins =================
static const int PIN_MIC_SCK = 5;
static const int PIN_MIC_WS  = 4;
static const int PIN_MIC_SD  = 6; // -> DIN of ESP_I2S

static const int PIN_SPK_SCK = 15;
static const int PIN_SPK_WS  = 16;
static const int PIN_SPK_SD  = 7; // -> DOUT of ESP_I2S

static const int PIN_BOOT = 0; // Press BOOT to record again

// ================= Audio parameters =================
static const uint32_t SAMPLE_RATE = 16000;
static const uint32_t REC_SECONDS = 5;
static const size_t   SAMPLE_CNT  = SAMPLE_RATE * REC_SECONDS; // 80000
static const size_t   PCM_BYTES   = SAMPLE_CNT * 2; // 160000
static const int      MIC_SHIFT   = 16; // 32bit slot -> 16bit

static const char *REC_DIR = "/recordings";

I2SClass i2s;
static bool     sdReady = false;
static uint32_t sdFreq  = 0;
static char     gLastPath[64] = "";
static int16_t *pcmBuf  = nullptr; // Temporary buffer when no SD card is available
static int32_t  sDc     = 0; // First-order DC offset tracking

// ================= WAV header =================
static void writeWavHeader(File &f, uint32_t dataBytes) {
  const uint16_t ch = 1, bits = 16;
  uint32_t byteRate   = SAMPLE_RATE * ch * bits / 8;
  uint16_t blockAlign = ch * bits / 8;
  uint32_t chunkSize  = 36 + dataBytes;
  uint32_t fmtSize    = 16;
  uint16_t pcm        = 1;

  uint8_t h[44];
  memcpy(h + 0, "RIFF", 4);
  memcpy(h + 4, &chunkSize, 4);
  memcpy(h + 8, "WAVEfmt ", 8);
  memcpy(h + 16, &fmtSize, 4);
  memcpy(h + 20, &pcm, 2);
  memcpy(h + 22, &ch, 2);
  memcpy(h + 24, &SAMPLE_RATE, 4);
  memcpy(h + 28, &byteRate, 4);
  memcpy(h + 32, &blockAlign, 2);
  memcpy(h + 34, &bits, 2);
  memcpy(h + 36, "data", 4);
  memcpy(h + 40, &dataBytes, 4);
  f.write(h, 44);
}

// ================= SD mount (SPI, retry at multiple frequencies) =================
bool mountSD() {
  SPI.begin(SD_SPI_SCK, SD_SPI_MISO, SD_SPI_MOSI, SD_SPI_CS);

  for (size_t i = 0; i < sizeof(SD_FREQS) / sizeof(SD_FREQS[0]); i++) {
    if (SD.begin(SD_SPI_CS, SPI, SD_FREQS[i])) {
      sdFreq = SD_FREQS[i];
      if (SD.cardType() == CARD_NONE) {
        SD.end();
        return false;
      }
      if (!SD.exists(REC_DIR)) SD.mkdir(REC_DIR);
      Serial.println("SD mounted");
      return true;
    }
    SD.end();
    delay(150);
  }
  Serial.println("No SD card (check the TF card is FAT32 and fully seated)");
  return false;
}

// Find the largest REC_xxxx number under /recordings and return the next one
int nextRecordIndex() {
  int maxIdx = 0;
  File dir = SD.open(REC_DIR);
  if (!dir) return 1;

  File f = dir.openNextFile();
  while (f) {
    const char *full = f.name();
    const char *base = strrchr(full, '/');
    base = base ? base + 1 : full;
    int idx = 0;
    if (sscanf(base, "REC_%d", &idx) == 1 && idx > maxIdx) maxIdx = idx;
    f.close();
    f = dir.openNextFile();
  }
  dir.close();
  return maxIdx + 1;
}

// ================= Read one chunk from the microphone (convert to 16-bit) =================
static size_t readMicChunk(int16_t *dst, size_t maxSamples) {
  static int32_t raw[512];
  if (maxSamples > 512) maxSamples = 512;

  size_t n = i2s.readBytes((char *)raw, maxSamples * 4);
  size_t cnt = n / 4;
  for (size_t i = 0; i < cnt; i++) {
    int32_t s = raw[i] >> MIC_SHIFT;
    sDc += (s - sDc) >> 10; // Remove DC offset
    s -= sDc;
    if (s > 32767)  s = 32767;
    if (s < -32768) s = -32768;
    dst[i] = (int16_t)s;
  }
  return cnt;
}

bool micBegin() {
  i2s.setPins(PIN_MIC_SCK, PIN_MIC_WS, -1, PIN_MIC_SD); // RX: din only
  if (!i2s.begin(I2S_MODE_STD, SAMPLE_RATE, I2S_DATA_BIT_WIDTH_32BIT,
                 I2S_SLOT_MODE_MONO, I2S_STD_SLOT_LEFT)) {
    Serial.println("Mic I2S init failed");
    return false;
  }
  sDc = 0;
  return true;
}

bool spkBegin() {
  i2s.setPins(PIN_SPK_SCK, PIN_SPK_WS, PIN_SPK_SD); // TX: dout only
  if (!i2s.begin(I2S_MODE_STD, SAMPLE_RATE, I2S_DATA_BIT_WIDTH_16BIT,
                 I2S_SLOT_MODE_STEREO, I2S_STD_SLOT_BOTH)) {
    Serial.println("Speaker I2S init failed");
    return false;
  }
  return true;
}

// ================= Record: stream to SD =================
bool recordToSD() {
  snprintf(gLastPath, sizeof(gLastPath), "%s/REC_%04d.WAV", REC_DIR, nextRecordIndex());

  if (!micBegin()) return false;

  File f = SD.open(gLastPath, FILE_WRITE);
  if (!f) {
    Serial.printf("Failed to create file: %s\n", gLastPath);
    i2s.end();
    return false;
  }

  writeWavHeader(f, PCM_BYTES);

  // Preallocate 5 seconds of space: avoids cluster allocation during writes interrupting I2S, reducing dropped frames
  f.seek(44 + PCM_BYTES - 1);
  f.write((uint8_t)0);
  f.seek(44);

  int16_t tmp[256];
  size_t written = 0;
  int    failCnt = 0;

  while (written < PCM_BYTES) {
    size_t cnt = readMicChunk(tmp, 256);
    if (cnt == 0) continue;

    size_t bytes = cnt * 2;
    if (written + bytes > PCM_BYTES) bytes = PCM_BYTES - written;
    if (f.write((uint8_t *)tmp, bytes) != bytes) {
      if (++failCnt > 8) { Serial.println("Repeated SD write failures, aborting"); break; }
    } else {
      failCnt = 0;
    }
    written += bytes;
  }

  f.flush();
  f.close();
  i2s.end();
  Serial.printf("Saved %s\n", gLastPath);
  return written > 0;
}

// ================= Record: fall back to internal RAM when no SD =================
bool recordToRam() {
  if (!pcmBuf) return false;
  if (!micBegin()) return false;

  int16_t tmp[256];
  size_t written = 0;
  while (written < PCM_BYTES) {
    size_t cnt = readMicChunk(tmp, 256);
    if (cnt == 0) continue;
    size_t bytes = cnt * 2;
    if (written + bytes > PCM_BYTES) bytes = PCM_BYTES - written;
    memcpy((uint8_t *)pcmBuf + written, tmp, bytes);
    written += bytes;
  }
  i2s.end();
  Serial.println("Saved to RAM");
  return true;
}

// ================= Playback =================
// 16-bit mono -> L/R stereo for the amplifier
static void writeMonoToSpk(const int16_t *src, size_t n) {
  static int16_t out[1024];
  while (n > 0) {
    size_t cnt = n > 512 ? 512 : n;
    for (size_t k = 0; k < cnt; k++) {
      out[2 * k]     = src[k];
      out[2 * k + 1] = src[k];
    }
    i2s.write((uint8_t *)out, cnt * 4);
    src += cnt;
    n   -= cnt;
  }
}

bool playFromSD() {
  File f = SD.open(gLastPath);
  if (!f) { Serial.printf("Open failed: %s\n", gLastPath); return false; }
  f.seek(44); // Skip the WAV header

  if (!spkBegin()) { f.close(); return false; }

  int16_t buf[512];
  while (f.available()) {
    size_t n = f.read((uint8_t *)buf, sizeof(buf)) / 2;
    if (n == 0) break;
    writeMonoToSpk(buf, n);
  }
  i2s.end();
  f.close();
  return true;
}

bool playFromRam() {
  if (!pcmBuf || !spkBegin()) return false;
  writeMonoToSpk(pcmBuf, SAMPLE_CNT);
  i2s.end();
  return true;
}

// ================= Main flow =================
void doRecordAndPlay() {
  Serial.printf("Recording %u s @ %u Hz ...\n", (unsigned)REC_SECONDS, (unsigned)SAMPLE_RATE);
  if (sdReady) {
    if (recordToSD()) {
      Serial.println("Playing back ...");
      if (playFromSD()) Serial.println("Playback done.");
    }
  } else {
    if (recordToRam()) {
      Serial.println("Playing back ...");
      if (playFromRam()) Serial.println("Playback done.");
    }
  }
  Serial.println("Done. Press BOOT to record again.");
}

void setup() {
  Serial.begin(115200);
  delay(800); // Wait for USB serial to stabilize
  pinMode(PIN_BOOT, INPUT_PULLUP);

  sdReady = mountSD();

  if (!sdReady) {
    Serial.println("Recording to internal RAM (nothing kept on the card)");
    pcmBuf = (int16_t *)heap_caps_malloc(PCM_BYTES, MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT);
    if (!pcmBuf) {
      Serial.printf("RAM allocation failed, free heap = %u bytes\n",
                    (unsigned)heap_caps_get_free_size(MALLOC_CAP_INTERNAL));
      while (true) delay(1000);
    }
  }

  doRecordAndPlay();
}

void loop() {
  if (digitalRead(PIN_BOOT) == LOW) {
    delay(30); // Debounce
    if (digitalRead(PIN_BOOT) == LOW) {
      doRecordAndPlay();
      while (digitalRead(PIN_BOOT) == LOW) delay(10);
    }
  }
  delay(20);
}
```

## Code Explanation

This program chains recording, saving to the card, and playback into one pipeline. Let us go through it block by block:

**1. Converting 32 bits to 16 (readMicChunk function)**

```cpp
    int32_t s = raw[i] >> MIC_SHIFT;
    sDc += (s - sDc) >> 10; // Remove DC offset
    s -= sDc;
```

*   `raw[i] >> 16`: the I2S microphone outputs one frame of 32 bits, but the useful data is in the high 16 bits and the low bits are padding. Using it as 16 bits without shifting gives noise close to 0.
*   `sDc += (s - sDc) >> 10`: this is a first-order low-pass filter that tracks the signal's "average level" very slowly. `>> 10` is a division by 1024, giving a time constant of about 1000 samples (about 64ms at 16kHz), far slower than the audio waveform, so it follows the DC offset rather than the sound itself.
*   `s -= sDc`: only after subtracting the offset does the waveform swing around 0; otherwise playback has a low-frequency "pop".

**2. Reserving file space (recordToSD function)**

```cpp
  f.seek(44 + PCM_BYTES - 1);
  f.write((uint8_t)0);
  f.seek(44);
```

*   First write one byte at the end of the file to "stretch" it to 160KB, forcing the file system to allocate all the clusters in one go; then seek back to byte 44 (after the WAV header) and start the real write.
*   Without those three lines, cluster allocation keeps triggering during the write, each taking tens of milliseconds, and once the I2S buffer overflows frames are dropped - the recording then has a regular "clicking" sound that many people blame on a faulty microphone.
*   Note that the byte written at the end during reservation is later overwritten, and the final file length is exactly 44 + 160000.

**3. Retrying failed card writes (recordToSD function)**

```cpp
    if (f.write((uint8_t *)tmp, bytes) != bytes) {
      if (++failCnt > 8) { Serial.println("Repeated SD write failures, aborting"); break; }
    } else {
      failCnt = 0;
    }
```

*   An SD card occasionally fails one write (usually internal garbage collection), and a single failure does no harm overall, so a counter tolerates 8 of them.
*   Every successful write clears the count, so "occasional failures" do not accumulate.
*   If all 8 in a row fail, the card really has a problem (poor contact, faulty card), and recording stops to avoid an endless loop.

**4. Expanding mono to stereo (writeMonoToSpk function)**

```cpp
    for (size_t k = 0; k < cnt; k++) {
      out[2 * k]     = src[k];
      out[2 * k + 1] = src[k];
    }
```

*   During playback I2S is configured as **stereo** (`I2S_SLOT_MODE_STEREO`), 4 bytes per frame. Recording is mono, so each sample must be written twice.
*   Processing in batches (512 samples each time) keeps the temporary array on the stack small; handling the whole segment at once would overflow the stack.

**5. RAM fallback (recordToRam function)**

```cpp
    pcmBuf = (int16_t *)heap_caps_malloc(PCM_BYTES, MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT);
```

*   `heap_caps_malloc(..., MALLOC_CAP_INTERNAL)` forces allocation from **internal RAM**, because I2S DMA can only access internal RAM and allocating from PSRAM fails outright.
*   160KB of internal RAM is just enough on an ESP32-S3 with PSRAM disabled (about 300KB available), but after one segment no second one can be recorded - and the file is never on the card, so it disappears when power is cut. This is only the fallback for "still able to do the project when the card misbehaves".

## Experiment Steps

1. Power off, connect the microphone and amplifier per the wiring table (two external groups), connect the speaker to the amplifier's speaker terminals, and insert the TF card into the slot on the back of the board.
2. Prepare a FAT32-formatted TF card and insert it into the back slot (you should hear a click when it seats).
3. Open the program in the Arduino IDE and set **Tools -> PSRAM -> Disabled**, **Partition Scheme -> Huge APP**, and **Flash Size -> 4MB**.
4. Upload, then open the serial monitor (115200).
5. At power-up the program records 5 seconds automatically (announced over serial) and plays it back when done.
6. Say something or clap in front of the microphone and you will hear your own voice on playback.
7. Press BOOT once to record another segment, and watch the file name go from `REC_0001.WAV` to `REC_0002.WAV`.
8. Put the card in a computer and check that the WAV files in the `/recordings` directory play normally.

## Expected Results

After power-up the serial port first prints the ESP32 boot log (from `ESP-ROM:esp32s3-20210327` to `entry 0x403c88b8`), then the status lines:

```
SD mounted
Recording 5 s @ 16000 Hz ...
Saved /recordings/REC_0038.WAV
Playing back ...
Playback done.
Done. Press BOOT to record again.
```

Once you see `Recording`, say something or clap in front of the microphone, and about 5 seconds later the speaker plays back what was just recorded.
Press BOOT and the serial port repeats the same lines with the file name incrementing; the flow is "button -> record -> save -> play", with nothing to do in between.
Put the card in a computer and the `recordings` folder holds several WAV files of about 160KB each, all playing normally when double-clicked.

Serial Output:
![Img](../../media/arduino_serial-27.png)

## FAQ and Safety Tips

**Problem: the recording is all hiss and the voice cannot be made out**
Cause: the microphone's SCK and WS are reversed, or the 32-bit data is not shifted right.
Fix: first confirm the microphone is on IO5 (SCK), IO4 (WS), and IO6 (DIN) - swapping SCK and WS gives no sound at all. If the wiring is right and there is still noise, check whether `MIC_SHIFT` in the code is 16.

**Problem: playback has regular "clicking" breaks**
Cause: the card write cannot keep up, or space was not reserved.
Fix: confirm the code still contains the three lines `f.seek(44 + PCM_BYTES - 1); f.write((uint8_t)0); f.seek(44);`; try a genuine Class 10 card; the mount retry array is `{1000000, 4000000, 10000000}`, so the code tries from 1MHz upward and stops at the first success, and 1MHz is the most reliable.

**Problem: the card will not mount (falls back to RAM mode), or is not detected and works only sometimes**
Cause: PSRAM not disabled, the card not seated or not FAT32, or oxidised, dusty contacts not pushed all the way in.
Fix: confirm PSRAM = Disabled; the card must be FAT32; push the card firmly into the back slot (the on-board pins 37/36/35/39 are fixed and need no wiring); **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, and power up to retry; inserting and removing two or three times usually gets stable detection. In RAM mode the program can still record and play, but files are not saved. Always power off before inserting or removing the card.

**Safety note**: always power off before wiring and before inserting or removing the TF card from the back slot; do not reverse the microphone or amplifier VCC; do not shout into the microphone while recording, as that clips the waveform and distorts it; do not use headphones at high volume for long periods, to protect your hearing; confirm no write is in progress before removing the TF card from the back slot (no new save message on the serial port).
