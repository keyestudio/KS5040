# Project 31: Xiaozhi Voice Ultrasonic Distance Measurement

## Overview

Connect an HC-SR04 to the Xiaozhi AI and just ask "how far ahead is it" to measure distance and get a spoken answer, learning how to turn a numeric result into natural language.

> <span style="color: rgb(255, 76, 65);">**Import the libraries this project needs**: this project uses `AI_Chatbot.zip` and `lvgl_slim.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you are not sure how to import a library, see [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
|ESP32S3 Pro Development Board ×1| ![Img](../../media/thumb_dev_board.png) |
| Keyestudio 1.54 inch TFT display module, black, RoHS x1 | ![Img](../../media/thumb_tft_1_54.png) |
| keyestudio DIY electronic building block ICS microphone module, black, eco-friendly ×1 | ![Img](../../media/thumb_ics_mic.png) |
| keyestudio DIY electronic building block I2S audio power amplifier module (with headphone jack), black, eco-friendly ×1 | ![Img](../../media/thumb_i2s_amp.png) |
| Speaker 8Ω 2W ×1 | ![Img](../../media/thumb_speaker.png) |
| HC-SR04 ultrasonic sensor module with straight male header pins, eco-friendly ×1 | ![Img](../../media/thumb_hc_sr04.png) |
| Jumper wire, male-to-female 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL, RoHS x14 (5 for the Xiaozhi base microphone + 5 for the amplifier + 4 for the ultrasonic module; the TFT plugs in directly and the speaker uses screw terminals, so neither needs jumper wires) | ![Img](../../media/thumb_dupont_mf.png) |

## Getting to Know the Components

The **HC-SR04 ultrasonic module** has four pins: VCC, Trig, Echo, and GND, and the two silver cylinders on the front are the ultrasonic transducers - one transmits (the T end) and one receives (the R end).
It has the transmit driver and receive amplifier built in, exposing only the "trigger" and "echo" signal lines, which makes it as simple to use as a switch: give Trig a 10 microsecond high level and it sends eight 40kHz pulses itself, then waits for the echo.
**Key specifications**: VCC is **5V** (it works from 4.5-5.5V, and at 3.3V it cannot measure distance), and with insufficient power the echo is very weak and readings come and go; Trig/Echo are 3.3V signal pins, so do not connect 5V - Trig counts anything above 2V as high, so 3.3V drives it fine.

**HC-SR04 Ultrasonic Module (MD0487)**

|Item|Specification|
| --- | --- |
| Type | HC-SR04 ultrasonic distance module |
| Pin | 4 pins: VCC / Trig / Echo / GND |
| Power Supply | 5V (4.5-5.5V); at 3.3V it cannot measure distance |
| Operating Mode | Hold Trig high for 10 µs and the module sends eight 40kHz pulses itself |
| Echo | The length of the high on Echo equals the round-trip time; distance (cm) = time (us) / 58 |
| Range | 2-450cm, 0.3cm accuracy, sensing angle 15 degrees or less |
| Common Uses | Parking radar, robot obstacle avoidance, water-level detection |

> Note: VCC must go to 5V (red V in the top digital area); at 3.3V it cannot measure distance. Trig/Echo are 3.3V signal pins - do not connect them to 5V.

## How It Works

The principle is echolocation, the same method bats use:

1. Trig receives a high level of at least 10 µs, and the module emits eight 40kHz ultrasonic pulses.
2. The sound travels through the air and reflects off an obstacle.
3. The Echo pin stays **high** from the moment of transmission to the moment of reception, and the width of that high level is how far the sound travelled round trip.
4. The speed of sound is about 340m/s = 0.034cm/us. Distance = high level duration (us) x 0.034 / 2.

The division by 2 is because the sound makes both the outbound and return trip. So a 1000 µs high level corresponds to about 17cm.

**The Echo signal line needs only one jumper wire straight through**: Echo plugs directly into the board's **IO13**, with no resistor and no divider in between (the module still needs all four wires VCC, GND, Trig, and Echo, as in the wiring table below; "one wire" here refers specifically to the Echo signal line needing no divider). HC-SR04's Trig/Echo are 3.3V signal pins, so do not connect 5V, and a direct connection to IO13 gives stable readings - this project's code is written for a direct IO13 connection too. One warning: the wire must be pushed all the way in, and **never plug or unplug it while powered**, since the level glitches from a loose wire damage pins more than a direct connection does.

The Xiaozhi program registers 9 MCP tools, 5 of them ultrasonic:

| Tool name | Specification | Return value |
|---|---|---|
| `self.audio_speaker.set_volume` | `volume` (0-100) | Sets the volume |
| `self.audio_speaker.get_volume` | None | Current volume |
| `self.led.set` | `state` (true/false) | Sets the on-board LED |
| `self.led.get` | None | On-board LED state |
| `self.sonar.read_distance` | None | Distance in centimetres; -1 when no echo is received |
| `self.sonar.watch` | `seconds`, `threshold_cm` | Starts continuous monitoring |
| `self.sonar.set_threshold` | `threshold_cm` | Sets the alarm threshold |
| `self.sonar.watch_stop` | None | Stops continuous monitoring |
| `self.sonar.beep` | `times` | Beeps |

Note that it returns a **number**, not a sentence; turning that number into plain speech is the large model's job. So for the same distance it may answer "about 23 centimetres" or "quite close, about a hand's width away" - which does not affect accuracy.

![Img](../../media/diagram_31_ultrasonic.png)

## Hardware Setup

The Xiaozhi base (TFT + microphone + amplifier) is wired as in the voice light control experiment, with the TFT plugged directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) and no jumper wires; only the ultrasonic part is covered here.

### Four Wires Plugged Straight In

| HC-SR04 pin | Where it goes | Description |
|-------------|---------|------|
| VCC | Board 5V header | Must be 5V; at 3.3V it cannot measure distance |
| GND | Board GND | Common ground |
| Trig | Right side header (silkscreen IO12, GPIO12) | Trigger signal, driven directly at 3.3V |
| Echo | Right side header (silkscreen IO13, GPIO13) | Echo signal, one jumper wire straight in |

Trig is "the board outputs to the module", and the HC-SR04 recognises a 3.3V high level (its input threshold is about 2V); Echo is "the module outputs to the board", and this project feeds it straight into IO13. Trig/Echo are 3.3V signal pins, so do not connect 5V. Do not swap the two signal wires: Trig to IO12 and Echo to IO13, or it simply never measures anything.

![Img](../../media/fritzing_31_xiaozhi_wave.png)

In the figure the TFT's 8 wires are shown as a flat-cable adapter for reference; in practice just plug the TFT screen directly into the TFT screen port at the top right (silkscreen G V 20 21 38 40 41 42) with no jumper wires, while the HC-SR04 is still wired per the table above.

## Key Code

This project mounts 9 tools on the Xiaozhi base, 5 of them ultrasonic. Only the three most important implementations are shown here.

> The code below is excerpted verbatim from `main.cpp`: `// ...` marks statements unrelated to this project that were omitted; **the comments at line ends were added by the tutorial for explanation and are not in the source**; the code in the project is the authoritative compilable version.

### 1. Trig Sends a 10 µs Pulse

```cpp
// At the end of SonarPoll(): fires once every 150 ms
if (!s_meas_pending && static_cast<int32_t>(now - s_next_measure_ms) >= 0) {
    s_next_measure_ms = now + kWatchPeriodMs;
    s_echo_done = false;
    s_echo_width_us = 0;
    s_echo_rise_us = 0;
    digitalWrite(kSonarTrigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(kSonarTrigPin, HIGH);
    delayMicroseconds(10); // >= 10 us, or the module will not emit a burst
    digitalWrite(kSonarTrigPin, LOW);
    s_meas_start_ms = millis();
    s_meas_pending = true; // mark that the burst is out and we now wait for the echo
}
```

Note that after `delayMicroseconds(10)` it **only leaves a marker and returns**, without waiting here for the echo. The moment the echo arrives is handled by an interrupt, and `loop()` carries on running the voice side.

### 2. Echo Is Timed with an Interrupt, Not by Spinning

```cpp
void IRAM_ATTR OnSonarEchoIsr() {
  if (digitalRead(kSonarEchoPin) == HIGH) {
    s_echo_rise_us = micros(); // rising edge: remember the departure time
  } else if (s_echo_rise_us != 0) {
    s_echo_width_us = micros() - s_echo_rise_us; // falling edge: difference = high-level width
    s_echo_rise_us = 0;
    s_echo_done = true;
  }
}
```

Project 9 used `pulseIn()`, which internally just waits - up to 1 full second. This project's `loop()` also has to run speech recognition and alarm tones, so it must never block. So an interrupt is used instead: any change on the pin calls this function, which records the time difference and exits at once, leaving the main loop to do its job.

`IRAM_ATTR` cannot be omitted - it places the function in internal RAM so it still executes while a Wi-Fi interrupt preempts or while the Flash is being read or written, otherwise it would occasionally crash.

### 3. Converting the Width to Centimetres

```cpp
if (s_echo_done) {
  const uint32_t width_us = s_echo_width_us;
  s_echo_done = false;
  s_echo_width_us = 0;
  s_last_distance_cm = (width_us == 0) ? -1 : static_cast<int32_t>(width_us / 58);
  s_meas_pending = false;
  ...
} else if (now - s_meas_start_ms > kWatchEchoTimeoutMs) {
  s_last_distance_cm = -1; // no echo
  s_meas_pending = false;
}
```

Dividing by 58 is the simplified form of `x 0.034 / 2`: the speed of sound is 0.034 cm/us, the round trip means dividing by 2, and combined that is `1/58 = 0.01724 cm/us`, exactly the one-way factor.

Both places must return `-1`: `width_us == 0` means an echo was received but the width could not be computed, and the timeout branch means no echo at all. **It must not return 0**, or the layer above would treat it as touching an obstacle and drive the alarm tone to full.

### 4. The Tool Returns Only a Number, Not a Sentence

```cpp
engine.AddMcpTool("self.sonar.read_distance", // tool name
                  "Read the distance measured by the HC-SR04 ultrasonic sensor, "
                  "in centimeters. Returns -1 if there is no echo.", // tool description
                  {
                      // empty
                  }  // parameter schema
);
```

The parameter table is empty - measuring a distance needs no parameters. The description states two things clearly: **the unit is centimetres** and **-1 means no echo**. From that the model knows to say "might be too far or blocked" for "nothing measured", instead of blurting out "distance minus 1 centimetre".

The other four tools (`watch`, `set_threshold`, `watch_stop`, `beep`) are all from line 403 of `main.cpp` onward, with the same structure and only more complex parameters and descriptions - the description of `self.sonar.watch` runs to a dozen lines, specifically reminding the model to convert "half a metre" into 50 before passing it.

## Compiling and Uploading

In this project, Trig/Echo on IO12 and IO13 are hard-coded in `main.cpp`, so the wiring must match the program.

### Step 1: Open the Project's .ino

Double-click `Project31_Xiaozhi_Voice_Ultrasonic_Distance_Measurement.ino` (or choose it with File -> Open in the IDE) to open the project.

![Img](../../media/xiaozhi_step1_open_project_ino_project31.png)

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
+
> If it hangs at `Connecting...` or the serial port is not found: hold **BOOT** down, press **RST** once, release **RST**, then release **BOOT**; once in download mode, click upload again.

Uploading the wrong project shows up clearly: ask "how far ahead" and it answers "I cannot measure that right now" or simply chats about something else - because that program has no distance tool at all (this project registers 9 MCP tools, 5 of them ultrasonic).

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
| How far ahead is it | `read_distance()` |
| Measure the distance | `read_distance()` |
| How far is the wall | `read_distance()` |
| Measure the distance from the table to my hand | `read_distance()` |
| Measure three times in a row and tell me | three consecutive `read_distance()` calls |

## Experiment Steps

1. Power off and set up the Xiaozhi base.
2. Use jumper wires to connect the HC-SR04's GND, Trig, and Echo to the board (GND to GND, Trig to IO12, Echo to IO13), pushing all wires fully in; **leave VCC unconnected for now** and connect it after uploading and provisioning are done.
3. Compile and upload this project with the settings above, restart, and complete SmartConfig provisioning with Espressif Esptouch per "First-time provisioning".
4. **Finally connect VCC to the board's 5V**, and after power-up the serial port (115200) should start normally and the speaker should give 3 self-test beeps (1200Hz, 130ms each, 160ms apart); if not, check the volume, wiring, or amplifier.
5. Hold your palm about 20cm directly in front of the module and say "how far ahead is it".
6. Change the palm distance (10cm, 30cm, 50cm) and repeat the question, recording the answers.
7. Point the module into open space (beyond about 5 metres; the 30ms timeout in the program corresponds to about 5m) and ask again, and observe how it answers "cannot measure".

## Expected Results

At power-up you first hear 3 short self-test beeps; hold your palm at 20cm and say "how far ahead is it", the screen shows Listening at the top, and about 2 seconds later the speaker answers "about 20 centimetres".
The closer the distance the shorter the answer, and at 30cm and 50cm the numbers grow accordingly, with the error usually within 1cm.
Asked while pointing into open space, the answer is something like "no echo detected" or "no obstacle ahead" - because the program returned -1.
The serial port (115200) prints records such as `on mcp tool call: self.sonar.read_distance, 1455 µs, 25 cm`, where the trailing 1455 µs is the echo duration and 25 cm the converted distance.
Serial Output:
![Img](../../media/arduino_serial-31.png)

## FAQ and Safety Tips

**Problem: an error after clicking upload, compilation failure, or a message about insufficient space**
Cause: the Tools menu options in step 2 were not set per the tutorial - the board is not `ESP32S3 Dev Module`, or Flash Size is still `4MB`, Partition Scheme still `default`, PSRAM still `Disabled`, and the Xiaozhi project fails to compile or upload.
Fix: go back to "Step 2: set the Tools menu options" and check each item: Tools -> Board -> esp32 and select `ESP32S3 Dev Module`; Flash Size `16MB (128Mb)`; Partition Scheme `Custom`; PSRAM `OPI PSRAM`; Erase All Flash Before Sketch Upload `Enabled` for the first Xiaozhi flash or when returning to Xiaozhi from another program, `Disabled` for a re-upload after a code change or switching between 29 and project 32. Click upload again after the changes; if it still errors, close the Arduino IDE, reopen the project, and upload once more, and paste the lines containing `error:` from the output at the bottom.
**Problem: it always answers "cannot measure", whatever obstacle you put in front**
Cause: the Trig/Echo wires are swapped, or Echo is not in IO13, or a jumper wire is not pushed in.
Fix: check Trig to IO12 and Echo to IO13 against the wiring table, unplug and replug them once; measure IO13 with a multimeter - near 0V at rest, jumping to a 3.3V high level during a measurement (Trig/Echo are 3.3V signal pins, so do not connect 5V).

**Problem: readings jump around, or occasionally stick at one or two fixed values**
Cause: poor contact on Echo or GND, or an unstable module supply.
Fix: power off and replug all four jumper wires, confirm VCC is on the **5V** header; replace a jumper wire that is too loose.

**Problem: VCC is on 3.3V and it occasionally measures but is extremely unstable**
Cause: the HC-SR04 needs a 5V supply.
Fix: VCC must go to the board's **5V** header. At 3.3V the transmit power is insufficient and the echo is very weak, showing up as intermittent readings.

**Safety note**: power off before wiring, and never reverse the HC-SR04's VCC and GND, as reversing them destroys the module immediately; with Echo connected straight to IO13 the wire must be firmly seated and **never plugged or unplugged while powered**; if a more power-hungry 5V module is used later, a divider on the signal line is still recommended; ultrasound is harmless to human ears, but do not transmit close to the ear for long periods.
