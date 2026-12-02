# Project 16: Speaker Audio Playback

## Overview

Use the ESP32S3 Pro's I2S bus to send square-wave data to an audio power amplifier, driving a speaker to produce a tone, mastering I2S audio transmission.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module, black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Jumper wires male-to-female 20CM ×5 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The I2S audio power amplifier module converts digital audio signals into sound. It has 5 pins: VCC, GND, BCLK, LRCK, DOUT (data input), and on the back it has two speaker connectors and a headphone jack. In this project you can connect the speaker to either of the two back connectors.

## How It Works

The I2S module receives digital audio data through signal lines and outputs analog sound at the speaker terminals. The board uses Python's I2S function to send audio data, and the module plays the sound according to the data. The whole process is like giving the speaker instructions to make sound — as long as the correct data is sent, you hear the result. This project sends a 1kHz square wave sampled at 16kHz (8 samples high, 8 low), the same as the Arduino version.

![Img](../../media/thumb_speaker.png)

## Wiring Guide

First power off the board to avoid mistakes while wiring. This header is, in order, G, 3V3, IO15, IO16, IO7; power goes to 3V3, ground to G, and the three signal lines connect in one pass. Connect according to the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Module VCC |Left blue header (3V3)|Connect to 3.3V|
| Module GND |Left blue header (G)|Ground|
| Module BCK | Left blue header (silkscreened IO15, GPIO15) | Bit clock signal |
| Module WS | Left blue header (silkscreened IO16, GPIO16) | Channel select signal |
| Module DOUT | Left blue header (silkscreened IO7, GPIO7) | I2S data input; `sd=` in the code is the data line, not a shutdown pin |
| Speaker's two wires | One of the two speaker connectors on the module's back | Output sound, either connector works |

Note the module pin polarity; reversing it may produce no sound. After wiring, check once more against the table before powering on. The module also has a headphone jack (headphones not included in the kit); this project uses the speaker by default and does not discuss headphone output.

![Img](../../media/shared_speaker_wiring.png)

> Wiring note: connect the amplifier's VCC to 3V3 (left blue header), GND to G, BCK / WS / DATA to IO15 / IO16 / IO7 in order, and the speaker to the SPK terminal.

## Example Code

This code plays square-wave audio data over I2S (a 1kHz square wave sampled at 16kHz, amplified by the audio amplifier and sounded by the speaker), making the speaker produce sound.

```python
# Filename    : Project16_Speaker_Audio_Playback
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import I2S, Pin
import struct

BCK_PIN = 15
WS_PIN = 16
SD_PIN = 7
SAMPLE_RATE = 16000
BUFFER_SIZE = 512

audio_out = I2S(0, sck=Pin(BCK_PIN), ws=Pin(WS_PIN), sd=Pin(SD_PIN),
                mode=I2S.TX, bits=16, format=I2S.STEREO,
                rate=SAMPLE_RATE, ibuf=BUFFER_SIZE)

samples = bytearray(BUFFER_SIZE * 2)
count = 0

while True:
    for i in range(BUFFER_SIZE // 2):
        # 1 kHz square wave at 16 kHz: 8 samples high, 8 samples low
        value = 7000 if (i % 16) < 8 else -7000
        struct.pack_into("<hh", samples, i * 4, value, value)

    bytes_written = audio_out.write(samples)
    count += 1
    if count >= 125:
        count = 0
        print("wrote %d bytes" % bytes_written)
```

## Code Explanation

This program makes the speaker continuously emit a 1kHz square wave and periodically prints the number of bytes written. Let's look at it in sections:

**1. Pins and sound parameters**

```python
BCK_PIN = 15
WS_PIN = 16
SD_PIN = 7
SAMPLE_RATE = 16000
BUFFER_SIZE = 512
```

*   Three signal lines: **BCLK=IO15**, **LRCK=IO16**, **DOUT=IO7**.
*   `SAMPLE_RATE = 16000` is **16000** samples per second; `BUFFER_SIZE = 512` is the number of samples per write.

**2. Create the I2S transmit channel**

```python
audio_out = I2S(0, sck=Pin(BCK_PIN), ws=Pin(WS_PIN), sd=Pin(SD_PIN),
                mode=I2S.TX, bits=16, format=I2S.STEREO,
                rate=SAMPLE_RATE, ibuf=BUFFER_SIZE)
```

*   `mode=I2S.TX` transmits only, `bits=16`, `format=I2S.STEREO` for stereo.
*   Each sample is written twice to make left/right channels; the KS6091 consumes stereo frames, consistent with the recording/playback experiment.

**3. Generate a 1kHz square wave and write in a loop**

```python
while True:
    for i in range(BUFFER_SIZE // 2):
        value = 7000 if (i % 16) < 8 else -7000
        struct.pack_into("<hh", samples, i * 4, value, value)

    bytes_written = audio_out.write(samples)
    count += 1
    if count >= 125:
        count = 0
        print("wrote %d bytes" % bytes_written)
```

*   16 samples per cycle: the first 8 `+7000`, the last 8 `-7000`, giving **1kHz**.
*   `struct.pack_into("<hh", …)` writes two signed 16-bit values into the buffer in little-endian order.
*   `write()` blocks until the buffer is full. Each write sends 256 stereo frames (`BUFFER_SIZE//2`), about **16ms** at 16000 frames/sec, so printing one line every **125** writes is about **2 seconds** (not 1 second; the Arduino version writes only 128 frames per write, about 8ms, so there 125 writes is 1 second).

## Experiment Steps

1. Connect the module and board according to the wiring table.
2. Copy the code into Thonny or a similar tool, save as main.py, and run it.
3. Connect the speaker's two wires to either of the two speaker connectors on the module's back and check whether sound is output.
4. Open the serial area and confirm that a line `wrote ... bytes` is printed every 125 writes.
5. If there is no sound, first check whether power and pin connections are correct.

## Expected Results

> **Tip: the sound may be a bit loud.** A 1kHz square wave is sharp and piercing, and can be startling when it suddenly starts. To lower the volume, reduce the **7000** in `value = 7000 if (i % 16) < 8 else -7000` in the sample program (e.g. to 4000); a smaller value means a softer sound, so just rerun after changing. Avoid prolonged high volume to protect your hearing.

After running, the speaker continuously emits a roughly 1kHz square-wave tone, sharper and more doorbell-like than the original 440Hz sine tone; the serial port periodically prints `wrote ... bytes`. If the sound is intermittent or absent, check the I2S pin connections and whether the speaker wires are firmly inserted.

Serial Output:

![Img](../../media/mp_serial-16.png)

## FAQ and Safety Tips

**Problem: no sound at all from the speaker**
Cause: pins wired incorrectly or the module is not powered.
Solution: after powering off, recheck that VCC, GND, and signal lines match the table, and confirm the speaker wires are firmly inserted in either of the two back connectors.

**Problem: board cannot recognise the module**
Cause: wrong pin number selected or a poor module contact.
Solution: confirm VCC connects to 3V3 in the left blue header, GND to G, and BCK / WS / DOUT to IO15 / IO16 / IO7 in the left blue header; reinsert the jumper wires and test.

Safety note: always disconnect power before wiring to avoid a short circuit that could burn the module. Connect the speaker to one of the two back connectors, not the headphone jack, and keep the volume moderate to protect your hearing. Connect the module's VCC to 3.3V (3V3 in the left blue header); this module supports 3.0~5.5V.
