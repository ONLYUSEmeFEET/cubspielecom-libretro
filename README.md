# Cub Spiele.Com Libretro Core

A pure C99 libretro core for the 1997 Tiger Game.Com handheld console, ported from [Cub Spiele.Com](https://github.com/ONLYUSEmeFEET/Cub-Spiele.Com) with zero external dependencies. Load it in RetroArch to play single or dual Game.Com cartridges with calibrated LCD palettes, 28mm speaker audio, and touchscreen or right-stick stylus controls.

*AI Disclosure: Developed with AI assistance from Gemini 4 (Gemini 4 Neon) in Google Antigravity.*

<p align="center">
  <img src="docs/screenshots/hero_olive_gameplay.png" alt="Cub Spiele.Com Libretro Core Olive Green Gameplay">
</p>

## Screenshots

| Game.Com OS Menu (13x10 Touch Grid) | High Contrast Mode (Cell Highlight) |
| :---: | :---: |
| ![Game.Com OS Menu with Touch Grid](docs/screenshots/bios_menu_grid.png) | ![High Contrast BIOS Menu](docs/screenshots/bios_high_contrast.png) |

| Pocket Monochrome (Castlevania Prototype) | Classic Grayscale (Sonic Jam) |
| :---: | :---: |
| ![Pocket Monochrome Castlevania](docs/screenshots/castlevania_pocket.png) | ![Classic Grayscale Sonic Jam](docs/screenshots/sonic_grayscale.png) |

## What's Included

- **Cycle-Accurate Emulation:** Runs the full Game.Com CPU, memory mapper, blitter, timers, and battery-backed saves with portable savestates and no-game BIOS boot.
- **Calibrated LCD Display Options:** Choose between Calibrated Olive Green, Classic Grayscale, Pocket Monochrome, and High Contrast palettes. Adjust the LCD Contrast Wheel, STN LCD Ghosting, and Tear-Free V-Sync Latch in Core Options.
- **Authentic 28mm Speaker Audio:** Emulates the handheld's wavetable, noise, and voice audio with an optional filter modeling the original 28mm internal speaker enclosure.
- **Touchscreen and Virtual Stylus:** Play touchscreen menus and games with a mouse, touchscreen, or your controller's Right Analog Stick (`R2` or `R3` to tap). Optional touch grid and active-cell overlays make aiming easy.
- **Dual-Cartridge Subsystem:** Insert two Game.Com cartridges at once in RetroArch and switch between them from the BIOS menu.
- **Automatic `gamecom.zip` BIOS Loading:** Detects standard RetroArch, MAME, and No-Intro `gamecom.zip` archives or loose BIOS files automatically.

## How to Play

*Note: No BIOS or game cartridge files are included in this repository. Supply your own legally owned Tiger Game.Com BIOS and cartridge dumps (`.tgc`, `.bin`, or `.rom`).*

1. Place `gamecom.zip` (containing internal and external BIOS files) or loose `internal.bin` and `external.bin` inside RetroArch's `system/` or `system/gamecom/` folder.
2. Copy the compiled `cubspielecom_libretro` core and `cubspielecom_libretro.info` into your RetroArch `cores/` and `info/` folders.
3. Load any `.tgc`, `.bin`, or `.rom` Game.Com cartridge (or boot the core with no content to open the built-in BIOS OS and Solitaire).
4. For two cartridges at once, go to **Main Menu -> Load Core -> Cub Spiele.Com -> Subsystems -> Load Dual Cartridge (Slot 1 + Slot 2)**.

## Controls

| Game.Com Input | RetroPad / Device |
| :--- | :--- |
| D-Pad | D-Pad |
| A / B / C / D | `B` / `A` / `Y` / `X` |
| Menu / Pause / Sound | `Select` / `Start` / `L` |
| Touchscreen (13x10 Grid) | Mouse, Touchscreen, or Right Stick + `R2`/`R3` |

## Core Options

- **Display & LCD:** `LCD Color Palette`, `LCD Contrast Wheel`, `STN LCD Ghosting`
- **Touch & Stylus:** `Touch Grid & Cursor Overlay`, `Touch Cursor Auto-Hide`, `Stylus Click Mode`, `Right Stick Virtual Stylus`
- **System & Audio:** `Fast Boot (Skip 3D Globe)`, `28mm Internal Speaker Filter`, `Tear-Free V-Sync Latch`, `Frame Pacing` (`60 Hz Real-Time` default or `Native 74.20 Hz` for VRR displays)

## Building from Source

Requires a C99 compiler (`gcc`, `clang`, or MinGW) and `make` or `cmake`.

```bash
# Shared library (Linux / macOS / Windows MinGW)
make -f Makefile.libretro

# Static library (iOS / Switch / Vita / 3DS / Emscripten)
make -f Makefile.libretro STATIC_LINKING=1

# CMake
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
```

## Technical Details

For C99 module architecture, SM8521 memory maps, audio DSP filter specifications, libretro API interfaces, and unit test commands, read [`docs/internals.md`](docs/internals.md).

---

Created by [ONLYUSEmeFEET](https://github.com/ONLYUSEmeFEET) with AI assistance from Gemini 4 (Gemini 4 Neon) in Google Antigravity. Licensed under BSD-3-Clause ([LICENSE](LICENSE)), with attribution to the MAME SM8500 and Game.Com driver authors (Wilbert Pol, Robbbert, MAMEdev).
