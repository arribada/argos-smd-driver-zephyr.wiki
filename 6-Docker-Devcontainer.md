# Docker / Devcontainer

> **Branch `v2`.** The devcontainer ships with the `v2` branch under [.devcontainer/](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/) — Dockerfile + `devcontainer.json`.

If you'd rather not install the Zephyr SDK on your host, use the bundled **VS Code devcontainer**. The image pre-installs everything needed to build, flash and debug the driver: Zephyr SDK 0.17.4, west, ninja, ccache, the ARM-zephyr-eabi toolchain, clang-20 toolset, J-Link tools, `nrfutil`, plus utilities like `minicom`, `gh`, `jq`, `cppcheck`, `dfu-util`.

## 1. Prerequisites on the host

| Component | Why |
|-----------|-----|
| **Docker Engine** (or Docker Desktop on macOS/Windows) | Build & run the container |
| **VS Code** + [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) | One-click integration; not strictly required if you `docker run` manually |
| **J-Link drivers on the host side** (Linux/macOS only) | The container reuses host USB devices through `--privileged -v /dev:/dev` |
| (Linux) the host user must be in the `plugdev` group | Same reason — match group id 27 used inside the container (see `runArgs` in [devcontainer.json](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/devcontainer.json#L30)) |

> **Windows / macOS — J-Link caveat.** Linux is the only OS that can pass a J-Link USB device straight through to the container via `/dev`. On Windows (Docker Desktop / WSL2) you typically need `usbipd-win` to attach the J-Link to WSL first, then start the container from inside WSL. On macOS USB passthrough into Docker is not supported — flash from the host (or from a VM with USB passthrough) and use the container only for building.

## 2. Open with VS Code (recommended)

1. Clone the repo on the host **on the `v2` branch**:
   ```bash
   git clone -b v2 https://github.com/arribada/argos-smd-driver-zephyr.git
   cd argos-smd-driver-zephyr
   ```
2. Open the folder in VS Code.
3. When prompted *"Reopen in Container"* — accept. (Or run **Dev Containers: Reopen in Container** from the Command Palette.)
4. The first build of the image takes 10–15 minutes (downloads the Zephyr SDK, ARM toolchain, Rust, J-Link `.deb`).
5. On first start, `onCreateCommand` runs **`west update`** automatically. Your workspace ends up at `/home/user/west-workspace/argos-smd-driver-zephyr` inside the container. Zephyr and modules sit under `/home/user/west-workspace/` (see [devcontainer.json:8](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/devcontainer.json#L8)).

The container ships with these VS Code extensions pre-installed (see `customizations.vscode.extensions` in the json):

- `twxs.cmake` — CMake support
- `llvm-vs-code-extensions.vscode-clangd` — clangd LSP
- `nordic-semiconductor.nrf-kconfig`, `nrf-terminal`, `nrf-devicetree` — Nordic's Kconfig / DTS tooling

## 3. Open with plain Docker (no VS Code)

Build the image once:

```bash
# From the repo root
docker build -t argos-zephyr -f .devcontainer/Dockerfile .
```

Run an interactive shell with the workspace mounted and host USB exposed:

```bash
docker run --rm -it \
  --privileged \
  -v /dev:/dev \
  --group-add=27 \
  -v "$(pwd)":/home/user/west-workspace/argos-smd-driver-zephyr \
  -w /home/user/west-workspace/argos-smd-driver-zephyr \
  argos-zephyr bash
```

Why each flag:

| Flag | Why |
|------|-----|
| `--privileged -v /dev:/dev` | Lets `west flash` / `JLinkExe` see the J-Link USB device on the host |
| `--group-add=27` | Matches `plugdev` GID inside the container so the `user` account can open USB devices |
| `-v "$(pwd)":/home/user/west-workspace/argos-smd-driver-zephyr` | Live-edit code from the host while building inside the container |
| `-w …/argos-smd-driver-zephyr` | Start the shell inside the app root (matches `WORKDIR` in the Dockerfile) |

If you also want SSH agent forwarding (so `git push`/`gh` work with your host keys), add:

```bash
-v "$SSH_AUTH_SOCK":/ssh-agent -e SSH_AUTH_SOCK=/ssh-agent
```

(This mirrors what the devcontainer json does at [devcontainer.json:32-41](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/devcontainer.json#L32-L41).)

## 4. Inside the container — typical workflow

Once your shell is up at `/home/user/west-workspace/argos-smd-driver-zephyr`:

```bash
# Refresh the workspace (already done on first start by onCreateCommand)
west update

# Build a sample
west build -p always -b adafruit_feather_nrf52840 samples/uart_cmd

# Flash via J-Link (the device must be exposed via /dev passthrough)
west flash

# Or, build & run the native_sim tests
make test

# Hardware integration tests (Feather + Wing + J-Link plugged in)
make test_target

# Build Doxygen docs
make docs
```

Environment variables already set inside the image (see the bottom of the [Dockerfile](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/Dockerfile#L311-L317)):

```bash
WEST_WORKSPACE=/home/user/west-workspace
ZEPHYR_BASE=$WEST_WORKSPACE/zephyr
APP_ROOT=$WEST_WORKSPACE/argos-smd-driver-zephyr
ZEPHYR_TOOLCHAIN_VARIANT=zephyr
PATH includes $ZEPHYR_BASE/scripts and /opt/python/venv/bin
```

So `west`, `cmake`, `ninja`, `arm-zephyr-eabi-gcc` are all on `PATH` with no further setup.

## 5. Flashing & RTT from inside the container

`west flash` uses the J-Link tools bundled in the image (`JLinkExe`, `nrfjprog` via `nrfutil device`). For RTT log streaming:

```bash
JLinkRTTClient
# in another terminal:
JLinkRTTLogger -Device NRF52840_XXAA -If SWD -Speed 4000 -RTTChannel 0 stdout
```

If the J-Link isn't detected:

1. `ls -l /dev/bus/usb` inside the container — confirm the J-Link node appears.
2. Check the host: `lsusb | grep -i segger`.
3. (Linux) make sure the host user is in the `plugdev` group, and `--group-add=27` matches the GID of `plugdev` on the host (run `getent group plugdev` to check).

## 6. Twister & device testing

The integration test (`make test_target`) runs Twister with `--device-serial-pty scripts/uart-pty.py`. This needs the Feather USB device (`/dev/ttyACM*`) **and** the J-Link to be available inside the container. Both come through the `/dev:/dev` bind. See [Tests](5-Tests) for the full flow.

## 7. Rebuilding the image

The Dockerfile is layered so that adding host packages is cheap, but changes near the top (apt packages, Zephyr SDK version) trigger a full rebuild.

- Bump `ZSDK_VERSION` ([Dockerfile:255](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/Dockerfile#L255)) to roll the Zephyr SDK.
- Add APT packages in the final block at [Dockerfile:295-301](https://github.com/arribada/argos-smd-driver-zephyr/blob/v2/.devcontainer/Dockerfile#L295-L301) — these run as late as possible, so adding one extra utility only invalidates the last few layers.

After editing the Dockerfile from VS Code, use **Dev Containers: Rebuild Container** (Command Palette) to apply changes.

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Permission denied` on `/dev/bus/usb/...` | Container started without `--privileged` or wrong `--group-add` | Restart the container with the exact flags above; check host `plugdev` GID |
| `west flash` says *No such device* | J-Link not exposed to container | On Linux: confirm `/dev:/dev` bind. On Windows: attach via `usbipd attach --busid=…` first |
| `west update` fails with SSH auth | SSH agent socket not forwarded | Add `-v "$SSH_AUTH_SOCK":/ssh-agent -e SSH_AUTH_SOCK=/ssh-agent` (or use HTTPS remotes) |
| Build "out of space" / very slow | Default Docker storage tight | Increase Docker storage (Settings → Resources on macOS/Windows), or move `/var/lib/docker` on Linux |
| Container builds for ages | First build always slow (SDK download). | Push the image to a registry and `docker pull` on future machines |

## Next

- Now that you have a working environment → [1. Getting Started](1-Getting-Started) (skip §1 Toolchain — the container already has it).
- Build and run a sample → [4. Samples](4-Samples).
- Run the test suites → [5. Tests](5-Tests).
