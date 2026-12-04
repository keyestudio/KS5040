# Project 18: Wi-Fi Connection & Web Server

## Overview

Connect an ESP32S3 Pro to Wi-Fi and start a web server, then use a phone browser to visit the board's address and view the page, mastering the basic operation of a Web Server.

## Required Components

|Component|Image|
|------|------|
|ESP32 S3 PRO Board ×1| ![Img](../../media/thumb_dev_board.png) |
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

This project uses one LED as a visual indicator: the ON/OFF buttons on the web page control this LED. The wiring is the same as the basic LED experiment; with power off, connect according to the table below.

|Component Pin|Board Pin|Description|
|----------|------------|------|
| LED long leg (positive) | Through a 220Ω resistor to the yellow S header in the top digital area (silkscreened IO12, GPIO12) | Basic output, high level lights it |
| LED short leg (negative) | Black G header in the top digital area |Grounded to complete the circuit|
| 220Ω resistor | In series between the LED's long leg and IO12 |Current-Limiting Protection|

Watch the LED polarity, put the 220 ohm resistor on the positive side, and do not connect 5V. Check once after wiring before powering up. Also change the two lines of account details at the top of the code to your own router name and password; the phone and the board must be on the same Wi-Fi.

![Img](../../media/shared_led_wiring.png)

## Example Code

This code makes the board connect to your WiFi and start a web server; after visiting from a phone browser you can see a simple page.

```cpp
/*
 * Filename    : Project18_Wi-Fi_Connection_and_Web_Server
 * Arduino IDE : Arduino IDE 2.3.11
 * Author      : http://www.keyestudio.com
 */

#include <WiFi.h>
#include <WebServer.h>

const int ledPin = 12;

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WebServer server(80);

const char* htmlPage = R"rawhtml(
<!DOCTYPE html>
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
)rawhtml";

void setup() {
  Serial.begin(115200);
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);

  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();
  Serial.println("WiFi connected!");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());

  server.on("/", []() {
    server.send(200, "text/html; charset=utf-8", htmlPage);
  });

  server.on("/control", []() {
    String cmd = server.arg("cmd");
    if (cmd == "on") digitalWrite(ledPin, HIGH);
    else if (cmd == "off") digitalWrite(ledPin, LOW);
    server.send(200, "text/plain", "ok");
  });

  server.begin();
  Serial.println("Web server started. Open the IP address above in a phone browser");
}

void loop() {
  server.handleClient();
}

```

## Code Explanation

This program is like opening a little web shop on the board: it connects to wireless and gets a door number, and when a phone browser visits, it hands back a welcome page. Let's look at it in sections:

**1. Credentials and server (global definitions)**

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

*   <span style="color: rgb(255, 76, 65);">`ssid` stores the SSID (wireless network name) and `password` the password; `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` in the code are placeholders that must be replaced with your own 2.4GHz Wi-Fi's real name and password (the phone must be on the same network) — one wrong character and it will never connect.</span>
*   At the top, `#include <WiFi.h>` and `#include <WebServer.h>` are two built-in libraries; `WebServer server(80)` creates a server object listening on TCP port **80** — the port browsers use by default. The board connects to Wi-Fi in STA (station) mode, and once connected the router assigns it an IP address via DHCP as its door number.
*   `ledPin` is set to **12**, corresponding to IO12 where the LED's positive leg connects through 220Ω; a low level turns it off, a high level turns it on.

**2. Embedded web page (global definitions)**

```text
const char* htmlPage = R"rawhtml(
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <button class="btn on" onclick="ctl('on')">ON</button>
  <button class="btn off" onclick="ctl('off')">OFF</button>
  <script>
    function ctl(cmd) { fetch('/control?cmd=' + cmd); }
  </script>
```

*   `R"rawhtml(`: a raw-string notation that stores a large block of web page verbatim in `htmlPage` without external files; `)rawhtml"` ends it.
*   The page's **ON/OFF** buttons call `fetch('/control?cmd=on|off')` to request the server, controlling the LED on IO12.
*   `<!DOCTYPE html>`, `<html>`, `<head>` are the opening skeleton of an HTML (HyperText Markup Language) page; `charset="UTF-8"` tells the browser to decode as UTF-8 so Chinese text is not garbled, and the `viewport` line adapts the page to phone screens.

**3. Register routes (setup function)**

```cpp
  server.on("/", []() {
    server.send(200, "text/html; charset=utf-8", htmlPage);
  });
  server.on("/control", []() {
    String cmd = server.arg("cmd");
    if (cmd == "on") digitalWrite(ledPin, HIGH);
    else if (cmd == "off") digitalWrite(ledPin, LOW);
    server.send(200, "text/plain", "ok");
  });
```

*   Connection part: `WiFi.begin(ssid, password)` starts the connection, and `while (WiFi.status() != WL_CONNECTED)` waits repeatedly, printing a dot every half second, until `WiFi.status() == WL_CONNECTED`; `WiFi.localIP()` prints the address you actually need to visit.
*   `server.on("/", []() {...})`: registers a **callback** for the root path; when the browser sends an HTTP (HyperText Transfer Protocol) GET (request) to "/", this function runs automatically.
*   `server.on("/control", ...)`: uses the `cmd` parameter from the button to write IO12 high or low, lighting or turning off the LED, and replies `ok`.
*   `server.send(200, "text/html; charset=utf-8", htmlPage)`: `200` is the success status code, `"text/html; charset=utf-8"` is the content type (MIME) telling the browser "this is a web page, decode as UTF-8", and finally the whole `htmlPage` is sent back; `server.begin()` officially opens for business.

**4. Handle requests (loop function)**

```cpp
void loop() {
  server.handleClient();
}
```

*   `server.handleClient()`: **must be placed in `loop()` and called repeatedly**! The board has no dedicated receptionist — the main loop must keep asking whether there is a new request. Missing this line means the page never opens; this is the core of the project!

## Experiment Steps

1. Open the project `Project18_Wi-Fi_Connection_and_Web_Server` and change `ssid` and `password` to your home 2.4GHz Wi-Fi's name and password.
2. Connect the board via USB, select the board and port, and upload.
3. Open the serial monitor (`115200`), wait for the dots to finish and an IP address to be printed.
4. Connect the phone to the same Wi-Fi, enter this IP in the browser, and confirm the page opens.
5. Click the page's **ON** button — the LED should light; click **OFF** — the LED should go out.

## Expected Results

The serial monitor first prints `Connecting to WiFi` and a string of dots; once connected it prints `WiFi connected!`, then `IP address: ` followed by an address like `192.168.x.x`, and finally `Web server started. Open the IP address above in a phone browser`.

Enter the IP in a phone browser and you see a page titled `ESP32 Control Panel` with a light-gray background, `Welcome to the ESP32 web server!` in the middle, and two buttons ON/OFF; clicking ON lights the LED and OFF turns it off; the serial port stops printing dots once connected. (Note: the web interface and serial status in the figures below are measured examples; actual content follows the page generated by the code.)

Demo Result:

![Img](../../media/project18_result.gif)

Serial Output:

![Img](../../media/arduino_serial-18.png)

## FAQ and Safety Tips

**Problem: WiFi connection times out**

Cause: wrong password or a weak router signal preventing the board from connecting.

Solution: check that ssid and password are correct, move closer to the router and try again, and confirm the router is working normally.

**Problem: phone cannot access the IP**

Cause: the phone and board are not on the same WiFi network.

Solution: connect the phone to the same WiFi router, then enter the IP address to access.

**Problem: web page shows garbled text**

Cause: the HTML content lacks a charset setting, causing browser parsing errors.

Solution: confirm the code's send function includes "charset=utf-8" and upload the program again.

Safety note: disconnect power before wiring and plugging/unplugging.
