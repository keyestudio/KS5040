# Project 28: Wi-Fi Webpage Control Smart Home

## Overview

Build a Wi-Fi web page smart home where the data is visible: the page shows temperature and humidity, motion, and light in real time, the LED can be switched by hand, and it also turns on automatically when someone is present and it is dim.

> <span style="color: rgb(255, 76, 65);">**Import the libraries needed for this project**: this project uses `DHT_sensor_library.zip` from the [3.1 Resources Download](<../3.1 Resource_Download.md>) page. (If you don't know how to import a library, see the [Arduino IDE Tutorial](<../3.2 Arduino_IDE_Tutorial.md>))</span>

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board Keyestudio ESP32 S3 PRO ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard type 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| LED F5 red, short leg x1 | ![Img](../../media/thumb_led_red.png) |
| Resistor metal film colour-band 1/4W 1% 220Ω ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| Temperature/humidity sensor DHT11, RoHS x1 | ![Img](../../media/thumb_dht11.png) |
| Resistor, metal film colour band, 1/4W 1%, 10kΩ, tape and reel, RoHS x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Human infrared pyroelectric sensor, keyestudio 2021 new version, black, RoHS x1 | ![Img](../../media/thumb_pir.png) |
| Photoresistor 5516 ×1 | ![Img](../../media/thumb_ldr.png) |
| Jumper wire, male-to-male 20CM/40P x12 | ![Img](../../media/thumb_dupont_mm.png) |

> This project uses only one 10kΩ resistor, forming a divider with the photoresistor; the other resistor is 220 ohm, in series in the LED path for current limiting. DHT11 uses the module version, which already has a pull-up resistor on board, so DATA can go straight to IO47 with no external pull-up.

## How It Works

This project puts the four modules learned so far into one web page system:

| Module | Pin | Reading method | Shown on the page as |
| :--- | :--- | :--- | :--- |
| DHT11 temperature/humidity module | IO47 | Single-bus digital signal, module includes a pull-up | Temperature in C, humidity in % |
| PIR motion sensor | IO48 | Digital HIGH / LOW | Occupied / Empty |
| Photoresistor | IO2 | Analog 0-4095 after the divider | Light value; darker gives a smaller reading and brighter gives a larger one (dark about 300, bright about 1500) |
| LED | IO13 | Digital output | On / Off |

The ESP32S3 Pro board has a built-in Wi-Fi module that can join the home wireless network like a phone, and once connected it gets an IP address automatically; that address is the door number you type into the phone browser.

The web page part still uses HTTP: the phone browser asks the board for data, and the board packages the current values of the four sensors into a small piece of **JSON** text and sends it back, and the page then uses JavaScript to unpack it into cards. JSON is a key-value format, for example `{"t":26.5,"h":55}` means temperature 26.5 and humidity 55, readable by both people and programs.

The **auto mode rule** is a single sentence: **someone present AND the light reading below the threshold (that is, dim) -> turn the light on**. Those two conditions come from PIR and the photoresistor, which is exactly the most typical combination in home automation - a light-sensing automatic lamp and a PIR motion light, with the two conditions ANDed together here.

> **Note the direction of the reading**: in this kit the photoresistor connects to 3V3, the 10kΩ to ground, and the midpoint to IO2: covering it raises the resistance and lowers the midpoint voltage, so the reading gets **smaller** (about 300 when covered, about 1500 in normal indoor light) - a larger reading means brighter, which matches intuition. The code tests for "dark" with `lightValue < LIGHT_DARK` (threshold 900).

![Img](../../media/diagram_28_wifi_smarthome.png)

## Wiring Guide

**⚠️ Be sure to unplug the USB cable and disconnect power before working.**
The overall plan: the LED goes through 220 ohm to IO13; the DHT11 module straddles the breadboard centre gap with DATA straight to IO47 and VDD to 3.3V; the PIR module's three wires go to 5V, G, and IO48; the photoresistor and 10kΩ resistor form a divider with the midpoint on IO2.

| Component Pin | Board area and silkscreen | Description |
| :--- | :--- | :--- |
| LED anode (long leg) | Through 220 ohm to top digital area yellow S (silkscreen IO13, GPIO13) | Light control signal |
| LED cathode (short leg) | Black G header in the top digital area | Ground |
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | 3.3V supply |
| DHT11 DATA (pin 2) | Top digital area yellow S (silkscreen IO47, GPIO47) | Temperature/humidity data line |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Black G header in the top digital area | Ground |
| PIR VCC | Top digital area red V header | 5V supply |
| PIR OUT | Top digital area yellow S (silkscreen IO48, GPIO48) | Motion signal |
| PIR GND |Black G header in the top digital area|Ground|
| One end of the photoresistor | Bottom ANALOG area red 3V3 | Upper arm of the divider |
| Other end of the photoresistor + one end of the 10kΩ | **Same vertical column** in the middle of the breadboard | Forms the divider node |
| Other end of the 10kΩ resistor | Bottom ANALOG area black G | Lower arm of the divider |
| Divider node | Bottom ANALOG area **IO2** | Light signal |

Points to watch:

*   DHT11 goes to 3.3V (3V3 in the bottom POWER area) and PIR to 5V (red V in the top digital area); the photoresistor divider still uses 3V3 in the bottom ANALOG area.
*   The order of the DHT11's four pins must not be reversed: pin 1 VDD, pin 2 DATA, pin 3 unused, pin 4 GND.
*   The photoresistor and the 10kΩ resistor must be in the **same vertical column** on the breadboard for the node to connect, and then run a wire from that column to IO2.
*   Check everything after wiring before powering up; confirm the Wi-Fi name and password are correct before uploading.

![Img](../../media/fritzing_28_WIFI.png)

## Example Code

This code connects the board to Wi-Fi and turns the four sensors into a single live panel: the page refreshes the data every 2 seconds, and you can also switch the light by hand or switch it to auto mode.

```cpp
/*
 * Filename    : Project28_Wi-Fi_Webpage_Control_Smart_Home
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */
#include <WiFi.h>
#include <WebServer.h>
#include <DHT.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

#define LED_PIN    13
#define DHTPIN     47
#define DHTTYPE    DHT11
#define PIR_PIN    48
#define LIGHT_PIN  2
#define LIGHT_DARK 900    // Readings below this threshold count as dark (measured: covered ~300, normal indoor light ~1500)

DHT dht(DHTPIN, DHTTYPE);
WebServer server(80);

float temperature = 0;
float humidity = 0;
bool  motion = false;
int   lightValue = 0;
bool  ledState = false;
bool  autoMode = false;
unsigned long lastRead = 0;

const char* htmlPage = R"rawhtml(
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ESP32 Smart Home</title>
<style>
  body { font-family: Arial; text-align: center; padding: 16px; background:#1a1a2e; color:white; }
  h1 { color:#e94560; font-size:22px; }
  .cards { display:grid; grid-template-columns:repeat(2,1fr); gap:12px; margin:16px 0; }
  .card { background:#16213e; border-radius:12px; padding:14px 6px; }
  .card .label { font-size:13px; color:#a9b0c8; }
  .card .value { font-size:26px; font-weight:bold; margin-top:6px; color:#4dd0e1; }
  #status { font-size:20px; margin:14px 0; padding:10px; border-radius:8px; background:#16213e; }
  .btn { padding:14px 22px; font-size:17px; margin:5px; border:none; border-radius:10px; cursor:pointer; }
  .on  { background:#4CAF50; color:white; }
  .off { background:#f44336; color:white; }
  .aut { background:#2196F3; color:white; }
</style>
</head>
<body>
  <h1>ESP32 Smart Home</h1>
  <div class="cards">
    <div class="card"><div class="label">Temp</div><div class="value" id="t">--</div></div>
    <div class="card"><div class="label">Humidity</div><div class="value" id="h">--</div></div>
    <div class="card"><div class="label">Motion</div><div class="value" id="m">--</div></div>
    <div class="card"><div class="label">Light</div><div class="value" id="l">--</div></div>
  </div>
  <div id="status">LED: --</div>
  <button class="btn on"  onclick="ctl('on')">ON</button>
  <button class="btn off" onclick="ctl('off')">OFF</button>
  <button class="btn aut" onclick="setAuto()">AUTO</button>
<script>
  function refresh() {
    fetch('/data').then(r => r.json()).then(d => {
      document.getElementById('t').textContent = d.t + ' ℃';
      document.getElementById('h').textContent = d.h + ' %';
      document.getElementById('m').textContent = d.m ? 'Detected' : 'Clear';
      document.getElementById('l').textContent = d.l;
      document.getElementById('status').textContent =
        'LED: ' + (d.s ? 'ON' : 'OFF') + (d.a ? ' (Auto)' : ' (Manual)');
    });
  }
  function ctl(cmd) { fetch('/control?cmd=' + cmd).then(refresh); }
  function setAuto() { fetch('/auto').then(refresh); }
  setInterval(refresh, 2000);
  refresh();
</script>
</body>
</html>
)rawhtml";

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);
  pinMode(PIR_PIN, INPUT);
  dht.begin();

  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected! IP: " + WiFi.localIP().toString());

  server.on("/", []() {
    server.send(200, "text/html; charset=utf-8", htmlPage);
  });

  server.on("/data", []() {
    String json = "{\"t\":" + String(temperature, 1) +
                  ",\"h\":" + String(humidity, 0) +
                  ",\"m\":" + String(motion ? 1 : 0) +
                  ",\"l\":" + String(lightValue) +
                  ",\"s\":" + String(ledState ? 1 : 0) +
                  ",\"a\":" + String(autoMode ? 1 : 0) + "}";
    server.send(200, "application/json", json);
  });

  server.on("/control", []() {
    String cmd = server.arg("cmd");
    if (cmd == "on") {
      autoMode = false;
      ledState = true;
    } else if (cmd == "off") {
      autoMode = false;
      ledState = false;
    }
    digitalWrite(LED_PIN, ledState ? HIGH : LOW);
    server.send(200, "text/plain", "ok");
  });

  server.on("/auto", []() {
    autoMode = true;
    server.send(200, "text/plain", "ok");
  });

  server.begin();
  Serial.println("Web server ready. Open: http://" + WiFi.localIP().toString());
}

void loop() {
  server.handleClient();

  if (millis() - lastRead >= 2000) {
    lastRead = millis();

    float t = dht.readTemperature();
    float h = dht.readHumidity();
    if (!isnan(t)) temperature = t;
    if (!isnan(h)) humidity = h;

    motion = digitalRead(PIR_PIN) == HIGH;
    lightValue = analogRead(LIGHT_PIN);

    if (autoMode) {
      bool shouldOn = motion && (lightValue < LIGHT_DARK);
      if (shouldOn != ledState) {
        ledState = shouldOn;
        digitalWrite(LED_PIN, ledState ? HIGH : LOW);
      }
    }
  }
}
```

## Code Explanation

This program is like assigning a duty officer to the room: it keeps an eye on temperature, humidity, whether anyone is there, and whether the light is on, while writing the situation on a small blackboard so the phone can check at any time. Let us go through it block by block:

**1. Credentials, pins, and objects (global definition)**

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

#define LED_PIN    13
#define DHTPIN     47
#define DHTTYPE    DHT11
#define PIR_PIN    48
#define LIGHT_PIN  2
```

*   <span style="color: rgb(255, 76, 65);">`ssid` stores the SSID (wireless network name) and `password` the password; `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` in the code are placeholders that must be replaced with your own 2.4GHz Wi-Fi's real name and password (the phone must be on the same network) — one wrong character and it will never connect.</span>
*   The four definitions map one to one with the wiring table: LED to 13, DHT11 to 47, PIR to 48, photoresistor divider to 2, with no overlaps.
*   `LIGHT_DARK 900` is the boundary for "dark", and a reading **below** it counts as dark (in this kit covering the sensor gives about 300 and indoor light about 1500); rooms differ, so check the value on the page first and then set this threshold.
*   `WebServer server(80)` takes port 80, and `DHT dht(DHTPIN, DHTTYPE)` creates the sensor object.

**2. Periodic sampling (loop function)**

```cpp
    float t = dht.readTemperature();
    float h = dht.readHumidity();
    if (!isnan(t)) temperature = t;
    if (!isnan(h)) humidity = h;
```

*   Timing with a `millis()` difference is **non-blocking**: the source wraps the sampling in `if (millis() - lastRead >= 2000) { ... }`, and before 2 seconds it skips the whole if block (not a `return`), while `server.handleClient()` runs on every `loop()` so page responses are unaffected; changing this to `delay(2000)` makes the buttons seem dead.
*   `isnan()` filters out failed readings so the numbers on the page never suddenly become `nan`.
*   PIR outputs only a high or low level, so a high `digitalRead` means someone is present; the light reading is **0-4095, smaller when covered and larger when bright** (about 300 dark, about 1500 bright), so "dark" is tested with a less-than sign.

**3. Auto mode decision (loop function)**

```cpp
      bool shouldOn = motion && (lightValue < LIGHT_DARK);
```

*   `&&` is AND: the light turns on only when **both conditions hold**, so someone walking past in daylight does not switch it on needlessly.
*   A **less-than sign** is used here: in this kit covering the sensor lowers the reading (about 300), so only below the 900 threshold counts as "dark"; classrooms differ, so fine-tune `LIGHT_DARK` against the measured values on the page.
*   `if (shouldOn != ledState)` writes the pin only when the state changes, avoiding repeated `digitalWrite`.
*   Tapping "on/off" by hand exits auto mode automatically, otherwise the program would switch it back the next second.

**4. Four routes (setup function)**

```cpp
  server.on("/data", []() {
    String json = "{\"t\":" + String(temperature, 1) +
                  ",\"h\":" + String(humidity, 0) +
                  ",\"m\":" + String(motion ? 1 : 0) +
                  ",\"l\":" + String(lightValue) +
                  ",\"s\":" + String(ledState ? 1 : 0) +
                  ",\"a\":" + String(autoMode ? 1 : 0) + "}";
    server.send(200, "application/json", json);
  });
```

*   Four jobs: `/` sends the page, `/data` returns JSON, `/control` handles the switch, and `/auto` switches modes.
*   `String(t, 1)` keeps one decimal and `String(h, 0)` rounds to an integer; `200` plus `application/json` lets the front end parse it directly with `r.json()`.
*   On the page, `setInterval(refresh, 2000)` fetches the data every 2 seconds by itself, so the panel needs no manual refresh.

## Experiment Steps

1. Power off, then per the wiring table connect the LED (`IO13`), DHT11 (`IO47`, module has its own pull-up), PIR (`IO48`), and the photoresistor divider (`IO2`); do not forget the 10kΩ resistor.
2. Open the project `Project28_Wi-Fi_Webpage_Control_Smart_Home` and change `ssid` / `password` to the name and password of the 2.4GHz Wi-Fi at home.
3. After uploading, open the serial monitor (`115200`) and note the printed IP address.
4. Connect the phone to the same Wi-Fi and open that IP in a browser, and confirm all four cards show readings.
5. Let the PIR settle and warm up for 30-60 seconds first. During warm-up the PIR keeps outputting high (the page's Motion stays `Detected`) and AUTO mode keeps the light on, which is normal.
6. Tap `ON` / `OFF` to switch the light by hand; tap `AUTO`, cover the photoresistor and wave your hand, and confirm the light comes on automatically.

## Expected Results

> The web interface is **all in English** (the project document explains in Chinese; the two do not conflict): the title is `ESP32 Smart Home`; the four cards are `Temp` / `Humidity` / `Motion` / `Light`; the status line is `LED: ON/OFF (Auto/Manual)`; the three buttons are `ON` / `OFF` / `AUTO`; motion shows `Detected` / `Clear`.

*   **Watch the serial port**: it prints the board's IP address, then `WiFi connected! IP: ...` and `Web server ready. Open: http://...`.
*   **The first 30-60 seconds after power-up**: the PIR is still warming up, so the Motion card keeps showing `Detected` and in AUTO mode the light stays on; do not rush to conclude the sensor is broken, wait for warm-up to finish.
*   **Open the page**: type that IP in the phone browser and you see a dark panel - four cards across the top for Temp, Humidity, Motion, and Light, with the light status and the ON / OFF / AUTO buttons below.
*   **The panel refreshes automatically**: it updates every 2 seconds. Breathe on the DHT11 and the Temp number rises; cover the photoresistor with your hand and the Light value drops clearly (with this kit's wiring, covering makes it smaller: about 1500 in indoor light and about 300 covered); wave in front of the PIR and Motion goes from `Clear` to `Detected`, returning to `Clear` after a dozen or so still seconds.
*   **Manual switching**: tap `ON` and the LED on the breadboard lights, with the status showing `LED: ON (Manual)`; tap `OFF` and it goes dark.
*   **Auto mode**: tap `AUTO` and the status becomes `LED: ... (Auto)`. Now in a dark place (or with the photoresistor covered) wave your hand and the light comes on by itself; move the photoresistor under a lamp and the light goes out automatically.

**Signs of success**: all four values on the page follow the real environment, and `Detected` plus darkness (Light < 900) turns the light on automatically. (Note: the page values and the Light threshold above are measured examples that change with the environment; the code is authoritative for the actual decision.)

Demo Result:
![Img](../../media/project28_result.gif)
Serial Output:
![Img](../../media/arduino_serial-28.png)


## FAQ and Safety Tips

**Problem: WiFi connection times out**
Cause: a wrong name or password, or the router only has 5GHz enabled.
Fix: check `ssid` / `password`, confirm the router has the 2.4GHz band on, and retry near the router.

**Problem: the phone cannot open the IP**
Cause: the phone and the board are on different networks, or the IP was copied wrong.
Fix: connect the phone to the same router and read the IP printed by the serial port again.

**Problem: tapping the buttons does nothing**
Cause: `server.handleClient()` is missing from `loop()`, or the page was not refreshed.
Fix: add that call and upload again, then refresh the page and tap again.

Safety note: DHT11 goes to 3.3V and PIR to 5V, so power off before plugging or unplugging; the DHT11 pin order must not be reversed; the photoresistor and the 10kΩ must be in the same vertical column.
