# Project 29: Xiaozhi AI Voice Light Control

## Overview

Build the Xiaozhi AI voice assistant base and connect 6 LEDs, then control the on-board pins directly with a sentence like "turn on the red lights" through cloud speech recognition and large-model reasoning.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `AI_Chatbot.zip` and `lvgl_slim.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| LED F5 red, short x2 | ![Img](../../media/thumb_led_red.png) |
| LED F5 yellow, short x2 | ![Img](../../media/thumb_led_yellow.png) |
| LED F5 blue, short x2 | ![Img](../../media/thumb_led_blue.png) |
| Resistor, metal film colour band, 1/4W 1%, 220Ω x6 | ![Img](../../media/thumb_resistor_220r.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x16 (5 for the microphone + 5 for the amplifier + 1 for each of the 6 LED channels; the TFT plugs in directly and the speaker uses screw terminals, so neither needs jumper wires) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The **Xiaozhi AI voice assistant** is not a separate module but a whole set of programs running on the board (one Arduino project). It chains four things together: the microphone listens, the screen shows expressions and status, the amplifier speaks, and Wi-Fi carries the audio to the cloud large model.
The **TFT display**, **ICS microphone**, and **I2S amplifier** were each used on their own in projects 15, 16, and 17; this project simply connects them all to one board to form the hardware base of "Xiaozhi".
The **6 LEDs** are split into three colour groups, two each of red, yellow, and blue, each with a 220 ohm current-limiting resistor on 6 spare pins, acting as the peripherals the voice assistant can control.

**F5 through-hole LED (red / yellow / blue)**

All three are 5mm (F5) through-hole with a long positive leg and short negative leg, differing only in colour and forward voltage, so they share one table:

| Model | Colour | Forward voltage | Current limiting | Operating mode | Use in this project |
| --- | --- | --- | --- | --- | --- |
| 22400032 | Red | 1.8-2.2V | 220 ohm in series to 3.3V | Lit by high level, PWM dimming | One of the 6 lights, also used as an indicator |
| 22400034 | Yellow | 1.8-2.2V | As above | As above | One of the 6 lights |
| 22400035 | Blue | 3.0-3.4V | As above | As above | One of the 6 lights |

The blue forward voltage is about 1V higher than red and yellow, so with the same 220 ohm resistor the current is smaller and it looks slightly dimmer, which is normal and needs no separate resistor.

## How It Works

The Xiaozhi chain has five steps, and the later projects only change the peripherals:

*   **Capture**: the microphone turns speech into digital audio and sends it into the board over I2S.
*   **Upload**: the audio is compressed and sent by Wi-Fi to the Xiaozhi server, which recognises it as text.
*   **Understand**: the large model reads that sentence plus the "capability list" (MCP tool list) reported by the board, and decides which tool to call with which arguments.
*   **Execute**: the server sends down the tool call, and the board operates the hardware directly.
*   **Respond**: the result goes back, and the model composes the wording and synthesises speech out of the speaker: "the red light is on now."

The key is in steps three and four: **the large model knows nothing about what hardware is on the board, only what the tool list says** - what this system can control depends on which tools the program registers. This project registers three lighting tools:

| Tool name | Specification | Function |
|---|---|---|
| `self.leds.set_mode` | mode: off / static / chase / breath; colour: red / yellow / blue / all; brightness: 0-100 | Whole-group control: off, steady, chase, breathing |
| `self.leds.set_color` | colour: red / yellow / blue / all; state: true / false | Switch by colour, leaving the other colours alone |
| `self.leds.set_one` | index: 0-5; state: true / false | Control a single LED, with 0 the leftmost |

The program also keeps `self.audio_speaker.set_volume` (volume) and `self.led.set` (on-board LED).

![Img](../../media/diagram_29_voice_chain.png)

## Hardware Setup

Power off the board first and build in two steps: the "Xiaozhi base" first (the TFT screen plugs directly into the TFT screen port at the top right, silkscreen G V 20 21 38 40 41 42, with no jumper wires), then the LEDs.

### Step 1: The Xiaozhi Base (TFT + Microphone + Amplifier)

| Component Pin | ESP32S3 Pro board pin | Description |
|---------|---------------------|------|
| TFT VCC | TFT port silkscreen V | 5V supply (provided by the TFT port) |
| TFT GND | TFT port silkscreen G | Ground (provided by the TFT port) |
| TFT SCL | TFT port silkscreen 20 (GPIO20) | SPI clock |
| TFT SDA | TFT port silkscreen 21 (GPIO21) | SPI data (MOSI) |
| TFT CS | TFT port silkscreen 41 (GPIO41) | Chip select |
| TFT DC | TFT port silkscreen 40 (GPIO40) | Data/command select |
| TFT RESET | TFT port silkscreen 38 (GPIO38) | Reset |
| TFT BL | TFT port silkscreen 42 (GPIO42) | Backlight, PWM dimming |
| Microphone VCC | Left blue header (3V3) | Connect to 3.3V |
| Microphone GND | Left blue header (G) | Ground |
| Microphone SCK | Left blue header (silkscreen IO5, GPIO5) | Serial clock |
| Microphone WS | Left blue header (silkscreen IO4, GPIO4) | Channel select |
| Microphone DIN | Left blue header (silkscreen IO6, GPIO6) | Audio data into the board |
| Amplifier VCC | Left blue header (3V3) | Connect to 3.3V |
| Amplifier GND | Left blue header (G) | Ground |
| Amplifier BCK | Left blue header (silkscreen IO15, GPIO15) | Bit clock |
| Amplifier WS | Left blue header (silkscreen IO16, GPIO16) | Channel select |
| Amplifier DATA | Left blue header (silkscreen IO7, GPIO7) | Audio data |
| Speaker wires | White screw terminal at the top left of the amplifier module (marked + / -) | Red wire to +, black wire to -; do not connect to the OUT/G header holes or the headphone jack |

Once these 5 devices are connected they need no further changes, and later voice experiments only swap peripherals on this base.

### Step 2: The 6 LED Channels

The long leg of an LED is positive and the short leg negative. Each LED's **long leg goes through a 220 ohm resistor** with the other end to a board pin, and **all short legs share GND**.

| LED position | Colour | Board pin | Index in the program |
|---------|------|-------------|---------------|
| 1st (leftmost) | Red | Right side header (silkscreen IO12, GPIO12) | 0 |
| 2nd | Red | Right side header (silkscreen IO13, GPIO13) | 1 |
| 3rd | Yellow | Right side header (silkscreen IO11, GPIO11) | 2 |
| 4th | Yellow | Right side header (silkscreen IO10, GPIO10) | 3 |
| 5th | Blue | Right side header (silkscreen IO48, GPIO48) | 4 |
| 6th (rightmost) | Blue | Right side header (silkscreen IO47, GPIO47) | 5 |

Note that the three colour groups are bound in pairs in the program: red = IO12+IO13, yellow = IO11+IO10, blue = IO48+IO47. So "turn on the yellow lights" lights the 3rd and 4th at once; that is by design, not a wiring error.

![Img](../../media/fritzing_29_xiaozhi_led.png)

> Wiring notes: the microphone and amplifier VCC both go to 3V3 (left blue header) with GND to G; the TFT's V goes to 5V, and each LED goes through 220 ohms to its IO.

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while the microphone, amplifier, and LEDs are still wired per the figure.

## Key Code

The programs for the first 28 projects are only a few hundred lines, read from `setup()` through to `loop()` and done. These 4 projects are different: besides the `.ino` there is a thousand-line `main.cpp` holding the whole Xiaozhi voice chain, screen, audio, and network. **Only three small blocks are really new in this project**; the rest is base code and does not need reading line by line.

Open `main.cpp` and you will find them at the positions marked below.

> The code below is excerpted verbatim from `main.cpp`: `// ...` marks statements unrelated to this project that were omitted; **the Chinese comments at line ends were added by the tutorial for explanation and are not in the source**; parameter tables were merged for readability, with values and format unchanged. The code in the project is the authoritative compilable version.

### 1. The Pin Table for the 6 Lights

```cpp
// ===== 6 single-color LEDs (left to right) =====
// 0=IO12 red  1=IO13 red  2=IO11 yellow  3=IO10 yellow  4=IO48 blue  5=IO47 blue
constexpr gpio_num_t kLedPins[] = {
    GPIO_NUM_12, GPIO_NUM_13, GPIO_NUM_11, GPIO_NUM_10, GPIO_NUM_48, GPIO_NUM_47,
};
constexpr size_t kLedCount = sizeof(kLedPins) / sizeof(kLedPins[0]);
constexpr uint32_t kLedPwmFreq = 1000;
constexpr uint8_t kLedPwmBits = 8;

// ... (effect-mode enum and state variables omitted)

// Color mask: bits 0-5 map to index 0-5
constexpr uint8_t kLedMaskRed = 0x03; // IO12 + IO13
constexpr uint8_t kLedMaskYellow = 0x0C; // IO11 + IO10
constexpr uint8_t kLedMaskBlue = 0x30; // IO48 + IO47
constexpr uint8_t kLedMaskAll = 0x3F;
uint8_t g_led_mask = kLedMaskAll;
```

The array index is simply "which LED", so `kLedPins[0]` is the leftmost red one. Colours are represented as a **bit mask**: `0x03` is the low two bits, exactly selecting index 0 and 1. That way "turn on the yellow lights" just sets `g_led_mask` to `0x0C` and then walks the 6 indices checking which bit is 1, with no six `if`s needed.

### 2. Why the Breathing Light Cannot Use Delay

```cpp
void LedService() {          // call once per loop()
  switch (g_led_mode) {
    // ... (chase branch omitted)

    case LedMode::kBreath: {
      if (millis() - g_led_last_step < 20) {
        return; // one step every 20 ms, return early if not due
      }
      g_led_last_step = millis();
      g_led_breath_phase += 0.06f;
      if (g_led_breath_phase > 6.2831853f) {
        g_led_breath_phase -= 6.2831853f; // a full turn (2*pi) wraps back to the start
      }
      const float level = (sinf(g_led_breath_phase) + 1.0f) * 0.5f; // map sin -1..1 to 0..1
      const auto value = static_cast<uint8_t>(level * g_led_brightness);
      for (size_t i = 0; i < kLedCount; i++) {
        LedWrite(i, LedMaskHas(g_led_mask, i) ? value : 0);
      }
      return;
    }
    default:
      return;
  }
}
```

The breathing light in project 1 blocked with `delay()`. This project cannot do that - `loop()` also runs the voice, screen, and buttons, and a `delay(600)` stalling for half a second would cut off speech. So it is turned into a **table-driven** form: each entry into the function only checks whether 20ms have passed, and if so takes one step and returns immediately, leaving the rest of the time to others.

`sinf()` turns the phase into a sine wave, and `+1` then `x 0.5` compresses -1 to 1 into 0 to 1, which is exactly usable as brightness, so the bright-to-dark transition is a soft curve rather than a straight line.

### 3. Registering Tools: Telling the Large Model "You Can Switch Lights"

```cpp
engine.AddMcpTool("self.leds.set_mode", // tool name
                  "Control the status LEDs as a group. "
                  "mode must be one of: off, static (steady on), chase (running light), "
                  "breath (breathing). "
                  "color selects which LEDs: red (IO12+IO13), yellow (IO11+IO10), "
                  "blue (IO48+IO47) or all. color defaults to all. "
                  "brightness is 0-100, default 100.", // tool description
                  {
                      { "mode", ai_chatbot::ParamSchema<std::string>{ .default_value = std::nullopt } },
                      { "color", ai_chatbot::ParamSchema<std::string>{ .default_value = std::string("all") } },
                      { "brightness", ai_chatbot::ParamSchema<int64_t>{ .default_value = 100, .min = 0, .max = 100 } },
                  }); // parameter schema
```

> In the source each parameter takes 5-6 lines (name, type, default, limits on separate lines); they are compressed to one line here for readability, with **not a single character of the parameter content changed**.

All three parts are essential:

*   **The tool name** must start with `self.`, since the server claims it by that prefix.
*   **The description** is documentation written for the large model, not a comment for humans. It must state what each value means, what the default is, and what the unit is - the model sees only this text, and if something is missing it will pass `brightness` as 255 (outside 0-100).
*   The `min` / `max` in the **parameter table** are checked by the server, and out-of-range arguments are rejected in the cloud, never reaching the board.

The other two tools, `self.leds.set_color` and `self.leds.set_one`, have exactly the same structure with different parameters; look from line 557 of `main.cpp` onward.

## Compiling and Uploading

The program for this project is the project in the code package, and **it just needs opening in the Arduino IDE, compiling, and uploading - no separate bin file to flash**. The project is already written and not a single line needs changing.

### Preparation

1. Install **Arduino IDE 2.x** and **ESP32 board support package 3.2.0** per the [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>) (the Xiaozhi library is precompiled and tends to fail linking across major versions).
2. Import two libraries from the course resource package: in the IDE use Sketch -> Include Library -> Add .ZIP Library and select `AI_Chatbot.zip` and `lvgl_slim.zip`, then restart the IDE. Both libraries are in the package, so there is no need to fetch them from the library manager.
3. Connect the board with the USB cable and note the serial port that appears under Tools -> Port (for example `COM20`).

### Step 1: Open the Project's .ino

Double-click `Project29_Xiaozhi_AI_Voice_Light_Control.ino` (or choose it with File -> Open in the IDE) to open the project.

![Img](../../media/xiaozhi_step1_open_project_ino_project29.png)

> The `.ino` of the same name is only an **empty entry point** for the IDE to recognise, and it says `Important: Do not add code in this file!`; the real program is `main.cpp` in the same directory. **Do not write code in the `.ino`.**

### Step 2: Set the Tools Menu Options

First select `ESP32S3 Dev Module` under Tools -> Board -> esp32 (red boxes 1 to 4 in the screenshot):

![Img](../../media/xiaozhi_step2_select_esp32s3_dev_module.png)

Then set the four items marked 1-4 with red boxes:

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
>
> **PSRAM must be set to `OPI PSRAM`**: this board has eight-line PSRAM, and it compiles with it off, but the voice data then lacks buffering, so long sentences stutter or even restart.
> **Flash Size must be 16MB**: `partitions.csv` gives app0/app1 4.5MB each, and selecting 4MB reports insufficient space immediately.
> The `build_opt.h` in the project directory adds `-fno-exceptions -Wall -Werror -DLV_LVGL_H_INCLUDE_SIMPLE` for the compiler, and all four must be copied exactly: `-fno-exceptions` disables exceptions and `-Wall -Werror` treats warnings as errors, so using `try/catch` or leaving an ordinary warning fails the build; `-DLV_LVGL_H_INCLUDE_SIMPLE` makes LVGL use the simplified `#include "lvgl.h"`, and without it the LVGL headers in the project are not found and the build fails.

### Step 3: Compile and Upload

Confirm that Tools -> Port has the serial port corresponding to the board: if the dropdown only shows `COM1` or an unknown device, click "Select other board and port...", choose `COM20 Serial Port (USB)` in the dialog (your actual port number will differ), and confirm.

![Img](../../media/xiaozhi_step4_open_board_port_selector.png)

![Img](../../media/xiaozhi_step5_select_com20_port.png)

Then click the two buttons at the top left of the toolbar: **1 verify/compile (tick)** and **2 upload (arrow)**. In daily use just click **2 (upload)** and the IDE compiles and downloads automatically; the first compile takes about 2-4 minutes, and `Hard resetting via RTS pin...` at the bottom means success. Finally press **RST** on the board, and the screen lights up into the Xiaozhi interface.

![Img](../../media/xiaozhi_step6_verify_and_upload.png)

> If it hangs at `Connecting...` or the serial port is not found: hold **BOOT** down, press **RST** once, release **RST**, then release **BOOT**; once in download mode, click upload again.

## Provisioning and Voice Commands

### First-Time Provisioning

> If `Erase All Flash Before Sketch Upload` was `Enabled` during upload, the Wi-Fi provisioning information is erased with everything else, and the device enters provisioning mode again after boot, needing another provisioning pass; if it was changed to `Disabled` as described in "Compiling and uploading", the information is still there and it connects directly.

On the first boot after uploading, the device has no Wi-Fi information yet and automatically enters provisioning mode. Use **SmartConfig** for one-tap provisioning (the full steps, when to press BOOT to re-provision, and troubleshooting are all in [SmartConfig Provisioning Guide](<../3.3 SmartConfig_Provisioning_Guide.md>)):

1. Install **Espressif Esptouch** on the phone: search for **Esptouch** in the phone's app store (developer Espressif) and install it (if the Android store does not have it, download the APK from [GitHub Releases](https://gh-proxy.com/https://github.com/EspressifApp/EsptouchForAndroid/releases/download/v2.4.0/esptouch-v2.4.0.apk)).
2. Open the app and choose **EspTouch** (or **EspTouch V2**) under **Home** on the first page; it must match the `kSmartConfigType` setting in the code (we normally choose EspTouch).
3. Enter the Wi-Fi password, tap **Confirm**, and wait 10-60 seconds; **EspTouch Complete** popping up means provisioning succeeded, and the board connects to the server automatically with an expression animation on the screen.

> The phone must be on a 2.4GHz Wi-Fi network, since the ESP32-S3 does not support 5GHz; if the router combines 2.4GHz and 5GHz under one name, split them into two Wi-Fi names in the router settings and have the phone connect to the 2.4GHz one.

### How to Talk to It

Press BOOT once to trigger a session; no need to hold it. Watch the status bar at the top of the screen for **Listening** - that means it is listening, so once you see Listening you can speak, and no button is needed after speaking. Pressing BOOT again aborts the current session or interrupts the announcement; after about 1.5 seconds of standby it enters the next round automatically. It shows no spinning "thinking" text; while thinking only the expression at the top left changes, and then it answers from the speaker.

![Img](../../media/smartconfig_06_listening_screen.png)

The sentences below can be said directly and will definitely take effect, with the arguments the program actually receives in parentheses:

| What you say | What the program does |
|---|---|
| Turn on the red lights | `set_color(color=red, state=true)` |
| Turn off the blue lights | `set_color(color=blue, state=false)` |
| Turn all the lights on | `set_mode(mode=static, color=all, brightness=100)` |
| Do a chase effect | `set_mode(mode=chase)` |
| Breathing light, brightness 30 | `set_mode(mode=breath, brightness=30)` |
| Turn all the lights off | `set_mode(mode=off)` |
| Turn on only the leftmost one | `set_one(index=0, state=true)` |
| Turn off the 5th one | `set_one(index=4, state=false)` |
| Turn the volume down | `set_volume(...)` |

If it does not respond, first check whether the status bar at the top shows `Listening` (if not, it is not awake yet, so press BOOT once more); when `emotion=thinking` the screen only shows a thinking face in the expression slot and the serial port prints `emotion: thinking`, with no "thinking" text on screen.

## Experiment Steps

1. Power off, plug the TFT screen directly into the TFT screen port at the top right per "Hardware setup" (silkscreen G V 20 21 38 40 41 42) (no jumper wires), and connect the microphone, amplifier, and 6 LEDs per the table, checking in particular that each LED has its 220 ohm resistor.
2. Power up and confirm the screen lights normally (if not, check BL and 3V3 first).
3. Compile and upload this project with the settings above, and restart.
4. Complete SmartConfig provisioning with Espressif Esptouch per "First-time provisioning".
5. Say the commands in the table above in turn and watch the LEDs change and the speaker reply.

## Expected Results

After successful provisioning the screen shows an expression animation, and the on-board LED stays lit to indicate the server connection.
Press BOOT once, wait for Listening at the top of the screen, then say "turn on the red lights"; no button is needed afterwards, and about 2 seconds later the speaker answers "OK, the red lights are on" while the 1st and 2nd red LEDs light.
Say "do a chase effect" and the 6 LEDs light from left to right like a marquee; say "breathing light, brightness 30" and all 6 dim and brighten slowly together at a low overall level.
The serial monitor (115200) prints a line such as `on mcp tool call: self.leds.set_color, red, state 1`, showing the tool call really reached the board.
Serial Output:
![Img](../../media/arduino_serial-29.png)

## FAQ and Safety Tips

**Problem: an error after clicking upload, compilation failure, or a message about insufficient space**
Cause: the Tools menu options in step 2 were not set per the tutorial - the board is not `ESP32S3 Dev Module`, or Flash Size is still `4MB`, Partition Scheme still `default`, PSRAM still `Disabled`, and the Xiaozhi project fails to compile or upload.
Fix: go back to "Step 2: set the Tools menu options" and check each item: Tools -> Board -> esp32 and select `ESP32S3 Dev Module`; Flash Size `16MB (128Mb)`; Partition Scheme `Custom`; PSRAM `OPI PSRAM`; Erase All Flash Before Sketch Upload `Enabled` for the first Xiaozhi flash or when returning to Xiaozhi from another program, `Disabled` for a re-upload after a code change or switching between 29 and project 32. Click upload again after the changes; if it still errors, close the Arduino IDE, reopen the project, and upload once more, and paste the lines containing `error:` from the output at the bottom.
**Problem: the screen stays black with only the on-board LED lit**
Cause: the TFT screen is not aligned and fully seated in the TFT port, or the BL / SPI pins are not connected.
Fix: first measure whether the TFT port silkscreen V has 5V (the TFT port provides it); then check whether BL is aligned with IO42 - with BL left unconnected the screen has a picture but is not lit at all, which is easily mistaken for not starting up.

**Problem: the screen shows an expression but it ignores you when you speak**
Cause: the microphone's I2S wires are in the wrong order, or it has not entered listening.
Fix: the microphone is IO5 (SCK), IO4 (WS), IO6 (DIN), and all three must be in place; swapping SCK and WS gives no sound at all. Also confirm you press BOOT and wait for Listening at the top of the screen before speaking, and that no button is needed after speaking.

**Problem: a voice command is given but the LEDs do not light**
Cause: LED polarity is reversed, or a missing resistor holds the pin down.
Fix: the LED long leg must face the board pin side (through the resistor) and the short leg to GND; test the 6 LEDs one at a time, starting with "turn on only the leftmost one" to verify index 0.

Safety note: LEDs must always have a current-limiting resistor, since connecting one straight to 3.3V destroys it instantly; do not turn the speaker volume all the way up, both to protect your hearing and to protect the amplifier.
