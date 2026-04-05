# Smart Clock — ESP32 + MAX7219 LED Matrix

A feature-rich desk clock built with [ESPHome](https://esphome.io/), running on an ESP32 and driving a MAX7219 LED dot-matrix display (4 × 8×8 modules = 32×8 pixels). Fully controllable from Home Assistant and a built-in web UI.

---

## Table of Contents

- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Wiring Diagram](#wiring-diagram)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Display Pages](#display-pages)
- [Health Reminders](#health-reminders)
- [Night Mode](#night-mode)
- [Home Assistant Controls](#home-assistant-controls)
- [Fonts](#fonts)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

| Feature | Description |
|---|---|
| **Clock** | 12-hour format with blinking colon separator |
| **Custom Text** | Display any text message up to 32 characters |
| **Stopwatch** | Start, stop, and reset — `MM:SS` display |
| **Countdown Timer** | Set minutes (0–99), start/stop with "DONE!" flash on completion |
| **Pomodoro Timer** | 25-min work / 5-min break cycles with phase indicator dot |
| **Eye Break Reminder** | 20-20-20 rule — every 20 min, flashes "LOOK AWAY" for 20 seconds |
| **Stand Up Reminder** | Every 45 min, flashes "STAND UP!" for 10 seconds |
| **Night Mode** | Configurable schedule dims the display to minimum brightness |
| **Auto Page Rotate** | Automatically cycle through pages at a configurable interval |
| **Brightness Control** | 16 levels (0–15), adjustable from Home Assistant |
| **Web Server** | Built-in web UI on port 80 for local control |
| **OTA Updates** | Flash new firmware over Wi-Fi |
| **Home Assistant** | Full integration via the native ESPHome API |

---

## Hardware Requirements

| Component | Specification |
|---|---|
| Microcontroller | ESP32 DevKit v1 (or compatible `esp32dev` board) |
| Display | MAX7219 LED dot-matrix module, **4 chips** (32×8 pixels) |
| Power Supply | 5V via USB or external supply (display draws ~200mA at full brightness) |
| Wiring | Jumper wires / breadboard or custom PCB |

---

## Wiring Diagram

| ESP32 Pin | MAX7219 Pin | Function |
|---|---|---|
| `GPIO26` | `CLK` | SPI Clock |
| `GPIO27` | `DIN` (MOSI) | SPI Data In |
| `GPIO25` | `CS` | Chip Select |
| `5V` | `VCC` | Power |
| `GND` | `GND` | Ground |

```
ESP32                MAX7219 (4 modules)
┌──────────┐         ┌─────────────────────┐
│     GPIO26├────────►│ CLK                 │
│     GPIO27├────────►│ DIN                 │
│     GPIO25├────────►│ CS                  │
│        5V ├────────►│ VCC                 │
│       GND ├────────►│ GND                 │
└──────────┘         └─────────────────────┘
```

---

## Software Requirements

- [ESPHome](https://esphome.io/) (CLI or Home Assistant add-on)
- [Home Assistant](https://www.home-assistant.io/) (optional, for remote control)
- Python 3.9+ (if using ESPHome CLI)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/arviprabhu/Smart-Clock-ESP32-MAX7219.git
cd Smart-Clock-ESP32-MAX7219
```

### 2. Configure Wi-Fi & API Credentials

Create a `secrets.yaml` file in the project root with your credentials:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
api_key: "YOUR_API_KEY"
```

The main configuration (`smart_clock.yaml`) references these via `!secret` directives, so your credentials stay out of version control.

> **Tip:** Generate a new API key with `esphome wizard` or use the Home Assistant ESPHome add-on.

### 3. Flash the Firmware

**First-time upload (USB):**

```bash
esphome run smart_clock.yaml
```

Select the serial port when prompted.

**Subsequent updates (OTA over Wi-Fi):**

```bash
esphome run smart_clock.yaml
```

Select the device hostname from the list.

### 4. Add to Home Assistant

Once flashed, the device will appear in **Settings → Devices & Services → ESPHome** for automatic adoption. Enter the API encryption key when prompted.

---

## Configuration

### Key Parameters (in `smart_clock.yaml`)

| Parameter | Default | Description |
|---|---|---|
| `board` | `esp32dev` | ESP32 board variant |
| `timezone` | `Asia/Kolkata` | SNTP timezone for the clock |
| `web_server.port` | `80` | Local web UI port |
| `num_chips` | `4` | Number of MAX7219 8×8 modules chained |
| `intensity` | `15` | Hardware-level default brightness (0–15) |

---

## Display Pages

Switch pages from Home Assistant using the **"1. Display - Page"** select entity.

### Clock (default)

- 12-hour time in large digits with a blinking colon.
- Before NTP sync, the display shows a scrolling dot pattern.

### Text

- Shows the string set in the **"1. Display - Text"** entity (up to 32 characters).

### Stopwatch

- Counts up in `MM:SS` format.
- Controls:
  - **"3. Stopwatch - Start/Stop"** — toggle switch
  - **"3. Stopwatch - Reset"** — button

### Timer (Countdown)

- Set duration via **"4. Timer - Minutes"** (0–99 min).
- Start/stop with **"4. Timer - Start/Stop"**.
- Colon blinks while running; "DONE!" flashes when time is up.

### Pomodoro

- **Work phase:** 25 minutes
- **Break phase:** 5 minutes (indicated by a dot in the bottom-right corner)
- Cycles automatically between work and break.
- Controls:
  - **"5. Pomodoro - Start/Stop"** — toggle switch
  - **"5. Pomodoro - Reset"** — button (resets to 25:00, clears cycle count)

---

## Health Reminders

Health reminders overlay on top of any active page when triggered.

### Eye Break (20-20-20 Rule)

- **Interval:** Every 20 minutes
- **Alert:** Flashes **"LOOK AWAY"** for 20 seconds
- **Toggle:** "6. Health - Eye Break" switch (on by default)

### Stand Up Reminder

- **Interval:** Every 45 minutes
- **Alert:** Flashes **"STAND UP!"** for 10 seconds
- **Toggle:** "6. Health - Stand Reminder" switch (on by default)

---

## Night Mode

Automatically dims the display to minimum brightness (intensity 0) during a configurable time window.

| Entity | Default | Description |
|---|---|---|
| **"2. Night - Start"** | `22:00` | Time to enter night mode |
| **"2. Night - End"** | `07:00` | Time to exit night mode |

- Supports schedules that cross midnight (e.g., 22:00 → 07:00).
- Only activates after NTP time sync is successful.

---

## Home Assistant Controls

All entities are organized with numeric prefixes for clean grouping in the UI:

### 1. Display

| Entity | Type | Description |
|---|---|---|
| Display - Power | Switch | Turn the display on/off |
| Display - Page | Select | Choose active page (Clock / Text / Stopwatch / Timer / Pomodoro) |
| Display - Text | Text | Set custom text to display |
| Display - Brightness | Number (0–15) | Set LED brightness |
| Display - Auto Rotate | Switch | Enable automatic page cycling |
| Display - Rotate Interval | Number (3–30 s) | Seconds between page rotations |

### 2. Night Mode

| Entity | Type | Description |
|---|---|---|
| Night - Start | Time | Night mode start time |
| Night - End | Time | Night mode end time |

### 3. Stopwatch

| Entity | Type | Description |
|---|---|---|
| Stopwatch - Start/Stop | Switch | Toggle stopwatch |
| Stopwatch - Reset | Button | Reset to 00:00 |

### 4. Timer

| Entity | Type | Description |
|---|---|---|
| Timer - Minutes | Number (0–99) | Set countdown duration |
| Timer - Start/Stop | Switch | Toggle countdown |

### 5. Pomodoro

| Entity | Type | Description |
|---|---|---|
| Pomodoro - Start/Stop | Switch | Toggle pomodoro timer |
| Pomodoro - Reset | Button | Reset to 25:00 work phase |

### 6. Health

| Entity | Type | Description |
|---|---|---|
| Health - Eye Break | Switch | Enable/disable 20-20-20 eye break reminders |
| Health - Stand Reminder | Switch | Enable/disable stand-up reminders |

---

## Fonts

Two bitmap-friendly fonts are used, stored in the `fonts/` directory:

| File | Font Name | Usage |
|---|---|---|
| `eight-bit-dragon.otf` | Eight Bit Dragon | General text, labels, alerts |
| `basis33.ttf` | Basis33 | Large digits for clock, timer, and stopwatch |

Font sources:
- [Basis33 on DaFont](https://www.dafont.com/basis33.font)
- [Eight Bit Dragon](https://www.dafont.com/eight-bit-dragon.font)

---

## Project Structure

```
Smart-Clock-ESP32-MAX7219/
├── smart_clock.yaml         # Main ESPHome configuration
├── secrets.yaml             # Wi-Fi & API credentials (not committed)
├── fonts/
│   ├── basis33.ttf          # Digit font for time display
│   └── eight-bit-dragon.otf # Text font for labels and alerts
└── README.md                # This file
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Display shows scrolling dots | NTP time has not synced yet. Check Wi-Fi connection and internet access. |
| Display is blank | Verify the **Display - Power** switch is on. Check wiring and 5V supply. |
| Very dim at night | Night mode is active. Adjust **Night - Start** / **Night - End** times. |
| Timer shows 00:00 | Set minutes first via **Timer - Minutes**, then toggle Start. |
| Pomodoro resets unexpectedly | Press the **Pomodoro - Reset** button to clear state, then start again. |
| Cannot connect to device | Ensure the ESP32 is on the same network. Try the fallback captive portal. |
| OTA fails | Ensure the device is reachable over the network. Try a USB flash as fallback. |

---

## License

This project is provided as-is for personal use. Font files are subject to their respective licenses.
