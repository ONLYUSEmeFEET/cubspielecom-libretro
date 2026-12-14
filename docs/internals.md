# Cub Spiele.Com Libretro Core: Technical Internals

This document covers the C99 module layout, Sharp SM8521 hardware model, LCD/audio DSP parameters, libretro interfaces, and unit test suite for `cubspielecom-libretro`.

## C99 Module Layout

- **`src/sm8521.c`:** Cycle-accurate Sharp SM8500/SM8521 CPU (full 256-opcode instruction set, datasheet ALU `FLAG_V`/`FLAG_S`, 16-bit `w(r)` indexed internal RAM addressing, `PS0`/`$001E` mirror sync), MMU, DMA blitter, timers, and `P3` bit 6 dual-cartridge slot isolation.
- **`src/lcd.c`:** `200x160` 2-bpp STN LCD renderer outputting `XRGB8888`. Supports calibrated olive-green (`#b9c48a`) plus 3 additional palettes, LCD Contrast Wheel, optional STN ghosting, tear-free VBlank column latching, and 16x16 hardware touch-cell overlays.
- **`src/audio.c`:** Cycle-accurate `SG0`/`SG1` 32-step wavetable, `SG2` 15-bit LFSR noise, `SGDA ($004E)` 8-bit DAC, and BIOS digitized clip mixer. Optional 28mm Game.Com enclosure DSP chain (`310 Hz HPF -> 1,350 Hz BPF / 1,220 Hz resonance -> soft clip -> 3,450 Hz LPF`) outputting 44,100 Hz stereo 16-bit PCM.
- **`src/zip_bios.c`:** Pure C99 ZIP loader parsing standard RetroArch/MAME (`internal.bin` 4 KB + `external.bin` 256 KB) and No-Intro (`[BIOS] Tiger Game.com (USA) (Internal/External).tgc`) archives from `system/` or `system/gamecom/`.
- **`src/libretro.c`:** Core Options V2 with legacy fallback, `RETRO_ENVIRONMENT_SET_MEMORY_MAPS`, `RETRO_MEMORY_SAVE_RAM` (8 KB NVRAM `.srm`), portable little-endian savestates, `RETRO_DEVICE_POINTER` with FIFO tap queue (`single_click`), right-stick virtual stylus, and `gamecom_dual_cart` subsystem (`RETRO_SUBSYSTEM_DUAL_CART`).

## Memory Map & Timing

- **VRAM:** 16 KB column-major 2-bpp (`$A000-$DFFF`).
- **NVRAM:** 8 KB battery-backed SRAM (`$E000-$FFFF`).
- **Frame Pacing:**
  - `60hz_realtime` (default): `81,920` SM8521 cycles and `735` PCM samples per frame at 60.0 Hz.
  - `native_74hz`: Native `4,915,200 / (320 * 207) = 74.20 Hz` for VRR/G-Sync displays.

## Automated Unit & ABI Tests

Runs without any BIOS or cartridge ROMs:

```bash
gcc -std=c99 -O2 -Iinclude -Isrc tests/unit_tests.c src/sm8521.c src/lcd.c src/audio.c src/zip_bios.c src/libretro.c -o unit_tests -lm && ./unit_tests
```
