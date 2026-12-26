# Arkanoid for KriSTer (AMD Kria KV260)

KV260 port of **Arkanoid** (`arkanoid`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Arcade
- **Status:** **CONVERTED + RTL CHECKED (pending Vivado .bit.bin + morning KV260 HDMI test)**
- **Live HDMI Output:** 48.000MHz PLL (0.000% err), ADC_BUS inout fixed
- **Test Media:** Pending morning KV260 HDMI test *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `900.000 MHz` (err `0.0000%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcade-Arkanoid_MiSTer](https://github.com/MiSTer-devel/Arcade-Arkanoid_MiSTer)
- **Upstream Commit:** `60913a349b81`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_arkanoid_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`arkanoid.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Arcade-Arkanoid_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `60913a349b81`:
   ```bash
   git clone https://github.com/MiSTer-devel/Arcade-Arkanoid_MiSTer.git Arcade-Arkanoid_KriSTer/upstream
   git -C Arcade-Arkanoid_KriSTer/upstream checkout 60913a349b81
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Arcade-Arkanoid_KriSTer/upstream"
   vivado -mode batch -source Arcade-Arkanoid_KriSTer/kv260/build_arkanoid_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/arkanoid.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Arcade-Arkanoid_MiSTer`.
