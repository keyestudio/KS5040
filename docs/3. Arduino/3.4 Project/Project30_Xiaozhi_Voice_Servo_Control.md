# Project 30: Xiaozhi Voice Servo Control

## Overview

Have the Xiaozhi AI voice assistant turn a servo to a given angle, focusing on the servo's wiring and power supply, and on how a continuous quantity like angle is conveyed by voice.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `AI_Chatbot.zip` and `lvgl_slim.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| Keyestudio 9G 23*12.2*29mm with cross arm, blue, 90 degrees (not self-locking when unpowered) x1 | ![Img](../../media/thumb_servo_9g.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x13 (for the servo, microphone, and amplifier; the TFT plugs in directly and needs none) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The **9G servo** is a "motor that holds a position": give it an angle and its output shaft turns there and stays locked, unlike an ordinary motor that only keeps spinning. Inside are a small DC motor, a set of reduction gears, a potentiometer, and a control chip - the potentiometer measures the current angle, the chip compares it with the target, turns toward it by the difference, and stops when they match.
Its three wires are **brown (GND), red (VCC), and orange (signal)**. The signal wire does not take a voltage level but a train of pulses with a 20ms period, where a 0.5ms pulse means 0 degrees and 2.5ms means 180 degrees.
The **Xiaozhi program** wraps this up as a tool, so the large model only has to supply an integer from 0 to 180 and the program does the pulse-width conversion.

**9G Servo (KS0209)**

|Item|Specification|
| --- | --- |
| Type | 9G micro servo (small motor + reduction gears + potentiometer + control chip) |
| Pin | 3 wires: brown = GND, red = VCC, orange = signal |
| Power Supply | 4.8-6V; can connect directly to the board's red V (5V) and black G (GND) |
| Operating Mode | 50Hz PWM (20ms period); pulse width sets the angle |
| Angle | 0.5ms to 0 degrees, 2.5ms to 180 degrees |
| Current | About 200mA unloaded, 600-750mA when stalled |
| Common Uses | Pan-tilt mounts, robot joints, automatic doors |

> Note: the nominal spec often says about 90 degrees (1000-2000 µs); this project uses 0.5-2.5ms for 0-180 degrees, and it is normal for an individual servo not to quite reach 180.

## How It Works

Servo control is essentially PWM, but it must be distinguished from ordinary LED PWM:

| | LED dimming | Servo positioning |
|---|---|---|
| Frequency | Around 1kHz | Fixed 50Hz (20ms period) |
| Key quantity | Duty cycle = brightness | High level **duration** = angle |
| Duty cycle range | 0-100% | 2.5%-12.5% (0.5ms-2.5ms) |

50Hz means a 20ms period, so 0.5ms is only 2.5% and 2.5ms is 12.5%. The servo's duty cycle range is therefore very narrow: at 8-bit resolution (256 levels) only levels 6-32, just 26 of them, are usable, which is far too coarse; the program uses **14-bit resolution** (16384 levels), where 0.5ms is 410 and 2.5ms is 2048, dividing 180 degrees into over a thousand steps so the motion is smooth.

The Xiaozhi program registers two servo tools:

| Tool name | Specification | Behaviour |
|---|---|---|
| `self.servo.set_angle` | angle: 0-180 | Turn to the given angle and **stay there** |
| `self.servo.sweep` | angle: 0-180; hold_ms: 100-30000 | Turn there, **hold for a while**, then **automatically return to the previous angle** |

The difference between the two tools matters. "Turn the servo to 90 degrees" uses `set_angle`; "turn the servo to 90 degrees, wait 2 seconds, then come back" uses `sweep`. The tool description states this rule, so the large model picks the right one by itself - and that is the core idea of adding peripherals to Xiaozhi: **describe the usage scenario clearly in natural language so the model knows when to use which tool**.

![Img](../../media/diagram_30_servo_pwm.png)

## Hardware Setup

The Xiaozhi base (TFT + microphone + amplifier) is wired as in the voice light control experiment, with the TFT plugged directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) and no jumper wires; that is not repeated here, and only the servo part is covered.

### Servo Wiring

| Servo wire | Where it goes | Description |
|-------|---------|------|
| Brown wire (GND) | Board black G (GND) | Common ground with the board |
| Red wire (VCC) | Board red V (5V) | The servo is powered from the board |
| Orange wire (signal) | Right side header (silkscreen IO11, GPIO11) | 50Hz PWM input |

**Power notes**: the stall current of a 9G servo can reach 600-750mA, but this project uses only one, drawing about 200mA unloaded, so it can take power straight from the board's red V (5V), with the brown GND to the board's black G for a common ground and the orange signal wire to IO11; always power off before wiring, and make sure V and GND are not reversed.

Suggested wiring order: connect GND first (servo brown to the board's black G), then the servo VCC (red to the board's red V), and finally the signal wire (orange to IO11). Reversing the order can easily burn out the servo.

![Img](../../media/fritzing_30_xiaozhi_servo.png)

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while the servo is still wired per the table above.

## Key Code

The project again has the structure of a "thousand-line `main.cpp` plus a 377-byte empty `.ino` shell", with voice, screen, and audio all in `main.cpp`. The only new part in this project is the servo block.

> The code below is excerpted verbatim from `main.cpp`: `// ...` marks statements unrelated to this project that were omitted; **the Chinese comments at line ends were added by the tutorial for explanation and are not in the source**; parameter tables were merged for readability, with values and format unchanged. The code in the project is the authoritative compilable version.

### 1. Four Constants Decide the Precision

```cpp
// Servo (SG90/MG996R): 50 Hz PWM, 0.5-2.5 ms maps to 0-180 deg
// Signal on IO11; power from an external 5 V supply sharing ground, not from the board's 5 V pin
// Note: ESP32-S3 LEDC has a 14-bit counter, so resolution must be <= 14 or ledcAttach returns false
// Channels 0/1 share timer 0 and the backlight analogWrite uses a low channel, so use channel 4 (timer 2)
constexpr gpio_num_t kServoPin = GPIO_NUM_11;
constexpr uint8_t kServoChannel = 4;
constexpr uint32_t kServoFreqHz = 50;
constexpr uint8_t kServoResolutionBits = 14;
constexpr int kServoMaxAngle = 180;
constexpr uint32_t kServoMinDuty = 410; // 0.5ms
constexpr uint32_t kServoMaxDuty = 2048; // 2.5ms
```

`410` and `2048` are calculated, not arbitrary:

*   At 14-bit resolution the count range is 0-16383, and one 20ms period corresponds to 16384 counts, which is about 0.819 counts per microsecond.
*   0.5 ms = 500 μs × 0.819 ≈ **410**
*   2.5 ms = 2500 μs × 0.819 ≈ **2048**

If it were switched to 8-bit resolution, 0.5ms would be only 6 and 2.5ms only 32, compressing 180 degrees into 26 steps - that is where the earlier "too coarse" came from, and it visibly jumps from step to step.

### 2. Converting the Angle to a Duty Cycle

```cpp
bool ServoWriteAngle(int angle) {
  if (angle < 0) {
    angle = 0;
  }
  if (angle > kServoMaxAngle) {
    angle = kServoMaxAngle; // clamp out-of-range values so the servo never hits its stop
  }
  // Attach once only, a repeated attach fails
  if (!g_servo_attached) {
    g_servo_attached = ledcAttachChannel(kServoPin, kServoFreqHz, kServoResolutionBits, kServoChannel);
    if (!g_servo_attached) {
      return false;
    }
  }
  const uint32_t duty = kServoMinDuty + (kServoMaxDuty - kServoMinDuty) *
                                             static_cast<uint32_t>(angle) /
                                             static_cast<uint32_t>(kServoMaxAngle);
  ledcWrite(kServoPin, duty);
  g_servo_current_angle = angle;
  return true;
}
```

> The source has an extra `printf` debug line inside the `if` body, omitted here; it does not affect the logic.

The core is one line of linear interpolation: `410 + (2048 - 410) * angle / 180`. 0 degrees gives 410, 180 degrees gives 2048, and everything between is proportional.

The detail most easily tripped over is `kServoChannel = 4`: the ESP32-S3 LEDC has 4 timers and 8 channels, and **channels 0/1 share timer 0**, while TFT backlight dimming already occupies a low-numbered channel. If the servo also used a low channel, the two different frequencies would overwrite each other's timer configuration, showing up as the screen flickering once and the servo twitching once. So channel 4 (timer 2) is used.

### 3. Two Tools Told Apart by Their Descriptions

```cpp
engine.AddMcpTool("self.servo.set_angle", // turn there and stay
                  "Rotate the servo motor connected to GPIO11 and leave it there. "
                  "angle is in degrees, 0 to 180. "
                  "If the user wants to turn, wait, then turn back, use self.servo.sweep instead.",
                  { { "angle", ai_chatbot::ParamSchema<int64_t>{ .default_value = std::nullopt, .min = 0, .max = 180 } } });

engine.AddMcpTool("self.servo.sweep", // turn -> hold -> return automatically
                  "Move the servo to the given angle, hold it there for hold_ms milliseconds, "
                  "then automatically return to the previous angle. "
                  "Use this whenever the user asks to turn and then turn back.",
                  { { "angle", ai_chatbot::ParamSchema<int64_t>{ .default_value = std::nullopt, .min = 0, .max = 180 } },
                    { "hold_ms", ai_chatbot::ParamSchema<int64_t>{ .default_value = std::nullopt, .min = 100, .max = 30000 } } });
```

> As in the previous project, the parameter table is spread over several lines in the source and is merged into one here, with the content unchanged.

Note the sentence at the end of the `set_angle` description, `If the user wants to turn, wait, then turn back, use self.servo.sweep instead.` - this is **teaching the large model to choose**. "Turn 90 degrees" and "turn 90 degrees, wait 2 seconds, then come back" are close in wording, and only this guidance tells them apart. The same is said in the `sweep` description, so the two point at each other and the model finds it whichever it asks about.

The "return automatically after holding" behaviour of `sweep` likewise avoids `delay()`:

```cpp
// Call once per loop(): swing back to the original angle when due, without blocking
void ServoServiceReturn() {
  if (g_servo_return_at_ms == 0) {
    return; // nothing is scheduled
  }
  // Compare a signed difference to survive millis() wrap-around
  if (static_cast<int32_t>(millis() - g_servo_return_at_ms) < 0) {
    return; // not due yet
  }
  g_servo_return_at_ms = 0;
  ServoWriteAngle(g_servo_return_angle);
}
```

Subtracting with `int32_t` and then testing for a negative value is to survive `millis()` overflowing to zero after 49 days; comparing directly would misjudge at the wrap, and the servo would never get its recentre command.

## Compiling and Uploading

This project is **another separate project**, not a parameter change on top of another one - every Xiaozhi experiment has its own `main.cpp` with different registered tools. Uploading this program overwrites the previous light control program on the board entirely, and one board can only hold one program at a time.

### Step 1: Open the Project's .ino

Double-click `Project30_Xiaozhi_Voice_Servo_Control.ino` (or choose it with File -> Open in the IDE) to open the project.

![Img](../../media/xiaozhi_step1_open_project_ino_project30.png)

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

Both this project and the previous one flash Xiaozhi, so when switching projects set `Erase All Flash Before Sketch Upload` to `Disabled` before uploading and the Wi-Fi provisioning information is kept, with no re-provisioning needed; only when the board holds an unrelated program, or when Xiaozhi is flashed for the first time, should it go back to `Enabled` and erase once. If it will not connect or keeps restarting after switching to `Disabled`, set it back to `Enabled` and flash once more.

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
| Turn the servo to 90 degrees | `set_angle(angle=90)` |
| Turn the servo to 0 degrees | `set_angle(angle=0)` |
| Turn the servo to 180 degrees | `set_angle(angle=180)` |
| Turn the servo to 45 degrees, wait 3 seconds, then come back | `sweep(angle=45, hold_ms=3000)` |
| Wave the servo | `sweep(...)` (the model chooses a small angle and a short time) |
| Swing the servo back and forth three times | three consecutive `sweep` calls |
| Louder | `set_volume(...)` |

The angle is an integer, so saying "turn to 90.5 degrees" gets truncated to 90 - the server sends an integer and the fractional part is lost; this is a limitation of the protocol, not a servo inaccuracy.

## Experiment Steps

1. Power off, and set up the Xiaozhi base (as in the voice light control experiment).
2. Wire the servo per the table above: brown to the board's G (GND), red to the board's V (5V), orange to IO11.
3. After checking the wiring, power up and confirm the screen displays normally.
4. Compile and upload this project's code with the settings above, restart, and complete SmartConfig provisioning with Espressif Esptouch per "First-time provisioning".
5. Say "turn the servo to 0 degrees", "turn to 90 degrees", and "turn to 180 degrees" in turn, and watch the position of the servo arm.
6. Then say "turn the servo to 45 degrees, wait 3 seconds, then come back" and watch the whole process of turning, waiting, and returning to the original position automatically.

## Expected Results

Say "turn the servo to 90 degrees" and the arm moves smoothly to the middle position and holds still, while the speaker answers "the servo is now at 90 degrees".
Say "turn to 0 degrees" and "turn to 180 degrees" and the arm goes to the far left and far right ends respectively.
Say "turn to 45 degrees, wait 3 seconds, then come back" and the servo first turns to 45 degrees, holds for about 3 seconds (a faint hum of holding can be heard), and then returns automatically to the angle it had before you spoke.
The serial port (115200) prints records such as `on mcp tool call: self.servo.set_angle, angle: 180`.
Serial Output:
![Img](../../media/arduino_serial-30.png)

## FAQ and Safety Tips

**Problem: an error after clicking upload, compilation failure, or a message about insufficient space**
Cause: the Tools menu options in step 2 were not set per the tutorial - the board is not `ESP32S3 Dev Module`, or Flash Size is still `4MB`, Partition Scheme still `default`, PSRAM still `Disabled`, and the Xiaozhi project fails to compile or upload.
Fix: go back to "Step 2: set the Tools menu options" and check each item: Tools -> Board -> esp32 and select `ESP32S3 Dev Module`; Flash Size `16MB (128Mb)`; Partition Scheme `Custom`; PSRAM `OPI PSRAM`; Erase All Flash Before Sketch Upload `Enabled` for the first Xiaozhi flash or when returning to Xiaozhi from another program, `Disabled` for a re-upload after a code change or switching between 29 and project 32. Click upload again after the changes; if it still errors, close the Arduino IDE, reopen the project, and upload once more, and paste the lines containing `error:` from the output at the bottom.

**Problem: the servo keeps twitching, or jams at a particular angle and stops**
Cause: it has mechanically hit its limit, or the board's 5V supply has poor contact.
Fix: confirm the servo arm is not hitting the desk or another structure - 0-180 degrees is the servo's mechanical range and going beyond it stalls it with a continuous high current; then check that the red V and black G wires are firmly connected.

**Problem: saying "turn 90 degrees" produces no servo movement and no mcp output on the serial port**
Cause: the board is still running the old light control project, which has no servo tools.
Fix: upload this project again (`Project30_Xiaozhi_Voice_Servo_Control`). A way to tell: ask it "what can you control", and it will not claim tools the program does not have.

**Safety note**: always power off before wiring or plugging/unplugging servo wires, since hot-plugging the signal wire can damage the IO; do not reverse the board's V and GND, as that immediately burns out the chip inside the servo; a stalled servo gets hot, so cut the power at once if it feels hot to the touch, and never force the arm of a powered servo by hand.
