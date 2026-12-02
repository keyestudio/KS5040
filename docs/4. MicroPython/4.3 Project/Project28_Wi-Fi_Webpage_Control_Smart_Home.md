# Project 28: Wi-Fi Webpage Control Smart Home

## Overview

Connect the ESP32S3 Pro to Wi-Fi and serve a page on port 80, with four cards showing temperature and humidity, motion, and light, and buttons or AUTO controlling the LED, learning how a page drives sensors.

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

## Getting to Know the Components

The ESP32S3 Pro board has Wi-Fi built in with the antenna on the board, so it takes no IO pin and needs no external module. It supports 802.11 b/g/n but only the **2.4GHz** band, so when joining a router pick the one whose name has no "5G", or it will never connect.

A red LED has two legs, the long one positive and the short one negative; this project puts a 220 ohm resistor in series and connects it to **IO13**, so IO13 high lights it and low turns it off. It plays the part of "the light at home", with the buttons on the page replacing the wall switch.

The DHT11 used here is the module version, which already has the data pull-up resistor soldered on; of its four pins only VDD, DATA, and GND are used, with pin 3 left unconnected. DATA goes straight to **IO47** and can be read with no external pull-up.

The human infrared pyroelectric module has three wires: VCC, OUT, GND. When it detects movement, OUT outputs a 3.3V high level and holds it for a few seconds. This project connects it to **IO48**.

The resistance of a photoresistor changes with light, falling as it gets brighter. It sits in series with a 10kΩ resistor between 3V3 and G, with the midpoint on **IO2**, and the ADC reads that divider value. The program treats **900** as the dividing line: below 900 counts as dark (about 300 when covered), while normal indoor light is about 1500.

The visiting end is a browser on a phone or computer, with no app to install. As long as it is on the same router as the board, entering the board's IP opens the control page.

## How It Works

The board works in **STA mode**, joins the router, gets a local IP, and starts a web service on **port 80**. This project connects four kinds of device: DHT11 (IO47) for temperature and humidity, PIR (IO48) for motion, a photoresistor (IO2, analog input) for brightness, and an LED (IO13) as output. The page has four cards showing these readings live and three buttons ON/OFF/AUTO for the LED: manual mode switches it directly, while AUTO mode lights it when "someone is moving and it is dark (light reading < 900)".

The page uses `fetch('/data')` every 2 seconds to fetch JSON (temperature, humidity, occupied/empty, light value, LED state, whether auto), refreshing the four cards and the status line. The buttons use `/control?cmd=on|off` to switch to manual and `/auto` to enable auto mode; the board dispatches requests by path, and in AUTO mode decides every 2 seconds from the PIR and light readings whether to light the lamp.

The status cards refresh by polling `/data` with `setInterval(refresh, 2000)` in the page, while the buttons are separate request-response calls. The two mechanisms work together so you can watch the sensor values live and control the light instantly.

![Img](../../media/diagram_28_wifi_smarthome.png)

## Wiring Guide

**Unplug the USB cable to power off before working.** The overall plan: the LED goes through 220 ohm to IO13; the DHT11 module straddles the breadboard centre gap with DATA straight to IO47 and VDD to 3V3; the PIR's three wires go to 5V, G, and IO48; the photoresistor and 10kΩ form a divider with the midpoint on IO2. This project does not use the SD card.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| LED anode (long leg) | Top digital area yellow S (silkscreen IO13, GPIO13) | Through 220 ohm to the signal |
| LED cathode (short leg) | Black G header in the top digital area | Ground |
| One end of the 220 ohm | LED anode | Current-limiting protection |
| Other end of the 220 ohm | Top digital area yellow S (silkscreen IO13) | Signal output |
| DHT11 VDD (pin 1) | **3V3** in the bottom POWER area (3.3V) | 3.3V supply |
| DHT11 DATA (pin 2) | Top digital area yellow S (silkscreen IO47, GPIO47) | Temperature/humidity data line |
| DHT11 NC (pin 3) | - | NC pin, leave unconnected |
| DHT11 GND (pin 4) | Black G header in the top digital area | Ground |
| PIR VCC | Top digital area red V | 5V supply |
| PIR OUT | Top digital area yellow S (silkscreen IO48, GPIO48) | Motion signal |
| PIR GND |Black G header in the top digital area|Ground|
| One end of the photoresistor | Bottom ANALOG area red 3V3 | Upper arm of the divider |
| Other end of the photoresistor + one end of the 10kΩ | **Same vertical column** in the middle of the breadboard | Forms the divider node |
| Other end of the 10kΩ resistor | Bottom ANALOG area black G | Lower arm of the divider |
| Divider node | Bottom ANALOG area yellow S (silkscreen IO2, GPIO2) | ADC input |

After wiring, check once more the LED orientation, the direction of the DHT11 notch, and the position of that 10kΩ resistor, and confirm the jumper wires are seated before powering up.

![Img](../../media/fritzing_28_WIFI.png)

## Example Code

This code connects the board to Wi-Fi and starts a web server, so the connected LED can be switched from a phone browser.

```python
# Filename    : Project28_Wi-Fi_Webpage_Control_Smart_Home
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

import network
import socket
import json
import dht
from machine import Pin, ADC
import time

ssid = 'YOUR_WIFI_SSID'
password = 'YOUR_WIFI_PASSWORD'

LED_PIN = 13
PIR_PIN = 48
LIGHT_PIN = 2
LIGHT_DARK = 900    # Below this counts as dark (covered ~300, normal indoor ~1500)

led = Pin(LED_PIN, Pin.OUT)
led.value(0)
pir = Pin(PIR_PIN, Pin.IN)
light = ADC(Pin(LIGHT_PIN))
light.atten(ADC.ATTN_11DB)
sensor = dht.DHT11(Pin(47))

temperature = 0.0
humidity = 0
motion = False
light_value = 0
led_state = False
auto_mode = False

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(ssid, password)
while not wlan.isconnected():
    time.sleep(0.5)
print('Connected, IP:', wlan.ifconfig()[0])

html = """<!DOCTYPE html>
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
      document.getElementById('t').textContent = d.t + ' C';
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
"""

addr = socket.getaddrinfo('0.0.0.0', 80)[0][-1]
s = socket.socket()
s.bind(addr)
s.listen(1)
s.settimeout(0.2)   # do not block in accept with no browser; AUTO still refreshes
print('Web server ready. Open: http://' + wlan.ifconfig()[0])

last_read = 0

while True:
    # read sensors and run AUTO first, regardless of any browser request
    if time.ticks_diff(time.ticks_ms(), last_read) >= 2000:
        last_read = time.ticks_ms()
        try:
            sensor.measure()
            t, h = sensor.temperature(), sensor.humidity()
            temperature, humidity = t, h
        except OSError:
            pass
        motion = pir.value() == 1
        light_value = light.read()
        if auto_mode:
            should_on = motion and (light_value < LIGHT_DARK)
            if should_on != led_state:
                led_state = should_on
                led.value(1 if led_state else 0)

    # then check for a browser request; on timeout skip it and keep refreshing
    try:
        conn, addr = s.accept()
    except OSError:
        continue
    request = conn.recv(1024).decode()
    path = request.split(' ')[1] if ' ' in request else request
    if path == '/data':
        payload = json.dumps({
            't': round(temperature, 1), 'h': humidity,
            'm': 1 if motion else 0, 'l': light_value,
            's': 1 if led_state else 0, 'a': 1 if auto_mode else 0,
        })
        conn.send('HTTP/1.1 200 OK\nContent-Type: application/json\n\n'.encode())
        conn.send(payload.encode())
    elif path == '/control?cmd=on':
        auto_mode, led_state = False, True
        led.value(1)
        conn.send('HTTP/1.1 200 OK\nContent-Type: text/plain\n\nok'.encode())
    elif path == '/control?cmd=off':
        auto_mode, led_state = False, False
        led.value(0)
        conn.send('HTTP/1.1 200 OK\nContent-Type: text/plain\n\nok'.encode())
    elif path == '/auto':
        auto_mode = True
        conn.send('HTTP/1.1 200 OK\nContent-Type: text/plain\n\nok'.encode())
    else:
        conn.send('HTTP/1.1 200 OK\nContent-Type: text/html; charset=utf-8\n\n'.encode())
        conn.send(html.encode())
    conn.close()
```

## Code Explanation

This program makes the board a web server that handles `/data`, `/control`, and `/auto` by path. Let us go through it block by block:

**1. Wi-Fi parameters and the controlled device**

```python
ssid = 'YOUR_WIFI_SSID'
password = 'YOUR_WIFI_PASSWORD'
```

```python
led = Pin(LED_PIN, Pin.OUT)
led.value(0)
```

*   <span style="color: rgb(255, 76, 65);">`ssid` stores the SSID (wireless network name) and `password` the password; `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` in the code are placeholders that must be replaced with your own 2.4GHz Wi-Fi's real name and password (the phone must be on the same network) — one wrong character and it will never connect.</span>
*   The light is on `LED_PIN` (value 13), and `value(0)` makes sure it is off at power-up.
*   To drive a relay or several LEDs, change only `LED_PIN`.

**2. Joining the network and getting an IP**

```python
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(ssid, password)
while not wlan.isconnected():
    time.sleep(0.5)
print('Connected, IP:', wlan.ifconfig()[0])
```

*   `STA_IF` makes the board a **client** joining the router, not a hotspot of its own.
*   `while not wlan.isconnected()` takes a few seconds normally, but stops here forever with a wrong password.
*   `ifconfig()[0]` is the address the phone needs to open.

**3. The page stored on the board**

```python
  <button class="btn on"  onclick="ctl('on')">ON</button>
  <button class="btn off" onclick="ctl('off')">OFF</button>
  <button class="btn aut" onclick="setAuto()">AUTO</button>
```

```python
  function ctl(cmd) { fetch('/control?cmd=' + cmd).then(refresh); }
  function setAuto() { fetch('/auto').then(refresh); }
```

*   The whole page is a **string constant**, so no app is needed on the phone.
*   Tapping ON/OFF issues a GET to `/control?cmd=on` in the background and the page does not navigate.
*   AUTO requests `/auto`; `refresh()` polls `/data` on a timer to update the cards.

**4. Creating the TCP service**

```python
addr = socket.getaddrinfo('0.0.0.0', 80)[0][-1]
s = socket.socket()
s.bind(addr)
s.listen(1)
```

*   Port **80** is the HTTP default, so the browser needs only the IP.
*   `0.0.0.0` listens on all addresses; a failing `bind` usually means the port is taken.
*   `listen(1)` queues one connection, enough for single-user control.

**5. Parsing the request and replying**

```python
    conn, addr = s.accept()
    request = conn.recv(1024).decode()
    path = request.split(' ')[1] if ' ' in request else request
    if path == '/data':
        payload = json.dumps({
            't': round(temperature, 1), 'h': humidity,
            'm': 1 if motion else 0, 'l': light_value,
            's': 1 if led_state else 0, 'a': 1 if auto_mode else 0,
        })
        conn.send('HTTP/1.1 200 OK\nContent-Type: application/json\n\n'.encode())
        conn.send(payload.encode())
```

*   `s.settimeout(0.2)` makes `accept()` return after at most 0.2 seconds; when no browser connects it raises `OSError`, which `except OSError: continue` skips over, returning to the top of the loop to keep refreshing sensors and AUTO rather than freezing the program.
*   The request line is `GET /data HTTP/1.1`, and `split(' ')[1]` is the path.
*   Send the status line, `Content-Type`, and a blank line before the body, and use `.encode()` to turn it into bytes.

**6. Reading the sensors every 2 seconds**

```python
    if time.ticks_diff(time.ticks_ms(), last_read) >= 2000:
        sensor.measure()
        motion = pir.value() == 1
        light_value = light.read()
```

*   The sensor read sits at the top of the loop, before `accept()`, so even with no browser page open it still updates every 2 seconds and AUTO mode never stalls.
*   `ticks_diff` measures the interval and the read happens only once 2 seconds have passed, because DHT11 must not be read too often.
*   A DHT11 checksum failure raises `OSError`, and the surrounding `try` simply skips it.

```python
            should_on = motion and (light_value < LIGHT_DARK)
```

*   AUTO recognises only two conditions: someone present, and the light value below 900.
*   Manual ON/OFF clears `auto_mode`, so AUTO does not steal control.

## Experiment Steps

1. Power off, then per the wiring table connect the LED: the long leg through 220 ohm to IO13, the short leg to G.
2. Connect DHT11: VDD to 3V3, GND to G, DATA straight to IO47; the module has its own pull-up, so no external resistor.
3. Connect PIR: VCC to 5V (red V in the top digital area), GND to G, OUT to IO48.
4. Connect the photoresistor: it sits in series with that 10kΩ between 3V3 and G, with the midpoint on IO2.
5. Open `Project28_Wi-Fi_Webpage_Control_Smart_Home.py` and change `ssid` and `password` at the top to the name and password of the 2.4GHz router at home.
6. Connect the board with the USB cable, select the right port in Thonny, save the code as `main.py`, run it, and note the IP address printed over serial.
7. Connect the phone to the same Wi-Fi and enter that IP in a browser, and confirm all four cards show readings (the DHT11 temperature and humidity take 2 seconds to refresh).
8. Let the PIR settle and warm up for 30-60 seconds first. During warm-up the PIR keeps outputting high (the page's Motion stays `Detected`) and AUTO mode keeps the light on, which is normal.
9. Tap **ON** / **OFF** to switch the light by hand; after tapping **AUTO**, cover the photoresistor and wave your hand to confirm the light comes on automatically, and that it goes out when you move away or the light gets brighter.

## Expected Results

The serial port prints the IP address the board obtained.
Once the phone is on the same Wi-Fi, entering that IP in a browser shows the control page.
During the first 30-60 seconds after power-up the PIR is still warming up, so the Motion card keeps showing `Detected` and in AUTO mode the light stays on; do not rush to conclude the sensor is broken, wait for warm-up to finish.
The page shows the `ESP32 Smart Home` title and four cards for Temp/Humidity/Motion/Light, with values refreshing every 2 seconds. Tap `ON` to light the LED and `OFF` to turn it off; after tapping `AUTO`, wave your hand in front of the PIR and cover the photoresistor, and the LED lights automatically; move your hand away or brighten the light and the LED goes out automatically, with the status line showing `(Auto)`. (Note: the page values and auto mode behaviour above are measured examples that change with the environment; the code is authoritative for the actual decision.)

Demo Result:
![Img](../../media/project28_result.gif)
Serial Output:
![Img](../../media/mp_serial-28.png)


## FAQ and Safety Tips

**Problem: tapping a button on the page does nothing**
Cause: the request path is not parsed correctly, or the LED is not connected to `LED_PIN` (IO13).
Fix: first confirm the code takes `path` with `split(' ')[1]` and then tests `path == '/control?cmd=on'` / `'/control?cmd=off'` / `'/auto'`; then check whether the LED long leg goes through 220 ohm to IO13, and make sure the browser address starts with `http://`.

**Problem: Temp / Humidity always show 0**
Cause: the DHT11 read fails, usually because DATA is on the wrong pin or the supply is wrong.
Fix: confirm DATA goes to IO47 and VDD is 3.3V rather than 5V; the module has its own pull-up so no extra resistor is needed; if OSError keeps appearing on the serial port, try another DHT11.

**Problem: AUTO mode does not switch the light on by itself**
Cause: the photoresistor divider midpoint is not connected, or the light reading does not fall below the 900 line.
Fix: open `http://<board-ip>/data` and look at the `l` value; covering the photoresistor should drop it to around 300, while indoor light is about 1500. If it does not, connect the divider midpoint to IO2, or adjust `LIGHT_DARK` to the actual light level.

Safety note: always power off before wiring to prevent a short damaging the board; use a resistor of the correct value to protect the LED from excessive current; disconnect power promptly after the experiment so it does not heat up from long energising.
