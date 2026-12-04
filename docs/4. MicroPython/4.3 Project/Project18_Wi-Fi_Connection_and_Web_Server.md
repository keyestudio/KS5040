# Project 18: Wi-Fi Connection & Web Server

## Overview

Connect the ESP32S3 Pro to a router and start a web server on port 80, open the page in a phone browser by entering the IP, and learn about STA mode and HTTP responses.

## Required Components

|Component|Image|
|------|------|
| ESP32 S3 PRO Board ×1 | ![Img](../../media/thumb_dev_board.png) |
|Breadboard ×1| ![Img](../../media/thumb_breadboard.png) |
| Red LED ×1 | ![Img](../../media/thumb_led_red.png) |
| 220Ω Resistor ×1 | ![Img](../../media/thumb_resistor_220r.png) |
| M-M Jumper Wire ×2 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

The ESP32S3 Pro board has Wi-Fi inside the chip and the antenna printed on the board, so wireless communication takes no IO pins and needs no external wireless module. It supports 802.11 b/g/n but **only the 2.4GHz band** - this matters: with a dual-band router at home, connect to the network whose name does not contain "5G".

This project also needs an external LED and a 220 ohm current-limiting resistor on the breadboard, with IO12 switching the LED; the USB cable powers the board and carries serial messages back to the computer so you can read the IP address the board was assigned.

The other end that opens the page is a browser on a phone or computer. It is on the same router as the board, which makes them two devices on the same local network that can reach each other directly by IP.

## How It Works

Here the board plays the role of a **client (STA)** rather than a hotspot: like a phone, it connects to the home router, and once connected the router's DHCP service gives it a local IP such as `192.168.x.x`. That IP is what the phone will open later.

With the IP in hand, the program opens a TCP service on **port 80** and starts listening. When you type the IP into the browser address bar, the browser sends an HTTP request to that port; the board replies with text per the HTTP protocol: first a status line (`HTTP/1.1 200 OK`) and a `Content-Type` header, then a blank line, and finally the HTML body. The browser renders the body, and that is the page you see.

The whole process is question and answer: `accept()` waits for a connection, the request is read, and after the page is sent `close()` drops the connection. So it serves one visitor at a time, which is plenty for your own debugging; all page content is hard-coded in the `html` string in the code, so changing the page means changing that string, with no server or database needed.

![Img](../../media/diagram_18_wifi_web.png)

## Wiring Guide

This project uses one LED as a visual indicator: the ON/OFF buttons on the page switch that LED. Power off and wire per the table below, the same as the basic LED experiment.

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| LED Long Leg (Positive) | Through a 220 ohm resistor to the top digital area yellow S header (silkscreen IO12, GPIO12) | High level lights it |
| LED Short Pin (Negative) | Black G header in the top digital area (GND) | Grounded to complete the circuit |
| 220 ohm resistor | In series between the LED long leg and IO12 | Current-limiting protection |

Watch the LED polarity, put the 220 ohm resistor on the positive side, and do not connect 5V. Check once after wiring before powering up. Also change the two lines of account details at the top of the code to your own router name and password; the phone and the board must be on the same Wi-Fi.

![Img](../../media/shared_led_wiring.png)

## Example Code

This code makes the board join the home Wi-Fi first, then start a web server on port 80; open the IP it prints in a phone browser and you see the page.

```python
# Filename    : Project18_Wi-Fi_Connection_and_Web_Server
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin
import network
import socket
import time

led = Pin(12, Pin.OUT)
led.value(0)

ssid = 'YOUR_WIFI_SSID'
password = 'YOUR_WIFI_PASSWORD'

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(ssid, password)
while not wlan.isconnected():
    time.sleep(0.5)
print("WiFi connected! IP:", wlan.ifconfig()[0])

html = """<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ESP32 Control Panel</title>
  <style>
    body { font-family: Arial; text-align: center; padding: 20px; background: #f0f0f0; }
    h1 { color: #333; }
    .btn { padding: 15px 30px; font-size: 18px; margin: 10px; border: none; border-radius: 8px; cursor: pointer; }
    .on  { background: #4CAF50; color: white; }
    .off { background: #f44336; color: white; }
  </style>
</head>
<body>
  <h1>ESP32 Control Panel</h1>
  <p>Welcome to the ESP32 web server!</p>
  <button class="btn on" onclick="ctl('on')">ON</button>
  <button class="btn off" onclick="ctl('off')">OFF</button>
  <script>
    function ctl(cmd) { fetch('/control?cmd=' + cmd); }
  </script>
</body>
</html>
"""

addr = socket.getaddrinfo("0.0.0.0", 80)[0][-1]
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(addr)
s.listen(1)
print("Web server started. Open the IP address above in a phone browser")

while True:
    conn, client = s.accept()
    request = conn.recv(1024).decode()
    path = request.split(' ')[1] if ' ' in request else request
    if path == '/control?cmd=on':
        led.value(1)
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nok".encode())
    elif path == '/control?cmd=off':
        led.value(0)
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nok".encode())
    else:
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/html; charset=utf-8\r\n\r\n".encode())
        conn.send(html.encode())
    conn.close()
```

## Code Explanation

This program turns the board into a web server: it joins the router, gets an IP, listens on **80**, and returns a page. Let us go through it block by block:

**1. Filling in the Wi-Fi details**

```python
ssid = "YOUR_WIFI_SSID"
password = "YOUR_WIFI_PASSWORD"
from machine import Pin
led = Pin(12, Pin.OUT)
led.value(0)
```

*   <span style="color: rgb(255, 76, 65);">`ssid` stores the SSID (wireless network name) and `password` the password; `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` in the code are placeholders that must be replaced with your own 2.4GHz Wi-Fi's real name and password (the phone must be on the same network) — one wrong character and it will never connect.</span>
*   The ESP32-S3 supports **2.4GHz** only; a 5GHz name cannot be found or joined.
*   Wrap the name and password in double quotes, and do not delete the quotes themselves.
*   `led = Pin(12, Pin.OUT)` sets IO12 as an output and, through the 220 ohm resistor, connects the LED anode; `led.value(0)` turns it off first.

**2. Joining the network and waiting**

```python
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(ssid, password)
while not wlan.isconnected():
    time.sleep(0.5)
print("WiFi connected! IP:", wlan.ifconfig()[0])
```

*   `network.STA_IF` makes the board a **client** joining the router, not a hotspot.
*   `while not wlan.isconnected()` usually waits **3-10 seconds**; a wrong password hangs forever.
*   `ifconfig()[0]` is the assigned IP, for example `192.168.x.x`.

**3. The page content (html string)**

```python
html = """<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ESP32 Control Panel</title>
  <style>
    body { font-family: Arial; text-align: center; padding: 20px; background: #f0f0f0; }
    h1 { color: #333; }
    .btn { padding: 15px 30px; font-size: 18px; margin: 10px; border: none; border-radius: 8px; cursor: pointer; }
    .on  { background: #4CAF50; color: white; }
    .off { background: #f44336; color: white; }
  </style>
</head>
<body>
  <h1>ESP32 Control Panel</h1>
  <p>Welcome to the ESP32 web server!</p>
  <button class="btn on" onclick="ctl('on')">ON</button>
  <button class="btn off" onclick="ctl('off')">OFF</button>
  <script>
    function ctl(cmd) { fetch('/control?cmd=' + cmd); }
  </script>
</body>
</html>
"""
```

*   The HTML lives in the board's memory and is sent whole when a browser asks.
*   `charset="UTF-8"` must be there, or non-ASCII text turns into garbage.
*   `"""` lets the text span several lines; only change content between the quotes.
*   The ON/OFF buttons on the page request `fetch('/control?cmd=on|off')` from the server to control the LED on IO12.

**4. Creating the TCP service and waiting for requests**

```python
addr = socket.getaddrinfo("0.0.0.0", 80)[0][-1]
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(addr)
s.listen(1)
```

*   Port **80** is the HTTP default, so the browser needs only the IP with no port.
*   `0.0.0.0` listens on all interfaces; `SO_REUSEADDR` lets port 80 be reused immediately after a restart.
*   `listen(1)` queues one connection, enough for single-user debugging.

**5. Receiving the request and returning the page**

```python
while True:
    conn, client = s.accept()
    request = conn.recv(1024).decode()
    path = request.split(' ')[1] if ' ' in request else request
    if path == '/control?cmd=on':
        led.value(1)
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nok".encode())
    elif path == '/control?cmd=off':
        led.value(0)
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nok".encode())
    else:
        conn.send("HTTP/1.1 200 OK\r\nContent-Type: text/html; charset=utf-8\r\n\r\n".encode())
        conn.send(html.encode())
```

*   `accept()` blocks until a browser connects, and `conn` is that connection.
*   `request.split(' ')[1]` extracts the request path; `/control?cmd=on|off` calls `led.value(1/0)` to light or clear the LED and replies with `ok`.
*   Send the status line and `Content-Type` before the body; `200 OK` means success.
*   Each HTTP header line ends with `\r\n`, and `\r\n\r\n` (a blank line) marks the end of the headers - miss one and the browser spins forever; call `close()` when done. Some browsers do not accept `\n` alone.

## Experiment Steps

1. Change `ssid` and `password` at the top of the code to your router's name and password (the 2.4GHz one).
2. Connect the board to the computer with the USB cable, select the right port in Thonny, and connect.
3. Copy the code above, save it as `main.py`, and run it.
4. Wait for the serial output `WiFi connected! IP:` followed by the address, and note it down.
5. Connect the phone to **the same** Wi-Fi as the board and open that IP in a browser (prefixed with `http://`).
6. Tap the **ON** button on the page and the LED should light; tap **OFF** and it should go dark.
7. Once the page appears, refresh a few times to confirm it is stable; to change the page content, edit the `html` string and run it again.

## Expected Results

When running, the serial area in Thonny first prints `WiFi connected! IP: 192.168.x.x`, then `Web server started. Open the IP address above in a phone browser`; that IP is the page address. Tapping ON/OFF only sends requests, and nothing more is appended to the serial output.

The page has two buttons, ON and OFF: tapping ON lights the LED and tapping OFF turns it off, and refreshing leaves the content unchanged. Power off the board and the phone can no longer open it, which shows the page really comes from the board. (Note: the button behaviour and access described in the figures below are measured examples; the actual page follows the code.)

Demo Result:

![Img](../../media/project18_result.gif)

> Note: the GIF above is a demo screen from an earlier version, whose page subtitle reads "Turn LED on/off"; the current code (the `html` string above) has the subtitle "Welcome to the ESP32 web server!", while the "ESP32 Control Panel" title, the ON/OFF buttons, and the control behaviour are unchanged. The page rendered by the current code is authoritative.

Serial Output:

![Img](../../media/mp_serial-18.png)

## FAQ and Safety Tips

**Problem: the Wi-Fi connection keeps timing out**

Cause: a wrong router name or password, the board out of range, or connecting to the 5GHz band.

Solution: check the spelling of `ssid` and `password`, and confirm the router has 2.4GHz enabled and the board is within its coverage.

**Problem: the phone cannot open that IP**

Cause: the phone and board are not on the same Wi-Fi, or the address bar is missing `http://`.

Solution: switch the phone to the same router and enter `http://192.168.x.x` in full, not https.

**Problem: the page spins forever and never loads**

Cause: the reply is missing the trailing `\r\n\r\n`, or `conn.close()` was forgotten.

Solution: go through the "receiving the request and returning the page" block line by line, confirming that the status line and blank line go out before the body and that the connection is closed at the end.

Safety note: always power off before wiring to prevent a short damaging the board; use a supply of the correct voltage and stay within what the board can take; disconnect power promptly after the experiment to protect the components and the battery.
