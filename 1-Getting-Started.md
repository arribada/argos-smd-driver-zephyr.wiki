# Getting Started

> **Branch `v2` (not yet merged).** Commands on this page assume you are on the `v2` branch of [arribada/argos-smd-driver-zephyr](https://github.com/arribada/argos-smd-driver-zephyr). After cloning, run `git checkout v2`. The `west init -mr v2` line below already does this for you.

End-to-end setup: from a fresh machine to flashing the first sample on an Adafruit Feather nRF52840 + Argos SMD Wing.

## 1. Prerequisites

### Hardware

| Item | Notes |
|------|-------|
| Host PC | Linux, macOS, or Windows |
| [Adafruit Feather nRF52840 Express](https://www.adafruit.com/product/4062) | Currently the only board with overlays in this repo |
| [Argos SMD Wing](https://github.com/arribada/featherwings-argos-smd-hw) | Stacks on the Feather; carries the STM32WL Argos module |
| SEGGER J-Link (or compatible SWD probe) | Required for `west flash` and for the hardware integration tests |
| USB cable (Feather → host) | For power and for the CDC ACM serial console |

### Toolchain

> **Shortcut — skip this section if you use Docker.** The repo ships a ready-to-use VS Code devcontainer that has the Zephyr SDK, west, J-Link tools and `nrfutil` pre-installed. See [6. Docker / Devcontainer](6-Docker-Devcontainer) — open the folder in VS Code, *"Reopen in Container"*, and jump to §3 *Build a first sample* below.

You need the Zephyr toolchain pinned to **Zephyr v4.2.0** (this is what [west.yml](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/west.yml) imports). Follow the official Zephyr getting-started for your OS:

- <https://docs.zephyrproject.org/4.2.0/develop/getting_started/index.html>

The minimum you need installed:

- **Zephyr SDK** (compiler, OpenOCD, etc.)
- **west** (Python tool: `pip install west`)
- **CMake ≥ 3.20**, **Python ≥ 3.10**, **devicetree compiler (`dtc`)**
- **J-Link tools** (provided as `.deb` in [resources/JLink_Linux_V854_x86_64.deb](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/resources/JLink_Linux_V854_x86_64.deb) for Linux convenience)
- **nrfutil** (also bundled in [resources/nrfutil](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/resources/nrfutil))

## 2. Get the sources

This repository is a **Zephyr module** with its own `west.yml`. You initialize a workspace with this repo as the manifest.

```bash
# Create a clean workspace
mkdir argos-workspace && cd argos-workspace

# Initialize west using this repo as the manifest
west init -m https://github.com/arribada/argos-smd-driver-zephyr --mr v2

# Fetch Zephyr v4.2.0 plus the minimal HAL set defined in west.yml
west update

# Export Zephyr CMake package
west zephyr-export
```

After `west update`, the structure looks like:

```
argos-workspace/
├── .west/
├── argos-smd-driver-zephyr/   # this repo
├── zephyr/                    # Zephyr v4.2.0
└── modules/                   # cmsis_6, hal_nordic, segger
```

### Using this driver in your own project

If you already have a Zephyr application and just want to pull this driver in, add it to your own `west.yml`:

```yaml
manifest:
  group-filter: [+optional]
  remotes:
    - name: zephyrproject-rtos
      url-base: https://github.com/zephyrproject-rtos
    - name: arribada
      url-base: https://github.com/arribada
  projects:
    - name: zephyr
      remote: zephyrproject-rtos
      revision: v4.2.0
      import:
        name-allowlist:
          - cmsis_6
          - hal_nordic
          - segger
    - name: argos-smd-driver-zephyr
      remote: arribada
      revision: v1.0.0
  self:
    path: my-project
```

Then in your `prj.conf`:

```ini
CONFIG_ARGOS_SMD=y
CONFIG_UART_INTERRUPT_DRIVEN=y        # for UART transport
# CONFIG_ARGOS_SMD_SPI=y              # uncomment for SPI transport
```

And declare the device in your board overlay (see [Architecture](2-Architecture) for the full UART and SPI overlay templates).

## 3. Build a first sample

The simplest end-to-end check is the UART command sample.

```bash
# From the workspace root
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/uart_cmd
```

- `-p always` forces a clean build directory
- `-b adafruit_feather_nrf52840` selects the only board for which overlays ship in this repo

Any other sample builds the same way — just swap the path. The repo ships nine samples: `uart_cmd`, `spi_cmd`, `uart_dfu_test`, `spi_dfu_test`, plus the low-power (LPM) helpers `lpm_test` / `lpm_test_spi` (UART/SPI wake tests), `lpm_conso`, `lpm_tx_test`, and the `uart_probe` diagnostic. For example, to build the SPI LPM wake test:

```bash
west build -p always -b adafruit_feather_nrf52840 argos-smd-driver-zephyr/samples/lpm_test_spi
```

See [Samples](4-Samples) for what each one does.

The build artifacts land in `build/zephyr/`:

- `zephyr.elf` — used by `west flash` over J-Link
- `zephyr.uf2` — drag-and-drop image for the Adafruit UF2 bootloader (double-click RESET)

## 4. Flash

### Option A — J-Link (recommended for development)

```bash
west flash
```

### Option B — UF2 bootloader (no probe needed)

1. Double-click the **RESET** button on the Feather. A `FEATHERBOOT` USB mass-storage drive appears.
2. Copy `build/zephyr/zephyr.uf2` onto that drive. The board re-flashes and reboots automatically.

## 5. Observe the output

The Feather + Wing sample uses **USB CDC ACM** as the Zephyr console. After reboot, a new serial device appears on the host:

| OS | Device |
|----|--------|
| Linux | `/dev/ttyACM0` (or `ttyACM1`, …) |
| macOS | `/dev/tty.usbmodem*` |
| Windows | `COMx` (Device Manager → Ports) |

Open it at **115200 8N1** (the CDC ACM speed; the actual UART to the Argos SMD is internally 9600 — that's a separate hardware UART). Examples:

```bash
# Linux / macOS — screen
screen /dev/ttyACM0 115200

# Linux — minicom
minicom -D /dev/ttyACM0 -b 115200

# Cross-platform — picocom or PuTTY also work
```

You should see the `uart_cmd` sample run its six test commands (ping → read RCONF → set/read address → send payload). See [Samples](4-Samples) for the expected output of each app.

## 6. Where to go next

- **Understand the driver internals** → [Architecture](2-Architecture)
- **Look up an API function** → [API Overview](3-API-Overview)
- **Try other samples** → [Samples](4-Samples)
- **Run the test suites** (including the non-hardware `native_sim` ones) → [Tests](5-Tests)
- **Prefer a containerized environment** → [Docker / Devcontainer](6-Docker-Devcontainer)
