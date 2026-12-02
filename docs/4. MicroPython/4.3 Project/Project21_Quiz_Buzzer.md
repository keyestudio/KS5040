# Project 21: Quiz Buzzer

## Overview

Combine two buttons, a four-digit 7-segment display, and a buzzer on the ESP32S3 Pro to make a two-player quiz buzzer with a countdown and answer locking, learning state machines and debouncing.

## Required Components

|Component|Image|
|------|------|
| ESP32S3 Pro Development Board ×1 | ![Img](../../media/thumb_dev_board.png) |
| Breadboard 102, 830 holes, white ×1 | ![Img](../../media/thumb_breadboard.png) |
| Tactile switch, 12*12*7.3MM, four-pin, black cap, through-hole x2 | ![Img](../../media/thumb_tactile_switch.png) |
| 7-segment display 3461AS 4-digit 0.36-inch common-cathode red ×1 | ![Img](../../media/thumb_seven_seg_4digit.png) |
| Buzzer, passive, 12*8.5MM, 5V, 2K x1 | ![Img](../../media/thumb_buzzer.png) |
| NPN transistor (such as S8050) x1 | ![Img](../../media/thumb_transistor_s8050.png) |
| 1kΩ resistor x1 | ![Img](../../media/thumb_resistor_1k.png) |
| 10kΩ resistor x1 | ![Img](../../media/thumb_resistor_10k.png) |
| Resistor, metal film colour band, 1/4W 1%, 220Ω x8 | ![Img](../../media/thumb_resistor_220r.png) |
| Jumper wire, male-to-male 20CM/40P/2.54/10-strand copper-clad aluminum, 24AWG BL x18 | ![Img](../../media/thumb_dupont_mm.png) |

## Getting to Know the Components

A tactile switch is a button that closes its internal contacts when pressed and opens them again when released; of its four legs the adjacent pairs are connected, so straddling the breadboard centre gap gives two usable terminals.
The 3461AS is a four-digit common-cathode 7-segment display, where each digit is made of segments a-g plus a decimal point; of its 12 pins, 8 are segments and 4 are the common terminals of the four digits, and the segment pins must each have a series resistor for current limiting.
A passive buzzer has no oscillator inside, so a steady high level makes no sound - the board must send a square wave at a given frequency. That frequency is set at the buzzer's resonance point, where it is loudest. In this project the buzzer is driven through an NPN transistor: the PWM from IO15 controls the transistor through a 1kΩ resistor, the 10kΩ resistor pulls the base down to GND, and the buzzer sits between 5V and the transistor, so the GPIO never drives the load directly.

## How It Works

The two tactile switches connect to two signal pins on the board with their other ends to a common ground; the board sets these pins to internal pull-up, so they normally read high and are pulled low by ground when pressed - a reading of 0 means someone buzzed in.
The display follows the wiring of the basic 7-segment experiment: each of the 8 segment pins has a series resistor, and the 4 digit selects are driven by the board; the program lights one digit at a time and cycles through them quickly, so persistence of vision makes all four look lit at once - that is dynamic scanning.
The quiz uses a state machine: idle (IDLE) -> press BOOT to start the countdown (COUNT) -> once it reaches 00 the buttons are live -> the first to press locks it (LOCKED). When locked the display freezes, the buzzer sounds for 1.5 seconds, all other buttons are ignored, and only another press of BOOT resets it. The buzzer is driven from IO15 through a 1kΩ resistor into the transistor, with the 10kΩ resistor as a base pull-down, and its operating current comes from 5V; the GPIO does not drive the buzzer directly.
Button debouncing follows the basic button experiment: any change in the reading restarts the timer, and the level must stay stable for more than 50 milliseconds to be accepted; it triggers only once on a stable falling edge, so contact bounce or a long press neither misreads nor repeats.

![Img](../../media/diagram_21_quiz_buzzer.png)

## Wiring Guide

Power off the board first so nothing goes wrong while wiring. All 12 yellow signal pins in the top digital area are needed for the display (exactly as in the basic 7-segment experiment), so the two buttons move to the IO2 and IO3 signal pins in the bottom ANALOG area. The buzzer is transistor-driven: IO15 is in the left blue header group and only controls the transistor through a 1kΩ resistor; the buzzer's operating current comes from V (5V) at the top. Connect as in the table below:

|Component Pin|Board Area and Pin|Description|
|---------|------------------|------|
| Segment a | Top digital area yellow S (silkscreen IO12, GPIO12) | Via 220 ohm resistor |
| Segment b | Top digital area yellow S (silkscreen IO13, GPIO13) | Via 220 ohm resistor |
| Segment c | Top digital area yellow S (silkscreen IO11, GPIO11) | Via 220 ohm resistor |
| Segment d | Top digital area yellow S (silkscreen IO10, GPIO10) | Via 220 ohm resistor |
| Segment e | Top digital area yellow S (silkscreen IO48, GPIO48) | Via 220 ohm resistor |
| Segment f | Top digital area yellow S (silkscreen IO47, GPIO47) | Via 220 ohm resistor |
| Segment g | Top digital area yellow S (silkscreen IO42, GPIO42) | Via 220 ohm resistor |
| Segment dp | Top digital area yellow S (silkscreen IO41, GPIO41) | Via 220 ohm resistor; not lit in this project |
| Digit 1 (leftmost) | Top digital area yellow S (silkscreen IO40, GPIO40) | Direct connection |
| Digit 2 | Top digital area yellow S (silkscreen IO38, GPIO38) | Direct connection |
| Digit 3 | Top digital area yellow S (silkscreen IO21, GPIO21) | Direct connection |
| Digit 4 | Top digital area yellow S (silkscreen IO20, GPIO20) | Direct connection |
| One end of button 1 | Bottom ANALOG area yellow S (silkscreen IO2, GPIO2) | Other end to the common negative |
| One end of button 2 | Bottom ANALOG area yellow S (silkscreen IO3, GPIO3) | Other end to the common negative |
| Other ends of both buttons | Common negative rail on the breadboard, one wire to the board's black G | Common ground |
| IO15 -> 1kΩ resistor -> transistor base | Left blue header (silkscreen IO15, GPIO15) | PWM control signal, current-limited by the 1kΩ resistor |
| Transistor base -> 10kΩ resistor -> GND | Breadboard negative rail, to the board's G | Base pull-down, prevents false triggering |
| Transistor emitter | Breadboard negative rail, to the board's G | Ground |
| Buzzer red wire | Top digital area yellow header V (5V) | 5V supplies the operating current |
| Buzzer black wire -> transistor collector | - | Switched on and off by the transistor |

The four common terminals of the display are digits 1-4, already connected to IO40, IO38, IO21, and IO20 respectively - **do not ground them separately**, or all four digits will stay lit together. The two buttons straddle the breadboard centre gap, where the legs on the same side are connected, so use one leg for the signal and the other for the negative rail. **Do not connect the buzzer straight to IO15**: IO15 goes through the 1kΩ resistor to the transistor base, the 10kΩ resistor connects the base to GND, and the emitter goes to GND; the buzzer red wire goes to 5V and the black wire to the transistor collector. Do not connect 5V to IO15, and do not short the two buzzer terminals. After wiring, check once more against the table before powering up.

![Img](../../media/fritzing_21_keypad_7seg_buzzer_resistor.png)

## Example Code

This code shows 0000 on standby at power-up; press BOOT to start a 3-second countdown, and once it reaches 00 the first button pressed wins, the display freezes on that number, the buzzer sounds for 1.5 seconds, and pressing BOOT again resets it.

```python
# Filename    : Project21_Quiz_Buzzer
# Thonny      : Thonny 5.0.1
# Author      : http://www.keyestudio.com

from machine import Pin, PWM
import time

# ---------- Pins ----------
SEGMENT_PINS = [12, 13, 11, 10, 48, 47, 42, 41]   # A B C D E F G DP
DIGIT_PINS = [40, 38, 21, 20]                     # digit 1..4 (active low)
BUTTON_PINS = [2, 3]                              # player 1 / player 2
BOOT_PIN = 0
BUZZER_PIN = 15

segments = [Pin(p, Pin.OUT) for p in SEGMENT_PINS]
digit_pins = [Pin(p, Pin.OUT) for p in DIGIT_PINS]
buttons = [Pin(p, Pin.IN, Pin.PULL_UP) for p in BUTTON_PINS]
boot = Pin(BOOT_PIN, Pin.IN, Pin.PULL_UP)
buzzer = PWM(Pin(BUZZER_PIN), freq=2700)
buzzer.duty(0)

for d in digit_pins:
    d.value(1)

# ---------- 7-segment patterns (A..G, DP) ----------
PATTERNS = [
    [1, 1, 1, 1, 1, 1, 0, 0], # 0
    [0, 1, 1, 0, 0, 0, 0, 0], # 1
    [1, 1, 0, 1, 1, 0, 1, 0], # 2
    [1, 1, 1, 1, 0, 0, 1, 0], # 3
    [0, 1, 1, 0, 0, 1, 1, 0], # 4
    [1, 0, 1, 1, 0, 1, 1, 0], # 5
    [1, 0, 1, 1, 1, 1, 1, 0], # 6
    [1, 1, 1, 0, 0, 0, 0, 0], # 7
    [1, 1, 1, 1, 1, 1, 1, 0], # 8
    [1, 1, 1, 1, 0, 1, 1, 0], # 9
]

# ---------- State machine ----------
STATE_IDLE = 0
STATE_COUNT = 1
STATE_LOCKED = 2

state = STATE_IDLE
seconds_left = 0
winner = 0
digits_buf = [0, 0, 0, 0]
locked_digits = [0, 0, 0, 0]
last_tick = 0
beep_start = 0
beeping = False

# BOOT edge detection (matches Arduino: trigger on two consecutive LOW readings)
last_boot = 1
boot_down = False

# Player-button debounce (matches Project02)
DEBOUNCE_MS = 50
last_raw = [1, 1]
stable_state = [1, 1]
last_debounce = [0, 0]


def display_digit(num):
    pattern = PATTERNS[num % 10]
    for i in range(8):
        segments[i].value(pattern[i])


def scan_display():
    for i in range(4):
        for d in digit_pins:
            d.value(1)
        digit_pins[i].value(0)
        if 0 <= digits_buf[i] <= 9:
            display_digit(digits_buf[i])
        time.sleep_ms(3)


def refresh_digits():
    if state == STATE_LOCKED:
        for i in range(4):
            digits_buf[i] = locked_digits[i]
        return
    digits_buf[0] = seconds_left // 10
    digits_buf[1] = seconds_left % 10
    digits_buf[2] = 0
    digits_buf[3] = winner


def read_key():
    """Return 1 or 2 once on a debounced press edge, otherwise 0."""
    now = time.ticks_ms()
    for i in range(2):
        reading = buttons[i].value()
        if reading != last_raw[i]:
            last_debounce[i] = now
            last_raw[i] = reading
        if time.ticks_diff(now, last_debounce[i]) > DEBOUNCE_MS and reading != stable_state[i]:
            stable_state[i] = reading
            if stable_state[i] == 0:
                return i + 1
    return 0


def start_beep():
    global beep_start, beeping
    beep_start = time.ticks_ms()
    beeping = True
    buzzer.freq(2700)
    buzzer.duty(512)


def update_beep():
    global beeping
    if beeping and time.ticks_diff(time.ticks_ms(), beep_start) >= 1500:
        buzzer.duty(0)
        beeping = False


def lock_winner(key):
    global winner, state
    winner = key
    locked_digits[0] = seconds_left // 10
    locked_digits[1] = seconds_left % 10
    locked_digits[2] = 0
    locked_digits[3] = winner
    state = STATE_LOCKED
    start_beep()
    print("WINNER=", winner)


def handle_boot():
    global state, seconds_left, winner, last_tick
    if state == STATE_IDLE:
        seconds_left = 3
        last_tick = time.ticks_ms()
        winner = 0
        state = STATE_COUNT
        print("BOOT -> COUNT")
    elif state == STATE_LOCKED or (state == STATE_COUNT and seconds_left == 0):
        seconds_left = 0
        winner = 0
        state = STATE_IDLE
        print("BOOT -> RESET")


# Initialize debounce state to the current button levels
last_raw[0] = buttons[0].value()
last_raw[1] = buttons[1].value()
stable_state[0] = last_raw[0]
stable_state[1] = last_raw[1]

print("Project21 ready. Press BOOT to start.")

while True:
    # BOOT edge detection
    b = boot.value()
    down = (b == 0 and last_boot == 0)
    last_boot = b
    if down and not boot_down:
        handle_boot()
    boot_down = down

    # Countdown
    if state == STATE_COUNT and seconds_left > 0 and time.ticks_diff(time.ticks_ms(), last_tick) >= 1000:
        last_tick = time.ticks_add(last_tick, 1000)
        seconds_left -= 1
        print("secondsLeft=", seconds_left)

    # A press counts only after the countdown reaches 00
    key = read_key()
    if key != 0 and state == STATE_COUNT and seconds_left == 0:
        lock_winner(key)

    update_beep()
    refresh_digits()
    scan_display()
```

## Code Explanation

Countdown from 3 on BOOT, and once it reaches 00 the first to press wins, the display freezes and the buzzer sounds for 1.5 seconds. Let us go through it block by block:

**1. The two buttons and BOOT (internal pull-up)**

```python
BUTTON_PINS = [2, 3]
BOOT_PIN = 0
buttons = [Pin(p, Pin.IN, Pin.PULL_UP) for p in BUTTON_PINS]
boot = Pin(BOOT_PIN, Pin.IN, Pin.PULL_UP)
```

*   `BUTTON_PINS = [2, 3]` are players 1 and 2 on IO2 and IO3, and `BOOT_PIN = 0` is the on-board BOOT button.
*   `Pin.PULL_UP` enables the internal pull-up: high when not pressed, reading 0 when pressed, with no external 10kΩ needed.
*   One list comprehension turns the numbers into pin objects, so `buttons[0]` is player 1.

**2. The buzzer: 2700Hz PWM, non-blocking 1.5 second beep**

```python
buzzer = PWM(Pin(BUZZER_PIN), freq=2700)
buzzer.duty(0)
```

*   `PWM(Pin(15), freq=2700)` produces a 2700Hz square wave that controls the transistor through the 1kΩ resistor; the buzzer is powered from 5V and the GPIO never drives the load directly.
*   `duty(512)` starts the sound and `duty(0)` stops it; `update_beep()` stops it only after **1500ms**.

**3. The display: 8 segment pins + 4 digit pins (exactly as in the basic 7-segment experiment)**

```python
SEGMENT_PINS = [12, 13, 11, 10, 48, 47, 42, 41]
DIGIT_PINS = [40, 38, 21, 20]
segments = [Pin(p, Pin.OUT) for p in SEGMENT_PINS]
digit_pins = [Pin(p, Pin.OUT) for p in DIGIT_PINS]
```

*   `SEGMENT_PINS` runs a-g plus dp, and `DIGIT_PINS` are the four digit selects, lit by pulling low.
*   Each of the 8 segment pins has a **220 ohm** resistor; the 4 common terminals go to IO40/38/21/20 and must not be grounded.

**4. Segment table**

```python
PATTERNS = [
    [1, 1, 1, 1, 1, 1, 0, 0], # 0
    [0, 1, 1, 0, 0, 0, 0, 0], # 1
]
```

*   One line per digit, 8 bits for a-g and dp, where **1 lights and 0 is off**.

**5. State machine and display: standby / countdown / locked**

```python
STATE_IDLE = 0
STATE_COUNT = 1
STATE_LOCKED = 2
state = STATE_IDLE
seconds_left = 0
winner = 0
```

*   `IDLE` is standby, `COUNT` is countdown, `LOCKED` is locked, and `winner` records the winner.
*   Standby and countdown show the seconds plus the number, and locking **freezes** the snapshot permanently.
*   `scan_display()` holds each digit for **3 milliseconds**, and persistence of vision makes all four look lit together.

**6. Reading keys and debouncing (read_key function)**

```python
def read_key():
    now = time.ticks_ms()
    for i in range(2):
        reading = buttons[i].value()
        if reading != last_raw[i]:
            last_debounce[i] = now
            last_raw[i] = reading
        if time.ticks_diff(now, last_debounce[i]) > DEBOUNCE_MS and reading != stable_state[i]:
            stable_state[i] = reading
            if stable_state[i] == 0:
                return i + 1
    return 0
```

*   Any change in the reading resets the timer, and `stable_state` updates only after **50 milliseconds** of stability.
*   It returns the number only on a falling edge where the stable value becomes 0, so bounce and long presses never repeat.

**7. Starting and resetting with BOOT, and the main loop**

```python
    key = read_key()
    if key != 0 and state == STATE_COUNT and seconds_left == 0:
        lock_winner(key)
```

*   Pressing BOOT in standby counts down from **3**; pressing BOOT while locked or already at 00 resets instead.
*   Buttons are live only when `state == COUNT` and `seconds_left == 0`, which rules out jumping the gun.
*   `lock_winner()` stores the snapshot, switches to `LOCKED`, starts the beep, and prints `WINNER=`.

## Experiment Steps

1. Disconnect the board's power, straddle the display across the breadboard centre gap, connect each of the 8 segment pins through a 220 ohm resistor to IO12, IO13, IO11, IO10, IO48, IO47, IO42, and IO41 in the top digital area, and connect the 4 common terminals to IO40, IO38, IO21, and IO20.
2. Straddle the two tactile switches across the breadboard centre gap, connect one leg of each to IO2 and IO3 respectively, connect all the other legs to the breadboard negative rail, and run one wire from that rail to the board's black G.
3. Connect IO15 through the 1kΩ resistor to the transistor base, connect the 10kΩ resistor from the base to GND and the emitter to GND as well; the buzzer red wire goes to V (5V) at the top and the black wire to the transistor collector.
4. Connect the board to the computer with the USB cable, open a new file in Thonny, copy the example program, and run it; the display should show a steady 0000.
5. Press BOOT once and the display counts from 03 down to 00; once it reaches 00, press button 1 or 2 and the display freezes on 0001 or 0002 while the buzzer sounds for about 1.5 seconds.
6. Pressing other buttons then does nothing; only another press of BOOT resets it to 0000 and the next round can start.

## Expected Results

After power-up the four-digit display shows 0000 with even brightness across the digits and no obvious flicker.
The Shell area in Thonny prints `Project21 ready. Press BOOT to start.`; after pressing BOOT it prints `BOOT -> COUNT`, then `secondsLeft= 2`, `secondsLeft= 1`, `secondsLeft= 0` line by line, and on a successful buzz it prints `WINNER= 1` (player 1 wins in the screenshot); once locked, pressing BOOT prints `BOOT -> RESET` and returns to 0000, and only then does pressing BOOT again print `BOOT -> COUNT` to start the next round.
Press BOOT once and the first two digits count down from 03 to 00 while the last two stay 00. Once it reaches 00, press either button and the first two digits stay at the current second while the last digit becomes the winner's number (0001 for player 1, 0002 for player 2); the picture **freezes permanently** and the buzzer sounds for about 1.5 seconds.
After locking, pressing other buttons has no effect, and only another press of BOOT resets it to 0000. Pressing before the countdown reaches 00 never works, which prevents jumping the gun. (Note: the locking behaviour above is a measured example; actual results follow the button presses and the code logic.)
Demo Result:
![Img](../../media/project21_result.gif)

Serial Output:
![Img](../../media/mp_serial-21.png)

## FAQ and Safety Tips

**Problem: displayed digits are missing segments or misaligned**
Cause: the segment pin order does not match the `SEGMENT_PINS` list, or one jumper wire is not seated.
Fix: start from segment a per the wiring table and light one segment at a time, checking that wire whenever a segment fails.

**Problem: the buttons do nothing, or pressing after 00 has no effect**
Cause: the other end of the button is not on the common negative, or BOOT was never pressed to start and the countdown has not reached 00.
Fix: confirm both buttons' other legs go to the breadboard negative rail and that the rail is connected to the board's G; press BOOT first and wait for the display to reach 00 before buzzing in.

**Problem: the picture does not hold after buzzing and jumps back to 0000 by itself**
Cause: the program was changed back to a 3-second auto-reset, or BOOT was touched by accident.
Fix: confirm that in the locked state (`STATE_LOCKED`) `refresh_digits()` restores the `locked_digits` snapshot and that only BOOT resets `state`; do not touch BOOT after locking.

**Safety note**: always disconnect the board's power before wiring to avoid a short damaging components; every segment pin of the display must have a 220 ohm resistor and the common terminals must not go to GND; the buzzer is transistor-driven, so do not connect 5V or the buzzer directly to IO15, do not sound it continuously for long periods, and disconnect power promptly after the experiment.
