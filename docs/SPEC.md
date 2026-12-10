# telltale_fw — Spec (draft)

Status: draft, 2026-10-27. Sections marked **(verify)** rest on facts not yet checked against hardware or the Signal K server.

**Status (2026-10-28):** Phases 2 and 3 are built and tested on the desk (§7): config saved on the device and changed over HTTP without a rebuild or reboot, last-known-good fallback, widget registry and descriptors, per-screen subscribe, Signal K metadata (units, decimals, zones, displayName), staleness from the server's timestamps, and `auto_screen` (switch screens from `navigation.state` or any text value, §6.6). Host tests: `test/host/run.sh`. Phase 4 widgets built: `ring`, `bar`, `state`, `alert` (§6.3). Derived values are computed in Signal K, not on the display (§6.5). An example boat's screens: `examples/sailboat.json` (§7 Phase 4). Not yet: the Phase 1 24 h soak, mDNS discovery of Signal K on the boat.

**Proposed (2026-11-10), not built:** BLE repeater (§5.7, Phase 6).

## 1. Purpose

A wall- or bulkhead-mounted touch display that shows Signal K data on screens defined entirely by config. First use is on a cruising sailboat; the firmware has nothing boat-specific in it.

### Goals

- **Config-driven.** Screens, widgets, paths, units, thresholds, labels and layout come from a JSON config. Adding a screen or changing a path never needs a rebuild.
- **AI-ready.** Screens are customised by asking an AI assistant, not with an editor app (owner, 2026-10-28). So the config schema, the widget descriptors (§6.3) and the validation messages must be complete enough for an assistant to write a correct config, and `GET /api/screenshot` lets it see the result.
- **Board-independent screens.** Layout is in grid units, not pixels, so one config can run on different boards.
- **Honest data.** Missing or stale values are shown as missing or stale, never as zero or the last value.
- **Signal K is the source of truth** for data, metadata (units, zones) and alarms (notifications).

### Non-goals (for now)

- NMEA 2000 or any data source other than Signal K.
- Writing to Signal K (no controls, no PUT requests) — except acknowledging and silencing notifications (Phase 5).
- Long-term history (InfluxDB). The display stores nothing across restarts and queries no database; what it shows of the past it has seen since boot or fetched from the Signal K History API (anchor trail §6.3, value trend §6.7).
- A screen editor app. AI assistants write the config (Goals).
- Showing or forwarding BLE sensor data. The BLE repeater (§5.7) only relays radio packets for the server's own Bluetooth plugins; nothing it hears is shown or sent to Signal K by the display.

## 2. Key decisions

| Decision | Choice | Why |
|---|---|---|
| Data source | Signal K WebSocket stream only | Victron, RuuviTag and N2K data already reach Signal K on the first boat |
| Screens | JSON config, no screens in code | Main requirement; avoids the hardcoded layouts in Boatingwiththebaileys/Marine-Displays |
| Board support | Compiled-in board profile per board (one build env each) | Pins and panel timing are hardware facts, not user config |
| Layout units | Grid cells per screen | Same config scales to other resolutions |
| Subscriptions | Only the paths the visible screen (and any background widgets) need | Keeps WiFi and server load low; same idea as Marine-Displays |
| Units and thresholds | From Signal K metadata by default, overridable in config | One place to set alarm limits (the server) |
| Config schema | [`docs/config.schema.json`](config.schema.json) in this repo; the firmware's checks (`src/config.c`) are the reference | One place for the firmware's rules and the docs an AI assistant reads |
| Framework | ESP-IDF 5.5.0 via PlatformIO (`espressif32@6.12.0`), LVGL 8.4.0 | Waveshare's LVGL demo for this board is ESP-IDF (Espressif RGB panel example, bounce buffer + anti-tear tuned); IDF has WebSocket client, HTTP server, cJSON, OTA built in. Platform 7.x/8.x moves to IDF 6.1 — not tried; the board code uses the legacy I2C driver |
| License | MIT | |

## 3. Hardware

### 3.1 First board profile: Waveshare ESP32-S3-Touch-LCD-7

From the Waveshare wiki (`waveshare.com/wiki/ESP32-S3-Touch-LCD-7`), read 2026-10-27:

| Item | Value |
|---|---|
| Module | Wiki says ESP32-S3-WROOM-1-N16R8 / 16 MB flash in one place and 8 MB in another. **The board on hand reads 8 MB flash** (esptool `flash_id`, 2026-10-27); 8 MB octal PSRAM per Waveshare's demo config, which runs |
| Display | 7" IPS, 800×480, RGB parallel interface. Driver IC not named on the wiki |
| Touch | Capacitive, GT911, I2C on GPIO8/9, INT GPIO4, reset via CH422G EXIO1 |
| IO expander | CH422G — backlight enable, touch reset, TF card CS, CAN/USB select |
| SD card | TF slot on SPI (GPIO11/12/13), CS on CH422G EXIO4 |
| CAN | TJA1051 on GPIO20 (TX) / GPIO19 (RX), shared with USB via the CH422G select. Not used (§1 non-goals) |
| RS485 | GPIO15 (TX) / GPIO16 (RX). Not used |
| Power | 5 V USB-C; wiki gives 5 V / 450 mA typical. Optional 3.7 V Li cell on PH2.0 |

Wiki notes that affect the design: LVGL benchmark about 26 fps single-core at PCLK 21 MHz; flash and PSRAM clock settings must match (120 MHz); possible screen drift (links an Espressif FAQ); keep the PCB antenna clear of metal.

Board on hand is the touch variant (GT911 initialises). Revision not recorded.

Bring-up notes: USB serial is a CH343 (COM6 on the dev PC). The current GT911 component sets `scl_speed_hz`, which the legacy I2C path rejects — cleared in `board_lcd7.c`. The panel goes blank while flashing over USB (chip held in the bootloader) — expected. Flash writes while running (OTA) made the whole panel flash until `CONFIG_SPIRAM_XIP_FROM_PSRAM=y` (code and rodata run from PSRAM, so flash writes don't stall the RGB panel's PSRAM framebuffer); costs about 1.4 MB of PSRAM, 6.8 MB left for the heap.

### 3.2 Power on the boat

The board takes 5 V only. Needs a fused 12 V → 5 V supply sized for the board's draw. Supply model and fuse size not chosen.

### 3.3 Mounting

A bulkhead visible from where people come and go. Near a companionway the enclosure must shed drips; keep metal away from the PCB antenna end. A central mount also makes it a candidate BLE repeater (§5.7) and, later, BLE gateway (Backlog).

### 3.4 Other boards

Each new board is a new profile (§5.1). No screen config changes. How to add one, and what the PR must show: [ADDING_A_BOARD.md](ADDING_A_BOARD.md).

### 3.5 Second board profile: Elecrow CrowPanel Advanced 10.1" ESP32-P4

Hardware **V1.2** (the revision is printed on the PCB; V1.3 has the same circuit, V1.0 and V2.0 differ and are not supported). Sources, all read 2026-11-25: Elecrow's repository `Elecrow-RD/CrowPanel-Advanced-10.1inch-ESP32-P4-HMI-AI-Display-1024x600-IPS-Touch-Screen` (the V1.2 Eagle schematic, the V1.1/V1.2 ESP-IDF lessons and their `sdkconfig`), and the board on hand. "Board" means read from the device itself.

| Item | Value | Source |
|---|---|---|
| Main chip | ESP32-P4, revision v1.3, 16 MB flash, 32 MB PSRAM at 200 MHz | Board (esptool, boot log) |
| WiFi | The P4 has no radio. An ESP32-C6-MINI-1 runs esp-hosted and is reached over 4-bit SDIO: CLK GPIO18, CMD 19, D0–D3 17/16/15/14, C6 enable on GPIO32 | Schematic; lesson 17 `sdkconfig`; board (link comes up) |
| C6 firmware | esp-hosted 2.12.0 as shipped. The host library is pinned to the same minor version (`src/idf_component.yml`) | Board (boot log) |
| Display | 10.1" IPS, 1024×600, MIPI-DSI, EK79007 controller, 2 data lanes at 900 Mbps, 51 MHz pixel clock, porches 160/70/160 and 23/10/12 | Lesson 7; board (driver initialises) |
| Touch | GT911 on I2C, SDA GPIO45, SCL GPIO46, reset GPIO40, interrupt GPIO42 (not used: polled) | Schematic; lesson 5; board (GT911 answers) |
| Backlight | MT9201 LED driver, enable and PWM on GPIO31 (30 kHz). GPIO29 is a power gate in the schematic, but its MOSFET (Q11) is unpopulated and a 0R link (R184) feeds the driver, so it is not driven | Schematic; lesson 7 |
| USB | UART0 through a CH340K for flashing and logs; a second USB-C for power or USB 2.0 | Schematic; board |
| Power | 5 V ±5 %, 5.5 V max, 2 A max, on either USB-C or the 4-pin 5 V connector; the inputs are diode-ORed. Elecrow gives 8–10 W with the screen on **(verify: not measured)** | Elecrow product manual; schematic |
| Battery | PH2.0 connector for a single Li cell. It feeds the main rail through a MOSFET with no boost converter; a TP4059 charges it from 5 V at up to 430 mA. No low-voltage cutoff on the board: the cell needs its own protection | Schematic; Elecrow product manual |

Not used: the camera connector, SD slot, microphone, speaker amplifier and the socket for LoRa or nRF24 modules.

Bring-up notes:

- **Toolchain.** The pinned PlatformIO platform has no ESP32-P4 support, so this board's env uses the pioarduino fork of it. That platform installs its own packages into the PlatformIO home it runs in and removes ones it doesn't expect: run in the default home it broke the PlatformIO install for the first board. Build this env with a separate `PLATFORMIO_CORE_DIR` and the `pio` that pioarduino installs there (README, Building). ESP-IDF's tools refuse to run from a Git Bash (MSYS) shell on Windows.
- **esp-hosted start-up.** The library starts its SDIO link from a constructor and relies on being linked as a whole archive. PlatformIO's link step drops it, and `esp_wifi_init()` fails with "Transport not initialized". `board_crowpanel101.c` calls `esp_hosted_init()` itself.
- **Hotspot name.** `esp_read_mac(ESP_MAC_WIFI_SOFTAP)` fails on a chip with no radio; there the name comes from the coprocessor's address (`wifi.c`).
- **Elecrow's code is not used.** Their lessons carry no license. Pins and timings are facts taken from them and from the schematic; the board file and the DSI display layer (`lvgl_port_dsi.c`) are written for this project.
- **Elecrow's own notes disagree in places.** The lesson 17 `sdkconfig.defaults` still has the V1.0 SDIO pins; the generated `sdkconfig` and the schematic have the V1.2 ones used here. The schematic routes the panel's reset to GPIO41 but their code leaves it unused, as does this profile.
- **Flashing during an update.** With the firmware running from flash, the panel flashed white pixels all through an update over WiFi, faster as the upload went on, and the log had task watchdog warnings (found 2026-11-26). `CONFIG_SPIRAM_XIP_FROM_PSRAM` (firmware copied to PSRAM at start, as on the LCD-7) stops it: no flashing on the next update. It takes about 1.7 MB of PSRAM. Whether it also stops the watchdog warnings was not checked.
- **Clean build after changing `sdkconfig` defaults.** The pioarduino platform does not regenerate its linker memory layout (`esp-idf/esp_system/ld/memory.ld.in` in the build folder) when the config changes. An image built that way after turning on `CONFIG_SPIRAM_XIP_FROM_PSRAM` stopped at start with `assert failed: process_segments … (cnt == 2)` and the bootloader went back to the previous image. Delete `.pio/build/<env>` first.
- **`upload_port` in the update env.** The pioarduino platform switches to its own `espota` uploader when `upload_port` is a host name or IP address, whatever `upload_protocol` says, and that fails in an ESP-IDF build. `crowpanel101-ota` sets no `upload_port`; `tools/ota_upload.py` takes the host from `TELLTALE_HOST`, default `telltale.local`.
- **Drawing speed.** Swiping between screens ran at about 8 frames a second (found 2026-11-26, by the owner; "swipe works" was all the first bring-up checked). Measured with the `render` numbers in `GET /api/status` over six animated screen changes of a five-screen config: a full-screen redraw took 115–128 ms. What each change did to that, in the order tried:

  | Change | Full-screen redraw |
  |---|---|
  | `CONFIG_SPIRAM_XIP_FROM_PSRAM` off | 118–214 ms: not the cause |
  | `CONFIG_COMPILER_OPTIMIZATION_PERF` | 94–152 ms |
  | LVGL draw buffer 100 lines → 32 lines, still in PSRAM | 88–106 ms |
  | Draw buffer in internal RAM (64 KB) | 74–88 ms |
  | LVGL's heap in internal RAM | 76–88 ms: no help, not kept |
  | Reading fonts not compressed (`src/fonts/`) | 34–42 ms |
  | The same, back at the default (debug) compiler level | 44–52 ms |

  The fonts were most of it: LVGL unpacks a compressed glyph every time it draws it, once for each strip of the screen the glyph crosses, and a swipe redraws every big number on two screens each frame. A screen with one small label redraws in about 10 ms and sixteen plain cards in about 19 ms. Kept: the fonts (both boards; flash use up about 0.18 MB), the 32-line buffer in internal RAM and the performance compiler level (this board). With them `free_internal` is about 179 KB and `min_free_dma` 71 KB after a start. The owner confirmed by eye that swiping is much better. The LCD-7 uses the same fonts and should gain too; not measured, there is no board to hand.
- **Blank screen after a power cycle (found 2026-12-09).** The board started, then the main task hung at touch start-up with task watchdog warnings every 5 s, before the panel was started, so the screen stayed dark. The GT911 NACKed at 0x5D, the I2C bus stayed busy, and the I2C driver waited on it for ever: `esp_lcd`'s I2C IO treats a `transaction_timeout_ms` of 0 as no timeout. The touch IO now has a 100 ms timeout, so a touch chip that doesn't answer falls through to the other address and then to running without touch. Why the GT911 didn't answer that time is not known; it answered at 0x5D on the next start. The INT pin (GPIO42), whose level at reset picks the address, is not driven **(verify: whether that was the cause)**. The fallback path itself has not been seen to run on the board. Until then the board had never been power-cycled, only reset; a power cycle test is now required for board and start-up changes (`docs/ADDING_A_BOARD.md`). **Not done yet for this fix:** five power cycles.
- **USB serial.** Reading the whole flash back over the CH340K failed with corrupt data at 460800 and 921600 baud; flashing at the default 460800 verifies.

Tested on the board, 2026-11-25: first boot with no resets; WiFi joined with `wifi_drops` 0; Signal K connected with values arriving; both built-in screens fit at 1024×600 (screenshots from the device); update over WiFi restarted into the other app slot. After that update: `free_internal` 277543, `free_dma` 237927, `largest_dma` 116736, `min_free_dma` 198928, `free_psram` 31797268.

Tested on the board, 2026-11-26:

- **Panel (by eye):** colours right, no tearing.
- **Touch:** swipes change screens, the gear opens Settings, and its Change button brings up the setup screen with its QR codes.
- **WiFi:** `wifi_drops` 0 after 11 h 17 min up (`uptime_s` 40636). It read 1 after the setup screen had been opened and closed.
- **Memory:** after the setup screen had been opened and closed, `min_free_dma` 133472 (lowest since boot) and `largest_dma` 81920.
- **`examples/sailboat.json`:** the screens looked at fit at 1024×600 (device screenshots of three of its five); the `tide` widget fetched through the server's redirect and drew its curve.

- **Update:** `pio run -e crowpanel101-ota -t upload` four times; an image that could not start was rolled back by the bootloader (twice); with the firmware running from PSRAM, no flashing on the panel during the update (by eye). After it: `free_internal` 241879, `free_dma` 202263, `free_psram` 29719984.

**Not tested yet:** joining the setup hotspot from a phone (the hotspot's name, its page, saving WiFi there).

## 4. Design rules

- No Signal K path, label, colour, threshold or position in code. If code needs one, it comes from config or Signal K metadata.
- Widgets only talk to the data store (§5.3), never to the WebSocket.
- Nothing blocks the UI task: network, config I/O and parsing run elsewhere.
- Every value has a state: `ok`, `stale`, `missing`, or a zone state from metadata. Widgets render each one visibly.
- A bad config never bricks the display: fall back to last-known-good, then to a built-in setup screen (§6.4).
- Config files carry `schema_version`; the firmware migrates older versions forward or refuses with a clear message.

## 5. Architecture

```
 board profile ──► display / touch / backlight / LVGL
                                │
 config.json ──► config loader ─┼─► screen builder ──► widgets (from registry)
                                │                         ▲
 Signal K ──WebSocket──► SK client ──► data store ────────┘
                         (subscribes to what the screens need)
```

### 5.1 Board profile (compiled in)

One file plus one PlatformIO env per board: panel timing, pins, touch, expander, backlight, resolution. The board is a build-time choice (`CONFIG_TELLTALE_BOARD_*` in `src/Kconfig.projbuild`, defaulting from the chip), `src/CMakeLists.txt` compiles only that board's files, and chip-specific settings live in `sdkconfig.defaults.<chip>`. Exposes resolution and capabilities (touch yes/no, SD yes/no) to the rest of the firmware.

### 5.2 Signal K client

- Server from config (`host`, `port`); an empty `host` means find it by mDNS (`_signalk-ws._tcp`, first IPv4 answer, retried every 10 s). A `.local` host name also resolves (lwIP mDNS queries are on). Built, not tested: there's no Signal K advertising on the home LAN. Planning assumption (owner, 2026-10-28): mDNS will work on the boat once Signal K runs outside Docker.
- Connect with `subscribe=none&sendMeta=all`, then subscribe to exactly the paths the visible screen and background uses (`auto_screen`) need. On a screen change: `{"context":"*","unsubscribe":[{"path":"*"}]}`, then the new subscribe. Checked on Signal K 2.26.0 (2026-10-28): unsubscribe-all works, and a new subscription replays each path's last value with its original timestamp.
- Metadata: `sendMeta=all` sends a `meta` delta for each newly subscribed path (checked on 2.26.0). The test server's metadata has `units` (SI), `displayUnits` (`targetUnit`, `symbol`, `displayFormat`, e.g. `F`, `foot`, `kn`, `percent`, `hour`, `degree`, `V`) and no zones on any path checked. Telltale uses `targetUnit` when it maps to its unit table and converts from the stated SI unit, and `displayFormat` for decimals; config overrides both. Units the table lacks (e.g. `btu`, which the test server picks for `yieldToday`) fall back to SI.
- Staleness by server time: the hello message's `timestamp` gives the server clock; each update's `timestamp` then says how old the value is, so a replayed value that is minutes old shows as stale at once. Timestamps ahead of the device clock by more than 2 s re-base it (the Pi has no RTC and may get NTP time late). No hello timestamp: ages count from arrival.
- Dead links: WebSocket ping every 10 s; no pong for 30 s drops and reconnects. A stream that is connected but silent for 30 s shows "Signal K: no data" on the status line.
- Silence watchdog: a fresh connection always gets the hello and the subscribed values' last state, so a "connected" stream silent for 60 s is dead and is reconnected; still silent at 180 s (client stuck), the display restarts. Added 2026-10-28 after the desk display sat "connected" for 9.7 h with nothing arriving: the relay had dropped the TCP connection, the ping/pong check never fired, and swiping (resubscribing) didn't help. Root cause in the client not found (no serial log at the time). Verified the same morning: the stream dropped about 4 min after boot and the watchdog reconnected 60 s later without a restart. The restart step is untested.
- Subscribe to `notifications.*` used by alert widgets.
- Reconnect every 5 s; on reconnect, re-subscribe and mark all values stale until fresh data arrives.
- Auth: the test server (Signal K 2.26.0) has security on with `readOnlyAccess: true` and device access requests allowed (`/skServer/loginStatus`, 2026-10-27). Reading needs no token. A token (device access request flow) is only needed if read-only access is turned off.
- Desk testing when the server can't be reached directly (e.g. only over a VPN the ESP32 can't join): `tools/sk_relay.py` on a PC forwards to it, with the display's Signal K server setting (§5.6) pointed at the PC. On a boat, if the server isn't found by mDNS, set its name or IP on the setup page.
- Subscriptions use `period: 1000` with the default policy. Values that stop updating go stale on the display as intended.
- Write token (Phase 5): owner's planning assumption (2026-10-28) is that Telltale will get a token with write access through the device access request flow.

### 5.3 Data store

Keyed by path (`$source` not yet). Each entry: value (number or text), when the server got it, metadata (SI unit, display unit and decimals, displayName, zones), which screens use it, and whether it is a background path. Staleness is checked against the binding's `stale_after_s` (§6.2). Derived values come from the Signal K server like any other path (§6.5); the store holds no computed entries.

### 5.4 Widget registry

Each widget type registers a type name, a descriptor (its props and bindings, with types and defaults — §6.3), and create/update functions. The screen builder only knows the registry. Built as two tables so the config side has no LVGL in it (and runs in the host tests): `src/widget_types.c` (names, bindings, descriptors) and `src/widgets.c` (drawing). A new type is an entry in each; boot logs an error if a type has no drawing code.

Readings (`value`, `state`, and the number inside `ring`) follow KIP's layout (ideas only, no code): caption at the top left, the number big and bold in the middle, the unit small in the bottom-right corner (under the number in a ring). Degrees stay on the number. The number takes the largest font that fits the space between caption and unit: Montserrat SemiBold at 96, 64, 48 and 36 px (`src/fonts/`, OFL-1.1, made with `lv_font_conv`; about 108 KB of flash), then LVGL's 24 and 16. So a long reading ("Not charging", a position on two lines) gets smaller instead of running off the card. Changed 2026-10-28 after the first screenshots showed text overflowing its card.

### 5.5 OTA and rollback (built)

- `POST /ota` on port 80, body = `firmware.bin`, header `X-OTA-Password` = the device password (§5.6, compared in constant time). Plain HTTP: keep the device on the boat LAN only.
- `GET /api/info` — version (git describe), running partition, IP.
- `pio run -e lcd7-ota -t upload` (CrowPanel: `crowpanel101-ota`, §3.5) runs `tools/ota_upload.py` (password from `TELLTALE_OTA_PASS`, so it's not on the command line). Device found as `<hostname>.local` via mDNS; hostname from config `device.hostname`.
- Status line shows upload progress.
- Rollback (`CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE`): a new image must get a WiFi IP within 5 min of first boot, or it restarts into the previous one; a crash before that also rolls back. WiFi is the test because it's what the next update needs.
- WiFi, HTTP and OTA start even when the config fails to parse.
- An upload that goes silent for 30 s is abandoned. Before this fix (2026-10-28) a stalled upload held the only HTTP task forever, and only a USB flash recovered it.
- Tested 2026-10-27: three updates over WiFi (`ota_0` ↔ `ota_1`), each confirmed itself; wrong password → 401. An actual rollback has not been tested.
- **WiFi interference from the panel's pixel clock — fixed 2026-10-28.** At the default GPIO drive, PCLK (GPIO7) radiated into the 2.4 GHz antenna: 10–65 % ping loss, pings up to 1.5 s, uploads 5–40 KB/s, stalled OTAs, with a −31 to −46 dBm signal 2 m from the AP while other WiFi devices on the same AP were clean. `board_lcd7.c` now sets PCLK to `GPIO_DRIVE_CAP_0` (weakest): 4 boots at 16 MHz, 0 % loss, 2–3 ms, uploads 270–300 KB/s, a 1.5 MB OTA in 7 s. How it was found (one variable at a time, a control device pinged alongside):
  - Panel output stopped: WiFi perfect. Panel stopped with core 1 reading PSRAM flat out: still perfect, so not PSRAM contention. CPU was >90 % idle on both cores throughout.
  - All-black image (same PSRAM traffic, quiet data lines): no better. PCLK pin alone disconnected (peripheral, DMA and bounce ISR still running): perfect. PCLK at drive 0: perfect.
  - Lower pixel clocks helped partly (12 MHz) but 8 MHz is below what the panel will display (it shows its colour-cycle test pattern). Not helpful or not needed: no bounce buffer (worse), panel ISR on core 1, LWIP/WiFi IRAM options, PSRAM 120 MHz (needs 120 MHz flash with HPM, not tried), 32 KB I-cache (RTC watchdog reset at boot).
  - A clock change over OTA (warm restart) can leave the panel blank until a power cycle; the same is reported for this board in the Home Assistant community thread.
  - 24 h soak at home passed 2026-10-30 (v0.1.2). Not done: checking the panel at drive 0 across temperature.

### 5.6 Device settings and setup (built)

Settings that belong to one display rather than to its screens live in NVS, not in the config, and nothing is compiled in, so one release binary fits every boat (`src/settings.c`):

- WiFi network and password.
- Device password (§6.4 auth). Made up on first boot: 12 characters from `a-z 2-9`, without the look-alikes `0 O 1 l i`.
- Optional Signal K server (`host[:port]`), which wins over the config's `signalk` block. Blank uses the config's server, and an empty config host means mDNS.
- A development build with `src/secrets.h` (gitignored, optional) uses its values for any setting not yet saved. Once a setting is saved, the saved value wins, even when it is blank.

**Setup hotspot** (`src/wifi.c`):
- **When it comes on:** with no network saved, when the saved network hasn't been joined for 3 minutes, from Change WiFi in Settings, or from `POST /api/wifi/setup` (password).
- **Network:** `Telltale-XXXX` (from the MAC), WPA2, with a password made up at each boot. The name and password show on the screen with two QR codes, one to join and one for `http://192.168.4.1/`. Serial also logs the password, since reading serial needs the device in hand, as reading the screen does.
- **What goes on:** while it's on, the saved network isn't tried, because a connect attempt scans every channel and the phone drops. The networks in range are scanned just before it comes on, for the setup page.
- **When it goes off:** with a network saved, after 5 minutes with no phone joined, or on Cancel. Then the saved network is tried again, and after 3 more minutes without it the hotspot comes back.
- **Captive portal:** every DNS name answers `192.168.4.1` (`src/captive_dns.c`), and any unknown URL redirects to the page, so phones open it by themselves.

**Setup page** (`src/setup.c`):
- **Where it's served:** at `/` on the hotspot, and at `http://<hostname>.local/` on the boat network.
- **Fields:** WiFi network (with the scanned names to tap), WiFi password (blank keeps the saved one for the same network), Signal K server, and a new device password (blank keeps it).
- **Saving:** from the boat network, saving needs the current device password. From the hotspot it doesn't, because joining needs the password on the screen. Saving restarts the display.

**Settings on the screen** (`src/settings_ui.c`): the gear at the top right of every screen opens it.
- **It shows:** WiFi (name, signal, channel), the display's address, the Signal K server and whether it's connected, firmware version, config source, free memory, and the device password (hidden until Show).
- **Buttons:** Show (the password), Change WiFi, Restart, Close.
- **No typing on the display:** it has no keyboard. Anything typed is done on a phone.

**Release** (`.github/workflows/release.yml`, on a `v*` tag): builds without `secrets.h`, runs the host tests, and publishes a GitHub release with two files for each board (`lcd7`, `crowpanel101`):
- `telltale-<ver>-<board>-full.bin`: everything, written at `0x0`. (On the ESP32-P4 the bootloader sits at `0x2000`; the file is padded in front of it.)
- `telltale-<ver>-<board>-update.bin`: the app alone, for updates over WiFi. The device refuses an image built for another chip.

Up to v0.1.2 there was one board and the files had no board in their names. The CrowPanel builds in its own job (another PlatformIO platform and home, §3.5) and hands its files to the job that packages.

The same run deploys the web flasher (`site/`, ESP Web Tools 10.4.0) to GitHub Pages, with the firmware copied into the site because release downloads don't allow cross-origin reads. Its manifest has one build per chip family (`ESP32-S3`, `ESP32-P4`), and the installer picks by the chip it finds, so two boards with the same chip would need another way to choose. ESP Web Tools 10.4.0 lists `ESP32-P4` as a chip family (its type definitions, read 2026-11-26); **(verify)** an install on the CrowPanel from the web flasher, not tried yet. Installing without erasing keeps a display's settings and screens.

Tested on the desk (2026-10-28):
- **Phone flow (owner's phone):** joined the hotspot, the setup page opened, Save and restart worked, and the display rejoined WiFi and Signal K with the saved settings.
- **API and timeout:** `POST /api/wifi/setup` brings the hotspot up within 4 s, with 6 networks scanned. With no phone joined, it went off after about 5 minutes, and WiFi and Signal K came back without a restart.
- **Plain HTTP:** a missing page gives 404 on the boat network.
- **Memory:** free internal RAM was about 31–36 KB with this build, down from about 45–50 KB. It later fell to about 26 KB, too little for the hotspot (2026-10-29, below).
- **Since tested:** the release build (no `secrets.h`), and the captive DNS from a PC (2026-10-29, below).

Hotspot out of memory (found and fixed 2026-10-29): in v0.1.1, with every screen built, a phone or PC joining the hotspot was dropped again and again (`reason = 8`) and never got the page. Serial showed failed allocations: `esp-aes: Failed to allocate memory` in the WPA2 handshake, and the WiFi driver's own buffers (200–700 bytes, DMA-capable internal RAM). Measured with a debug build: with the hotspot on, DMA-capable free RAM was about 3–4 KB, largest block a few hundred bytes. LVGL's objects took 62 KB of internal RAM, because they are small and the allocator puts anything under 16 KB (`CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL`) in internal RAM first. The fix puts LVGL's heap in PSRAM (`src/lv_mem_psram.h`); CI checks it stays there. Tested on the desk after the fix:
- **Memory:** after boot, with Signal K connected, 66 KB internal free (was 26 KB), 58 KB DMA-capable (was 18 KB), largest DMA block 26 KB. With the hotspot on and a PC joined: 46 KB DMA-capable free, largest block 20 KB, no failed allocations.
- **Hotspot from a PC:** joined, DNS answered `192.168.4.1`, the captive check redirected, the page loaded, and Save restarted the display onto its WiFi and Signal K. Left without saving: the hotspot went off 301 s later and WiFi came back.
- **Screens:** all five screens of the test config draw correctly; OTA works.
- **Phone:** the owner's phone joined the hotspot on the fixed build.
- **Clean install of v0.1.2 (2026-10-29):** installed from the web flasher with erase. The display came up on Set up WiFi by itself, and setup from the phone (WiFi, Signal K server, a chosen device password) worked. It joined WiFi and Signal K on the built-in screens with 91 KB of internal RAM free. The chosen password then worked for a config upload, which applied without a restart; `min_free_dma` fell to 19 KB while it was applied.
- **Open:** once, the hotspot stayed on more than 9 minutes after the PC left; not seen again, cause unknown.


### 5.7 BLE repeater (proposed 2026-11-10, not built)

**Why.** Some BLE sensors broadcast from where the Signal K server's Bluetooth adapter can't hear them, but a centrally mounted display can. The repeater listens for broadcasts from a list of devices and sends each one out again **unchanged, under the device's own address**. The server's existing Bluetooth plugins then receive it as if the device were in range: no change on the server, any Signal K version.

Seen on the first boat (2026-11-10): a Victron Orion XS DC-DC charger reached the server at about −90 dBm on a phone, and the server's adapters (built-in and a USB dongle) received none of its broadcasts in several 90–120 s `btmon` captures. At the display's mount spot a phone reads it at about −80 dBm (−70 to −86).

**Why a repeater before the gateway (Backlog).** The gateway needs Signal K 2.31+ and plugins that use Signal K's BLE API. The repeater works with whatever the server runs today. Both can share the scanner later.

**Config** (`ble_repeater`; absent means off):

```json
"ble_repeater": {
  "mode": "measure",
  "devices": [ { "mac": "AA:BB:CC:DD:EE:FF", "label": "dc-dc charger" } ],
  "hold_s": 10
}
```

- `mode`: `off`, `measure` (scan and count only, transmit nothing) or `repeat`.
- `devices`: the allowlist. Only these addresses are ever repeated, so neighbours' devices never are. `label` is for the status page only.
- `hold_s`: stop repeating a device this long after its last received broadcast, so a device that goes quiet also goes quiet at the server (Honest data, §1).

**Behaviour:**

- **Scan** passively and continuously, with the controller's duplicate filter off; match the address in the host and drop everything not on the list.
- **Only random static addresses are repeated.** The Victron devices and RuuviTags on the first boat all use them (`btmon`, 2026-11-10). A listed device seen with another address type is skipped and shown in status.
- **Repeat** (mode `repeat`): one advertising instance per listed device — legacy PDU, non-connectable, non-scannable — with its random address set to the device's address. When a broadcast arrives whose advertising data differs from the last one repeated, that data becomes the instance's advertising data.
- **Advertising data only, not the scan response.** For the Orion XS, the Victron Instant Readout manufacturer data (company 0x02E1) is in the advertising data and the name is in the scan response (nRF Connect raw capture, 2026-11-10: 41 bytes of advertising plus scan response). **(verify)** the same for RuuviTag data format 5.
- **No echoes:** advertising data identical to what was already repeated for that device is ignored. This also stops two repeaters repeating each other.
- **Interval:** **(verify)** chosen on the desk. The server only needs about one packet per source packet; Victron devices broadcast about once a second.
- **Status:** `GET /api/status` gains `ble_repeater`: mode, and per device `label`, `mac`, `hits`, `rssi_last`, `rssi_avg` (last minute), `last_seen_s`, `repeats`, `skipped`; plus total broadcasts seen and BLE errors. `tools/telltale.py status` shows it.
- **Host tests:** address parsing, allowlist match, change detection, the hold timer and the status JSON.

**To verify before building on it:**

1. NimBLE in ESP-IDF 5.5 on the ESP32-S3: several extended advertising instances with legacy PDUs, each with its own random address (`ble_gap_ext_adv_set_addr`), while scanning. **(verify)** the API and the instance limit (`CONFIG_BT_NIMBLE_MAX_EXT_ADV_INSTANCES`), which also caps the device list.
2. **Internal RAM:** about 66 KB is free today (§6.3 memory note), and the Bluetooth controller and NimBLE need internal RAM. Measure with Bluetooth on. Options if short: NimBLE's host memory in PSRAM (`CONFIG_BT_NIMBLE_MEM_ALLOC_MODE_EXTERNAL`) **(verify)**, and the store tables in PSRAM (§6.3 memory note).
3. **WiFi and Bluetooth share one radio:** the effect on the Signal K stream, OTA and the setup hotspot. Pause Bluetooth during OTA and while the hotspot is on if needed.
4. No display regression: frame rate, tearing, touch.
5. The server takes the repeated packets as the device: BlueZ sees the same address and address type, and the plugins decode them.

## 6. Config

### 6.1 Files and delivery

- `config.json` on the device filesystem (LittleFS on the `storage` partition, mounted at `/data`; LittleFS survives power loss mid-write). `config.lkg.json` is the config that was running before the last change.
- The built-in config (`data/default_config.json`) runs when nothing is saved. It's generic for any boat: standard Signal K paths only (navigation, wind and water, and all notifications), no units given so the server's display units apply, and the server found by mDNS. Battery, solar and similar names differ from boat to boat, so they belong in a boat's own config (e.g. `examples/sailboat.json`).
- Upload raw JSON over HTTP (§6.4); `tools/telltale.py` wraps the API.
- Later: optionally pull config from the Signal K server so several displays can share one config. **(verify)** whether Signal K's application data storage fits this.

### 6.2 Shape (example, not final)

Paths below are illustrations. Real paths from the first boat are in §8 Resolved 3 and `examples/sailboat.json`.

```json
{
  "schema_version": 1,
  "device": { "name": "Nav station", "hostname": "telltale-nav" },
  "signalk": { "host": "<server host>", "port": <port> },
  "display": { "brightness": 80, "screen_timeout_s": 0 },
  "theme": "day",
  "screens": [
    {
      "id": "health",
      "title": "Boat health",
      "grid": { "cols": 6, "rows": 4 },
      "widgets": [
        { "type": "ring", "at": { "col": 0, "row": 0, "w": 2, "h": 2 },
          "label": "Battery", "min": 0, "max": 1,
          "bind": { "value": { "path": "electrical.batteries.<id>.capacity.stateOfCharge",
                               "unit": "%", "stale_after_s": 30 } } },
        { "type": "value", "at": { "col": 2, "row": 0, "w": 2, "h": 1 },
          "label": "Battery power",
          "bind": { "value": { "path": "electrical.batteries.<id>.power", "unit": "W" } } },
        { "type": "value", "at": { "col": 2, "row": 1, "w": 2, "h": 1 },
          "label": "Fridge",
          "bind": { "value": { "path": "<fridge temperature path>", "unit": "degC",
                               "zones": [ { "upper": 280.15, "state": "normal" },
                                          { "lower": 280.15, "state": "alarm" } ] } } }
      ]
    }
  ]
}
```

Rules (built and checked by `config_parse`, mirrored in `docs/config.schema.json`):

- `at` is in grid cells; the board profile maps cells to pixels. Widgets may not overlap or leave the grid.
- Strings too long for the device are rejected, never cut short (a cut path would bind the wrong value).
- A binding is a Signal K `path` (optional `source`, not built). Computed values are paths too, made on the server (§6.5).
- Signal K values are SI; `unit` is the display unit and the firmware converts. The unit table is part of the schema.
- `unit` and `decimals` default to Signal K's `displayUnits` / `displayFormat` (§5.2), then SI and 1 decimal.
- `zones` in config override zones from Signal K metadata; same shape as Signal K zones (`lower`, `upper`, `state`: `nominal`, `normal`, `alert`, `warn`, `alarm`, `emergency`). Zone limits are in SI, like the data. A value inside several zones takes the most severe. Colours: `alert`/`warn` amber, `alarm`/`emergency` red.
- `label` defaults to the metadata `displayName`, then to the path's last element.
- `signalk.host` empty → mDNS (§5.2). `device.hostname` changes apply after a restart (the PUT reply says `restart_required`).

### 6.3 Widget descriptors

`GET /api/widgets` returns every registered type with its props, bindings, types, defaults and allowed values. It's how an AI assistant (or any tool) learns what each widget takes; the firmware validates config against the same rules.

First set:

| Type | Shows | Props | Bindings | Built |
|---|---|---|---|---|
| `value` | Number (with unit) or text, with label; colour from zones; optionally a faint chart of the number's recent past behind it (§6.7) | `label`, `trend`, `history` | `value` | yes |
| `ring` | 270° arc from `min` to `max`, value in the middle; arc in the zone colour (accent blue when in no warning zone) | `label`, `min` (default 0), `max` (required) — SI like the data | `value` | 2026-10-28 |
| `bar` | Bar from `min` to `max` with the value; horizontal (value above) or vertical (bar on the left) | `label`, `min`, `max`, `orientation` (default from the cell shape) | `value` | 2026-10-28 |
| `state` | An enum as text and colour, e.g. charger mode. Values not in the map show as received | `label`, `states`: up to 8 × `{value, text, state}`; `value` as received (numbers as written, booleans `true`/`false`), `state` a zone state for the colour | `value` | 2026-10-28 |
| `alert` | The most severe active notification (`alert` or worse) under a path prefix: its message on an amber (`alert`/`warn`) or red (`alarm`/`emergency`) card, "+N more" for the others; "No alerts" when none; "Alerts unknown: no Signal K" when not connected (a dead link must not look like a quiet boat) | `label` (default "Alerts") | `notifications`: `{prefix}` under `notifications.`, e.g. `electrical.batteries`; absent = all | 2026-10-28 |
| `tide` | Predicted tide curve from an hour back to `hours` ahead, every high and low labelled with height and local time, a dot at now, the lowest low ahead in amber with a footer "Lowest next 18 h: −2.3 ft at 1:47 AM"; the height now and ↑/↓ from the curve (so they agree with the dot; signalk-tides' `heightNow` was seen republishing an unchanged value for minutes, 2026-10-28), the binding's value until predictions arrive; the station name above the footer | `label` (default "Tide"), `api` (required: the tides API base on the Signal K server), `hours` (6–48, default 18) | `value`: the height now, e.g. `environment.tide.heightNow` | 2026-10-28 |
| `anchor` | North-up plot centred on the anchor: alarm circle, anchor, the boat as a triangle along its heading, and its swing trail; "distance / radius" on top; circle, boat and footer message red while a notification under the prefix is active or the boat is outside the circle. With no anchor set, centred on the boat with its recent track ("Anchor not set") | `label` (default "Anchor"), `trail_minutes` (10–720, default 240; the example uses 720, a night at anchor) | `value`: distance to the anchor (e.g. `navigation.anchor.currentRadius`); `position`, `anchor`, `radius` (required) and `heading` paths; `notifications.prefix` (optional) | 2026-10-28 |
| `label` | Static text | `label` (required) | — | yes |

`max` is required for gauges so a scale can't silently peg on a default that doesn't suit the value. Out-of-range values clamp to the ends; the number shown is still the real value. Signal K booleans are stored as the text `true`/`false` (for `state` and `value`).

`tide` details: predictions come from a Signal K tides API over HTTP, not the stream: the stream has only the *next* high and *next* low (`environment.tide.*`), which can't answer "how low tonight" when the next low is the small afternoon one (as on 2026-10-28: next low 6.8 ft at 1:43 PM, overnight low −2.3 ft at 1:47 AM). `src/tides.c` fetches `<api>/timeline` (level every 10 min) and `<api>/extremes` for the window every 30 min, retrying every 5 s until Signal K is connected and its clock known, then every 60 s on failure; the `vessel/default` URL redirects to the station's own, which the HTTP client follows. Predictions are signalk-tides' (offline, from NOAA harmonics; levels in metres above the station's datum, MLLW for NOAA). Curve and labels use the binding's unit rules. No computed depth at the low (owner: shows the transducer depth beside it and adjusts mentally). Parsing, interpolation and "lowest in a window" are host-tested against saved real responses (`test/host/fixtures/`). `GET /api/status` has a `tides` summary.

Memory note (2026-10-28): with the tide and history tasks and the HTTP client, free internal RAM at runtime is about 45–50 KB (it was about 100 KB before them). Watch it as features are added. Update 2026-10-29: LVGL's heap is now in PSRAM (§5.6, hotspot out of memory), and free internal RAM is about 66 KB. `GET /api/status` has `free_dma`, `largest_dma` and `min_free_dma` (lowest since boot): WiFi needs DMA-capable internal RAM, and the setup hotspot with a phone joined took 12–15 KB more than normal running in these measurements. Where it goes, besides WiFi and task stacks: our fixed tables are static arrays in internal RAM — `s_entries` (store, 96 paths) 43,008 bytes, `s_alerts` 5,888, `s_views` 4,608, `s_watches` 1,600 (`xtensa-esp32s3-elf-nm` on the build, 2026-10-28). Option when needed (not done): mark the store and alerts tables `EXT_RAM_BSS_ATTR` with `CONFIG_SPIRAM_ALLOW_BSS_EXT_MEM=y` to put them in PSRAM, freeing about 49 KB of internal RAM; check first that nothing touches them while flash is written. Task stacks can also move to PSRAM.

Clock: Signal K has no local time, only UTC (`navigation.datetime`). Telltale takes the server's clock from its hello and shows local time from a (-)hhmm offset path given in config, `"clock": { "offset_path": "environment.time.timezoneOffset", "hour12": true }`, published by [signalk-ships-time](https://github.com/meri-imperiumi/signalk-ships-time) in auto mode (offset from position, daylight saving included; installed 2026-10-28, publishes −700 for PDT). Without an offset, times show as UTC and say so.

`anchor` details: paths as hoekens-anchor-alarm publishes them (its `docs/API.md`, read 2026-10-28): `navigation.anchor.position` (`{latitude, longitude}`, null when raised), `currentRadius` and `maxRadius` (m; `maxRadius` null for non-circle watch zones, then no circle is drawn). The store now keeps positions (`{latitude, longitude}` objects) and nulls (value gone); a `value` widget bound to a position shows degrees and decimal minutes. The trail fades by age — six equal stretches of the trail time, oldest faint, newest full-strength blue and thicker — so how she's been lying reads at a glance; red stays reserved for the alarm (hoekens-anchor-alarm colours its track red → yellow → green, oldest to newest, but here red means alarm; owner agreed 2026-10-28). The trail is kept on the display (`src/track.c`, host-tested): a fix at most every 5 s and only after 0.5 m of movement, at least one a minute, 12000 points (16 h at the fastest rate, ~190 KB of PSRAM); with `history` set (e.g. `/signalk/v2/api/history/values`), the trail is first filled from the Signal K History API — the last `trail_minutes` of the position path at 30 s resolution (12 h ≈ 1440 rows, ~80 KB), fetched once in the background when the widget is built (`src/history.c`; a small scanner, not cJSON, which would need a few hundred KB of internal RAM for that many rows) — and put in front of the live 5 s points, so a restart or update doesn't lose the night. On the test server a history provider answers (which plugin isn't recorded; it returned 1441 positions for 12 h on 2026-10-28). Not the tracks plugin hoekens uses: its v1 route returns coordinates without times (85,327 points at once on the test server), and the fading bands need times. Without `history` the trail starts at boot. Bands are equal slices of `trail_minutes` (2 h each at 720). The widget's paths are subscribed whatever screen is on show so the trail has no gaps. View radius: the larger of the circle and the boat's distance, at least 15 m, plus 20 %. Redrawn at most every 2 s. Tested on the desk against a scripted fake server (anchor set, boat swinging ±60° on a 25 m arc bow-to-anchor, then dragging past a 40 m circle with an `emergency` notification) and on a boat's server with no anchor set (trail around the boat at the dock). Not yet seen with a real anchor set.

`alert` details: notifications live in their own table (`src/alerts.c`), not the value store, written by the SK client. Each alert widget subscribes `notifications.<prefix>` and `notifications.<prefix>.*` (or `notifications.*`) while its screen is on show — both, because a wildcard doesn't match the path itself and hoekens-anchor-alarm raises its alarm at exactly `notifications.navigation.anchor` (found 2026-10-28; with only the wildcard the anchor alarm would never have shown); Signal K replays the active notifications on subscribe (checked on the test server 2026-10-28, and that prefix patterns filter correctly). `normal`/`nominal` and null values count as cleared; an unknown state shows as `alert`. On reconnect the table is emptied and refilled by the replay. Tested on the desk against a scripted fake server (warn → alarm with "+1 more" → cleared → none → connection lost = unknown) and against a boat's server (two `normal` notifications → "No alerts"). `GET /api/status` has an `alerts` summary (live, active count, worst). This is a per-screen widget; the always-on alarm banner, acknowledge and announcing are Phase 5.

Later: `graph`, `compass`, `wind`.

### 6.4 Config API and safety

Built 2026-10-28 (`src/api.h`):

- `GET /api/config` — running config; header `X-Config-Source`: `saved`, `last-known-good` or `built-in`.
- `PUT /api/config` — validate; on success save, keep the previous one as last-known-good, rebuild screens and re-subscribe without a reboot; on failure return the error and change nothing. Reply `{"ok":true,"restart_required":false}` or `{"ok":false,"error":"..."}`.
- `POST /api/config/validate` — validate only. `GET /api/config/lkg` — the last-known-good config.
- `DELETE /api/config` — forget saved configs and run the built-in one.
- `GET /api/status` — IP, uptime, heap (including the DMA-capable RAM that WiFi needs), config source, Signal K server and last-message age, visible screen, and each subscribed value with its age and metadata. `POST /api/screen?index=N` — show a screen (counts as a swipe for `auto_screen`). `POST /api/restart`. `POST /api/wifi/setup` turns the setup hotspot on (§5.6). `GET /api/screenshot` returns what the screen shows (or the Settings panel or setup screen, if one is open) as a 16-bit BMP, which `tools/telltale.py screenshot` saves as PNG. It's for docs and bug reports, and the README's screenshots come from it. `render` is how drawing has gone since the last request: `frames`, `total_ms`, `max_ms` and `kilopixels` drawn; a slow panel or build shows there as numbers (§3.5, drawing speed).
- Auth: changes (`PUT`, `DELETE`, `/ota`, `/api/restart`, `/api/wifi/setup`, the setup page from the boat network) need the device password (§5.6, header `X-OTA-Password`, checked in constant time). Reads don't. Plain HTTP: boat LAN only.
- Boot: `config.json`; if invalid, `config.lkg.json`; then the built-in config; if all fail, an error screen with the device IP. A fallback shows as an amber line at the bottom of the screen.
- Crash-loop guard: 2 crashes in a row (panic or watchdog, counted in RTC memory, cleared after 60 s up) skip `config.json`; 4 skip `config.lkg.json` too; 6 leave the screens off so WiFi and OTA keep working.
- Tested on the desk (2026-10-28): eight kinds of bad config rejected with a clear message; good config applied live; wrong password → 401; saved config survives restart and USB flashing; 24 PUTs in a row with no heap loss.

### 6.5 Derived values: in Signal K, not here

Decided 2026-10-28 (owner): values computed from other values (net power, totals across charge controllers, rates) are made on the Signal K server and published as ordinary paths. Telltale binds to them like anything else; it has no `derived` config.

Why: one number for every consumer (Telltale, Grafana/InfluxDB history, phone apps, a second display) instead of a formula copied into each display's config; a server path can carry zones and raise notifications, which Phase 5 alarms need; it gets logged; and it keeps Telltale a display, the same split as BLE decoding staying in server plugins (Backlog). Local derived values were planned here (`sum`, `diff`, `min`, `max`, `scale`) and dropped before being built.

How, on the server (owner's step, when a screen needs one): a server plugin. Candidates, **not checked** for what they compute or whether they run on Signal K 2.26.0: signalk-derived-data (standard calculations) and Node-RED (custom formulas). Check before relying on either. Often no derived value is needed: the SmartShunt already reports `electrical.batteries.shunt.power`, the net flow into or out of the battery from all sources.

### 6.6 Auto screen (built)

```json
"auto_screen": {
  "path": "navigation.state",
  "screens": { "anchored": "anchor", "moored": "health", "sailing": "sail", "motoring": "engine" },
  "manual_hold_s": 300
}
```

- Shows the mapped screen when the value changes (and on the first value after boot or reconnect). Values not in the map leave the screen alone.
- A swipe (or `POST /api/screen`) wins: no automatic switch for `manual_hold_s`, and after that only when the value changes again.
- The path is subscribed in the background, whatever screen is showing.
- Any text path works. Tested on the desk with `electrical.solar.dodger_solar.chargingMode` standing in for `navigation.state`.
- `navigation.state` is a Signal K path; the [signalk-autostate](https://github.com/meri-imperiumi/signalk-autostate) plugin sets it (README read 2026-10-28): `anchored` when `navigation.anchor.position` is set; `moored` from little movement or zero speed with the engine stopped; `sailing` / `motoring` when moving, from `propulsion.*.state` / `propulsion.*.revolutions`, with a configured default. Not installed on the test server (the path doesn't exist there yet). Without engine data (e.g. HALMET) it can't tell sailing from motoring.
- Phase 5's context-aware announcing (night / underway / aboard) should read the same state rather than guess its own.

### 6.7 Value trend (built 2026-11-26)

**Why.** A number says what the value is now; a faint chart behind it says where it has been: wind building or easing, battery voltage through the night, depth as the tide runs. Owner's request, after the background chart on KIP's numeric widget.

**Config.** Two optional props on the `value` widget:

```json
{ "type": "value", "label": "Apparent wind",
  "bind": { "value": "environment.wind.speedApparent" },
  "trend": { "minutes": 60, "min": 0 },
  "history": "/signalk/v2/api/history/values" }
```

- `trend.minutes`: the window, 5–1440, default 60. Absent `trend` means no chart, as now.
- `trend.min`, `trend.max`: optional fixed ends of the scale, in the binding's SI unit. Without them the scale is the lowest and highest value in the window, with a little room above and below.
- `history`: the same prop the `anchor` widget has. With it the chart is filled from the Signal K History API when the widget is built; without it the chart starts empty at boot. `history` without `trend` is refused.
- At most 16 widgets with a trend in a config: each one's path stays subscribed on every screen.

**Where the data comes from.**

- The display keeps the trend itself (`src/trend.c`): up to 120 buckets per trend, each the average of the values that arrived in it. Buckets are whole seconds: 30 s for 60 minutes, 12 minutes for 24 hours, and a window that doesn't divide into 120 gets fewer, longer ones (5 minutes: 100 buckets of 3 s). About 1 KB of PSRAM per trend. Widgets with the same path and window share one.
- Bucket times come from Signal K's timestamps, like staleness and the tide curve: the board has no clock of its own.
- A trend's path is subscribed whatever screen is on show, like the anchor widget's, so the chart has no holes from swiping away. A bucket with no values (connection lost, sensor off) is drawn as a gap, not joined across.
- With `history`, one request in the background when the widget is built: `<history>?paths=<path>&duration=PT<minutes>M&resolution=<bucket seconds>`, the request `src/history.c` makes for the anchor trail. Its rows fill the buckets older than the first live value. At most 120 rows whatever the window. Five tries 30 s apart, then the chart just starts from live values; a reply with no rows counts as an answer.
- A trend whose path and window are also in a new config keeps its data when the config changes; one that is no longer asked for is dropped.
- No direct database queries (InfluxDB or other) and no pictures from a charting server: both tie the display to one boat's setup. The History API is the Signal K interface in front of whichever database the server uses.

**Drawing.** One column per bucket in a dim tone (a shade up from the card) behind the reading, below the caption line, newest at the right; redrawn when a bucket closes or history arrives. The number, unit, label and zone colour are drawn on top, unchanged. No axes or labels: the tile's number is the scale's anchor. A stale value greys the number as now; the chart stays.

**Not charted.** Values that are not plain numbers (text, positions), and angles (SI unit `rad`): an average across north is wrong and the line would jump at the wrap. A `trend` on such a binding draws nothing. The unit comes from Signal K metadata, which can arrive after the first values; anything collected before it says `rad` is dropped. Angles need their own handling; not in the first build.

**Checked on the test server, 2026-11-26** (through the History API at `/signalk/v2/api/history`):

- `paths` for the last hour listed 220 paths, seven of them under `environment.wind`.
- `values?paths=environment.wind.speedApparent&duration=PT60M&resolution=10` returned 359 rows in 15 KB, each `[ISO time, number]`, in SI units (m/s), method `average`.
- `environment.wind.speedTrue` was in the `paths` list but returned no rows for that hour, so a listed path can still come back empty; the chart then just starts from live values.
- A request for `path:max` and `path:average` together answered 200. The reply's layout was not looked at **(verify)** before any gust line is built on it.
- Which plugin answers the History API on that server is still not recorded (§6.3, `anchor` details). **(verify)** that a null or missing value in a row is handled: none was seen.

**KIP, for comparison** (source read 2026-11-26; idea only, no code taken): its numeric widget's background chart is a live trace of the last 12 seconds at 120 points, not filled from history. Its separate chart widget has longer windows and does fill them from the History API. Here the window is long by default, because the tile already shows the value now.

**Tests.** Host tests for the buckets (averaging, gaps, the window sliding and rolling over, a clock jumping back, history rows in front of live ones and never over them), the scale with and without fixed ends, the config rules, and parsing a saved History API reply (`test/host/fixtures/history_numbers.json`).

On the CrowPanel, 2026-11-26, against a boat's server: apparent wind over 60 minutes and battery voltage over 12 hours each filled all 120 buckets from history within 25 s of the config being sent; a depth tile with no `history` filled from live values, one column every 3 s; an apparent-angle tile with a `trend` drew nothing; two tiles on the same path shared one trend; sending the config again kept the data, and removing a trend dropped it. `GET /api/status` lists each trend (`path`, `minutes`, `points`, `history`: `none`, `pending`, `ok` or `failed`). After a restart both history-backed trends were full again within 25 s. Swiping with trends on measured the same as without (about 30 ms a frame on average, §3.5). **Not tested:** a dropped connection, a server with no History API, and the LCD-7 board (it builds).

**Open.**

- A gust line (the bucket's highest value) for wind.
- Trends on `ring` and `bar`.
- Whether 16 trends is the right limit: it is a guess at what the stream traffic of always-subscribed paths (1 s subscribe period) allows, not a measurement.
- A smooth filled line instead of columns.

## 7. Phases

### Phase 1 — Board bring-up

Display, touch, backlight, LVGL on the LCD-7 profile; WiFi; OTA; logging. Start from Waveshare's LCD-7 demo for panel timing. Acceptance: stable UI with WiFi active for 24 h, no drift or flicker (wiki §3.1 notes). **Status:** built; WiFi interference fixed (§5.5); 24 h soak passed at home 2026-10-29 → 2026-10-30 on v0.1.2 (WiFi active, live Signal K data, no drift or flicker; owner observed). Not yet repeated on the boat's 12 V supply.

### Phase 2 — Config and screens

Config loader, schema validation, last-known-good, screen builder, widget registry with `value` and `label`; config API. Acceptance: change a screen by PUTting JSON, no rebuild, no reboot; bad JSON is rejected and the display keeps running. **Status:** built and accepted on the desk 2026-10-28 (§6.4).

### Phase 3 — Signal K client

Connect, per-screen subscribe, metadata, staleness, reconnect. Acceptance: values update; pulling the server shows stale state within `stale_after_s`; reconnect restores values without user action. **Status:** built 2026-10-28. Seen working: per-screen subscribe (12 paths on screen 1, 6 on screen 2), metadata units/decimals, server-timestamp ages, reconnect after the device restarts. The "pull the server" test isn't done yet: it needs the relay stopped, which is the owner's window.

### Phase 4 — First widget set and the first boat's screens

`ring`, `bar`, `state`, `alert` with notifications, `tide`, `anchor` (built 2026-10-28; zones were done before, §6.2). Derived values moved to the Signal K server (§6.5). The first boat's config: [`examples/sailboat.json`](../examples/sailboat.json) (2026-10-28) — five screens: **health** (battery ring, battery power and voltage, time to go, fridge, cabin, outside, cabin humidity, sea temp, all alerts), **power** (battery ring, dodger solar bar 0–400 W, dodger charger `state` mapped from the plugin's `chargingMode` names, battery current and power, solar today, electrical alerts), **sail** (apparent wind and angle, true wind over ground and direction, heading, SOG, COG, STW, depth), **anchor** (anchor view with circle, swing trail and alarm; tide curve for the next 18 h; transducer depth; wind) and **weather** (cabin barometer, outside temperature and humidity, true wind, sea temp); `auto_screen` on `navigation.state` (moored → health, anchored → anchor, sailing and motoring → sail until the engine screen exists). Ranges only where the boat's documents give them (dodger panels ~400 W); no zones or other thresholds yet — the owner's to choose. `chargingMode` values are the victron_ble `OperationMode` names lower-cased (signalk-victron-ble `plugin.py`, main branch, read 2026-10-28). Units given explicitly: Signal K sends some paths (battery power, yieldToday, pressure) without display units. Not yet: engine screen (HALMET), anchor view and AIS (Backlog), forecast (a weather provider plugin on the server), morning summary (history).

The first boat's screens, by boat state (`auto_screen` on `navigation.state`, §6.6). These are from the use-case list (owner liked them, 2026-10-28) plus the owner's ask for a display that knows whether the boat is motoring, sailing, anchored or at the dock:

| State | Screen | Shows | Needs |
|---|---|---|---|
| `moored` (dock) | Boat health | SoC + net power, shore power / charger on, fridge, bilge cycles 24 h, cabin and outside temp; each colours on its own zone | Bilge monitor for bilge cycles |
| `anchored` | Anchor / night | Dimmed red: wind, depth, drift from the anchor, battery; dark until something changes, then the alert full-screen | Night mode (Backlog); anchor position/drift — hoekens-anchor-alarm is on the test server, but which paths it writes isn't checked (none under `navigation.anchor` while not anchored, 2026-10-28) |
| `anchored`, also | Power at anchor | Solar per MPPT, battery current, SoC, time to go, today's harvest vs the energy budget — "can we run the heater/watermaker tonight?" | Missing MPPT/MultiPlus data (§8 Q9) |
| `sailing` | Sail | Wind (apparent/true), SOG, COG, heading, depth | Compass/wind widgets (Backlog) for the nice version |
| `motoring` | Engine | RPM, coolant, oil pressure, alternator output via B2B, fuel burn | HALMET engine data |
| any | Morning summary | Overnight lows inside/out, Ah used overnight, wind trend, bilge cycles | Value trend (§6.7) |
| — | Returning to the boat | "Since you left": lowest SoC, highest fridge temp, bilge runs, shore power drops | History beyond the device's boot: InfluxDB, outside "Signal K only" — later |

For it to work on the first boat: install signalk-autostate on its server (owner's step), engine data from HALMET for `motoring`, and Phase 4's widgets.

### Phase 5 — Alarm center

Telltale shows Signal K alarms, lets you acknowledge them, and decides how loudly to announce them. It is an annunciator, never the only alarm for anything life-safety: it depends on the Pi, WiFi and Signal K. A high-water alarm, for one, should stay standalone.

- **Alarm list and banner** from `notifications.*`: message, severity colour, source path, age. Tap to acknowledge or silence.
- **Write access:** Signal K ≥ 2.21 has `POST …/notifications/:id/acknowledge`, `…/:id/silence`, `acknowledgeAll`, `silenceAll` (checked in signalk-server source); the test server's notifications already carry `status.{silenced, acknowledged, canSilence, canAcknowledge}`. Its anonymous access is read-only, so this needs a device token with write access (device access request flow). **(verify)** the exact URL prefix and the permission those endpoints require.
- **Signal K lost is an alarm:** if the stream drops (or every subscribed value goes stale) for longer than a config time, raise a local alarm. A dead chain must not look like a quiet boat.
- **Context-aware announcing** (all in config): per severity × context → outputs.

  | Context | Detected from | Example |
  |---|---|---|
  | Night | Sunrise/sunset from `navigation.position` + `navigation.datetime` | Screen wakes, flashes red; quiet chirp; escalate if not acknowledged |
  | Underway | `navigation.speedOverGround` above a threshold; engine RPM once HALMET is in | Cockpit output; cabin sound is useless over the engine |
  | Day, aboard | Neither | Banner + normal sound |
  | Manual override | Tap: Sleeping / Underway / Auto | When detection guesses wrong |

- **Escalation ladder:** start gentle; no acknowledgement in N minutes → louder / more outputs; top severities go straight to everything.
- **Outputs:** the board has no buzzer or audio amp and almost no free GPIO. Use an **RS485 relay module** on the RS485 terminal (GPIO15/16): long cable runs, relays wherever the sounders are. Planned channels on the first boat: (1) quiet piezo near the display for night; (2) dry contact onto the high-water alarm's line (a horn/strobe box with fail-safe timed mute) — wired **in parallel** with the high-water float, closed only for `emergency` severity and held closed. Which alarm it is shows on Telltale's screen. **(verify)** the RS485 relay module's protocol (likely Modbus RTU) once one is chosen.
- **Pi speaker:** the test server has `signalk-notification-player` (`digital.notificationPlayer.{silence,resolve,disable}`); Telltale could mute it at night. **(verify)** that those paths accept writes and what they do.
- **First worked example — bilge** (a bilge pump monitor publishing to Signal K): normal pump runs → screen only, no sound; `notifications.environment.bilge.main.currentRunDuration` (long run) → alarm; runs-per-hour → alarm only if it is raised as a Signal K notification (a Grafana-only alert won't reach Telltale); bilge data stale → "bilge monitor offline" alarm.

### Phase 6 — BLE repeater

§5.7. Off unless configured.

1. **Measure** at the mount spot: `measure` mode, the target devices' hit rate and RSSI over at least an hour. Acceptance: each target heard several times a minute, and no change to the display, WiFi or Signal K stream.
2. **Repeat** on the desk, then at the mount spot. Acceptance: the server's plugin shows fresh values for a device its own adapter can't hear; when the device goes quiet the server's values go stale (repeating stops after `hold_s`); 24 h with WiFi, Signal K, OTA and the display all normal.

### Backlog

A full graph widget, night mode (red, dimmed), compass/wind, config pull from Signal K, more board profiles. A visual design pass (layout, type sizes, colours, value placement) once the first boat's screens exist — owner suggests a session with a design agent (2026-10-28). Current layout: small caption top left, reading centred below it; ring and bar tracks a lighter blue than the card. (Screen switching by boat state is built: §6.6.)

**BLE gateway mode** (optional, switched on in config): forward raw BLE advertisements to Signal K's BLE API, decoding stays in the server plugins — the role a separate BLE gateway (e.g. an AtomS3) plays. Needs Signal K 2.31+ (the test server is 2.26.0). WiFi and BLE share one radio; check the WiFi impact when built. Shares the scanner with the BLE repeater (§5.7), which comes first.

## 8. Open questions

6. Grid size default and minimum widget size for readability at 800×480.
7. 12 V → 5 V supply and mounting location.

### Resolved

5. Where the first boat's screen config lives → `examples/sailboat.json` here, so the host tests check every example against the firmware's rules on each run (2026-10-28). The boat's own docs link to it. The built-in `data/default_config.json` is a generic fallback (2026-10-28: standard paths only, for any boat).
1. Framework → ESP-IDF 5.5.0 via PlatformIO (§2).
11. Signal K stream behaviour on 2.26.0 → `sendMeta=all`, unsubscribe-all and replay-on-subscribe all work (§5.2, checked 2026-10-28).
2. LVGL → 8.4.0 (Waveshare demo requires >8.3.9, <9).
3. The first boat's paths (2026-10-27): `electrical.batteries.shunt.{voltage,current,power}`, `electrical.batteries.shunt.capacity.{stateOfCharge,timeRemaining,dischargeSinceFull}`, `electrical.solar.dodger_solar.{panelPower,current,voltage,chargingMode,yieldToday}`, `environment.{inside,fridge}.{temperature,relativeHumidity,pressure}`, `environment.water.temperature`, `environment.depth.belowKeel`, `environment.wind.{speedApparent,angleApparent,directionTrue}`, `navigation.{headingTrue,speedOverGround,courseOverGroundTrue}`.
4. Signal K security → on, read-only access allowed (§5.2).
8. Board variant → touch (§3.1).
