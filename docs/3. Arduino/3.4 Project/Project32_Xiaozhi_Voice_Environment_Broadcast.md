# Project 32: Xiaozhi Voice Environment Broadcast

## Overview

Connect DHT11 and ENS160 to the Xiaozhi AI at the same time and have it announce temperature, humidity, equivalent CO2, volatile organic compounds, and the air quality level in one sentence, understanding how a single bus and I2C coexist.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `DHT_sensor_library.zip`, `SD.zip`, `AI_Chatbot.zip`, and `lvgl_slim.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| DHT11 temperature and humidity, eco-friendly ×1 | ![Img](../../media/thumb_dht11.png) |
| keyestudio 2021 new DIY electronic building block ENS160 air quality sensor TVOC, eCO2, AQI, black, eco-friendly ×1 | ![Img](../../media/thumb_ens160.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x13 (5 for the Xiaozhi base microphone + 5 for the amplifier + 3 for DHT11; the TFT plugs in directly, the ENS160 plugs into the on-board I2C BUS, and the speaker uses screw terminals, so none of those need jumper wires) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

**DHT11** is a cheap, reliable temperature and humidity sensor with four pins (VCC, DATA, NC, GND) and a row of small holes in the case to let air in. It combines the measurement and digital output, so the DATA pin alone carries values such as "temperature 25C, humidity 60%".

![Img](../../media/ks5040_dht11.jpg)

**ENS160** is an air quality sensor with four independent gas sensing elements inside, reporting three metrics at once:

| Metric | Meaning | Unit | Reference range |
|---|---|---|---|
| eCO2 | Equivalent CO2 concentration | ppm | 400 is clean outdoor air; above 1000 means poor ventilation |
| TVOC | Total volatile organic compounds | ppb | Lower is better; under 50 is excellent |
| AQI | Air quality index | 1-5 | 1 is best, 5 worst |

It uses the **I2C bus** and needs only SDA and SCL. The module presents the interface as a four-pin socket marked **SCL, SDA, V, G**, matching the board's I2C header directly. The address is fixed on the module board: modules marked `0X52` on the edge are the `0x52` version, and there is also an `0x53` version; this program probes both addresses automatically, so either module reads.

![Img](../../media/ks5040_ens160.jpg)

**DHT11 Temperature & Humidity Sensor (22900027)**

|Item|Specification|
| --- | --- |
| Type | Digital temperature/humidity sensor (DHT11) |
| Pin | 4 pins, left to right VDD / DATA / NC / GND (pin 3 unused) |
|Power Supply| 3.3V |
| Interface | Single bus, DATA carries the data on one wire, open-drain output |
| Pull-up | DATA needs a 10kΩ pull-up to VDD (internal pull-up is fine for a short direct connection) |
|Range| 0~50°C ±2°C; 20~90%RH ±5%RH |
| Common Uses | Thermometer-hygrometers, air conditioners/humidifiers, weather stations |

**ENS160 Air Quality Module (KS6083)**

|Item|Specification|
| --- | --- |
| Type | Air quality sensor module (ENS160) |
| Measured metrics | eCO2 / TVOC / AQI |
| Interface | I2C, four pins SCL / SDA / V / G |
| Address | 0x52 or 0x53 (see the module silkscreen; the program probes both) |
|Power Supply| 5V |
|Range| eCO2 400~65000ppm; TVOC 0~65000ppb; AQI 1~5 |
| Warm-up | 3 minutes recommended (1 minute is fine on an aged module) |

> Note: the module comes in two address versions, 0x52 and 0x53, and the program tries both; it warms up for about 3 minutes after power-up before readings settle.

## How It Works

The two sensors work in completely different ways, which is the main point of this project.

**DHT11 uses a single bus**: the DATA wire carries both clock and data. The board first pulls it low for at least 18ms to say "I want to read", then releases the bus, and DHT11 returns 40 bits (humidity integer 8 bits + humidity fraction 8 bits + temperature integer 8 bits + temperature fraction 8 bits + checksum 8 bits). Each bit is distinguished by the **duration** of the high level - 26 µs is 0 and 70 µs is 1. The whole exchange takes about 4ms, with timing held by microsecond delays, so DHT11 needs **at least 1 second between reads**; reading too often returns errors. This program keeps a 2-second cache precisely to respect that rule.

**ENS160 uses the I2C bus**: one SCL for the clock and one SDA for data, with a slave address (0x53/0x52) so one master and several slaves share the pair without interfering. The program reads by register: write register `0x21` to read AQI, `0x22` for TVOC, and `0x24` for eCO2.

**One thing you must know about the ENS160: it needs warm-up**. Right after power-up its readings are high or even jump around, and the manufacturer recommends **3 minutes** of warm-up (1 minute on an aged module) before they are trustworthy. So if the numbers look bad the first time you ask "how is the air", wait a while and ask again.

The program splits the two sensors into two independent tools:

| Tool name | Specification | Return value |
|---|---|---|
| `self.dht.read` |None| `temperature=25C, humidity=60%` |
| `self.air.read` |None| `eCO2=550ppm, TVOC=80ppb, AQI=2` |

The benefit of two tools is that you can ask only half: "what is the temperature now" calls only `self.dht.read` and does not read out the air data along with it.

![Img](../../media/diagram_32_voice_envreport.png)

## Hardware Setup

The Xiaozhi base (TFT + microphone + amplifier) is wired as in the voice light control experiment, with the TFT plugged directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) and no jumper wires; only the two sensors are covered here, and both plug into headers on this board:

![Img](../../media/ks5040_board.jpg)

### DHT11 Wiring

| DHT11 pin | Where it goes | Description |
|-----------|---------|------|
| VCC | Left blue header (3V3) | 3.3V supply |
| DATA | Right side header (silkscreen IO47, GPIO47) | Single-bus data |
| NC | Not connected | Leave it unconnected |
| GND |Left blue header (G)|Ground|

**This project adds no external pull-up resistor**: DATA plugs straight into IO47 and the board's internal pull-up (about 45 kΩ) is enough, with the jumper wire kept under 20cm for stable reads. With a breadboard or long wires a 10kΩ external pull-up is still recommended; a short direct connection like this can use the internal one. Also do not place DHT11 right against the board or the amplifier, since the module's own heat makes the temperature reading 2–3 °C high.

### ENS160 Wiring

| ENS160 pin (left to right per the module silkscreen) | Where it goes | Description |
|------------|---------|------|
| SCL | On-board I2C BUS white SCL header (GPIO9) | I2C clock line |
| SDA | On-board I2C BUS yellow SDA header (GPIO8) | I2C data line |
| V | On-board I2C BUS red V header | Connect to 5V |
| G | On-board I2C BUS black G header | Ground |

The module has only these four pins (SCL, SDA, V, G), with no ADDR or NC, so do not plug it into other headers. The on-board I2C BUS order matches the module's four pins exactly, so it plugs straight in.

ENS160's V goes to 5V (on-board I2C BUS red V). The SDA/SCL pull-up resistors are already soldered on the module, so no external resistors are needed here either.

Both sensors can be connected at once without interfering: DHT11 takes IO47 and the ENS160 takes IO8/IO9 on the I2C BUS, which do not overlap at all with the microphone (IO5/4/6), the amplifier (IO15/16/7), or the TFT (IO20/21/40/41/38/42).

![Img](../../media/fritzing_32_xiaozhi_ens160_dht11.png)

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while DHT11 and ENS160 are still wired per the tables above.

## Key Code

This project mounts two sensors on the same Xiaozhi base, and the code only adds three blocks: reading DHT11, reading the ENS160, and registering the two tools.

> The code below is excerpted verbatim from `main.cpp`: `// ...` marks statements unrelated to this project that were omitted; **the Chinese comments at line ends were added by the tutorial for explanation and are not in the source**; the code in the project is the authoritative compilable version.

### 1. Reading DHT11: Cache It, Do Not Read Back to Back

```cpp
// ===== DHT11 temp/humidity: data pin IO47, read with the DHT sensor library =====
constexpr gpio_num_t kDhtPin = GPIO_NUM_47;
constexpr uint32_t kDhtCacheMs = 2000; // DHT11 wants >=1 s between reads, so use 2 s here

DHT g_dht(static_cast<uint8_t>(kDhtPin), DHT11);

bool Dht11Read(float& temperature_c, float& humidity_pct, const char** stage = nullptr) {
  // ... (stage pointer initialization omitted)
  if (g_dht_valid && (millis() - g_dht_last_read_ms) < kDhtCacheMs) {
    temperature_c = g_dht_temperature_c; // asked again within 2 s, so return the cached value
    humidity_pct = g_dht_humidity_pct;
    *stage = "cached";
    return true;
  }

  const float humidity = g_dht.readHumidity();
  const float temperature = g_dht.readTemperature();
  if (isnan(humidity) || isnan(temperature)) {
    *stage = "read returned NaN (check wiring / pull-up)";
    return false; // never report 0 as if it were real data
  }
  // ... (write the cache and return)
}
```

Two key points:

*   **Cache for 2 seconds**. The large model may ask "what is the temperature now" twice in a row, while DHT11 itself requires at least 1 second between reads; forcing a read returns a stale value or even NaN.
*   **Treat NaN as failure**. A true `isnan()` means the timing did not line up (loose wire, missing pull-up), and returning 0 instead would make the model solemnly say "it is 0 degrees and 0% humidity" - worse than reporting an error.

### 2. ENS160: No Data Until the Status Bits Pass

```cpp
bool Ens160ReadData(int& eco2_ppm, int& tvoc_ppb, int& aqi) {
  uint8_t status = 0;
  if (!Ens160ReadRegs(kEns160RegDeviceStatus, &status, 1)) {
    return false;
  }
  // bits 5:4 = validity flag, 0 means valid output; non-zero means warming up / starting
  if (((status >> 4) & 0x03) != 0) {
    return false;
  }
  // ... (read the AQI, TVOC and eCO2 registers in turn)
}
```

The ENS160 needs a few minutes of warm-up after power-up. During that time the registers **do contain numbers**, but they are inaccurate placeholders. So the `0x20` status register must be read first and bits 5:4 examined: `00` means the output is valid, `01` is warm-up, `10` is start-up, and `11` is invalid. Reading data without checking the status would announce numbers like "eCO2 400ppm, air quality level 1" that look normal but are invented.

The temperature and humidity compensation is also written here, so eCO2 is computed more accurately:

```cpp
// Compensate with DHT11 temp/humidity for a more accurate eCO2
void Ens160SetCompensation(int temperature_c, int humidity_pct) {
  const auto temp_kelvin = static_cast<uint16_t>((temperature_c + 273) * 64);
  Ens160WriteReg(kEns160RegTempIn, static_cast<uint8_t>(temp_kelvin & 0xFF));
  Ens160WriteReg(static_cast<uint8_t>(kEns160RegTempIn + 1), static_cast<uint8_t>(temp_kelvin >> 8));

  const auto rh = static_cast<uint16_t>(humidity_pct * 512);
  Ens160WriteReg(kEns160RegRhIn, static_cast<uint8_t>(rh & 0xFF));
  Ens160WriteReg(static_cast<uint8_t>(kEns160RegRhIn + 1), static_cast<uint8_t>(rh >> 8));
}
```

The `x 64` and `x 512` are the fixed-point formats specified in the chip datasheet: the fraction is multiplied into an integer and then split into low and high bytes written into two consecutive registers. It still produces numbers without this step, but when the humidity is far off, eCO2 drifts along with it.

### 3. Neither Tool Takes Parameters

```cpp
engine.AddMcpTool("self.dht.read", // tool name
                  "Read temperature and humidity from the DHT11 sensor on GPIO47. "
                  "Returns a string like temperature=25C, humidity=60%.", // tool description
                  {
                      // empty
                  }  // parameter schema
);

engine.AddMcpTool("self.air.read", // tool name
                  "Read indoor air quality from the ENS160 sensor over I2C. "
                  "Returns eCO2 in ppm, TVOC in ppb and AQI (1 best - 5 worst). "
                  "The sensor needs a few minutes of warm-up after power on.", // tool description
                  {
                      // empty
                  }  // parameter schema
);
```

The description of `self.air.read` deliberately ends with `needs a few minutes of warm-up`. That way, if the user asks "how is the air" right after power-up, the model first explains that a few minutes of warm-up are still needed, instead of reading out the fake numbers from the first moments. **One extra sentence in the description saves an embarrassing announcement** - and that is where the effort is best spent when adding sensors to a voice assistant.

## Compiling and Uploading

In this project DHT11 uses IO47 and the ENS160 uses the on-board I2C bus, with the pins hard-coded in `main.cpp`.

### Step 1: Open the Project's .ino

Double-click `Project32_Xiaozhi_Voice_Environment_Broadcast.ino` (or choose it with File -> Open in the IDE) to open the project.

![Img](../../media/xiaozhi_step1_open_project_ino_project32.png)

> The `.ino` of the same name is only an **empty entry point** for the IDE to recognise, and it says `Important: Do not add code in this file!`; the real program is `main.cpp` in the same directory. **Do not write code in the `.ino`.**
> The project name in the screenshot is only illustrative; the project name for this project is authoritative.

### Step 2: Set the Tools Menu Options

First select `ESP32S3 Dev Module` under Tools -> Board -> esp32, then set the four items marked 1-4 with red boxes in the screenshot:

| Project | Value |
|---|---|
| Erase All Flash Before Sketch Upload | `Enabled` (for the first Xiaozhi flash, or when switching back to Xiaozhi from another program; `Disabled` otherwise) |
| Flash Size | `16MB (128Mb)` |
| Partition Scheme | `Custom` (automatically uses the project's `partitions.csv`) |
| PSRAM | `OPI PSRAM` |

![Img](../../media/xiaozhi_step3_configure_board_options_en.png)

Leave the other items in the figure at their defaults: `USB CDC On Boot: Disabled`, `CPU Frequency: 240MHz (WiFi)`, `Flash Mode: QIO 80MHz`, `Upload Speed: 921600` (drop to `115200` if it fails), `Core Debug Level: None` (set to `Error` when diagnosing a crash).

> **When to set `Erase All Flash Before Sketch Upload` to `Enabled`**: this option decides whether the whole Flash is erased before uploading, and the Wi-Fi credentials live in the NVS partition of the Flash, so every erase means provisioning again. **Only two cases need `Enabled`**:
>
> 1. **The first time flashing Xiaozhi onto the board**: the board is blank, or holds some other program, so erase it clean and then flash;
> 2. **After another program has been flashed and Xiaozhi is going back on**: this clears the partition table and NVS data left by the previous program, avoiding interference from leftovers.
>
> In all other cases - re-uploading Xiaozhi itself after a code change, or switching from project 29 to projects 30-32 - set this to `Disabled` and upload, and the Wi-Fi provisioning information is kept, so BOOT does not need pressing to re-provision every time. If it will not connect or keeps restarting after switching to `Disabled`, set it back to `Enabled` and erase once.

### Step 3: Compile and Upload

Confirm that Tools -> Port has the serial port corresponding to the board selected, then click the two buttons at the top left of the toolbar: **1 verify/compile (tick)** and **2 upload (arrow)**. In daily use just click **2 (upload)** and the IDE compiles and downloads automatically; the first compile takes about 2-4 minutes, and `Hard resetting via RTS pin...` at the bottom means success. Finally press **RST** on the board, and the screen lights up into the Xiaozhi interface.

![Img](../../media/xiaozhi_step6_verify_and_upload.png)

> If it hangs at `Connecting...` or the serial port is not found: hold **BOOT** down, press **RST** once, release **RST**, then release **BOOT**; once in download mode, click upload again.

**Do not test immediately after uploading**; let the board sit powered for 1-3 minutes so the ENS160 finishes warming up.

## Provisioning and Voice Commands

### First-Time Provisioning

> If `Erase All Flash Before Sketch Upload` was `Enabled` during upload, the Wi-Fi provisioning information is erased with everything else, and the device enters provisioning mode again after boot, needing another provisioning pass; if it was changed to `Disabled` as described in "Compiling and uploading", the information is still there and it connects directly.

On the first boot after uploading, the device has no Wi-Fi information yet and automatically enters provisioning mode. Use **SmartConfig** for one-tap provisioning (the full steps, when to press BOOT to re-provision, and troubleshooting are all in [SmartConfig Provisioning Guide](<../3.3 SmartConfig_Provisioning_Guide.md>)):

1. Install **Espressif Esptouch** on the phone: search for **Esptouch** in the phone's app store (developer Espressif) and install it (if the Android store does not have it, download the APK from [GitHub Releases](https://gh-proxy.com/https://github.com/EspressifApp/EsptouchForAndroid/releases/download/v2.4.0/esptouch-v2.4.0.apk)).
2. Open the app and choose **EspTouch** (or **EspTouch V2**) under **Home** on the first page; it must match the `kSmartConfigType` setting in the code (we normally choose EspTouch).
3. Enter the Wi-Fi password, tap **Confirm**, and wait 10-60 seconds; **EspTouch Complete** popping up means provisioning succeeded, and the board connects to the server automatically with an expression animation on the screen.

> The phone must be on a 2.4GHz Wi-Fi network, since the ESP32-S3 does not support 5GHz; in a classroom with several devices, it is best to set the Wi-Fi name to 2.4GHz as well.

### Things You Can Say

![Img](../../media/smartconfig_06_listening_screen.png)

Once the screen shows Listening, you can speak.

| What you say | What the program does |
|---|---|
| What is the temperature now | `dht.read()` reports only the temperature |
| What is the humidity | `dht.read()` reports only the humidity |
| How is the air in the room | `air.read()` reports eCO2/TVOC/AQI |
| Is the air quality good | `air.read()` comments on the level in plain words |
| Report the indoor environment | both tools called once each, for a combined announcement |
| What is the CO2 concentration | `air.read()` takes eCO2 |
| Is there any pollution | `air.read()` takes TVOC |

## Experiment Steps

1. Power off and set up the Xiaozhi base.
2. Connect DHT11: VCC to 3V3, DATA to IO47, GND to G, NC unconnected, and no pull-up resistor needed.
3. Connect the ENS160: plug the module's four pins straight into the on-board I2C BUS - V to red V (5V), G to black G, SDA to yellow SDA, SCL to white SCL.
4. Power up, compile and upload this project, and complete SmartConfig provisioning with Espressif Esptouch per "First-time provisioning".
5. **Wait 1-3 minutes** for warm-up; the screen displays normally during that time and you can chat about other things first.
6. Say "what is the temperature now" and "what is the humidity", record the values, and compare with a thermometer or phone weather.
7. Say "report the indoor environment" and listen to the whole announcement.
8. Breathe gently on the ENS160, or move it to a crowded, enclosed spot, wait 1 minute, and then say "is the air quality good" to compare the changes in AQI and eCO2.

## Expected Results

Say "what is the temperature now" and the speaker answers "the current temperature is 25 degrees Celsius"; say "what is the humidity" and it answers "the humidity is 60%".
Say "report the indoor environment" and it reads out temperature, humidity, eCO2, TVOC, and the air quality level in turn, for example: "temperature 25 degrees, humidity 60%, equivalent CO2 550ppm, total volatile organic compounds 80ppb, air quality level 2, which is good."
After breathing on the sensor, eCO2 rises clearly from the 400s and AQI goes from 1 to 2 or even 3; move the board to a ventilated place and the values fall back within a few minutes.
The serial port (115200) prints records such as `on mcp tool call: self.air.read, eco2 406 ppm, tvoc 26 ppb, aqi 1`.
Serial Output:
![Img](../../media/arduino_serial-32.png)

## FAQ and Safety Tips

**Problem: an error after clicking upload, compilation failure, or a message about insufficient space**
Cause: the Tools menu options in step 2 were not set per the tutorial - the board is not `ESP32S3 Dev Module`, or Flash Size is still `4MB`, Partition Scheme still `default`, PSRAM still `Disabled`, and the Xiaozhi project fails to compile or upload.
Fix: go back to "Step 2: set the Tools menu options" and check each item: Tools -> Board -> esp32 and select `ESP32S3 Dev Module`; Flash Size `16MB (128Mb)`; Partition Scheme `Custom`; PSRAM `OPI PSRAM`; Erase All Flash Before Sketch Upload `Enabled` for the first Xiaozhi flash or when returning to Xiaozhi from another program, `Disabled` for a re-upload after a code change or switching between 29 and project 32. Click upload again after the changes; if it still errors, close the Arduino IDE, reopen the project, and upload once more, and paste the lines containing `error:` from the output at the bottom.

**Problem: asked about temperature it answers "sensor read failed", or the value is always 0**
Cause: DATA is not connected to IO47, or DHT11 is reversed or unpowered.
Fix: check VCC to 3V3, GND to G, DATA to IO47, and NC unconnected; the DHT11 pin order is VCC-DATA-NC-GND, and reversing it means no response at all. A loose or overly long jumper wire also blocks reading, so try a short one and replug. This project adds no external pull-up, so do not look for the cause there.

**Problem: the three air quality numbers stay at 400/0/1**
Cause: the ENS160 is still warming up, or I2C is not working.
Fix: wait 3 minutes first. If it never moves, check over serial for a message such as `ENS160 not found`; check whether the module's four pins are on the on-board I2C BUS in the order V-G-SDA-SCL, since reversed or misaligned pins give exactly this symptom.

Safety note: the ENS160 is powered from 5V (on-board I2C BUS red V); do not pinch the sensing area of either sensor with your fingers, since body heat and oils distort the readings; unplug the power when unused for long periods, because the ENS160's internal heating element keeps working.
