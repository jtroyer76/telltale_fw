# Adding a board

Telltale runs on two boards today: the Waveshare ESP32-S3-Touch-LCD-7 (800×480, SPEC §3.1) and the Elecrow CrowPanel Advanced 10.1" ESP32-P4 (1024×600, SPEC §3.5). If yours isn't supported, this is how to add it. It's written for people and for AI coding agents; agents should follow it to the letter.

A board PR is accepted when it's small, sourced and shown working on the real board. Untested or guessed hardware support costs more to review than it saves, and will be closed.

## Before you start

Your board is a good fit if it has:

- **ESP32-S3 with PSRAM,** or an ESP32-P4 with a WiFi coprocessor that runs esp-hosted. The framebuffer, the code (run from PSRAM so flash writes don't stall an RGB panel) and the anchor trail live in PSRAM. The current board has 8 MB.
- **8 MB flash or more.** `partitions.csv` has two 3 MB app slots for updates with rollback; the firmware is about 1.7 MB.
- **A touch screen.** Swiping between screens and the Settings gear need touch.
- **A screen between 800×480 and 1024×600.** Screens are laid out in grid units and readings pick the largest font that fits; those two sizes are the ones tried. A much smaller screen may need a smaller font set.

You need the board on your desk. Without one, open an issue instead of a PR.

## Find the facts first, with sources

Collect these from the vendor's schematic, wiki, datasheet or demo code, and note where each came from and when you read it:

- module, flash and PSRAM size and mode (check flash with `esptool flash_id`; vendor pages are sometimes wrong)
- display interface (RGB, SPI, QSPI, MIPI), driver IC, resolution, timings and pixel clock
- every pin: display, touch (controller, I2C pins, interrupt, reset), backlight, any IO expander
- anything shared or muxed (for example a pin shared between USB and CAN)

**Never guess a pin, timing or part number.** If a fact can't be found, say so in the PR and mark it **(verify)** in the SPEC. A wrong pin can damage hardware; a plausible guess hides that it was never checked.

## What the PR contains

One board per PR, and only these:

1. **`src/board/board_<id>.c`**: implements `src/board/board.h` (`board_init`, `board_backlight`) for your board. Base it on `board_lcd7.c` (RGB panel) or `board_crowpanel101.c` (MIPI-DSI panel, which uses `lvgl_port_dsi.c`). If you adapt vendor demo code, its license must allow use in an MIT project; keep its headers and say where it came from.
2. **Board selection.** Add your board to the `TELLTALE_BOARD` choice in `src/Kconfig.projbuild`, to `board.h` (name and resolution) and to the list in `src/CMakeLists.txt` that leaves the other boards' files out. Settings for a chip go in `sdkconfig.defaults.<chip>`; a second board on a chip that already has one needs its own per-env defaults file, so describe how you did it. The existing boards must build and behave exactly as before.
3. **`platformio.ini`**: `[env:<id>]` and `[env:<id>-ota]`, like the `lcd7` pair.
4. **CI**: build the new env in `.github/workflows/ci.yml`. Leave `release.yml` and the web flasher alone; the owner extends releases to new boards (the web flasher picks firmware by chip family, so a second board on a chip already listed needs more than a new entry).
5. **SPEC**: a §3 section for the board, like §3.1: a facts table with sources and dates, and bring-up notes (what went wrong and how it was fixed). Add it to the README's Hardware section.

Not in a board PR: changes to widgets, the config format, the Signal K client, the built-in config or the existing board, reformatting, renames, refactors or new dependencies that the board doesn't need. If the board really needs a shared change, keep it minimal, explain why in the PR, and show `lcd7` still passes.

## Show it working

Run each of these on the real board and put the results in the PR. `tools/telltale.py` and the device API do the work; `TELLTALE_OTA_PASS` is the device password from Settings.

| Check | How | Passes when |
|---|---|---|
| Builds | `pio run -e <id>` and `sh test/host/run.sh` | No errors, no new warnings |
| Boots | serial log of the first boot | No resets or errors |
| Power cycle | Cut all power (every USB-C port and any other supply), wait 10 s, power it again. Five times. A reset from USB or the reset button doesn't count: it doesn't power the touch controller or the display down | Each time: the screen comes up, touch works, Signal K values arrive |
| Setup | erase flash, flash, follow the QR codes from a phone | Joins your WiFi; both QR codes scan |
| Signal K | `python tools/telltale.py <ip> status` | `signalk.connected` is true, values arriving |
| Screens | `python tools/telltale.py <ip> screenshot nav.png 0` (and each screen) | Text fits its cards; attach the PNGs |
| Touch | swipe between screens; tap the gear | Screen changes; Settings opens (attach a screenshot of it) |
| WiFi | leave it running 30 min, then `status` | `wifi_drops` is 0. RGB panels can radiate into the antenna: see SPEC §5.5 |
| Memory | `status` after 30 min, and with the setup hotspot on and a phone joined | Report `free_internal`, `free_dma`, `largest_dma`, `min_free_dma` and `free_psram`. WiFi needs DMA-capable internal RAM; on `lcd7` about 58 KB is free, and the hotspot with a phone joined takes 12–15 KB more |
| Drawing speed | Swipe between full screens, then `tools/telltale.py <host> status` and read `render` | `max_ms` is the slowest redraw since the last `status`. The CrowPanel: about 40 ms for a full screen of big numbers (the first board was never measured). Say what you measured |
| Update | `pio run -e <id>-ota -t upload --upload-port <ip>` | Restarts into the new build; `GET /api/info` shows it. The screen must not flicker while it writes |

Say plainly what you didn't test, and why.

## Known traps (from the first board)

- **Flash writes disturb the panel:** the screen flashes during updates. Seen on both boards (RGB and MIPI-DSI) and fixed on both with `CONFIG_SPIRAM_XIP_FROM_PSRAM=y` (SPEC §3.1, §3.5).
- **The pixel clock radiates into WiFi.** At default drive strength WiFi lost 10–60 % of pings; the weakest drive on the PCLK pin fixed it (SPEC §5.5, `board_lcd7.c`).
- **GT911 on the legacy I2C driver** rejects the `scl_speed_hz` its config macro sets; clear it (`board_lcd7.c`).
- Flash and PSRAM clock settings must match on the S3 (Waveshare's notes for the first board).
- **ESP32-P4 needs another PlatformIO platform,** which must not share a PlatformIO home with the pinned one (SPEC §3.5).
- **Resets are not power cycles.** The CrowPanel booted fine through weeks of resets and updates, then stayed blank on its first real power cycle: the touch controller didn't answer and the firmware waited for it for ever (SPEC §3.5).
- **"Swipe works" is not a speed test.** The second board animated at 8 frames a second until it was measured: compressed fonts, and a draw buffer in PSRAM (SPEC §3.5, drawing speed).
- **With that platform, build clean after changing `sdkconfig` defaults,** and don't set `upload_port` in the update env (SPEC §3.5).
- **esp-hosted doesn't start by itself under PlatformIO** on a board with a WiFi coprocessor; the board file calls `esp_hosted_init()` (SPEC §3.5).
