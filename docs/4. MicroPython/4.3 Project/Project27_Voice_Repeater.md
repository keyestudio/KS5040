# Project 27: Voice Repeater

## Overview

Use an ESP32S3 Pro with an I2S microphone, onboard TF card slot, and speaker to record five seconds on power-up and play it back, mastering dual I2S channels and WAV storage.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |
| Jumper wires male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG, BL, eco-friendly ×10 (mic VCC/GND/SCK/WS/SD = 5 wires + amp VCC/GND/BCK/WS/DATA = 5 wires; TF slot and speaker wires are not counted) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The I2S microphone outputs digital audio over three wires (SCK, WS, SD), and the board reads the data in according to the sampling clock using I2S receive mode.

The I2S speaker uses another three wires; the board sends PCM data out at the same sample rate and the amplifier drives the speaker to reproduce the sound. Recording and playback use two separate I2S channels that do not interfere with each other.

The SD card is used to store recordings long-term. The program packages 5 seconds of PCM data into a standard WAV file (16-bit, mono). When the SD card mounts successfully, the sample rate is **16kHz** (same as Arduino, and the rate the speaker amplifier prefers); recordings are written directly to `/sd/recordings/REC_0001.WAV`, with the number automatically incrementing each time. Only when the SD mount fails and it falls back to in-memory recording does the rate drop to **8kHz** — because the firmware with PSRAM disabled (NO_PSRAM.bin) cannot hold 160KB of 16kHz data in memory; such fallback recordings stay only in memory for playback and are **not** written to `/sd/recordings/`.

![Img](../../media/board_tf_slot.png)

## How It Works

On power-up the program first mounts the SD card and immediately does one record/play cycle; after that, pressing the BOOT button (GPIO0) triggers a new recording: the I2S microphone samples at 16kHz for 5 seconds, producing about 160KB of PCM data, which is DC-offset removed and given modest digital gain before being written to a WAV file. Immediately after recording it reads the file back and plays it through the I2S speaker. If the SD card fails to mount, PCM is temporarily stored in memory and played back directly, so the function is uninterrupted.

![Img](../../media/diagram_27_record_flow.png)

## Wiring Guide

With power off, wire two groups: the microphone to one I2S channel and the amplifier to the other; insert the SD card in the back slot of the board (SPI2 is already wired internally). Connect the speaker only to the amplifier's speaker terminals. Connect according to the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Mic SCK / WS / SD | IO5 / IO4 / IO6 | I2S receive channel |
| Amp BCK / WS / DATA | IO15 / IO16 / IO7 | I2S transmit channel |
| SD SCK / MISO / MOSI / CS | IO37 / IO36 / IO35 / IO39 | Onboard TF slot (SPI2, wired internally) |
| BOOT button | IO0 | Press to trigger recording |
| Mic VCC / GND | Left blue header (3V3) / G | Mic VCC to 3.3V |
| Amp VCC / GND | Left blue header (3V3) / G | Amp VCC to 3.3V (TF slot power is internal, no wiring needed) |
| Speaker's two wires | Amplifier speaker terminals (SPK / + −) | Do not use the headphone jack |

![Img](../../media/fritzing_27_speaker_mic.png)

> Wiring note: connect both the microphone's and amplifier's VCC to 3V3 (left blue header), GND to G; connect mic SCK / WS / SD to IO5 / IO4 / IO6 in order, and amp BCK / WS / DATA to IO15 / IO16 / IO7 in order.

All three wiring groups are shown in one figure for easier checking: mic SCK5/WS4/SD6, amp BCK15/WS16/DATA7, and the TF card uses the onboard SPI2 slot; the three groups share no clock pins.

![Img](../../media/diagram_27_wiring_nospeaker.png)

**Prerequisites**: the `sdcard` library is frozen into the firmware and needs no upload; format the SD card as FAT32; flash `NO_PSRAM.bin` (the SD card uses IO35–37, shared with OPI PSRAM, so PSRAM must be disabled or the pins conflict and the card will not mount).

## Example Code

This code records and plays once on power-up, then uses the BOOT button to trigger a new recording, storing PCM as WAV and playing it back through the I2S speaker.

```python
# Filename    : Project27_Voice_Repeater
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import os
import time
import struct
from machine import Pin, SPI, I2S
import sdcard

SD_SCK, SD_MISO, SD_MOSI, SD_CS = 37, 36, 35, 39
MIC_SCK, MIC_WS, MIC_SD = 5, 4, 6
SPK_SCK, SPK_WS, SPK_SD = 15, 16, 7

REC_SECONDS = 5
MIC_SHIFT = 16          # 32-bit slot -> 16-bit sample
MIC_GAIN_SHIFT = 1      # << 1 = 2x digital gain. 0 = no boost, 2 = 4x.
                        # INMP441 pinhole mics record speech around -55 dBFS, so
                        # a little lift keeps the level out of the hiss floor.
DC_SHIFT = 10           # DC tracker time constant (1024 samples ~ 64 ms).
                        # Same value as the Arduino sketch. A much shorter
                        # constant turns into an 80 Hz high-pass, which eats the
                        # speech fundamental and adds a floor of "shhh" noise;
                        # 1024 removes the true DC offset only.
DENOISE = True          # 2-point moving average on the mic stream.
                        # Its frequency response is cos(pi*f/fs), which is a
                        # genuine ZERO at Nyquist: exactly where the "shhh" of an
                        # INMP441 sits (self-noise plus aliased switching noise
                        # folding down, worst at 8 kHz where Nyquist is only
                        # 4 kHz). Speech lives at 300-3000 Hz, so the loss is
                        # small. Set False to hear the raw microphone.

BOOT = Pin(0, Pin.IN, Pin.PULL_UP)

# ---------- SD card ----------
# Pin()/SPI() constructors also raise ValueError on invalid pins, so they must
# live inside the try. Two attempts with a short delay handle slow cards; a
# single "timeout waiting for response" is often just a start-up race.
sd_ready = False
for attempt in range(2):
    try:
        sd_spi = SPI(2, baudrate=5000000, sck=Pin(SD_SCK),
                     miso=Pin(SD_MISO), mosi=Pin(SD_MOSI))
        time.sleep_ms(200)   # let the card settle before the first command
        sd = sdcard.SDCard(sd_spi, Pin(SD_CS))
        os.mount(sd, '/sd')
        sd_ready = True
        try:
            os.mkdir('/sd/recordings')
        except OSError:
            pass
        print('SD mounted')
        break
    except Exception as e:
        print('SD attempt %d failed: %s' % (attempt + 1, e))
        time.sleep_ms(200)

if not sd_ready:
    print('Using RAM fallback (no SD card).')
    print('  Hint: "Invalid pin" -> flash NO_PSRAM.bin (OPI PSRAM off) '
          'so GPIO 35/36/37 become usable.')
    print('  Hint: "timeout" -> check the TF card is FAT32 and seated.')

# With SD the PCM streams straight to a file, so keep Arduino's 16 kHz (the
# KS6091 amp expects >= 8 kHz and is happiest at 16 kHz). Only the RAM fallback
# needs 8 kHz: 16 kHz x 5 s x 2 = 160 KB cannot fit the NO_PSRAM.bin heap.
SAMPLE_RATE = 16000 if sd_ready else 8000
SAMPLE_CNT = SAMPLE_RATE * REC_SECONDS
PCM_BYTES = SAMPLE_CNT * 2


def wav_header(data_bytes):
    """Build a 44-byte 16-bit mono WAV header."""
    h = bytearray(44)
    h[0:4] = b'RIFF'
    struct.pack_into('<I', h, 4, 36 + data_bytes)
    h[8:12] = b'WAVE'
    h[12:16] = b'fmt '
    struct.pack_into('<I', h, 16, 16)
    struct.pack_into('<H', h, 20, 1)          # PCM
    struct.pack_into('<H', h, 22, 1)          # mono
    struct.pack_into('<I', h, 24, SAMPLE_RATE)
    struct.pack_into('<I', h, 28, SAMPLE_RATE * 2)
    struct.pack_into('<H', h, 32, 2)          # block align
    struct.pack_into('<H', h, 34, 16)         # bits
    h[36:40] = b'data'
    struct.pack_into('<I', h, 40, data_bytes)
    return h


def record():
    """Record 5 s to a WAV file on SD (or RAM fallback). Returns (path, ram, ram_len)."""
    mic = I2S(1, sck=Pin(MIC_SCK), ws=Pin(MIC_WS), sd=Pin(MIC_SD),
              mode=I2S.RX, bits=32, format=I2S.MONO,
              rate=SAMPLE_RATE, ibuf=16384)

    path = None
    f = None
    if sd_ready:
        try:
            names = [n for n in os.listdir('/sd/recordings') if n.startswith('REC_')]
            idx = len(names) + 1
            path = '/sd/recordings/REC_%04d.WAV' % idx
            f = open(path, 'wb')
            f.write(wav_header(PCM_BYTES))
            # Preallocate the whole clip (same fix as Arduino): seek to the end
            # and write one byte so FAT allocates all clusters up front. Without
            # this, cluster allocation during recording stalls I2S, drops frames
            # and the playback sounds choppy.
            f.seek(44 + PCM_BYTES - 1)
            f.write(b'\0')
            f.seek(44)
        except OSError as e:
            print('file create failed:', e)
            path = None
            f = None

    # Pre-allocate once: bytearray.extend() would request ~2x contiguous memory
    # while growing and raise MemoryError on NO_PSRAM.bin.
    ram = None
    ram_len = 0
    if not sd_ready:
        try:
            ram = bytearray(PCM_BYTES)
        except MemoryError:
            print('Not enough RAM - insert a FAT32 TF card to record.')
            mic.deinit()
            return None, None, 0

    # Reusable buffers: unpack_from/pack_into avoid a temp bytearray per sample.
    # The pure-Python per-sample loop must stay lean to keep up with the live
    # stream; a slow loop overflows the I2S DMA buffer and drops samples.
    buf = bytearray(8192)
    out = bytearray(8192)
    remaining = PCM_BYTES
    dc = 0
    prev = 0                 # previous raw sample, for the 2-point average
    stall = 0
    print('Recording %d s @ %d Hz ...' % (REC_SECONDS, SAMPLE_RATE))
    while remaining > 0:
        got = mic.readinto(buf)
        if got == 0:
            # A disconnected/wrong microphone otherwise spins here forever.
            stall += 1
            if stall > 200:
                print('microphone read timeout - check SCK=5 WS=4 SD=6')
                break
            time.sleep_ms(5)
            continue
        stall = 0
        nsamp = got // 4
        used = 0
        for i in range(nsamp):
            raw = struct.unpack_from('<i', buf, i * 4)[0] >> MIC_SHIFT
            dc += (raw - dc) >> DC_SHIFT        # slow DC tracker (Arduino value)
            x = (raw - dc) << MIC_GAIN_SHIFT    # digital gain
            if DENOISE:
                v = (x + prev) >> 1             # 2-point average, zero at Nyquist
                prev = x
            else:
                v = x
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            struct.pack_into('<h', out, used, v)
            used += 2
        if used > remaining:
            used = remaining
        if f is not None:
            f.write(out[:used])
        elif ram is not None:
            ram[ram_len:ram_len + used] = out[:used]
            ram_len += used
        remaining -= used
    mic.deinit()
    if f is not None:
        f.close()
        print('saved', path)
    return path, ram, ram_len


def write_stereo(audio, data):
    """Expand 16-bit mono PCM to left/right pairs (Arduino I2S is stereo)."""
    n = len(data) // 2
    out = bytearray(n * 4)
    j = 0
    for i in range(n):
        a = data[2 * i]
        b = data[2 * i + 1]
        out[j] = a
        out[j + 1] = b
        out[j + 2] = a
        out[j + 3] = b
        j += 4
    audio.write(out)


def play_file(path):
    """Stream a WAV file from SD to the I2S speaker."""
    f = open(path, 'rb')
    header = f.read(44)
    if len(header) < 44 or header[:4] != b'RIFF':
        f.close()
        return
    rate = struct.unpack_from('<I', header, 24)[0]
    print('Playing WAV @ %d Hz ...' % rate)
    # ibuf holds four stereo blocks: write() can run ahead of the DAC and absorb
    # the SD read + Python expand time between blocks. With a one-block buffer
    # the DAC drains it before the next write is ready, so the I2S stream
    # starves between blocks and the playback sounds choppy.
    audio = I2S(0, sck=Pin(SPK_SCK), ws=Pin(SPK_WS), sd=Pin(SPK_SD),
                mode=I2S.TX, bits=16, format=I2S.STEREO,
                rate=rate, ibuf=32768)
    buf = bytearray(4096)          # 4096 mono bytes -> 8192 stereo per block
    blocks = 0
    print('  I2S writing started (~5 s to play, please wait)')
    while True:
        data = f.read(4096)        # FileIO.read() is more portable than readinto()
        if not data:
            break
        write_stereo(audio, data)
        blocks += 1
        if blocks % 8 == 0:
            print('  ... %d blocks written' % blocks)
    print('  playback done, %d blocks' % blocks)
    audio.deinit()
    f.close()


def play_ram(pcm, length):
    """Play back length bytes of PCM bytes held in RAM."""
    print('Playing RAM @ %d Hz ...' % SAMPLE_RATE)
    audio = I2S(0, sck=Pin(SPK_SCK), ws=Pin(SPK_WS), sd=Pin(SPK_SD),
                mode=I2S.TX, bits=16, format=I2S.STEREO,
                rate=SAMPLE_RATE, ibuf=32768)
    buf = bytearray(4096)          # 4096 mono bytes -> 8192 stereo per block
    blocks = 0
    print('  I2S writing started (~5 s to play, please wait)')
    for off in range(0, length, len(buf)):
        chunk = pcm[off:off + len(buf)]
        write_stereo(audio, chunk)
        blocks += 1
        if blocks % 8 == 0:
            print('  ... %d blocks written' % blocks)
    print('  playback done, %d blocks' % blocks)
    audio.deinit()


# Power-on record/play, same as Arduino setup(): it records once automatically,
# then BOOT starts another 5-second recording.
print("Power-on record/play ...")
try:
    _path, _ram, _ram_len = record()
    if _path is not None:
        play_file(_path)
    elif _ram is not None:
        play_ram(_ram, _ram_len)
except Exception as e:
    print('Power-on record/play failed:', e)
print("Press BOOT to record again.")

last_boot = 1
while True:
    boot = BOOT.value()
    if boot == 0 and last_boot == 1:
        try:
            path, ram, ram_len = record()
            print('Playing back ...')
            if path is not None:
                play_file(path)
            elif ram is not None:
                play_ram(ram, ram_len)
        except Exception as e:
            print('Record/play failed:', e)
        print('Done. Press BOOT to record again.')
        time.sleep(0.5)
    last_boot = boot
    time.sleep(0.05)
```

## Code Explanation

**1. Dual I2S channels**

```python
    mic = I2S(1, sck=Pin(MIC_SCK), ws=Pin(MIC_WS), sd=Pin(MIC_SD),
              mode=I2S.RX, bits=32, format=I2S.MONO,
              rate=SAMPLE_RATE, ibuf=16384)
```

```python
    audio = I2S(0, sck=Pin(SPK_SCK), ws=Pin(SPK_WS), sd=Pin(SPK_SD),
                mode=I2S.TX, bits=16, format=I2S.STEREO,
                rate=rate, ibuf=32768)
```

*   Microphone **I2S(1) RX**, speaker **I2S(0) TX**, two independent groups — do not share the same numbers.
*   The speaker is configured for **two channels**; `write_stereo()` writes each sample twice.
*   `ibuf=32768` holds 4 blocks, hiding the time spent on expansion and card reads; otherwise playback stutters.

**2. Remove DC offset, reduce noise, and write WAV**

```python
        for i in range(nsamp):
            raw = struct.unpack_from('<i', buf, i * 4)[0] >> MIC_SHIFT
            dc += (raw - dc) >> DC_SHIFT        # slow DC tracker (Arduino value)
            x = (raw - dc) << MIC_GAIN_SHIFT    # digital gain
            if DENOISE:
                v = (x + prev) >> 1             # 2-point average, zero at Nyquist
                prev = x
            else:
                v = x
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            struct.pack_into('<h', out, used, v)
            used += 2
```

*   The signal carries DC; playing directly produces a "pop"; a first-order low-pass estimates `dc` which is then subtracted.
*   `DC_SHIFT = 10` means 1024 samples (about 64ms); too small will remove the speech fundamental.
*   `DENOISE` places a zero at Nyquist to suppress background noise; `seek` before writing reserves space to avoid dropping frames.

**3. Sample-rate selection and automatic record/play on power-up**

```python
print("Power-on record/play ...")
_path, _ram, _ram_len = record()
if _path is not None:
    play_file(_path)
elif _ram is not None:
    play_ram(_ram, _ram_len)
print("Press BOOT to record again.")
```

*   **16kHz** with a card inserted, **8kHz** for memory fallback — it still works without a card.
*   Record and play once on power-up, then a BOOT falling edge triggers a new round; holding the button does not repeat.
*   The serial port prints `Playing`, `I2S writing started`, `playback done` — whichever step it stops at indicates the type of problem.

## Experiment Steps

1. First follow the prerequisites to prepare a FAT32 card and flash `NO_PSRAM.bin` (the `sdcard` library is built in and needs no upload).
2. With power off, connect the microphone and speaker (two I2S groups) according to the wiring table, confirming pins are not mixed; insert the TF card in the board's back slot.
3. Copy the code into Thonny, upload and run, and open the serial area.
4. After power-on the program automatically records and plays: the serial port first prints the SD mount result (`SD mounted` or `SD attempt ... failed` + `Using RAM fallback`), then `Power-on record/play ...`, then `Recording 5 s @ 16000 Hz ...` (with SD) or `@ 8000 Hz ...` (memory fallback).
5. After 5 seconds of recording, you immediately hear the just-recorded sound from the speaker; thereafter each press of the BOOT button records and plays another segment, with file numbers incrementing automatically.

## Expected Results

After power-on, the serial port prints `MPY: soft reboot`, `SD mounted`, `Power-on record/play ...`, then `Recording 5 s @ 16000 Hz ...` — speak into the microphone at this point. After 5 seconds it shows `saved /sd/recordings/REC_0033.WAV`, then prints `Playing WAV @ 16000 Hz ...` and line by line `... 8 blocks written` up to `... 40 blocks written`, and finally `playback done, 40 blocks`, playing your recorded sound back through the speaker as it was. Thereafter each BOOT press records another segment with incrementing file names. If the SD card is not inserted properly or is not FAT32, the program falls back to in-memory recording: you still hear playback, but it is not saved after power-off — this is normal behaviour without an SD card.

Serial Output:
![Img](../../media/mp_serial-27.png)

## FAQ and Safety Tips

**Problem: card fails to mount, or is not recognised intermittently**
Cause: card not fully inserted, not FAT32, or oxidized gold contacts.
Solution: insert the card firmly into the back slot (SPI2's 37/36/35/39 are fixed onboard wiring); reformat the card to FAT32; **first disconnect power, remove the card from the back slot, gently wipe the gold contacts with an eraser, then reinsert it and press it fully in**, then power on and retry; two or three reinsertions usually make recognition stable. When mounting fails, the program automatically uses memory playback, so the experience is unaffected. Always disconnect power before inserting or removing the card.

**Problem: playback is only noise or crackling, or there is constant hiss**
Cause: first distinguish the path — with a card it is **16kHz**, memory fallback is **8kHz** with a Nyquist of only 4kHz and naturally heavy aliasing noise, so it is unfair to judge quality there. Three main causes: ① DC offset not filtered (`DC_SHIFT = 10`, 1024 samples ≈ 64ms); ② recording level too low, so raising playback volume amplifies the noise floor; ③ sample-rate mismatch — recording and playback must use the same value.
Solution: only `Recording 5 s @ 16000 Hz` on the serial port means recording at 16kHz; `@ 8000 Hz` means the card did not mount; confirm the `dc` first-order filter is still present and move the microphone closer to your mouth and try again.

**Problem: playback is choppy and not continuous**
Cause: either end — dropped frames during recording (pure Python per-sample is too slow, or allocating FAT clusters during SD writes interrupts I2S), or playback underflow (speaker `ibuf` only holds one block).
Solution: this version has four hardening measures — `seek` reserves the whole space before recording, the microphone `ibuf` is enlarged to 16384, per-sample processing uses `unpack_from`/`pack_into`, and the speaker `ibuf` is enlarged to **32768** (4-block buffer). If you copied old code, reopen this project's sample program.

Safety note: always disconnect power before wiring; connect both the microphone's and amplifier's VCC to 3.3V (3V3 in the left blue header); do not mix up the BCK/WS of the two I2S groups; during recording avoid pointing the speaker directly at the microphone to prevent howling; after the experiment, disconnect power before removing the card from the back slot.
