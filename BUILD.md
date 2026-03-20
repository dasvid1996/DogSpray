# DogSpray Build Guide

## Prerequisites

1. Install **nRF Connect SDK (NCS) v2.7.0** via the nRF Connect for VS Code extension
   - Open VS Code → nRF Connect extension → Manage toolchains → Install v2.7.0
   - This installs the SDK to `C:\ncs\v2.7.0` and a matching toolchain under `C:\ncs\toolchains\`

2. Replace the stock `nrf` and `zephyr` directories with our patched forks:

   ```bash
   # Back up originals (optional)
   mv C:/ncs/v2.7.0/nrf C:/ncs/v2.7.0/nrf.orig
   mv C:/ncs/v2.7.0/zephyr C:/ncs/v2.7.0/zephyr.orig

   # Clone patched forks
   git clone -b dogspray https://github.com/dasvid1996/sdk-nrf.git C:/ncs/v2.7.0/nrf
   git clone -b dogspray https://github.com/dasvid1996/sdk-zephyr.git C:/ncs/v2.7.0/zephyr
   ```

   These forks contain modifications to:
   - **sdk-nrf** (`subsys/dm/`): Increased DM timeslot overhead for reliable ranging on XIAO BLE, simplified timeslot collision check
   - **sdk-zephyr** (`boards/seeed/xiao_ble/`): Added I2S peripheral, remapped PWM0 to P1.14, disabled unused I2C1/SPI2

3. Both `spray_initiator` and `spray_reflector` are git worktrees in this folder

## Environment Setup

Before building from the command line, set these environment variables:

```bash
export ZEPHYR_BASE="C:/ncs/v2.7.0/zephyr"
export ZEPHYR_SDK_INSTALL_DIR="C:/ncs/toolchains/ce3b5ff664/opt/zephyr-sdk"
```

The NCS-bundled Python (with `west` installed) is at:
```
C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe
```

> **Note:** The system Python does not have `west`. Always use the NCS-bundled Python shown above.

## Building

### spray_initiator

```bash
cd C:/Users/dasvi/Projects/DogSpray/Software/spray_initiator
"C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe" -m west build -b xiao_ble/nrf52840 -d build .
```

### spray_reflector

```bash
cd C:/Users/dasvi/Projects/DogSpray/Software/spray_reflector
"C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe" -m west build -b xiao_ble/nrf52840 -d build .
```

### Rebuilding (after code changes)

Once the build directory exists, just run:

```bash
"C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe" -m west build -d build
```

### Clean rebuild

```bash
"C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe" -m west build -d build -p
```

The `-p` (pristine) flag wipes the build directory and regenerates everything.

## Build Output

Output artifacts are in `<project>/build/zephyr/`:

| File | Purpose |
|------|---------|
| `zephyr.uf2` | Flash via UF2 bootloader (double-tap reset, drag & drop) |
| `zephyr.hex` | Flash via J-Link / nrfjprog |
| `zephyr.elf` | Debug symbol file |

## Flashing

### Via UF2 bootloader (no debugger needed)

1. Connect the XIAO BLE board via USB
2. Double-tap the reset button — a USB drive named `XIAO-SENSE` (or similar) appears
3. Copy `build/zephyr/zephyr.uf2` to the drive
4. The board reboots automatically with the new firmware

### Via west flash (requires J-Link)

```bash
"C:/ncs/toolchains/ce3b5ff664/opt/bin/python.exe" -m west flash -d build
```

## Target Board

Both projects target **Seeed XIAO BLE (nRF52840)**.

## Build Configuration Summary

| Setting | Value |
|---------|-------|
| Board | `xiao_ble/nrf52840` |
| SDK | NCS v2.7.0 (Zephyr 3.6.99) |
| Toolchain | Zephyr SDK 0.16.5 |
| NCS Toolchain | 2.6.20240605 |

## Build Results

| Project | FLASH | RAM | UF2 Size |
|---------|-------|-----|----------|
| spray_initiator | 263 KB / 788 KB (33%) | 75 KB / 256 KB (29%) | 526 KB |
| spray_reflector | 216 KB / 788 KB (27%) | 54 KB / 256 KB (21%) | 433 KB |
