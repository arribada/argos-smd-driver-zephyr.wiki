# Argos SMD Driver for Zephyr

> **⚠️ Wiki scope — branch `v2` (not yet merged).** This wiki documents the **`v2`** branch of [arribada/argos-smd-driver-zephyr](https://github.com/arribada/argos-smd-driver-zephyr), which is **not merged into `main` yet**. The split UART / SPI driver, the SPI Protocol A+ samples, and the `tests/spi` suite are only available on `v2`. When you check out the repo, run `git checkout v2` before following any instructions on this wiki.

Zephyr RTOS driver for the [Arribada Argos SMD](https://github.com/arribada/argos-smd-hw) satellite modem (based on STM32WL). The driver works with both the **Argos SMD Module** and the **Argos SMD Wing** (Adafruit Feather form factor).

Two transport interfaces are supported, selected at build time:

| Transport | Protocol | Speed | When to use |
|-----------|----------|-------|-------------|
| **UART**  | AT commands (text) | 9600 baud, 8N1 | Standard. Simple to debug with a serial monitor. |
| **SPI**   | Protocol A+ (binary, CRC-8 CCITT) | 125 kHz | Faster, binary framing, suitable for full-duplex. |

> **Heads-up — STM32 firmware logs.** Compile the STM32 side of the Argos SMD with `VERBOSE=0` and `DEBUG=0`. If logging is on, debug output on the serial line interleaves with AT responses and corrupts parsing.

> **Before transmitting.** You need an [Argos CLS account](https://www.argos-system.org/get-started/) to obtain a valid Argos `ID`, `ADDR` and `SECKEY`. Without these, the module won't be authorized to transmit on the constellation.

> **Low-power modes (LPM).** Both transports expose the module's LPM bitmap (`SLEEP` / `STOP` / `STANDBY` / `SHUTDOWN`). The SPI driver can now wake the module from the deep modes — `argos_spi_set_lpm_forced()` to enter, and `argos_spi_wakeup_enable()` / `_disable()` to drive the WKUP3 line — and enforces a per-transaction minimum spacing (`ARGOS_SPI_MIN_TX_SPACING_MS`, 8 ms) so sustained load can't wedge the slave. See the `lpm_*` [samples](4-Samples).

## Wiki contents

Wiki pages are numbered to keep the reading order. Start at the top:

| # | Page | What's inside |
|---|------|---------------|
| 1 | [Getting Started](1-Getting-Started) | Install the Zephyr SDK, `west init` with this repo, supported boards, first flash |
| 2 | [Architecture](2-Architecture) | Driver layers (UART/SPI/DFU), RX thread, callback model, Kconfig choices |
| 3 | [API Overview](3-API-Overview) | Public headers tour (`argos_smd.h`, `argos_smd_spi.h`, `argos_dfu.h`) with code snippets |
| 4 | [Samples](4-Samples) | The nine `samples/*` apps — command (UART/SPI), DFU, the LPM low-power suite, and a UART probe — what each does, how to build/flash, expected output |
| 5 | [Tests](5-Tests) | The three test suites in `tests/` — `local` (native_sim), `spi` (native_sim with emulator), `integration` (Feather + Wing via Twister) |
| 6 | [Docker / Devcontainer](6-Docker-Devcontainer) | Use the bundled VS Code devcontainer (or plain Docker) to skip the host toolchain install |

## Repository layout

```
argos-smd-driver-zephyr/
├── drivers/argos-smd/          # Driver implementation (UART + SPI + DFU)
├── include/argos-smd/          # Public headers
├── dts/bindings/sensor/        # Devicetree bindings (UART + SPI)
├── samples/                    # 9 example applications
│   ├── uart_cmd/               # AT commands over UART
│   ├── spi_cmd/                # Protocol A+ over SPI
│   ├── uart_dfu_test/          # Firmware DFU over UART
│   ├── spi_dfu_test/           # Firmware DFU over SPI
│   ├── lpm_test/               # UART low-power-mode wake test (all deep modes)
│   ├── lpm_conso/              # UART per-mode current-consumption helper
│   ├── lpm_tx_test/            # AT+TX after a STANDBY/SHUTDOWN cold boot (config persists)
│   ├── lpm_test_spi/           # SPI low-power-mode wake test
│   └── uart_probe/             # UART diagnostic utility (multi-baud / poll-vs-irq / wake)
├── tests/                      # 3 test suites
│   ├── local/                  # native_sim, UART emulator
│   ├── spi/                    # native_sim, SPI Protocol A+ emulator
│   └── integration/            # Feather + Argos SMD Wing, hardware-in-the-loop
├── docs/                       # Doxygen sources + AT command reference
├── scripts/                    # Twister helpers (uart-pty.py)
├── west.yml                    # Zephyr v4.2.0 manifest
└── Makefile                    # `make`, `make docs`, `make test`, `make test_target`
```

## Quick reference (full details on the [Getting Started](1-Getting-Started) page)

```bash
# Build & flash the UART command sample on the Feather + Argos SMD Wing
west build -b adafruit_feather_nrf52840 samples/uart_cmd
west flash

# Run native_sim tests (no hardware needed)
make test       # = west twister -T . -c -p native_sim -p adafruit_feather_nrf52840

# Run hardware-in-the-loop integration tests (Feather + Wing + J-Link)
make test_target

# Build Doxygen documentation
make docs
```

## External resources

- Hardware repo: [arribada/argos-smd-hw](https://github.com/arribada/argos-smd-hw)
- Featherwing repo: [arribada/featherwings-argos-smd-hw](https://github.com/arribada/featherwings-argos-smd-hw)
- Doxygen-generated API: <https://arribada.github.io/argos-smd-driver-zephyr>
- Argos system / CLS account: <https://www.argos-system.org/get-started/>
