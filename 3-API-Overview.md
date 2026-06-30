# API Overview

> **Branch `v2`.** The SPI API (`argos_smd_spi.h`) and the SPI DFU API (`argos_smd_dfu_spi.h`) are only on the `v2` branch. The UART API also gained `argos_send_raw()` and the wakeup helpers on `v2`.

A guided tour of the public headers. For the full Doxygen-generated reference, see <https://arribada.github.io/argos-smd-driver-zephyr>.

The driver exposes **four public headers** under [include/argos-smd/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/):

| Header | Purpose | Enabled by |
|--------|---------|------------|
| [argos_smd.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd.h) | UART AT command interface | `CONFIG_ARGOS_SMD=y` + `CONFIG_ARGOS_SMD_UART=y` |
| [argos_smd_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h) | SPI Protocol A+ interface | `CONFIG_ARGOS_SMD=y` + `CONFIG_ARGOS_SMD_SPI=y` |
| [argos_dfu.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_dfu.h) | DFU/OTA over **UART** | `CONFIG_ARGOS_SMD_DFU=y` (with UART) |
| [argos_smd_dfu_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_dfu_spi.h) | DFU/OTA over **SPI** | `CONFIG_ARGOS_SMD_DFU=y` (with SPI) |

Plus one helper used by DFU:

| Header | Purpose |
|--------|---------|
| [argos_crc.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_crc.h) | CRC32 used by `DFU_VERIFY` |

---

## 1. UART API — `argos_smd.h`

Asynchronous, callback-based AT command interface at 9600 baud. **All read functions return immediately** and the response is delivered later via the callback.

### Lifecycle

```c
#include <argos-smd/argos_smd.h>

const struct device *dev = DEVICE_DT_GET_ONE(arribada_argos_smd_uart);

static void on_response(const char *line, void *user_data)
{
    /* Called from ISR context. Copy into a queue and process elsewhere. */
}

int main(void)
{
    if (!device_is_ready(dev)) return -1;

    argos_smd_set_callback(dev, on_response, NULL);

    /* Optional: wake the module out of AT+LPM */
    argos_smd_wakeup_enable(dev);

    argos_read_ping(dev);          /* → "+OK"                              */
    argos_set_address(dev, "ABCDEF01");
    argos_read_address(dev);       /* → "+ADDR=ABCDEF01" then "+OK"        */
    argos_send_payload(dev, "FFFFFFFF");
                                   /* → "+OK" then later "+TX=0,FFFFFFFF"  */

    argos_smd_wakeup_disable(dev);
    return 0;
}
```

### Function families

All groups follow the same naming convention: `argos_read_<param>()` to send `AT+<PARAM>=?` and `argos_set_<param>(value)` to send `AT+<PARAM>=<value>`.

| Family | Read (returns immediately, response via callback) | Write |
|--------|---------------------------------------------------|-------|
| Identity | `argos_read_ping`, `argos_read_version`, `argos_read_firmware_version`, `argos_read_serial_number`, `argos_read_id`, `argos_read_address`, `argos_read_seckey` | `argos_set_id`, `argos_set_address`, `argos_set_serial_number`, `argos_set_seckey` |
| Radio config | `argos_read_radioconf`, `argos_read_radioconf_raw` | `argos_set_radioconf`, `argos_set_saveradioconf` *(deprecated)* |
| MAC / scheduling | `argos_read_kmac`, `argos_read_mc`, `argos_read_tcxo_wu`, `argos_read_prepass_enable` | `argos_set_kmac`, `argos_set_mc`, `argos_set_tcxo_wu`, `argos_set_prepass_enable` |
| Power | `argos_read_lpm` | `argos_set_lpm` *(BITMAP, hex — see below)* |
| Time | `argos_read_udate` | `argos_set_udate` |
| RF test | `argos_read_cw` | `argos_set_cw` *(modulation, freq, power, duration)* |
| Uplink | — | `argos_send_payload` *(sends `AT+TX=<hex>`)* |
| Generic escape hatch | `argos_read_command(dev, AT_*)` | `argos_set_command(dev, AT_*, data)`, `argos_send_raw(dev, "AT+ANY=...")` |

The `at_command_t` enum in [argos_smd.h:32-51](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd.h#L32-L51) lists every AT name (e.g. `AT_VERSION`, `AT_RCONF`, `AT_TX`). Each value also has a string form in the driver's internal `command_strings[]` ([drivers/argos-smd/argos_smd.c:28-47](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/drivers/argos-smd/argos_smd.c#L28-L47)).

### Callback & buffer rules

- The callback receives one **null-terminated** line at a time (newline stripped).
- The string memory is valid only inside the callback — **copy if you need to keep it**.
- `ARGOS_SMD_BUF_SIZE` (255) is the maximum line length the driver will deliver.
- The callback runs in **UART ISR context** — do not block, do not call back into the driver. Use a `K_MSGQ` like the samples do.

### Wakeup GPIO

```c
int ret = argos_smd_wakeup_enable(dev);
if (ret == -ENOTSUP) {
    /* No wakeup-gpios in the overlay — ignore */
}
```

Use this when the module is configured into a low-power mode (`AT+LPM` > 0). Pair every `enable` with a `disable` once you're done.

### Low power (`AT+LPM`) — bitmap, not an index

`AT+LPM` takes a **bitmap in hex**, not a 0..4 index: `NONE=0x00`, `SLEEP=0x01`, `STOP=0x02`, `STANDBY=0x04`, `SHUTDOWN=0x08`. A decimal argument is rejected (`AT+LPM=1` → `+ERROR=1200`), so pass the hex form to `argos_set_lpm()` (e.g. `argos_set_lpm(dev, "0x04")`).

The bitmap sets the *allowed* modes; on its own it clears the **forced** mode, so the module never actually enters a deep mode. To enter a mode, force it with the two-argument form `AT+LPM=0x<bitmap>,0x<forced>` (e.g. `argos_send_raw(dev, "AT+LPM=0x04,0x04")` to enter STANDBY; `forced=0x00` clears the force). The SPI side mirrors this with `argos_spi_set_lpm_forced()` (see below).

### See it in action

→ [samples/uart_cmd/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_cmd/src/main.c) walks through ping → read RCONF → set/read address → send payload.

---

## 2. SPI API — `argos_smd_spi.h`

Synchronous, binary Protocol A+ interface at 125 kHz. **Each call blocks** until the slave acknowledges (or returns `-ETIMEDOUT` / a protocol error).

### Lifecycle

```c
#include <argos-smd/argos_smd_spi.h>

const struct device *dev = DEVICE_DT_GET_ONE(arribada_argos_smd_spi);

int main(void)
{
    if (!device_is_ready(dev)) return -1;

    argos_spi_sync(dev);             /* Resync the pipelined protocol */
    argos_spi_reset(dev);            /* Optional: hardware reset via reset-gpios */
    argos_spi_ping(dev);             /* PROT_OK if the slave is alive */

    char version[32];  size_t vlen = sizeof(version);
    argos_spi_get_version(dev, version, &vlen);

    uint8_t addr[4] = {0x01, 0x02, 0x03, 0x04};
    argos_spi_set_addr(dev, addr, sizeof(addr));

    static const uint8_t payload[24] = "HELLO ARGOS TEST...";
    argos_spi_write_tx(dev, payload, sizeof(payload));
    argos_spi_wait_tx_complete(dev, K_SECONDS(30));   /* poll MAC status */
}
```

### Function groups

| Category | Functions |
|----------|-----------|
| Bring-up | `argos_spi_init`, `argos_spi_sync`, `argos_spi_reset`, `argos_spi_diagnostic` |
| Liveness | `argos_spi_ping` |
| Reads | `argos_spi_get_version`, `argos_spi_get_sn`, `argos_spi_get_id`, `argos_spi_get_addr`, `argos_spi_get_secret_key`, `argos_spi_get_rconf`, `argos_spi_get_rconf_raw`, … |
| Writes | `argos_spi_set_id`, `argos_spi_set_addr`, `argos_spi_set_secret_key`, `argos_spi_set_rconf`, `argos_spi_set_kmac`, … |
| Low power | `argos_spi_get_lpm`, `argos_spi_set_lpm`, `argos_spi_set_lpm_forced`, `argos_spi_wakeup_enable`, `argos_spi_wakeup_disable` |
| Uplink | `argos_spi_write_tx`, `argos_spi_wait_tx_complete` |
| Low-level escape hatch | `argos_spi_transact(dev, cmd, tx, tx_len, rx, &rx_len, &status)`, `argos_spi_send_only(dev, cmd, tx, tx_len)` |

### Protocol constants worth knowing

From [argos_smd_spi.h:55-103](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_spi.h#L55-L103):

```c
ARGOS_SPI_TRANSACTION_SIZE    = 64    /* every transfer is 64 bytes */
ARGOS_SPI_MAX_PAYLOAD         = 250   /* DATA field maximum */
ARGOS_TIMING_STANDARD_MS      = 30    /* normal command -> response delay */
ARGOS_TIMING_WRITE_MS         = 100   /* flash write commands */
ARGOS_TIMING_ERASE_MS         = 3000  /* flash erase */
ARGOS_SPI_MAGIC_REQUEST       = 0xAA  /* master -> slave */
ARGOS_SPI_MAGIC_RESPONSE      = 0x55  /* slave -> master */
```

### Status decoding

`argos_spi_transact()` writes a `uint8_t status` you should check. The codes are in `enum argos_protocol_status` (`PROT_OK`, `PROT_BUSY`, `PROT_FRAME_CRC_ERROR`, …). Three helper inlines simplify common checks:

```c
argos_is_recoverable(status);   /* PROT_BUSY or PROT_FRAME_CRC_ERROR — retry */
argos_is_tx_complete(mac);      /* MAC_TX_DONE or MAC_TXACK_DONE */
argos_is_tx_failed(mac);        /* MAC_TX_TIMEOUT / MAC_RX_ERROR / MAC_ERROR */
argos_is_tx_pending(mac);       /* MAC_TX_IN_PROGRESS — keep polling */
```

### Low power & wakeup

LPM is the same **bitmap** as on UART: `NONE=0x00`, `SLEEP=0x01`, `STOP=0x02`, `STANDBY=0x04`, `SHUTDOWN=0x08`.

```c
uint8_t lpm;
argos_spi_get_lpm(dev, &lpm);                 /* read current bitmap          */

argos_spi_set_lpm(dev, 0x04);                 /* allow STANDBY; clears forced */
argos_spi_set_lpm_forced(dev, 0x04, 0x04);    /* allow AND force STANDBY now   */
argos_spi_set_lpm_forced(dev, 0x04, 0x00);    /* forced=0 clears the force     */
```

`argos_spi_set_lpm(dev, bitmap)` sets the allowed mask but **clears the forced mode**, so the module never actually enters the deep mode. To enter one you must force it with `argos_spi_set_lpm_forced(dev, bitmap, forced)` (mirrors the UART `AT+LPM=0x<bitmap>,0x<forced>`).

Waking depends on the mode. STANDBY wakes on a **rising edge** of the WKUP3 wake line (Feather `P0.26` → STM32 `PB3`); drive it with `argos_spi_wakeup_enable(dev)` / `argos_spi_wakeup_disable(dev)` (both return `-ENOTSUP` if no `wakeup-gpios` is in the overlay). SHUTDOWN does **not** wake on WKUP3 over SPI and needs `NRST` (`argos_spi_reset()` via the optional `reset-gpios`). See [lpm_test_spi](4-Samples) for the wake/reset wiring.

> **Back-to-back spacing.** The driver enforces `ARGOS_SPI_MIN_TX_SPACING_MS` (8 ms) between **every** SPI transaction. The module's SPI slave needs ~3 ms of RX silence to close a transaction and re-arm its RX DMA; a transfer clocked into that window causes an OVR/desync that wedges the slave (`MISO=0xFF`, recoverable only by a power-cycle). The spacing is automatic — you don't call anything — and keeps sustained back-to-back load safe.

### See it in action

→ [samples/spi_cmd/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_cmd/src/main.c) exercises every group and includes restore-after-write behavior.

---

## 3. DFU API — UART (`argos_dfu.h`) and SPI (`argos_smd_dfu_spi.h`)

Both DFU layers share the same logical flow:

```
enter bootloader  → ping  → get_info  → erase  → write chunks  → verify CRC32  → jump to app
```

### One-shot helper

The simplest path is the bundled helper that wraps the full sequence with progress callback:

**UART:**

```c
#include <argos-smd/argos_dfu.h>

void progress(uint32_t cur, uint32_t total) {
    printk("%u%%\n", (cur * 100) / total);
}

argos_ota_update(dev, firmware_image, firmware_size, progress);
```

**SPI:**

```c
#include <argos-smd/argos_smd_dfu_spi.h>

void progress(uint32_t cur, uint32_t total, void *ctx) { ... }

argos_spi_firmware_update(dev, firmware_image, firmware_size, progress, NULL);
```

### Manual control

If you need finer control (e.g. you're streaming firmware over Bluetooth and want to chunk it differently), use the underlying steps:

```c
uint32_t crc = argos_dfu_crc32(image, size);

argos_enter_bootloader(dev);
argos_wait_bootloader_ready(dev, K_SECONDS(10));
argos_dfu_start(dev, size, crc);
for (size_t off = 0; off < size; off += ARGOS_DFU_CHUNK_SIZE) {
    size_t len = MIN(ARGOS_DFU_CHUNK_SIZE, size - off);
    argos_dfu_send_chunk(dev, &image[off], len);
}
argos_dfu_finish(dev);
k_msleep(2000);
argos_read_ping(dev);   /* confirm app boots */
```

For SPI the equivalents are `argos_dfu_erase()`, `argos_dfu_write_chunk()`, `argos_dfu_verify()`, `argos_dfu_jump()` — defined in [argos_smd_dfu_spi.h](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/include/argos-smd/argos_smd_dfu_spi.h).

### See it in action

- UART → [samples/uart_dfu_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/src/main.c) + [samples/uart_dfu_test/README.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/uart_dfu_test/README.md)
- SPI  → [samples/spi_dfu_test/src/main.c](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/samples/spi_dfu_test/src/main.c)

---

## 4. AT command reference

A complete AT command ↔ API function mapping is maintained in [docs/commands.md](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/docs/commands.md). The most useful subset:

| AT command | API call | Returned response |
|------------|----------|-------------------|
| `AT+PING=?`         | `argos_read_ping` | `+OK` |
| `AT+VERSION=?`      | `argos_read_version` | `+VERSION=<string>` then `+OK` |
| `AT+ADDR=?`         | `argos_read_address` | `+ADDR=<8 hex>` then `+OK` |
| `AT+ADDR=<hex>`     | `argos_set_address` | `+OK` |
| `AT+RCONF=?`        | `argos_read_radioconf` | `+RCONF=<bytes>` then `+OK` |
| `AT+RCONFRAW=?`     | `argos_read_radioconf_raw` | `+RCONFRAW=<32 hex>` then `+OK` |
| `AT+LPM=0x<bitmap>[,0x<forced>]` | `argos_set_lpm` | `+OK` (bitmap is hex: SLEEP=0x01, STOP=0x02, STANDBY=0x04, SHUTDOWN=0x08) |
| `AT+TX=<hex>`       | `argos_send_payload` | `+OK`, later `+TX=<status>,<payload>` |
| `AT+CW=<m>,<f>,<p>,<d>` | `argos_set_cw` | `+OK` |

---

## Next

- See the actual usage on hardware → [Samples](4-Samples)
- See how the test suites exercise the API → [Tests](5-Tests)
