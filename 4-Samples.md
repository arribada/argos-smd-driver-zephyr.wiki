# Samples

> **Branch `v2`.** The four samples below live under [samples/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples) on the **`v2`** branch. The `spi_cmd` and `spi_dfu_test` samples are new on `v2`; the UART samples were renamed and reworked.

Four ready-to-build applications ship in [samples/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples). All four target the **Adafruit Feather nRF52840** + **Argos SMD Wing**; only that board has overlays in [`boards/`](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/boards/).

| Sample | Transport | Purpose | Destructive on the SMD? |
|--------|-----------|---------|-------------------------|
| [uart_cmd](#1-uart_cmd) | UART (AT) | Fixed sequence of read/write/TX AT commands | No (only sets `ADDR`) |
| [spi_cmd](#2-spi_cmd) | SPI (Protocol A+) | Same idea over SPI, with read-modify-restore pattern | No (writes are restored at the end) |
| [uart_dfu_test](#3-uart_dfu_test) | UART | DFU sub-protocol checks; optional full OTA | **Yes** if `CONFIG_ARGOS_OTA_TEST_FULL_UPDATE=y` |
| [spi_dfu_test](#4-spi_dfu_test) | SPI | DFU over SPI; optional full firmware flash | **Yes** if `CONFIG_ARGOS_SMD_DFU_TEST_FULL_UPDATE=y` |

All samples log to **RTT** (J-Link `JLinkRTTViewer` / `JLinkRTTClient`) for fastest iteration, and some additionally expose **USB CDC ACM** as the Zephyr console — read each section for the exact output channel.

## Common build & flash

From a `west` workspace with this repo (see [1-Getting-Started](1-Getting-Started)):

```bash
# Build (replace <sample>)
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/<sample>

# Flash via J-Link
west flash

# Or drag-and-drop UF2: double-click RESET, copy build/zephyr/zephyr.uf2 to FEATHERBOOT
```

To follow the logs:

```bash
# RTT (recommended) — needs J-Link plugged in
JLinkRTTClient
# or use the JLinkRTTViewer GUI

# USB CDC ACM (uart_cmd, spi_cmd console)
screen /dev/ttyACM0 115200     # Linux/macOS
# Windows: open the COM port at 115200 with PuTTY
```

---

## 1. `uart_cmd`

**What it does.** Runs a fixed 6-step AT command flow against the SMD and prints the parsed responses. Source: [samples/uart_cmd/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/src/main.c).

```
Test 1: AT+PING=?        → expect +OK
Test 2: AT+RCONF=?       → expect +RCONF=<bytes> then +OK
Test 3: AT+RCONFRAW=?    → expect +RCONFRAW=<32 hex> then +OK (or +ERROR)
Test 4: AT+ADDR=ABCDEF01 → expect +OK
Test 5: AT+ADDR=?        → expect +ADDR=ABCDEF01 then +OK
Test 6: AT+TX=FFFFFFFF   → expect +OK then async +TX=0,FFFFFFFF
```

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_cmd
west flash
```

**Where to read output.**

- USB CDC ACM (`/dev/ttyACM0`, 115200) — Zephyr console
- RTT (J-Link) — same logs, lower latency

**Key configs** ([samples/uart_cmd/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/prj.conf)):

```ini
CONFIG_ARGOS_SMD=y
CONFIG_UART_INTERRUPT_DRIVEN=y
CONFIG_USBD_CDC_ACM_CLASS=y    # USB serial for the console
CONFIG_USE_SEGGER_RTT=y
CONFIG_ARGOS_SMD_LOG_LEVEL_DBG=y
```

**Devicetree** ([samples/uart_cmd/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/boards/adafruit_feather_nrf52840.overlay)) sets `&uart0` to 9600 baud, attaches the `argos_smd` child with `compatible = "arribada,argos-smd-uart"`, and routes the console to USB CDC ACM.

**Not interactive.** This sample executes a hard-coded sequence in `main()` — it does **not** forward user keystrokes from USB into AT commands. If you want a passthrough you have to write a custom app on top of `argos_send_raw()`.

---

## 2. `spi_cmd`

**What it does.** Same coverage as `uart_cmd` but over SPI Protocol A+, in five phases plus a diagnostic. Source: [samples/spi_cmd/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_cmd/src/main.c).

```
INIT      : SYNC, RESET
READ      : PING, VERSION, SERIAL, ID, ADDR, RCONF, RCONFRAW
WRITE     : SET_ID, SET_ADDR, SET_SECRET_KEY   (each test restores the original)
TX_MSG    : configure RCONF for LDA2, KMAC=1, send 24-byte payload, poll TX status
RCONF     : SET_RCONF (final because it changes the MAC profile)
DIAG      : argos_spi_diagnostic — GPIO states, last TX/RX buffers
```

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/spi_cmd
west flash
```

**Where to read output.** RTT only (`CONFIG_UART_CONSOLE=n` in [prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_cmd/prj.conf)). Plug your J-Link and run `JLinkRTTClient`.

**Devicetree.** [samples/spi_cmd/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_cmd/boards/adafruit_feather_nrf52840.overlay) wires:

| Signal | Feather | nRF52840 | STM32WL (SMD Wing) |
|--------|---------|----------|--------------------|
| SCK    | —       | P0.14    | PA1 |
| MOSI   | —       | P0.13    | PB5 |
| MISO   | —       | P0.15    | PB4 |
| CS     | —       | P0.10    | PA15 |
| RESET  | —       | P0.07    | (RST input)   |

`spi-max-frequency = <125000>` — 125 kHz is the lower bound supported by the nRF52840 SPIM (do not lower it).

---

## 3. `uart_dfu_test`

**What it does.** Validates the UART DFU flow in six phases. Source: [samples/uart_dfu_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/src/main.c). Full description (with sequence diagrams of the AT commands exchanged) is in [samples/uart_dfu_test/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/README.md).

```
Phase 1 — Basic comms: PING, READ VERSION, READ FW
Phase 2 — Bootloader:  AT+BOOT, wait_bootloader_ready, BL ping
Phase 3 — DFU session: DFU_START, send 1 chunk, DFU_ABORT
Phase 4 — Errors:      bad CRC, oversized chunk, data without START
Phase 5 — Full OTA*:   only if CONFIG_ARGOS_OTA_TEST_FULL_UPDATE=y
Phase 6 — Stress*:     only if CONFIG_ARGOS_OTA_TEST_STRESS=y
```

> **⚠️ Phase 5 actually flashes the SMD.** Don't enable it unless you have a known-good firmware image ready to restore.

**Build with built-in dummy firmware (safe — phases 1–4 only):**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_dfu_test
```

**Build with full OTA enabled and a real firmware file:**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_dfu_test \
  -- -DCONFIG_ARGOS_OTA_TEST_FULL_UPDATE=y \
     -DCONFIG_ARGOS_OTA_FIRMWARE_FILE=\"/abs/path/to/firmware.bin\"
```

The CMake glue in [samples/uart_dfu_test/CMakeLists.txt](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/CMakeLists.txt) and [samples/uart_dfu_test/fw_to_array.py](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/fw_to_array.py) converts the binary into a C array (`firmware_image[]`) at build time.

**RTT-only logging variant.** [samples/uart_dfu_test/prj_rtt.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/prj_rtt.conf) is provided for J-Link-only setups (no CDC ACM). Use:

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_dfu_test -- -DCONF_FILE=prj_rtt.conf
```

---

## 4. `spi_dfu_test`

**What it does.** End-to-end DFU validation over SPI: sync → ping app → enter bootloader → erase → write chunk → optional full firmware flash. Source: [samples/spi_dfu_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test/src/main.c).

The repo ships a pre-built test image at the repo root: [argos-smd-at-kineis-firmware_dfu_spi.bin](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/argos-smd-at-kineis-firmware_dfu_spi.bin) — useful as a known-good payload during DFU bring-up.

**Build (defaults to a tiny dummy image, safe):**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/spi_dfu_test
```

**Build with the bundled real firmware:**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/spi_dfu_test \
  -- -DFIRMWARE_FILE=$PWD/argos-smd-driver-zephyr/argos-smd-at-kineis-firmware_dfu_spi.bin
```

`-DFIRMWARE_FILE=...` triggers the CMake snippet in [samples/spi_dfu_test/CMakeLists.txt](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test/CMakeLists.txt) that converts the binary into `firmware_image.h` (≈77 kB array). Defining the symbol `USE_EXTERNAL_FIRMWARE` automatically.

**Where to read output.** RTT only (same as `spi_cmd`).

**Devicetree.** [samples/spi_dfu_test/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test/boards/adafruit_feather_nrf52840.overlay) is identical to `spi_cmd`'s overlay but lowers `spi-max-frequency` to 100 kHz for debug margin and additionally declares `irq-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `device_is_ready()` returns false on UART | Overlay is missing or `CONFIG_UART_INTERRUPT_DRIVEN=n` | Check the `argos_smd` node sits under `&uart0` and that the Kconfig is set |
| `device_is_ready()` returns false on SPI | NFC pins not freed | The overlay must contain `&uicr { nfct-pins-as-gpios; };` |
| AT responses garbled (lots of stray chars) | STM32 firmware compiled with `VERBOSE=1` / `DEBUG=1` | Recompile the SMD firmware with both flags at `0` |
| `+TX=` never arrives | RCONF / KMAC profile not configured, or you have no Argos CLS account yet | Provision the module first; see the warning on [Home](Home) |
| SPI `PROT_BUSY` repeatedly | Trying to talk during flash erase (3 s) | Wait `ARGOS_TIMING_ERASE_MS` and retry |
| Full OTA fails at VERIFY | Wrong CRC32, partial chunk, or wrong firmware format | Recompute CRC32, ensure all chunks transferred, verify the `.bin` is a valid STM32 image |

## Next

- See how the same code paths are exercised under CI without hardware → [Tests](5-Tests)
