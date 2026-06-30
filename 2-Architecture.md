# Architecture

> **Branch `v2`.** The UART/SPI split documented below is the layout introduced on the `v2` branch. The legacy `main` branch had a single combined UART driver only.

This page describes how the driver is structured, the Kconfig choices, the devicetree bindings, and how data flows between your application and the Argos SMD module.

## 1. High-level picture

```
┌─────────────────────────────────────────────────────────────────┐
│  Your Zephyr application                                         │
│                                                                  │
│    argos_set_address(dev, "ABCDEF01");      ← public API call    │
│                                                                  │
└───────────┬──────────────────────────────────────────────────────┘
            │   #include <argos-smd/argos_smd.h>   (or argos_smd_spi.h)
            ▼
┌──────────────────────────┐    ┌───────────────────────────────┐
│  argos_smd.c   (UART)    │    │  argos_smd_spi.c   (SPI)      │
│  ────────────────────────│    │  ─────────────────────────────│
│  • Builds AT lines       │    │  • Builds Protocol A+ frames  │
│  • UART polling TX       │    │  • CRC-8 CCITT                │
│  • UART IRQ RX           │    │  • Full-duplex 64-byte tx     │
│  • Filters/parses lines  │    │  • Pipelined req/resp model   │
│  • Async callback to app │    │  • Synchronous return         │
└────────┬─────────────────┘    └────────────┬──────────────────┘
         │                                   │
         ▼                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  Zephyr subsystems                                               │
│  • drivers/serial/uart.h   (UART polling + IRQ APIs)             │
│  • drivers/spi/spi.h       (SPI bus + spi_dt_spec)               │
│  • drivers/gpio.h          (wakeup / reset GPIOs)                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │  Argos SMD module (STM32WL)│
                │  • Application firmware    │
                │  • DFU bootloader          │
                └───────────────────────────┘
```

## 2. Transport selection (Kconfig)

The driver exposes a Kconfig choice in [drivers/argos-smd/Kconfig](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/Kconfig). You enable exactly one transport per build:

```ini
CONFIG_ARGOS_SMD=y                  # Enable the driver

# Pick exactly one:
CONFIG_ARGOS_SMD_UART=y             # UART AT commands (default)
# CONFIG_ARGOS_SMD_SPI=y            # SPI Protocol A+

# Optional add-on (works with either transport):
CONFIG_ARGOS_SMD_DFU=y              # DFU/OTA support
```

UART additionally requires `CONFIG_UART_INTERRUPT_DRIVEN=y`. SPI requires `CONFIG_SPI=y`. Both benefit from `CONFIG_GPIO=y` (wakeup pin on UART, reset/IRQ pins on SPI).

You can adjust the log level per module:

```ini
CONFIG_ARGOS_SMD_LOG_LEVEL_DBG=y         # main driver
CONFIG_ARGOS_SMD_DFU_LOG_LEVEL_DBG=y     # DFU layer
```

## 3. Devicetree bindings

Two compatibles ship in [dts/bindings/sensor/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/dts/bindings/sensor/):

| Compatible | Transport | Parent node | Required props | Optional props |
|------------|-----------|-------------|----------------|----------------|
| `arribada,argos-smd-uart` | UART | a `uart` node | none | `wakeup-gpios` |
| `arribada,argos-smd-spi`  | SPI  | a `spi` node  | `reg`, `spi-max-frequency` | `reset-gpios`, `irq-gpios`, `wakeup-gpios` |

### UART overlay template

```dts
&uart0 {
    status = "okay";
    current-speed = <9600>;     /* mandatory: SMD module is fixed at 9600 8N1 */

    argossmd {
        compatible = "arribada,argos-smd-uart";
        /* Optional: pull this pin high to wake the module from AT+LPM */
        /* wakeup-gpios = <&gpio0 15 GPIO_ACTIVE_HIGH>; */
    };
};
```

The driver instance is matched by `compatible = "arribada,argos-smd-uart"`. In code you obtain it with:

```c
const struct device *dev = DEVICE_DT_GET_ONE(arribada_argos_smd_uart);
```

### SPI overlay template

```dts
&spi1 {
    compatible = "nordic,nrf-spim";
    status = "okay";
    cs-gpios = <&gpio0 10 GPIO_ACTIVE_LOW>;

    argos_smd: argos-smd@0 {
        compatible = "arribada,argos-smd-spi";
        reg = <0>;
        spi-max-frequency = <125000>;      /* 125 kHz — minimum supported */
        /* reset-gpios  = <&gpio0 7 GPIO_ACTIVE_LOW>;  */  /* optional host NRST */
        /* irq-gpios    = <&gpio0 9 GPIO_ACTIVE_HIGH>; */
        /* wakeup-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>; */ /* WKUP3/PB3 wake line for LPM */
    };
};
```

Pinout for the Feather + SMD Wing is documented inline in [samples/spi_cmd/boards/adafruit_feather_nrf52840.overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_cmd/boards/adafruit_feather_nrf52840.overlay).

> **nRF52840 gotcha.** P0.09/P0.10 are NFC pins by default. To use P0.10 as SPI CS you must add `nfct-pins-as-gpios;` to `&uicr` — both SPI overlays in the samples already do this.

## 4. UART data flow (AT command interface)

### What the driver does for you

[drivers/argos-smd/argos_smd.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd.c) implements a half-duplex AT command exchange:

1. **TX path (synchronous).** The public functions (`argos_read_*`, `argos_set_*`, `argos_send_payload`, `argos_send_raw`) format an AT line like `AT+ADDR=ABCDEF01\r` into an internal buffer and push it out using the **UART polling API**. They return immediately after the bytes are queued.
2. **RX path (interrupt-driven).** The UART RX ISR collects bytes into a per-instance `argos_smd_buf`. When a complete line is recognized (line boundary tracking via `at_line_start`), the line is delivered to the application **through the registered callback**.
3. **Line filtering.** Lines that aren't AT responses (debug noise, lines not starting with `+`) are filtered out so your callback only sees `+OK`, `+ERROR=…`, `+ADDR=…`, `+TX=…`, etc.

### Callback model

```c
static void on_response(const char *line, void *user_data)
{
    /* Called from UART ISR / driver thread context.
     * Keep it short — copy into a queue and process elsewhere. */
}

argos_smd_set_callback(dev, on_response, NULL);
argos_read_ping(dev);   /* Triggers AT+PING=?  → response delivered via on_response */
```

The samples push the received line into a `K_MSGQ` and process it in `main()` (see [samples/uart_cmd/src/main.c:17-32](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/src/main.c#L17-L32)).

### Wakeup GPIO (low-power)

If the module is in `AT+LPM` mode it ignores UART until a wake pin is asserted. Two helpers handle this when `wakeup-gpios` is declared in the overlay:

```c
argos_smd_wakeup_enable(dev);    /* drive HIGH before talking to the module */
argos_read_ping(dev);
argos_smd_wakeup_disable(dev);   /* let the module return to LPM */
```

If the property is absent both calls return `-ENOTSUP` and you can ignore the error.

## 5. SPI data flow (Protocol A+)

[drivers/argos-smd/argos_smd_spi.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_spi.c) implements a **pipelined, binary** protocol described in [include/argos-smd/argos_smd_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h).

### Frame format

Each SPI transaction is a fixed **64-byte** full-duplex exchange:

```
| MAGIC | SEQ | CMD/STATUS | LEN | DATA[0..LEN-1] | CRC8 | …padding to 64 bytes… |
|   1B  | 1B  |     1B     | 1B  |    0..250 B    |  1B  |                       |
```

- `MAGIC` = `0xAA` for request, `0x55` for response
- `CRC8` = CRC-8 CCITT, polynomial `0x07` ([argos_spi_crc8_ccitt()](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_spi.c) at the top of the SPI driver)

### Pipelined exchange

The slave's response to command **N** arrives during transaction **N+1**. Sending a `NOP` (`0x00`) as command N+1 is the standard way to fetch the previous response without issuing a new request. The public API (`argos_spi_ping`, `argos_spi_get_version`, …) hides this — internally it calls `argos_spi_transact()`, which does:

1. Build the request frame and send it.
2. Wait `ARGOS_TIMING_STANDARD_MS` (30 ms — flash erase uses 3 s, see the timing constants in [argos_smd_spi.h:84-103](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h#L84-L103)).
3. Send a NOP and read the response frame.
4. Verify the CRC; surface `PROT_OK` / `PROT_ERROR` / `PROT_BUSY` / etc. to the caller.

A mutex (`struct argos_spi_data::lock`) serializes concurrent callers, so the driver is safe to call from multiple threads.

### Per-transaction spacing (slave re-arm window)

Every 64-byte NSS cycle goes through `spi_transaction_64()`, which enforces a **minimum gap of `ARGOS_SPI_MIN_TX_SPACING_MS` (8 ms)** between any two transactions (see [argos_smd_spi.h:107-115](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h#L107-L115)). This is not a throughput tweak — it is a correctness requirement:

- The module SPI slave needs **~3 ms of RX silence** after a transaction to detect end-of-transaction, abort, and re-arm its RX DMA.
- A frame clocked into that **unarmed window** triggers an OVR/desync that **wedges the slave**: it goes mute, returns `MISO = 0xFF` for everything, and only a **power-cycle** recovers it.
- The driver timestamps the last NSS cycle (`argos_spi_last_tx_uptime`) and sleeps the remainder of the 8 ms window before the next transaction, keeping the host out of the re-arm window.

With spacing in place, sustained back-to-back load is safe (validated at 200/200 pings + 100/100 LPM writes with zero degradation). The module firmware adds a recovery watchdog as defense in depth, but the host-side spacing is what keeps normal operation off the failure path.

### TX completion polling

`argos_spi_write_tx()` queues a payload but RF transmission happens asynchronously on the SMD side. Use `argos_spi_wait_tx_complete(dev, timeout)` to poll the MAC status (`MAC_TX_DONE`, `MAC_TXACK_DONE`, `MAC_TX_TIMEOUT`, …) until completion or timeout.

### Low-power modes over SPI

The LPM setting is a **bitmap**, not a 0..4 index: `NONE=0x00`, `SLEEP=0x01`, `STOP=0x02`, `STANDBY=0x04`, `SHUTDOWN=0x08`. The write path mirrors the UART `AT+LPM` semantics:

- `argos_spi_set_lpm(dev, bitmap)` sends a **1-byte** `WRITE_LPM` — it sets the *allowed* mask but **clears the forced mode**, so the module never actually enters the deep mode.
- `argos_spi_set_lpm_forced(dev, bitmap, forced)` sends a **2-byte** `WRITE_LPM` `[bitmap, forced]` — the mode is both allowed AND forced now (`forced=0` clears the force). This is the SPI equivalent of `AT+LPM=0x<bitmap>,0x<forced>`.

How the module wakes depends on which mode it was forced into — this is the key asymmetry of the SPI transport (in STANDBY/SHUTDOWN the SPI bus itself is dead, so wake must come over a side channel):

| Mode | Entry | Wake over SPI |
|------|-------|---------------|
| `STOP` (0x02) | forced | Wakes on an **NSS edge**, but immediately re-sleeps. Recovered via the firmware **~500 ms grace-window**: send a wake transaction, then `WRITE_LPM 0x00` within the window (retry). `WKUP3` does *not* wake STOP. |
| `STANDBY` (0x04) | forced | Wakes on a **`WKUP3` rising edge** (LOW→HIGH cold-boots it). A *held* HIGH does nothing — it must be an edge. Drive it with `argos_spi_wakeup_enable()`. |
| `SHUTDOWN` (0x08) | forced | Does **not** wake on `WKUP3` over SPI — needs **`NRST`** (host `reset-gpios`/`argos_spi_reset()`) or a power-cycle. |

`WKUP3` is the STM32 `PB3` line, wired on the Feather to `P0.26` and driven by `argos_spi_wakeup_enable()` / `argos_spi_wakeup_disable()`. `NRST` is the optional host `reset-gpios` (Feather `P0.07`). The `lpm_test_spi` sample exercises this whole matrix (see its [overlay](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/lpm_test_spi/boards/adafruit_feather_nrf52840.overlay)): `wakeup-gpios` is required, `reset-gpios` is optional (wire it only if you want NRST control, e.g. to recover SHUTDOWN).

## 6. DFU layer

When `CONFIG_ARGOS_SMD_DFU=y`, both transports gain a firmware-update API on top of the transport functions:

- UART → [drivers/argos-smd/argos_dfu.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_dfu.c), public header [include/argos-smd/argos_dfu.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_dfu.h)
- SPI  → [drivers/argos-smd/argos_smd_dfu_spi.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_dfu_spi.c), public header [include/argos-smd/argos_smd_dfu_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_dfu_spi.h)

Both follow the same logical sequence (numbers refer to SPI command bytes; the UART variant uses textual `AT+DFU=…` equivalents — see [docs/commands.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/docs/commands.md)):

```
1. CMD_DFU_ENTER (0x3F)       — switch from app to bootloader
2. DFU_PING     (0x30)        — confirm bootloader is up
3. DFU_GET_INFO (0x31)        — read flash layout / bootloader version
4. DFU_ERASE    (0x32)        — erase application zone (~3 s)
5. DFU_WRITE_REQ + WRITE_DATA — stream firmware chunks (max 250 B/chunk for SPI, 64 B for UART)
6. DFU_VERIFY   (0x37)        — host sends CRC32, slave checks
7. DFU_JUMP     (0x39)        — boot the new application
```

A high-level helper (`argos_ota_update()` for UART, `argos_spi_firmware_update()` for SPI) runs the full sequence with an optional progress callback. Both DFU samples ([samples/uart_dfu_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test), [samples/spi_dfu_test](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test)) exercise these in turn.

## 7. Threading model

| Transport | Driver-owned threads | Where your callback runs |
|-----------|----------------------|--------------------------|
| UART | None — RX is purely ISR-driven | **UART RX ISR** context. Keep work short or hand off to a workqueue / msgq. |
| SPI  | None — calls are synchronous on the caller's thread | Not applicable (SPI API is blocking, no callback). |

Both transports use a small per-instance state struct (`argos_smd_data` / `argos_spi_data`) and require no additional Zephyr threads.

## 8. Files at a glance

| File | Role |
|------|------|
| [drivers/argos-smd/argos_smd.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd.c) | UART driver + AT command builders |
| [drivers/argos-smd/argos_smd_priv.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_priv.h) | Private state struct shared with `argos_dfu.c` |
| [drivers/argos-smd/argos_smd_spi.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_spi.c) | SPI Protocol A+ driver |
| [drivers/argos-smd/argos_dfu.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_dfu.c) | UART DFU (AT+DFU=…) |
| [drivers/argos-smd/argos_smd_dfu_spi.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd_dfu_spi.c) | SPI DFU (cmd 0x30–0x3F) |
| [drivers/argos-smd/argos_crc.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_crc.c) | CRC32 helper for DFU verify |
| [include/argos-smd/argos_smd.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd.h) | Public UART API |
| [include/argos-smd/argos_smd_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h) | Public SPI API + protocol constants |
| [include/argos-smd/argos_dfu.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_dfu.h) | Public UART DFU API |
| [include/argos-smd/argos_smd_dfu_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_dfu_spi.h) | Public SPI DFU API |

## Next

- See the [API Overview](3-API-Overview) for code-level usage of each layer.
- See the [Samples](4-Samples) for a working application of each transport.
