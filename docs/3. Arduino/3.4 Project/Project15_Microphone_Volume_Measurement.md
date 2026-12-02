# Project 15: Microphone Volume Measurement

## Overview

Use an I2S digital microphone to measure volume: configure the SCK/WS/DIN pins, read back the audio samples, convert them to a volume value, and watch the numbers change over serial when you speak or clap.

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x5 | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The keyestudio DIY electronic building block ICS microphone module turns sound straight into a digital signal. It looks like a small black board with five pins: VCC and GND supply power, SCK provides the serial clock, WS selects the left or right channel, and DIN sends the measured data to the board. Phones, voice recorders, and smart speakers all use this kind of digital microphone, where sound becomes 0s and 1s inside the module so the board does no analog-to-digital conversion.

**ICS Microphone Module (KS6089)**

|Item|Specification|
| --- | --- |
| Type | I2S digital MEMS microphone (ICS-43432) |
| Pin | 5 pins: VCC / GND / SCK / WS / DIN |
|Power Supply| 3.3V |
| Interface | I2S digital output, 24 bit, omnidirectional |
| Specs | 65dBA signal-to-noise ratio, -26dBFS sensitivity |
| Common Uses | Recording, volume detection, speech recognition |

> Note: VCC goes to 3.3V (the 3V3 pin on the left blue header).

## How It Works

Sound is vibration of air; the MEMS diaphragm in the module vibrates with it, converting sound pressure into a weak electrical signal, which an internal chip samples at a fixed rhythm and converts to a digital value. The board reads the measurement back over the I2S bus: SCK provides the clock beats, WS marks the left/right channel of each sample, and DIN sends data bit by bit in time with the clock. The program reads a batch of values at once, takes the largest amplitude as the volume at that instant, and prints it to the serial port — the louder the sound, the larger the number.

## Wiring Guide

First power off the board, then connect the I2S microphone module's pins directly to the board's left blue header with jumper wires. Connect power to 3V3, ground to G, and the three signal lines to the matching silkscreened pins.

| Component Pin | ESP32S3 Pro board area | Description |
|---------|---------------------|------|
| Module VCC | Left blue header (3V3) | Connect to 3.3V |
| Module GND | Left blue header (G) | Ground |
| Module DIN | Left blue header (silkscreened IO6, GPIO6) | Audio data into the board |
| Module WS | Left blue header (silkscreened IO4, GPIO4) | Left/right channel select clock |
| Module SCK | Left blue header (silkscreened IO5, GPIO5) | Serial clock |

![Img](../../media/fritzing_15_mic.png)

Note that if any one of the module's SCK, WS, and DIN signal wires is wrong, the serial monitor will only print 0.

## Example Code

This code uses the I2S bus to read data from the microphone and prints the largest amplitude in each batch of readings to the serial port.

```cpp
/*
 * Filename    : Project15_Microphone_Volume_Measurement
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <driver/i2s.h>

const int I2S_SCK = 5; // SCK serial clock
const int I2S_WS  = 4; // WS left/right channel select
const int I2S_DIN = 6; // DIN data input
const int sampleRate = 16000;

void setup() {
  Serial.begin(115200);

  i2s_config_t i2sConfig = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
    .sample_rate = sampleRate,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_32BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_STAND_I2S,
    .intr_alloc_flags = 0,
    .dma_desc_num = 8,
    .dma_frame_num = 64,
    .use_apll = false
  };
  i2s_pin_config_t pinConfig = {
    .bck_io_num = I2S_SCK,
    .ws_io_num = I2S_WS,
    .data_out_num = I2S_PIN_NO_CHANGE,
    .data_in_num = I2S_DIN
  };
  i2s_driver_install(I2S_NUM_0, &i2sConfig, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pinConfig);
}

void loop() {
  int32_t buffer[128];
  size_t bytesRead = 0;
  i2s_read(I2S_NUM_0, buffer, sizeof(buffer), &bytesRead, portMAX_DELAY);

  int samples = bytesRead / sizeof(int32_t);
  int32_t peak = 0;
  for (int i = 0; i < samples; i++) {
    int32_t sample = buffer[i] >> 14;
    if (sample < 0) sample = -sample;
    if (sample > peak) peak = sample;
  }

  Serial.print("Sound value: ");
  Serial.println(peak);
  delay(200);
}
```

## Code Explanation

This program is like fitting sound with a thermometer: it turns how loud the surroundings are into a number and keeps reporting it over serial. Let us go through it block by block:

**1. Three signal pins (global definitions)**

```cpp
const int I2S_SCK = 5; // SCK serial clock
const int I2S_WS  = 4; // WS left/right channel select
const int I2S_DIN = 6; // DIN data input
```

*   `I2S_SCK = 5`, `I2S_WS = 4`, `I2S_DIN = 6`: the three signal wires go to IO5, IO4, and IO6 on the left blue header; the variable names match the module silkscreen one to one, so moving a wire means changing these three numbers.
*   In those names SCK is the clock, WS selects the left or right channel, and DIN is the data input; only with all three wires in place can the board take the data correctly in step with the clock.

**2. Configuring the I2S receive channel (setup function)**

```cpp
  i2s_config_t i2sConfig = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
    .sample_rate = sampleRate,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_32BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_STAND_I2S,
    .intr_alloc_flags = 0,
    .dma_desc_num = 8,
    .dma_frame_num = 64,
    .use_apll = false
  };
```

*   `I2S_MODE_MASTER | I2S_MODE_RX`: the board acts as **master** and only **receives**, while the microphone is the passive side sending data. This is the exact opposite of the `TX` used in the speaker experiment; get the direction wrong and you will not read a single value.
*   `sample_rate = 16000`: **16000** samples per second. Human voice energy is mostly below 4kHz, so 16k is plenty.
*   `I2S_BITS_PER_SAMPLE_32BIT`: each sample is read as **32 bits**. A digital microphone puts its valid data in the high bits, so reading only 16 bits loses the high bits and leaves nothing but noise.

**3. Binding the three wires to the channel (setup function)**

```cpp
  i2s_pin_config_t pinConfig = {
    .bck_io_num = I2S_SCK,
    .ws_io_num = I2S_WS,
    .data_out_num = I2S_PIN_NO_CHANGE,
    .data_in_num = I2S_DIN
  };
  i2s_driver_install(I2S_NUM_0, &i2sConfig, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pinConfig);
```

*   `bck_io_num` is the bit clock, that is, the SCK wire; `ws_io_num` is the channel select; `data_in_num` is the DIN data input.
*   `data_out_num = I2S_PIN_NO_CHANGE` means this path **sends nothing out**; the microphone only receives, so the output pin can be left unassigned.
*   The order cannot be swapped: `i2s_driver_install` first installs the channel with the given parameters, then `i2s_set_pin` binds the pins to that channel.

**4. Taking the peak and printing it (loop function)**

```cpp
  for (int i = 0; i < samples; i++) {
    int32_t sample = buffer[i] >> 14;
    if (sample < 0) sample = -sample;
    if (sample > peak) peak = sample;
  }
```

*   `i2s_read(I2S_NUM_0, buffer, sizeof(buffer), &bytesRead, portMAX_DELAY)`: reads a full 128 32-bit values at once; `portMAX_DELAY` means it waits when there is no data instead of spinning.
*   `buffer[i] >> 14`: shifts the 32-bit raw data right by **14** bits so the magnitude lands within a few tens of thousands, which is easier to read and compare; `if (sample < 0) sample = -sample;` takes the absolute value, because sound is a symmetric positive-negative waveform and we care only about magnitude.
*   `peak` starts at 0 and the loop keeps whichever value is larger, so after one pass `peak` is the largest amplitude in this batch of readings, that is, **the volume at this instant**.

## Experiment Steps

1. Connect the module and board according to the wiring table.
2. Connect the board to the computer with a USB cable.
3. Create a new project in the Arduino IDE and paste the example program in.
4. Select the correct board model and port, then click Upload.
5. After uploading, open the serial monitor and set the baud rate to 115200.

## Expected Results

After uploading and opening the serial monitor you will see a line printed every 0.2 seconds with `Sound value:` followed by a number. When it is quiet the value jitters slightly between `394` and `8333`; speaking toward the module or clapping raises it noticeably (the screenshot reaches `72019` and `80552`), and it falls back once the sound stops.

Serial Output:
![Img](../../media/arduino_serial-15.png)

## FAQ and Safety Tips

**Problem: no values appear on the serial monitor**
Cause: wrong serial baud rate, or the module VCC and GND are not connected properly.
Fix: confirm the baud rate is 115200 and check whether the module power and ground are reversed.

**Problem: the value never changes, or stays at 0**
Cause: the SCK, WS, and DIN signal wires are wrong, or one is not seated.
Fix: check that SCK goes to IO5, WS to IO4, and DIN to IO6, and reseat the jumper wires.

**Problem: values fluctuate greatly but not due to sound**
Cause: power-supply ripple interference or a poor pin contact.
Solution: keep the module away from power wires and speakers, and reinsert the jumper wires firmly.

Module VCC goes to 3.3V (the 3V3 pin on the left blue header).
