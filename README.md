# Super Bomberman 2 Recomp

<p align="center"><img src="docs/media/banner.svg" alt="Super Bomberman 2  Recomp" width="100%"></p>

<p align="center">
  <img alt="original: SNES" src="https://img.shields.io/badge/original-SNES-7664a7?style=flat-square">
  <img alt="published binaries: Windows x64" src="https://img.shields.io/badge/published%20binaries-Windows%20x64-0078D4?style=flat-square">
  <a href="https://github.com/RetroPortingToolKit/snesrecomp"><img alt="framework: SNESRecomp" src="https://img.shields.io/badge/framework-SNESRecomp-526d85?style=flat-square"></a>
  <a href="LICENSE"><img alt="project license: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/project%20license-PolyForm%20Noncommercial%201.0.0-506779?style=flat-square"></a>
  <img alt="status: Preview" src="https://img.shields.io/badge/status-Preview-b38a42?style=flat-square">
  <a href="https://github.com/Zaxaerith/SuperBomberman2Recomp/releases"><img alt="Published release (including previews)" src="https://img.shields.io/github/v/release/Zaxaerith/SuperBomberman2Recomp?style=flat-square&amp;include_prereleases"></a>
</p>
<p align="center"><a href="https://github.com/Zaxaerith/SuperBomberman2Recomp/releases">Downloads &amp; releases</a> · <a href="https://github.com/Zaxaerith/SuperBomberman2Recomp/issues">Issues</a> · <a href="LICENSE">License</a></p>
<p align="center">Unofficial project · Bring your own legally obtained ROM · See verified scope below</p>

---

A native Windows x64 recompilation of **Super Bomberman 2** (USA), built on [SNESRecomp](https://github.com/RetroPortingToolKit/snesrecomp) and [recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui).

> [!IMPORTANT]
> **Legal Notice & Disclaimer**: This project is an unofficial, noncommercial static recompilation intended for personal study, preservation, and experimentation. It is **not** endorsed by, affiliated with, or licensed by Hudson Soft, Konami, or Nintendo. No commercial ROM data, copyrighted assets, or ROM-derived C source code are included in this repository or in any release package. You must provide your own legally obtained ROM dump.

---

## Features

- **Ahead-of-Time (AOT) Recompilation**: 65816 machine code statically recompiled into native C / x64 machine code, running natively on Windows without standard CPU emulation overhead.
- **Story Mode (Normal Game)**: Complete single-player campaign featuring 5 distinct worlds, stage mechanics, destructible soft blocks, enemy behaviors, exit gates, boss battles, and full password resumption.
- **4-Player Battle Mode**: Classic 4-player competitive battle arena utilizing native SNES Multitap architecture on Console Port 2, featuring independent player inputs, item pickups, bomb kicking/throwing, blast propagation, player eliminations, victory tally, and round cycling.
- **recomp-ui Launcher**: Modern graphical launcher powered by Dear ImGui with ROM verification, display scaling (1x~10x, 4:3 aspect ratio, fullscreen), audio configuration, keyboard/gamepad mapping, and live settings.
- **Savestates & Rewind**:
  - **F7**: Visual save state browser and multi-slot management (`F1`~`F10` quick load, `Shift+F1`~`Shift+F10` quick save).
  - **F8**: Live circular buffer rewind (gamepad gesture: `Select + R3`).
  - Cold-boot state loading support.
- **Authentic Audio & Timing**: Cycle-accurate SNES APU / SPC700 emulation via beam-aligned driver at authentic SNES NTSC field rate (~60.0988 Hz) with WASAPI / SDL audio output.

---

## ROM Identity

The recompilation requires the original, unaltered North American retail release of Super Bomberman 2:

| Property | Value |
|---|---|
| **ROM File** | `Super Bomberman 2 (USA).sfc` |
| **Region** | USA (NTSC) |
| **ROM Size** | 1,048,576 bytes (1 MiB / 8 Mbit, 16 Banks) |
| **Cartridge Layout** | HiROM ($00-$1F / $80-$9F: $8000-$FFFF) |
| **Coprocessor** | None (pure 65816 + SPC700) |
| **Battery SRAM** | None (Original game utilizes a 4-character password system) |
| **CRC32** | `9C1F11E4` |
| **SHA-256** | `0A4B4A783A7FAF6ADA3E1326ECF85DE77E8C2A171659B42A78A1FAE43F806CA6` |

> [!NOTE]
> **Cartridge Architecture Note**: Both *Super Bomberman 1* and *Super Bomberman 2* are HiROM cartridges (SB1 is 512 KiB HiROM; SB2 is 1 MiB HiROM). Neither uses LoROM mapping.

---

## Running on Windows x64

### Launching the Game
- **GUI Launcher Mode**: Launch `SuperBomberman2SNESRecomp.exe` directly. The launcher displays a ROM file selector with real-time SHA-256 verification.
- **Cached ROM Launch**: Once a valid ROM is selected, its path is recorded in `rom.cfg`. Enabling **"Skip launcher on boot"** (`SkipLauncher = 1` in `config.ini`) boots directly into gameplay.
- **Command-Line Direct Boot**:
  ```powershell
  .\SuperBomberman2SNESRecomp.exe "path\to\Super Bomberman 2 (USA).sfc"
  ```
- **Force Launcher Override**: Pass `--launcher` to open the settings window even if `SkipLauncher = 1` is configured:
  ```powershell
  .\SuperBomberman2SNESRecomp.exe --launcher
  ```

---

## 4-Player Multitap Configuration

Super Bomberman 2 natively supports up to 4 simultaneous players via the SNES Multitap connected to **Controller Port 2**:

| Multitap Seat | Target Player | Default Source | Supported Devices |
|---|---|---|---|
| **Seat 0** | **Player 1 (White Bomberman)** | Keyboard / Gamepad 1 | Keyboard or XInput/DirectInput Gamepad |
| **Seat 1** | **Player 2 (Black Bomberman)** | Gamepad 2 / Keyboard | Gamepad (or secondary keyboard keys) |
| **Seat 2** | **Player 3 (Red Bomberman)** | Gamepad 3 / Keyboard | Gamepad (or keypad controls) |
| **Seat 3** | **Player 4 (Blue Bomberman)** | Gamepad 4 / Keyboard | Gamepad (or alternate keys) |
| **Seat 4** | *Disconnected* | None | Reserved for hardware compatibility |

Each player slot is independently configured in `config.ini` (`SourceP1`..`SourceP4`) and `keybinds.ini`. The GUI launcher allows assigning different controllers or keyboards to each seat without input crosstalk.

---

## Controls & Keybinds

### Default Keyboard Mapping

| Action | Player 1 | Player 2 | Player 3 | Player 4 |
|---|---|---|---|---|
| **D-Pad Up** | `Up Arrow` | `W` | `Keypad 8` | `I` |
| **D-Pad Down** | `Down Arrow` | `S` | `Keypad 5` | `K` |
| **D-Pad Left** | `Left Arrow` | `A` | `Keypad 4` | `J` |
| **D-Pad Right** | `Right Arrow` | `D` | `Keypad 6` | `L` |
| **B (Drop Bomb)** | `Z` | `J` | `Keypad 1` | `B` |
| **A (Detonate / Kick / Throw)**| `X` | `K` | `Keypad 2` | `N` |
| **Y (Special)** | `A` | `U` | `Keypad 4` | `G` |
| **X (Special)** | `S` | `I` | `Keypad 5` | `H` |
| **Start** | `Return` | `1` | `Keypad Enter` | `9` |
| **Select** | `Right Shift` | `2` | `Keypad +` | `0` |

### System Hotkeys

- **F7**: Open Save State Visual Menu
- **F8**: Rewind Gameplay
- **F1 ~ F10**: Quick Load Slot 1 ~ 10
- **Shift + F1 ~ Shift + F10**: Quick Save Slot 1 ~ 10
- **Alt + Enter**: Toggle Fullscreen
- **Ctrl + R**: Soft Reset
- **Shift + P**: Pause Gameplay
- **P**: Dimmed Pause
- **Keypad + / -**: Adjust Volume
- **F**: Toggle Performance / FPS Overlay

---

## Original Password System

The original cartridge uses a 4-character password system rather than battery-backed SRAM. The password menu can be accessed directly from the main menu:

- **World 2 Resumption**: `1111`
- **World 3 Resumption**: `2222`
- **World 4 Resumption**: `3333`
- **World 5 Resumption**: `5555`

---

## Building from Source

### Prerequisites

- 64-bit Windows (10 or 11)
- GCC with C11 and C++17 support (e.g. MinGW-w64 x86_64)
- CMake 3.20 or newer
- Ninja build system
- Python 3.10 or newer

### Framework Pin Baseline

- **snesrecomp**: `82b4acbf909095184cee32a20cf6f78557598234`
- **recomp-ui**: `eaf99cacd861707ca84726fe8a416785b2b0daf2`

### Build Instructions

```powershell
# 1. Clone repository and initialize submodules
git clone https://github.com/Zaxaerith/SuperBomberman2Recomp.git
cd SuperBomberman2Recomp
git submodule update --init --recursive

# 2. Place your valid Super Bomberman 2 (USA).sfc in the project root

# 3. Generate AOT C sources from ROM
bash tools/regen.sh --rom "Super Bomberman 2 (USA).sfc"

# 4. Configure with CMake
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release

# 5. Compile binary (using 2 parallel jobs)
ninja -C build -j2
```

The resulting executable will be located at `build/SuperBomberman2SNESRecomp.exe`.

---

## Known Limitations & Verification Status

- **Automated Verification (PASS)**: ROM hash verification, cold boot, Story 1-1 initialization, password recovery to Worlds 2 & 5, Battle mode 4P spawn and elimination lifecycle, savestates, rewind ring buffer, and launcher GUI.
- **Physical Gamepad Verification**: Multitap input routing and dual-gamepad physical testing have been confirmed; full simultaneous 4 physical gamepad validation is supported by design and open for user testing.
- **Story Mode Coverage**: Stage 1-1 progression, bomb mechanics, and world password jumps are verified; full campaign playthrough is open for user completion.

---

## Third-Party Licenses

- **SNESRecomp Framework**: [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)
- **recomp-ui & Dear ImGui**: MIT License
- **Simple DirectMedia Layer (SDL2)**: zlib License
- **Fonts & Typography**: SIL Open Font License 1.1 / CC BY-SA 4.0
- See [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) for full licensing terms and copyright notices.
