# Samples

> **Branch `v2`.** The nine samples below live under [samples/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples) on the **`v2`** branch. The `spi_cmd`, `spi_dfu_test` and the five low-power / probe samples are new on `v2`; the UART samples were renamed and reworked.

Nine ready-to-build applications ship in [samples/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples). All target the **Adafruit Feather nRF52840** + **Argos SMD Wing**; only that board has overlays in [`boards/`](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/boards/).

| Sample | Transport | Purpose | Destructive on the SMD? |
|--------|-----------|---------|-------------------------|
| [uart_cmd](#1-uart_cmd) | UART (AT) | Fixed sequence of read/write/TX AT commands | No (only sets `ADDR`) |
| [spi_cmd](#2-spi_cmd) | SPI (Protocol A+) | Same idea over SPI, with read-modify-restore pattern | No (writes are restored at the end) |
| [uart_dfu_test](#3-uart_dfu_test) | UART | DFU sub-protocol checks; optional full OTA | **Yes** if `CONFIG_ARGOS_OTA_TEST_FULL_UPDATE=y` |
| [spi_dfu_test](#4-spi_dfu_test) | SPI | DFU over SPI; optional full firmware flash | **Yes** if `CONFIG_ARGOS_SMD_DFU_TEST_FULL_UPDATE=y` |
| [lpm_test](#5-lpm_test) | UART (AT) | Wakes the module from every LPM mode (proves the wake path) | No |
| [lpm_conso](#6-lpm_conso) | UART (AT) | Holds each LPM mode so you can read its current on an ammeter | No |
| [lpm_tx_test](#7-lpm_tx_test) | UART (AT) | `AT+TX` after a STANDBY/SHUTDOWN cold boot without re-sending KMAC | No |
| [lpm_test_spi](#8-lpm_test_spi) | SPI (Protocol A+) | SPI equivalent of `lpm_test` (SPI wake path) | Can brick on SHUTDOWN (needs NRST) |
| [uart_probe](#9-uart_probe) | UART (raw) | Low-level diagnostic (baud sweep / poll-vs-irq / wake) — not pass/fail | No |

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

**Devicetree.** [samples/spi_dfu_test/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test/boards/adafruit_feather_nrf52840.overlay) keeps the same `spi-max-frequency = <125000>` (125 kHz) as `spi_cmd` — 100 kHz is rejected by the nRF52840 SPIM (`-EINVAL`) — but adds an explicit `&pinctrl` block (default + low-power `sleep` states) and declares both `irq-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>` (P0.26) and `reset-gpios = <&gpio0 7 GPIO_ACTIVE_LOW>` (P0.07 → NRST).

---

## Low-power-mode (LPM) samples

The next four samples exercise the STM32WL55 low-power profiles. `AT+LPM` / the SPI `set_lpm` register is a **bitmap, not a 0..4 index**: `NONE=0x00`, `SLEEP=0x01`, `STOP=0x02`, `STANDBY=0x04`, `SHUTDOWN=0x08`. Over UART the value is **hex** (`AT+LPM=1` decimal → `+ERROR=1200`). Sending only the bitmap sets the *allowed* mask and clears the forced mode (so the module never sleeps); to actually **enter** a mode you must **force** it — UART `AT+LPM=0x<bitmap>,0x<forced>`, SPI [`argos_spi_set_lpm_forced(dev, bitmap, forced)`](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h).

These four are **hardware-in-the-loop** (real module + ammeter/scope); they are not part of CI.

---

## 5. `lpm_test`

**What it does.** Wakes the module from every LPM mode over UART, proving the **wake path** (consumption is measured separately by `lpm_conso`). Source: [samples/lpm_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test/src/main.c). Full notes: [samples/lpm_test/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test/README.md).

It pulses NRST so the module starts responsive, then for each mode 1..4 it drives the wake line HIGH and pings (pre-check), sets the mode, drops the wake line and dwells 3 s, then drives the wake line HIGH again and re-pings → **WAKE OK / FAIL**. SLEEP/STOP keep the UART up and ack; STANDBY/SHUTDOWN power down the UART so "no ack" (`set=slept`) *confirms* the deep mode engaged. Validated 2026-06 (all four wake OK).

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_test
west flash
```

**Where to read output.**

- RTT (J-Link) — `JLinkRTTClient`
- USB CDC ACM (`/dev/ttyACM0`, 115200) — Zephyr console (so `uart0` is free for the module link)

**Devicetree** ([samples/lpm_test/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test/boards/adafruit_feather_nrf52840.overlay)) sets `&uart0` to 9600 baud with the `argos_smd` child, routes the console to USB CDC ACM, and adds the **wake line** `wakeup-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>` — **Feather D9 (P0.26) → STM32 PB3 / WKUP3** (required: the test drives it via `argos_smd_wakeup_enable()` / `argos_smd_wakeup_disable()`).

**Key configs** ([samples/lpm_test/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test/prj.conf)):

```ini
CONFIG_ARGOS_SMD=y
CONFIG_UART_INTERRUPT_DRIVEN=y
CONFIG_GPIO=y                  # wake-up line
CONFIG_USBD_CDC_ACM_CLASS=y    # USB serial console
CONFIG_USE_SEGGER_RTT=y
CONFIG_ARGOS_SMD_LOG_LEVEL_DBG=y
```

---

## 6. `lpm_conso`

**What it does.** Current-consumption helper: drives the module through each LPM mode and **holds** it (default `HOLD_MS` = 60 s) so you can read the steady current on an external ammeter. This sample is about **power**, not the wake path. Source: [samples/lpm_conso/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_conso/src/main.c). Notes: [samples/lpm_conso/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_conso/README.md).

For each mode it drops WKUP3 LOW (via `argos_smd_wakeup_disable()`), **forces** the mode (`AT+LPM=0x<bitmap>,0x<forced>`), prints a marker, dwells, then restores NONE. WKUP3 **must be LOW** before forcing STANDBY/SHUTDOWN — a HIGH level at entry wakes the module instantly. Build with `-DHOLD_MODE=<n>` to hold one mode indefinitely. Measured on this board/firmware:

```
ACTIVE/NONE  5.5 mA
SLEEP        2.50 mA
STOP         1.38 mA
STANDBY      0.93 µA
SHUTDOWN     0.93 µA
```

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_conso
west flash
# Hold a single mode for one reading. -DHOLD_MODE is a 1..4 INDEX
# (1=SLEEP, 2=STOP, 3=STANDBY, 4=SHUTDOWN), not the bitmap; e.g. STOP:
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_conso -- -DHOLD_MODE=2
```

**Where to read output.** RTT (J-Link) and USB CDC ACM — same channels as `lpm_test`.

**Devicetree.** [samples/lpm_conso/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_conso/boards/adafruit_feather_nrf52840.overlay) is identical to `lpm_test`'s: `&uart0` @ 9600 with the `argos_smd` child, console on USB CDC ACM, and `wakeup-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>` (**D9/P0.26 → PB3/WKUP3**).

**Key configs.** Same as `lpm_test` ([samples/lpm_conso/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_conso/prj.conf)).

---

## 7. `lpm_tx_test`

**What it does.** Verifies that the radio configuration (KMAC) **persists across a deep-sleep cold boot** — you do **not** have to re-send `AT+KMAC` after the module wakes from STANDBY/SHUTDOWN before transmitting. Source: [samples/lpm_tx_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_tx_test/src/main.c). Notes: [samples/lpm_tx_test/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_tx_test/README.md).

```
1. Baseline AT+TX                       → expect +TX=0,...
2. Force STANDBY  (AT+LPM=0x04,0x04), wake via WKUP3
3. AT+TX WITHOUT re-sending AT+KMAC      → expect +TX=0,...
4. Repeat for SHUTDOWN (AT+LPM=0x08,0x08)
```

All three `AT+TX` return `+TX=0,FFFFFFFF`: KMAC/config persists in NVM across both STANDBY and SHUTDOWN cold boots.

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_tx_test
west flash
```

> **⚠️ This sample transmits over the Argos radio.** Provision the module (RCONF / KMAC) and have a CLS account before relying on `+TX=`.

**Where to read output.** RTT (J-Link) and USB CDC ACM — same channels as `lpm_test`.

**Devicetree.** [samples/lpm_tx_test/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_tx_test/boards/adafruit_feather_nrf52840.overlay) is identical to `lpm_test`'s (UART @ 9600 + `wakeup-gpios` **D9/P0.26 → PB3/WKUP3**).

**Key configs.** Same as `lpm_test` ([samples/lpm_tx_test/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_tx_test/prj.conf)).

---

## 8. `lpm_test_spi`

**What it does.** SPI equivalent of `lpm_test`: puts the module into each LPM mode over SPI and **wakes it back**, proving the **SPI wake path**. Source: [samples/lpm_test_spi/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/src/main.c). Notes: [samples/lpm_test_spi/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/README.md).

It uses [`argos_spi_set_lpm(bitmap)`](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h) / `argos_spi_set_lpm_forced(bitmap, forced)` and validates, in order (deep modes last because SHUTDOWN bricks the module):

```
WRITE-PATH : set_lpm(0x00)              → clean ACK
STANDBY    : forced entry sleeps; a WKUP3 RISING edge (P0.26 LOW→HIGH) cold-boots/wakes it
STOP       : entry, then ~500 ms grace-window recovery (wake tx + set_lpm(0x00))
SHUTDOWN   : forced entry sleeps; WKUP3 does NOT wake it over SPI → needs NRST
```

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_test_spi
west flash
```

> A module left in SHUTDOWN (or wedged) needs a **power-cycle or NRST** — a plain reset of the host nRF is not enough. The module must run the **SPI** firmware.

**Where to read output.** RTT only (`CONFIG_UART_CONSOLE=n` in [prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/prj.conf)). Run `JLinkRTTClient`.

**Devicetree** ([samples/lpm_test_spi/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/boards/adafruit_feather_nrf52840.overlay)) uses the same SPI wiring as `spi_cmd` at `spi-max-frequency = <125000>` (125 kHz), plus:

| Signal | Feather | nRF52840 | STM32WL (SMD Wing) |
|--------|---------|----------|--------------------|
| SCK    | —       | P0.14    | PA1 |
| MOSI   | —       | P0.13    | PB5 |
| MISO   | —       | P0.15    | PB4 |
| CS     | —       | P0.10    | PA15 |
| WKUP3  | D9      | P0.26    | PB3 (wake — REQUIRED) |
| RESET  | D6      | P0.07    | NRST (OPTIONAL host reset) |

`wakeup-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>` is **enabled** (the test drives WKUP3); there is **no** `irq-gpios` (the driver is pipelined/polled, so P0.26 is free for the wake line). `reset-gpios = <&gpio0 7 GPIO_ACTIVE_LOW>` is declared but **optional** — wire P0.07 → NRST only if you want host NRST (e.g. to recover SHUTDOWN).

**SPI transaction spacing.** The driver enforces `ARGOS_SPI_MIN_TX_SPACING_MS` (**8 ms**) between *every* SPI transaction: the module's SPI slave needs ~3 ms of RX silence to close a transaction and re-arm its RX DMA, and a transaction clocked into that window causes an OVR/desync that **wedges the slave** (mute, `MISO=0xFF`, only a power-cycle recovers). With the spacing, sustained load is safe (200/200 back-to-back pings + 100/100 LPM writes, zero degradation).

**Key configs** ([samples/lpm_test_spi/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/prj.conf)):

```ini
CONFIG_ARGOS_SMD=y
CONFIG_ARGOS_SMD_SPI=y
CONFIG_SPI=y
CONFIG_GPIO=y                  # wake line
CONFIG_USE_SEGGER_RTT=y
CONFIG_UART_CONSOLE=n          # RTT only
CONFIG_ARGOS_SMD_LOG_LEVEL_INF=y
```

---

## 9. `uart_probe`

**What it does.** A low-level **diagnostic utility** (not a pass/fail test), written to debug "module is silent on UART" situations. It owns `uart0` directly (no `argos_smd` child node). Source: [samples/uart_probe/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_probe/src/main.c). Notes: [samples/uart_probe/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_probe/README.md).

Configurable at the top of `main.c`:
- multi-baud sweep — send `AT+FW` / `AT+PING` at several baud rates and dump the raw bytes, to find the link speed and confirm the module answers;
- poll-vs-IRQ A/B read of the same response;
- a UART-wake probe (drive a frame, see if a sleeping module answers).

It just prints what it sees — there is no automated verdict. Findings: the module answers `+FW=..._Tx_gui_basic_Pa_Uart` at **9600 8N1**, and `uart_poll_in` is fine (earlier 0-byte reads were a module/port-state issue, not the read method).

**Build & flash.**

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_probe
west flash
```

**Where to read output.** RTT (J-Link) and USB CDC ACM — same channels as `lpm_test`.

**Devicetree.** [samples/uart_probe/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_probe/boards/adafruit_feather_nrf52840.overlay) leaves `&uart0` **raw** at 9600 (no `argos_smd` child — the probe drives it directly) and routes the console to USB CDC ACM.

**Key configs** ([samples/uart_probe/prj.conf](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_probe/prj.conf)): note it does **not** enable `CONFIG_ARGOS_SMD` (the probe is bare-UART) and adds `CONFIG_UART_USE_RUNTIME_CONFIGURE=y` for the baud sweep.

```ini
CONFIG_UART_INTERRUPT_DRIVEN=y
CONFIG_UART_USE_RUNTIME_CONFIGURE=y   # runtime baud reconfiguration
CONFIG_GPIO=y                         # NRST (P0.07) + wake (P0.26)
CONFIG_USBD_CDC_ACM_CLASS=y
CONFIG_USE_SEGGER_RTT=y
```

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
