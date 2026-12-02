# Project 24: Music Player

## Overview

Use the on-board TF card slot of the ESP32S3 Pro to read WAV files and play them through an I2S amplifier in a loop, with volume and track skipping controlled over serial, learning how audio files are parsed.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Micro SD/TF card (FAT32 format, inserted in the back slot of the board) ×1 | ![Img](../../media/thumb_sd_card.png) |
| I2S audio amplifier x1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker x1 | ![Img](../../media/thumb_speaker.png) |
| Jumper wires male-to-female 20CM ×5 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The SD card holds the songs. The back of the board has its own TF card slot wired to SPI2 on IO37/IO36/IO35/IO39, so no extra wiring is needed.

![Img](../../media/board_tf_slot.png)

The I2S amplifier receives three signals (BCK, WS, DATA) and amplifies the digital audio sent by the board before driving the speaker. It accepts only 16-bit PCM.

The speaker connects to the amplifier output; around 8 ohm 2W is enough, and it still plays if positive and negative are reversed.

## How It Works

WAV is "PCM with a file header". The program first reads the 44-byte header to get the sample rate, channel count, and audio length, then reads the data into memory in 8KB blocks: mono is duplicated to stereo, multiplied by the current volume, and written into the I2S DMA buffer. The speaker clocks data out on its own sample clock, and `write()` waits automatically when the buffer is full, so the timing falls into step naturally.

Stereo at 44.1kHz needs 176KB per second, so two things must be right: the block and buffer cannot be too small, and per-sample volume scaling must use a `viper` native loop - pure Python is 20 times slower, the DMA starves, and the sound turns to hiss.

![Img](../../media/diagram_24_music_mpy.png)

## Wiring Guide

Power off and wire up: insert the SD card into the slot on the back of the board, connect the amplifier VCC to 3V3 on the left blue header and GND to G, connect the three signal wires to IO15 / IO16 / IO7, and connect the speaker to the amplifier output.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| SD SCK / MISO / MOSI / CS | IO37 / IO36 / IO35 / IO39 | Onboard TF slot (SPI2, wired internally) |
| Amplifier BCK | Left blue header (silkscreen IO15, GPIO15) | Bit clock |
| Amplifier WS | Left blue header (silkscreen IO16, GPIO16) | Channel select |
| Amplifier DATA | Left blue header (silkscreen IO7, GPIO7) | Audio data |
| Amplifier VCC / GND | Left blue header (3V3) / G | Power and ground |
| Speaker + / - | Amplifier output | Still plays if reversed |
![Img](../../media/shared_speaker_wiring.png)

> Wiring note: connect the amplifier's VCC to 3V3 (left blue header), GND to G, BCK / WS / DATA to IO15 / IO16 / IO7 in order, and the speaker to the SPK terminal.

**Preparation**: the `sdcard` library is already frozen into the firmware, so nothing needs uploading; format the SD card as FAT32; convert songs to **16-bit PCM WAV** and put them in the root directory; flash `NO_PSRAM.bin` (IO35-IO37 are taken by PSRAM, so PSRAM must be turned off).

> **How to convert MP3 to WAV**: open [mp3towavconvert.com](https://mp3towavconvert.com/), drag the MP3 into the page, choose **16-bit** for Bit depth (if the file is large or the card is slow, also choose 16 kHz for Sample rate and Mono for Channels), click **Download WAV**, then copy it to the SD card root directory. The conversion happens in the browser, with no software to install and nothing to upload. Other conversion tools work too, as long as they output 16-bit PCM WAV.

## Example Code

This code scans the root directory for WAV files at power-up and plays them in order in a loop; over serial you can change volume and skip tracks at any time.

```python
# Filename    : Project24_Music_Player
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import os
import sys
import time
import struct
import select
from machine import Pin, SPI, I2S
import sdcard

SD_SCK, SD_MISO, SD_MOSI, SD_CS = 37, 36, 35, 39
BCK_PIN, WS_PIN, SD_PIN = 15, 16, 7

volume = 70          # 0~100
stop_track = False
CHUNK = 8192         # bytes per read: ~46ms of 44.1kHz stereo audio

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


def list_tracks():
    if sd is None:
        return []
    try:
        names = os.listdir('/sd')
    except OSError:
        return []
    return ['/sd/' + n for n in names if n.lower().endswith('.wav')]


def parse_wav(path):
    """Return (file, rate, bits, channels, data_offset, data_size) or None."""
    f = None
    try:
        f = open(path, 'rb')
        if f.read(4) != b'RIFF':
            f.close()
            return None
        f.read(4)
        if f.read(4) != b'WAVE':
            f.close()
            return None

        rate = bits = channels = data_offset = data_size = 0
        while True:
            chunk = f.read(8)
            if len(chunk) < 8:
                break
            size = struct.unpack('<I', chunk[4:8])[0]
            if chunk[:4] == b'fmt ':
                fmt = f.read(16)
                channels = struct.unpack_from('<H', fmt, 2)[0]
                rate = struct.unpack_from('<I', fmt, 4)[0]
                bits = struct.unpack_from('<H', fmt, 14)[0]
                if size > 16:
                    f.seek(size - 16, 1)
            elif chunk[:4] == b'data':
                data_offset = f.tell()
                data_size = size
                break
            else:
                f.seek(size + (size & 1), 1)

        if bits != 16 or rate == 0:
            print('only 16-bit PCM WAV supported:', path)
            f.close()
            return None
        f.seek(data_offset)
        return f, rate, bits, channels, data_offset, data_size
    except Exception as e:
        print('WAV parse failed:', path, e)
        if f is not None:
            f.close()
        return None


def open_i2s(rate):
    last = None
    for ibuf in (131072, 98304, 65536, 32768, 16384, 8192):
        try:
            audio = I2S(0, sck=Pin(BCK_PIN), ws=Pin(WS_PIN), sd=Pin(SD_PIN),
                        mode=I2S.TX, bits=16, format=I2S.STEREO,
                        rate=rate, ibuf=ibuf)
            print('I2S TX buffer:', ibuf, 'bytes')
            return audio
        except Exception as e:
            last = e
    raise last


def gain(vol):
    """Volume 0-100 -> Q8 multiplier (256 = 100%)."""
    if vol >= 100:
        return 256
    if vol <= 0:
        return 0
    return (vol * 256) // 100


# 44.1kHz stereo needs 176KB/s. Scaling every sample with struct.unpack/pack
# costs ~30ms for each 23ms of audio, so the DMA starves and the sound
# stutters no matter how big the I2S buffer is. These viper loops do the same
# work in native code, roughly 20x faster.
try:
    import micropython

    @micropython.viper
    def mono_to_stereo_gain(src: ptr8, dst: ptr8, n: int, q8: int):
        for i in range(n):
            v = src[2 * i] | (src[2 * i + 1] << 8)
            if v >= 32768:
                v -= 65536
            v = (v * q8) >> 8
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            b0 = v & 255
            b1 = (v >> 8) & 255
            j = 4 * i
            dst[j] = b0
            dst[j + 1] = b1
            dst[j + 2] = b0
            dst[j + 3] = b1

    @micropython.viper
    def stereo_gain(buf: ptr8, n: int, q8: int):
        for i in range(n):
            v = buf[2 * i] | (buf[2 * i + 1] << 8)
            if v >= 32768:
                v -= 65536
            v = (v * q8) >> 8
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            buf[2 * i] = v & 255
            buf[2 * i + 1] = (v >> 8) & 255

    print('audio conversion: viper')
except Exception as _e:
    def mono_to_stereo_gain(src, dst, n, q8):
        for i in range(n):
            v = struct.unpack_from('<h', src, 2 * i)[0] * q8 >> 8
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            s = struct.pack('<h', v)
            dst[4 * i:4 * i + 2] = s
            dst[4 * i + 2:4 * i + 4] = s

    def stereo_gain(buf, n, q8):
        for i in range(n):
            v = struct.unpack_from('<h', buf, 2 * i)[0] * q8 >> 8
            if v > 32767:
                v = 32767
            elif v < -32768:
                v = -32768
            buf[2 * i:2 * i + 2] = struct.pack('<h', v)

    print('audio conversion: python fallback:', _e)


def check_serial():
    """Non-blocking volume/skip command, best effort on Thonny stdin."""
    global volume, stop_track
    try:
        if select.select([sys.stdin], [], [], 0)[0]:
            line = sys.stdin.readline().strip()
            if line.lower() == 'n':
                stop_track = True
                print('skip current track')
            elif line.isdigit() and 0 <= int(line) <= 100:
                volume = int(line)
                print('volume =', volume, '% (next chunk)')
    except (ImportError, OSError, AttributeError, TypeError, ValueError):
        pass


def play(path):
    global stop_track
    parsed = parse_wav(path)
    if parsed is None:
        return False
    f, rate, bits, channels, data_offset, data_size = parsed
    print('playing', path, rate, 'Hz,', channels, 'ch')
    audio = None
    try:
        audio = open_i2s(rate)
        nch = channels or 1
        remaining = data_size if data_size else 0xFFFFFFFF
        # Buffers are allocated once and reused: nothing is created inside the
        # loop, so the garbage collector never pauses while the DMA drains.
        buf = bytearray(CHUNK)
        mv_in = memoryview(buf)
        out = bytearray(CHUNK * 2) if nch == 1 else buf
        mv_out = memoryview(out)
        while remaining > 0 and not stop_track:
            check_serial()
            want = min(remaining, CHUNK)
            got = f.readinto(mv_in[:want])
            if not got:
                break
            q8 = gain(volume)      # re-read every chunk: serial changes apply at once
            n = got // 2
            total = n * 4 if nch == 1 else n * 2
            if nch == 1:
                mono_to_stereo_gain(buf, out, n, q8)
            else:
                stereo_gain(buf, n, q8)
            # write() blocks until the DMA has room, which is the pause this
            # thread should take anyway; no extra sleep is needed.
            off = 0
            while off < total:
                w = audio.write(mv_out[off:total])
                if not w:
                    break
                off += w
            remaining -= got
        return True
    except Exception as e:
        print('play failed:', path, e)
        return False
    finally:
        if audio is not None:
            try:
                audio.deinit()
            except Exception:
                pass
        try:
            f.close()
        except Exception:
            pass


tracks = list_tracks()
print('found', len(tracks), 'wav')
for t in tracks:
    print('  ', t)

if not tracks:
    print('No WAV files. Put 16-bit PCM .wav files in the SD root.')
    if sd is None:
        print('SD is not mounted; check firmware and card.')
    while True:
        time.sleep(1)

track_index = 0
print('Serial input: 0~100 changes volume, n skips current track')
while True:
    stop_track = False
    play(tracks[track_index])
    track_index = (track_index + 1) % len(tracks)
    time.sleep(0.15)
```

## Code Explanation

Let us go through it block by block:

**1. Mounting the SD card (loop at the top)**

```python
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
```

*   It tries from 10MHz downward, and a slow card automatically drops to 4M, then 1M.
*   Only if all three attempts fail is the card considered unmounted, and the serial port prints a hint.
*   Changing card or board needs no code change.

**2. Listing the WAV files in the root (`list_tracks`)**

```python
    return ['/sd/' + n for n in names if n.lower().endswith('.wav')]
```

*   Only `.wav` suffixes are picked, in either letter case.
*   There is no sorting; playback follows the directory order on the card.
*   It returns full paths so playback can open them directly.

**3. Parsing the WAV header (`parse_wav`)**

```python
        if bits != 16 or rate == 0:
            print('only 16-bit PCM WAV supported:', path)
            f.close()
            return None
```

*   Only 16-bit PCM is accepted; other formats are skipped.
*   Read `fmt ` first and then `data`, or the sample rate cannot be obtained.
*   After reading, `seek` back to the start of the audio so playback has no noise at the beginning.

**4. Starting I2S and converting volume to a multiplier**

```python
def open_i2s(rate):
    last = None
    for ibuf in (131072, 98304, 65536, 32768, 16384, 8192):
        try:
            audio = I2S(0, sck=Pin(BCK_PIN), ws=Pin(WS_PIN), sd=Pin(SD_PIN),
                        mode=I2S.TX, bits=16, format=I2S.STEREO,
                        rate=rate, ibuf=ibuf)
            print('I2S TX buffer:', ibuf, 'bytes')
            return audio
```

*   The buffer is tried from 128KB downward, stepping down a size when it does not fit.
*   At 44.1kHz stereo, 128KB holds about 0.74 seconds.
*   Volume 0-100 becomes a Q8 multiplier, where 256 means 100%.

**5. The playback loop and serial commands**

```python
        while remaining > 0 and not stop_track:
            check_serial()
```

*   The serial port is checked once per block, so commands respond immediately even while a song plays.
*   The buffer is allocated once; no new objects are created inside the loop.
*   `write()` blocks at the playback rate by itself, so no sleep is needed.

## Experiment Steps

1. Prepare per the preparation steps: a FAT32 card, 16-bit WAV, and `NO_PSRAM.bin` (the `sdcard` library is built in and needs no upload).
2. Power off and wire up: connect the amplifier's three signal wires to IO15 / IO16 / IO7 and the speaker to the amplifier output.
3. Paste the code into Thonny and run it, then open the serial area.
4. Wait for `SD mounted at 10000000 Hz`, and the speaker should start playing.
5. Type `30` and press Enter in the serial port to lower the volume; type `n` and press Enter to jump to the next track.

## Expected Results

The serial port prints `SD mounted at 10000000 Hz`, `audio conversion: viper`, `found 3 wav`, and a list of three `/sd/...wav` tracks, then prints `Serial input: 0-100 changes volume, n skips current track`, followed by `I2S TX buffer: 131072 bytes` and `playing /sd/mixkit-sun-and-his-daughter-580.wav 44100 Hz, 2 ch`, and the speaker starts looping. Typing a number midway changes the volume from the next block on, printed as `volume = 10 % (next chunk)`; typing `n` switches to the next track immediately (the screenshot prints `skip current track`), and after the last track it returns to the first. Setting volume to 0 only mutes it; playback does not stop.

Serial Output:
![Img](../../media/mp_serial-24.png)

## FAQ and Safety Tips

**Problem: SD mount failed, or the card is not detected and works only sometimes**
Cause: firmware with PSRAM, a card that is not FAT32, oxidised contacts, or the card not pushed all the way in.
Fix: flash `NO_PSRAM.bin`; reformat the card as FAT32; **power off first, pull the card out of the back slot, gently rub the contacts with an eraser, then reinsert and push it all the way in**, and power up to retry; inserting and removing two or three times usually gets stable detection. Always power off before inserting or removing the card.

**Problem: no sound at all, or only hiss**
Cause: the amplifier's three wires are wrong, there is no common ground, or the WAV is not 16-bit.
Fix: check IO15 / IO16 / IO7 and GND; convert the song to 16-bit PCM on a computer; if `audio conversion: viper` does not appear on serial, viper is not active.

**Problem: it plays only one track and stops, or stutters**
Cause: there is only one track on the card, or the card is too slow to supply 176KB/s.
Fix: put several tracks in to confirm looping; convert the WAV to 16kHz mono, and the smaller file keeps up naturally.

Safety note: always power off before wiring; amplifier VCC goes to 3.3V (3V3 on the left blue header); start at volume 30 and do not max it out straight away; power off before removing the card.
