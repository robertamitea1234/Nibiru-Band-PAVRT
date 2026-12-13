# NIBIRU 2026 – Interactive Festival Map (ESP32 + LVGL) & ORBIT Command Center

An interactive festival wristband/handheld **prototype** for the NIBIRU 2026 festival (Costinești, Romania). It runs on an ESP32 board with a 2.8" 240×320 touchscreen and shows the official festival map, sponsor/artist/influencer announcements, a demo route-navigation feature and an SOS mode. A local Python bridge and web panel ("ORBIT Command Center") let a PC talk to the device over Bluetooth Low Energy.

> **Demo status:** the position shown on the map, the navigation graph and the SOS coordinates are **demonstrative**. The firmware itself labels them `DEMO`. Navigation weights are pixel lengths, not metres, and the graph is not verified for pedestrian access. SOS GPS coordinates are picked at random inside the festival area. There is no real GPS.

---

## Key Features

**Firmware (`NibiruESP32.ino`)**
- Welcome screen with an optional BLE connection. It goes to the map after 20 s (`START_AUTO_SEC`), or when the user taps "Continue without phone".
- Embedded 240×320 festival map with an on-screen position marker.
- Scheduled announcements, in the order defined in `anunturi.h`:
  - **Sponsors** (Coca-Cola, BT, eMAG) get full-screen ads with a branded animation (bubbles / contactless payment / parcels), a "Skip" button enabled after 5 s, and a "Details" page.
  - **Artists and influencers** get a short top notification (3 s).
- After an announcement disappears, a **balloon** is placed on the map. Blue is a sponsor, pink an artist, green an influencer. Tapping it pops it and opens the details page. An untouched balloon floats away after 60 s.
- **Demo navigation ("TRASEU")**: pick one of 8 destinations and the device draws the shortest path (Dijkstra) over a hand-digitized graph of 30 nodes and 38 edges.
- **SOS mode**:
  - siren on a small speaker (GPIO 26);
  - red/blue flashing RGB LED;
  - live (simulated) position on the map;
  - coordinates printed every second on the serial port and sent over BLE.
- **BLE UART (Nordic UART Service)** with the device name `NIBIRU-BAND`. It supports:
  - the text commands `urmator` / `next`, `ajutor` / `help` / `?`;
  - any other text, which is shown as a notification on screen;
  - the line-based `ORBIT|…` protocol.
- 5-point touch calibration (least-squares fit), stored in NVS (`Preferences`). Hold a finger on the screen at boot to recalibrate. Touch input is filtered against noise and sudden jumps.
- Serial test console (115200 baud) with simulated touch and a screen-capture command.
- Bounded, allocation-free ORBIT command parsing: frames are limited to 120 characters, and the serial console accepts at most 40 characters per command.

**PC side (`server.py`, `panel.html`, `index.html`)**
- Local `aiohttp` server on `127.0.0.1:8000`.
- BLE bridge based on `bleak`: scans for a device by exact name, connects, subscribes to TX notifications and writes commands (in 20-byte chunks) to RX.
- Web "Command Center" with:
  - connect/disconnect;
  - PING, Status and Read position;
  - a clickable map for sending a demo position;
  - destination selection with route overlay;
  - sending a free-text message to the device;
  - a "next announcement" button;
  - a live BLE log.
- `index.html` is a saved copy of the public NIBIRU website with an injected floating **ORBIT CONTROL** button that opens `/panel` in an iframe.
- Local-only protections: the server binds to `127.0.0.1`, no CORS is enabled, and POST requests require the `X-Orbit-Local: 1` header plus an `Origin` of `http://127.0.0.1:8000` or `http://localhost:8000`.

**Tests (`test_navigation.cpp`)**
- Verifies `OrbitNav::shortest()` against a Floyd–Warshall reference for every node pair, checks that each route follows real edges with matching total length, and tests `nearest()` and out-of-range handling.

---

## Architecture / Project Structure

The uploaded files are listed flat. The tree below is a suggested layout. The Arduino IDE requires the `.ino` file to sit in a folder with the same name, with the headers next to it.

```text
.
├── NibiruESP32/                 # Arduino sketch folder (ESP32 firmware)
│   ├── NibiruESP32.ino          # Main firmware: LVGL UI, touch calibration, BLE, ORBIT protocol,
│   │                            #   announcements scheduler, navigation UI, SOS
│   ├── anunturi.h               # Content & timing: sponsors, artists, influencers, map coordinates,
│   │                            #   map-to-GPS bounds, landmarks (REPERE)
│   ├── orbit_navigation.h       # Graph (nodes/edges/destinations) + nearest() / shortest() (Dijkstra)
│   ├── img_harta.h              # Map image 240x320 RGB565 (auto-generated)
│   ├── img_fundal.h             # Cosmic background 240x320 RGB565 (auto-generated)
│   ├── img_tema.h               # Banner 214x80 + icons 30/40/72 px, RGB565A8 (auto-generated)
│   └── img_baloane.h            # Balloons 42x56 (pink/blue/green) + basket, RGB565A8 (auto-generated)
├── tests/
│   └── test_navigation.cpp      # Host-side test of orbit_navigation.h
└── pc/                          # Local PC bridge + web UI
    ├── server.py                # aiohttp server + BLE bridge (bleak)
    ├── panel.html               # ORBIT Command Center (served at /panel)
    ├── index.html               # Saved NIBIRU website with injected ORBIT CONTROL dock (served at /)
    ├── orbit_map.png            # Map image used by the panel (served at /orbit_map.png)
    └── requirements.txt         # bleak, aiohttp
```

**Data flow**

```text
Browser (index.html + panel.html)
        │  HTTP, 127.0.0.1:8000  (/api/status, POST /api/connect|disconnect|send)
        ▼
   server.py (aiohttp + bleak)
        │  BLE – Nordic UART Service (RX 6e400002…, TX 6e400003…), 20-byte writes
        ▼
 ESP32 firmware (BLEStream)  ──►  ORBIT|… protocol / text commands  ──►  LVGL
