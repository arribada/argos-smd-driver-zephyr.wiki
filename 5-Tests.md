# Tests

> **Branch `v2`.** The `tests/spi` suite is new on the `v2` branch. The `tests/local` and `tests/integration` suites already existed but have been updated to match the UART/SPI driver split.

The repository ships **three Ztest suites** under [tests/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests). They run with **Twister**, the Zephyr test runner. Two of them run on a host PC with no hardware; one runs against a real Feather + SMD Wing.

| Suite | Platform | Hardware needed | What it actually exercises |
|-------|----------|-----------------|----------------------------|
| [tests/local](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/local) | `native_sim` (host PC) | None | Driver layer: builds AT lines and pushes them to a Zephyr **UART emulator** that replies with `+OK`. Verifies the bytes on the wire. |
| [tests/spi](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/spi) | `native_sim` (host PC) | None | Driver layer: high-level SPI calls go through a **Protocol A+ emulator** ([tests/spi/src/argos_spi_emul.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/spi/src/argos_spi_emul.c)) that mimics the slave's responses. |
| [tests/integration](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration) | `adafruit_feather_nrf52840` + Argos SMD Wing | **Yes** — Feather, Wing, J-Link, USB cable | Driver layer against the **real STM32WL** module: writes/reads `ADDR`, sends a payload, checks `+OK` / `+TX=…`. |

> **⚠️ The integration test is not an interactive AT-passthrough.** It runs a fixed Ztest suite ([tests/integration/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration/src/main.c)) that hardcodes test values like `"00000000"`, `"abcdef01"`, `"FFFFFFFF"`. The USB CDC ACM endpoint exposes the **Ztest output** for Twister to read (`PASS`/`FAIL`), not a bidirectional AT relay. The helper script [scripts/uart-pty.py](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/scripts/uart-pty.py) is read-only. If you want to type AT commands manually and forward them to the SMD, you need to write your own application on top of `argos_send_raw()`.

## Running everything

The [Makefile](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/Makefile) provides the two main entry points:

```bash
# All host-only tests (local + spi) and host-buildable tests
make           # alias for `make test`
make test      # → west twister -T . -c -p native_sim -p adafruit_feather_nrf52840

# Hardware-in-the-loop integration test (needs Feather + Wing + J-Link)
make test_target
# → west twister -T . -c -p adafruit_feather_nrf52840 \
#       --device-testing --device-serial-pty scripts/uart-pty.py
```

Both write reports under `twister-out/`. `make clean` removes that and the doc build directory.

## 1. `tests/local` — UART driver on `native_sim`

[testcase.yaml](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/local/testcase.yaml) restricts the platform to `native_sim`:

```yaml
tests:
  local.argos_smd:
    platform_allow: [native_sim, native_sim/native/64]
    integration_platforms: [native_sim]
```

What runs ([tests/local/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/local/src/main.c)):

1. A `uart_emul` device replaces the real UART (see [tests/local/boards/native_sim.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/local/boards/native_sim.overlay)).
2. A `K_TIMER` schedules a fake `+OK` reply 10 ms after each command.
3. The test calls `argos_send_payload(dev_smd, "FFFFFFFF")` and asserts the bytes the driver emitted to the emulator equal `AT+TX=FFFFFFFF`. Same for `argos_set_address(dev_smd, "FFFF")` → `AT+ADDR=FFF`.

**Run alone:**

```bash
west twister -T tests/local -p native_sim -c -v
```

Use this suite when you change anything in [drivers/argos-smd/argos_smd.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd.c) (line formatting, parameter validation, escaping).

## 2. `tests/spi` — SPI driver on `native_sim` (with emulator)

[testcase.yaml](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/spi/testcase.yaml):

```yaml
tests:
  spi.argos_smd:
    platform_allow: [native_sim, native_sim/native/64]
    integration_platforms: [native_sim]
    tags: [drivers, spi]
```

[tests/spi/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/spi/src/main.c) covers:

```
test_device_ready
test_ping
test_get_version       → "1.0.0-test"
test_get_sn            → "SN12345678"
test_get_id            → 0xDE 0xAD 0xBE 0xEF
test_get_addr          → 0x01 0x02 0x03 0x04
test_set_get_id        → write 0xCA 0xFE 0xBA 0xBE, read back, compare
test_set_get_addr      → write 0xAA 0xBB 0xCC 0xDD, read back, compare
```

The fake slave lives in [tests/spi/src/argos_spi_emul.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/spi/src/argos_spi_emul.c) — it builds Protocol A+ responses with the right magic / sequence / CRC. The driver under test is the real production code from [drivers/argos-smd/argos_smd_spi.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_spi.c).

**Run alone:**

```bash
west twister -T tests/spi -p native_sim -c -v
```

Use this suite when you change anything in the SPI driver (frame builder, CRC, pipelined exchange, status decoding).

## 3. `tests/integration` — UART driver on real hardware

[testcase.yaml](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration/testcase.yaml):

```yaml
tests:
  integration.argos_smd:
    harness: ztest
    platform_allow: [adafruit_feather_nrf52840]
    integration_platforms: [adafruit_feather_nrf52840]
```

[tests/integration/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration/src/main.c) runs two cases against the **real SMD module**:

- `test_write` — sets `ADDR=00000000`, reads it back, sets `ADDR=abcdef01`, reads it back. Asserts each `+OK` / `+ADDR=…` response.
- `test_read`  — sends `AT+TX=FFFFFFFF`, expects `+OK` then `+TX=0,FFFFFFFF`.

[tests/integration/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration/boards/adafruit_feather_nrf52840.overlay) routes the Zephyr console to **USB CDC ACM** so Twister can read the Ztest results from the host. [scripts/uart-pty.py](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/scripts/uart-pty.py) is the `--device-serial-pty` helper that waits for `/dev/ttyACM*` to appear and forwards bytes to Twister.

**Hardware setup:**

```
Host PC ──USB── Feather nRF52840 ──header pins── Argos SMD Wing
   │
   └── SWD/J-Link ── Feather (for flashing)
```

**Run:**

```bash
make test_target
```

What happens under the hood:

1. Twister builds the test for `adafruit_feather_nrf52840`.
2. `west flash` (via J-Link) programs the Feather.
3. The Feather enumerates as `/dev/ttyACM*`.
4. `uart-pty.py` opens that port and pipes the Ztest output back to Twister.
5. Twister marks each `ZTEST(…)` case as PASS or FAIL.

The `SYS_INIT_NAMED(uart_delay, …)` line at the bottom of [tests/integration/src/main.c:90-96](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/tests/integration/src/main.c#L90) inserts a 3 s busy-wait before the Ztest framework starts, so the host has time to open the CDC ACM port before any output is emitted.

## What the tests do **not** cover

The current suites give you regression coverage on:

- AT line formatting (UART)
- Protocol A+ framing / CRC (SPI)
- Basic happy-path read/write/TX on real hardware (UART only)

They do **not** cover (in CI):

- SPI on real hardware (no `tests/spi-integration` exists yet)
- DFU paths on hardware
- The `argos_smd_wakeup_*` / `argos_spi_wakeup_*` helpers (no Ztest asserts the WKUP3 pin behavior)
- The low-power module (`AT+LPM` / `argos_spi_set_lpm[_forced]`)
- Continuous wave / RF test paths (`AT+CW`)

Several of these areas **are** exercised, but by **hardware-in-the-loop samples** rather than CI Ztests. These samples need a Feather + SMD Wing (and a current meter / wake wiring), so Twister does **not** build or run them — see [Samples](4-Samples):

| Sample | What it proves | Not in CI because |
|--------|----------------|-------------------|
| [lpm_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test) | UART wake from every LPM bitmap mode (SLEEP/STOP/STANDBY/SHUTDOWN) | needs the WKUP3 wake wire + a live module |
| [lpm_test_spi](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi) | SPI equivalent of `lpm_test` (`argos_spi_set_lpm_forced` + WKUP3 wake) | same |
| [lpm_conso](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_conso) | per-mode current draw (hold a mode, read an ammeter) | needs an external current meter |
| [lpm_tx_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_tx_test) | `AT+TX` after a STANDBY/SHUTDOWN cold boot without re-sending KMAC (config persists in NVM) | needs a live module |
| [uart_dfu_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test) / [spi_dfu_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test) | firmware transfer (write → CRC → jump) over each transport | needs a live module + a firmware `.bin` |
| [uart_probe](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_probe) | UART diagnostics (multi-baud / poll-vs-irq / wake) — a tool, not pass/fail | needs a live module |

> **Note on `AT+LPM` / SPI `set_lpm`:** the mode argument is a **bitmap** (`NONE=0x00`, `SLEEP=0x01`, `STOP=0x02`, `STANDBY=0x04`, `SHUTDOWN=0x08`), not a `0..4` index. To **enter** a mode you must force it (`AT+LPM=0x<bitmap>,0x<forced>` over UART, `argos_spi_set_lpm_forced(dev, bitmap, forced)` over SPI); a plain `set_lpm(bitmap)` only sets the allowed mask. The `lpm_*` samples document the exact wake behaviour per mode.

If you add features in these areas and they **can** run on `native_sim`, add a Ztest case alongside (preferably under `tests/spi` or `tests/local`); if they need the live module, add a hardware sample like the ones above.

## Next

- Want to ship a change? Build and run [make test](#running-everything) before pushing.
- Look up the precise APIs used in each test → [API Overview](3-API-Overview).
