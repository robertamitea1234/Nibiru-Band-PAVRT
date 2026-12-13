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
- **BLE UART (Nordic UART Service)** with the device name `NIBIRU-XXXX`. It supports:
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
 ESP32 firmware (BLEStream)  ──►  ORBIT|… protocol / text commands  ──►  LVGL UI, navigation, SOS
```

> `orbit_map.png` is the map image served by `server.py` (`/orbit_map.png`). It was provided separately from the code files and must sit next to `server.py`. `lv_conf.h` (required by LVGL) was **not** among the uploaded files. See *Prerequisites*.

---

## Tech Stack & Dependencies

**Hardware**
- ESP32 board with a 2.8" 240×320 touchscreen. The firmware targets the **ESP32-2432S028** (display driver `ILI9341_2`, touch controller `XPT2046`).
- Small 8 Ω speaker on the board's `SPEAK` connector (GPIO 26).
- On-board RGB LED (GPIO 4 = R, 16 = G, 17 = B, active LOW).
- Screen held vertically (`ROTATIE = 6`, USB port at the bottom; `4` = USB on top).

**Pin map (as configured in the sketch)**

| Function | Pins |
|---|---|
| Display (SPI2) | SCLK 14, MOSI 13, MISO 12, DC 2, CS 15, backlight 21 |
| Touch (SPI3) | SCLK 25, MOSI 32, MISO 39, CS 33, INT 36 |
| Speaker (PWM channel 4) | 26 |
| RGB LED | 4 / 16 / 17 |

**Firmware libraries**
- Arduino-ESP32 core (board: *ESP32 Dev Module*). The version is not specified in the code. `ledcAttachChannel` / `ledcWriteTone(pin, …)` imply the 3.x API.
- **LVGL 9.x** (code uses the v9 API, e.g. `lv_display_create`, `lv_image_dsc_t`) plus a `lv_conf.h`.
- **LovyanGFX**, used only as display/touch driver.
- **`BLE.h`** (provides `BLEStream` for the BLE UART). The exact library/version is not specified in the code.
- `Preferences`, `esp_heap_caps` (from the ESP32 core).

**PC side** (`requirements.txt`)
- `bleak >= 1.0, < 4`
- `aiohttp >= 3.9, < 4`
- Python 3 (version not pinned in the repo: `[Insert Python version]`)

**Frontend:** plain HTML/CSS/JavaScript (no build step).
**Tests:** a C++ compiler with C++11 or later (uses `constexpr`, `<cassert>`).

---

## Prerequisites & Installation

### 1. Get the code

```bash
git clone [Insert repository URL]
cd [Insert repository folder]
```

### 2. Flash the firmware (Arduino IDE)

1. Install the **ESP32 board package** and select the board **ESP32 Dev Module**.
2. Set **Partition Scheme → Huge APP (3MB No OTA/1MB SPIFFS)**. The sketch states this is **mandatory** because the program is large.
3. Install the libraries **LovyanGFX** and **lvgl (9.x)** from the Library Manager. Make sure the `BLE.h` library used by the sketch is available.
4. Put a **`lv_conf.h`** next to the LVGL library (e.g. `Documents/Arduino/libraries`), as the sketch header describes. Its contents are not part of this project's uploaded files: `[Insert lv_conf.h]`. The sketch uses at least Montserrat 12 and 20 fonts and the `LV_SYMBOL_*` icons, so enable those fonts in your `lv_conf.h`.
5. Open `NibiruESP32/NibiruESP32.ino` (with `anunturi.h`, `orbit_navigation.h` and the four `img_*.h` files in the same folder), connect the board and click **Upload**.

### 3. Set up the PC bridge

```bash
cd pc
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows (PowerShell)
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

`server.py` serves `index.html`, `panel.html` and `orbit_map.png` from its own folder, so all four files must stay together. The PC needs a Bluetooth LE adapter.

### 4. Environment variables

None are used. Host and port are hard-coded in `server.py` (`127.0.0.1:8000`).

---

## Usage / Execution

### A. Run the device standalone

1. Power the board. On the first boot a **touch calibration** appears: tap the centre of each of the 5 targets.
2. The welcome screen opens. Tap the Bluetooth button to start advertising, or wait 20 s / tap "Continue without phone".
3. On the map, announcements start `DEMO_START_SEC` (120 s) after the map appears. Tap a balloon for details, **TRASEU** to choose a destination, or the red **SOS** button to start/cancel SOS.
4. To redo calibration, hold a finger on the screen while powering on (or send `C` over serial).

### B. Serial Monitor (115200 baud, line ending "Newline")

| Command | Effect |
|---|---|
| `N` | Show the next announcement now |
| `A k` | Show announcement number `k` (0 = first) |
| `P` | Pause / resume the demo scheduler |
| `O` | Toggle SOS |
| `T x y` | Simulate a touch at (x, y) |
| `S` | Screen capture (binary data) |
| `C` | Erase calibration and reboot |
| `H` | Print heap/memory info |
| `X` | (during calibration only) skip calibration, for testing |

Every real touch is also logged as `Atingere x=.. y=..`. The `ORBIT|…` commands below also work over serial.

### C. Run the PC Command Center

```bash
cd pc
python server.py
```

Open **http://127.0.0.1:8000/panel** (or **http://localhost:8000/panel**), or open `http://127.0.0.1:8000/` and click the floating **ORBIT CONTROL** button. Use `127.0.0.1` or `localhost`, because other origins are rejected for POST requests.

1. Enter the device name shown on the board's Bluetooth screen. It has the form `NIBIRU-XXXX` (4 hex characters from the MAC address, e.g. `NIBIRU-D918`) and must match `NIBIRU-[A-Za-z0-9]{4}`.
2. Click **Conecteaza**. The bridge scans for up to 12 s, so make sure the phone is not already connected to the band. It then sends `ORBIT|PING`, `ORBIT|POS?` and `ORBIT|NAV?`.
3. Use PING / Status / Read position, click the map to pick coordinates and **Trimite pozitia**, choose a destination and **Calculeaza traseul**, or send a free-text message.
4. Press **SOS** on the band to see the demo messages in the BLE log.

### D. ORBIT line protocol (newline-terminated)

| Command | Reply |
|---|---|
| `ORBIT\|PING` | `ORBIT\|PONG\|1` |
| `ORBIT\|STATUS` | `ORBIT\|STATUS\|BLE=<connected/active/off>\|SOS=<0/1>\|POS=x,y\|DEMO=1` |
| `ORBIT\|POS?` | `ORBIT\|POS\|x\|y\|DEMO` |
| `ORBIT\|POS\|x\|y` (x 0–239, y 0–319) | `ORBIT\|POS\|x\|y\|DEMO` (+ updated route if one is active) |
| `ORBIT\|NAV\|<0-7>` | `ORBIT\|NAV\|<dest>\|<length_px>\|<node ids…>` or `ORBIT\|NAV\|NO_PATH` |
| `ORBIT\|NAV?` | current route, or `ORBIT\|NAV\|STOP` |
| `ORBIT\|NAV\|STOP` | `ORBIT\|NAV\|STOP` |
| *errors* | `ORBIT\|ERR\|FRAME`, `SOS_ACTIVE`, `NAV_RANGE`, `POS_RANGE`, `UNKNOWN` |

Destinations: `0` Scena A, `1` Scena B, `2` Scena C, `3` Scena D, `4` Acces Camping, `5` Acces principal, `6` Coca-Cola, `7` BT Lounge. Route lengths are in **pixels**, not metres. While SOS is active, ORBIT commands other than `PING`/`STATUS`/`POS?`/`NAV?` are rejected with `ORBIT|ERR|SOS_ACTIVE`. Legacy text commands (`urmator`, `ajutor`, free text) still work from generic BLE UART apps such as nRF Connect or LightBlue.

### E. HTTP API of `server.py`

| Method & path | Description |
|---|---|
| `GET /` | `index.html` |
| `GET /panel` | `panel.html` |
| `GET /orbit_map.png` | Map image |
| `GET /api/status` | JSON: `connected`, `name`, `position`, `route`, `events` (last 150 log lines) |
| `POST /api/connect` | Body `{"name": "NIBIRU-XXXX"}` |
| `POST /api/disconnect` | Body `{}` |
| `POST /api/send` | Body `{"command": "..."}`, 1–120 bytes, no newline |

POST requests need the headers `X-Orbit-Local: 1` and a localhost `Origin`.

### F. Run the navigation test

```bash
cd tests   # folder containing test_navigation.cpp and orbit_navigation.h (or add -I../NibiruESP32)
g++ -std=c++17 -I../NibiruESP32 test_navigation.cpp -o test_navigation
./test_navigation
```

Expected output:

```text
900 routes OK; 30 nodes; 38 edges
```

The test aborts on the first failed `assert`.

---

## Configuration / Parameters

**Timing and behaviour – `anunturi.h`**

| Constant | Default | Meaning |
|---|---|---|
| `START_AUTO_SEC` | `20` | Seconds before the welcome screen moves to the map |
| `DEMO_START_SEC` | `120` | Delay before the first announcement after the map appears |
| `SPONSOR_TIMP_SEC` | `10` | Duration of a full-screen sponsor ad |
| `SKIP_DUPA_SEC` | `5` | Seconds before "Skip" becomes active |
| `SPONSOR_PAUZA_SEC` | `110` | Pause between two sponsor ads (an artist/influencer notification appears in the middle) |
| `NOTIF_TIMP_SEC` | `3` | Duration of an artist/influencer notification |
| `BALON_TIMP_SEC` | `60` | Seconds until an untouched balloon floats away (`0` = stays until touched) |
| `DEMO_REPETA` | `true` | Loop the announcement list |

**Announcements – `anunturi.h`**
- `ANUNTURI[]`: add or edit entries (type, notification/details texts, `x, y` map position, optional `&ECRAN_…` for a full-screen sponsor ad). Keep ~45 px between balloons. Text length limits are given in the comments.
- `ECRAN_COCA_COLA`, `ECRAN_BT`, `ECRAN_EMAG`: sponsor screen colours and animation (`ANIM_BULE`, `ANIM_CONTACTLESS`, `ANIM_COLETE`).
- `STILURI[]`: label, colour and balloon colour per announcement type.
- `HARTA_LAT_SUS/JOS`, `HARTA_LON_ST/DR`: GPS bounds mapped onto the 240×320 map for SOS coordinates.
- `REPERE[]`: named landmarks used to describe the SOS position.

**Navigation – `orbit_navigation.h`**
- `nodes`, `edges` (pixel-length weights) and `destinations` define the route graph. If you change the number of destinations or nodes, also update the destination list and `navNodes` / `navNames` in `panel.html`, and the `0 <= … < 8` and `< 30` bounds in `server.py`.

**Firmware – `NibiruESP32.ino`**
- `ROTATIE` (`6` or `4`) and `INVERSARE` (colour inversion for the panel).
- Touch calibration targets `CAL_X/CAL_Y` and the accepted error threshold (12 px, up to 3 attempts).
- Pin numbers (see the pin map), and `tft.setBrightness(200)`.

**PC bridge – `server.py`**
- Host/port: `127.0.0.1:8000`. The allowed `Origin` values are hard-coded in the `action` handler.
- BLE scan timeout 12 s, connection timeout 15 s, 20-byte write chunks.
- Nordic UART UUIDs `RX` / `TX`.

---

## License

[Insert License]

## Authors & Credits

[Insert Author / Credits]

The festival name, map and sponsor names (Coca-Cola, BT, eMAG) belong to their respective owners. The announcement texts are described in the code as based on public information about NIBIRU Costinești 2026 and the companies' websites. Check usage rights before redistributing `index.html` and the map assets: `[Insert asset licensing notes]`.

## Live Demo

[Insert Live Demo URL]
