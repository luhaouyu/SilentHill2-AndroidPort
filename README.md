# Silent Hill 2: Restless Dreams — Native Android ARM64 Port (50–60 FPS on Unisoc T7250)

![Platform](https://img.shields.io/badge/Platform-Android%20ARM64-3DDC84?style=flat-square&logo=android&logoColor=white)
![Graphics](https://img.shields.io/badge/Graphics-Vulkan%201.1%2B-AC162C?style=flat-square&logo=vulkan&logoColor=white)
![Framerate](https://img.shields.io/badge/FPS-50%E2%80%9360%20on%20Unisoc%20T7250%20%7C%20up%20to%2090%20FPS-DC2626?style=flat-square)
![Engine](https://img.shields.io/badge/Static%20Recompilation-No%20Emulator%2FJIT-2563EB?style=flat-square)
![Camera](https://img.shields.io/badge/Camera-Free%20TPP%20%2F%20Classic%20Fixed-18181B?style=flat-square)
![Release](https://img.shields.io/badge/Status-Early%20Release-F59E0B?style=flat-square)

> **Silent Hill 2 on Android, running natively — no x86 emulator, no JIT, no BIOS.** Stable **50–60 FPS on a budget Unisoc T7250 (Mali-G57, TECNO KN3)** at 100% render scale, and up to **90 FPS** on higher-end phones.

A **native Android (`arm64-v8a`) Vulkan 1.1+ static recompilation port** of the original Xbox release of ***Silent Hill 2: Restless Dreams*** (USA). The Xbox executable is statically recompiled directly into native ARM64 code with a custom mobile Vulkan renderer — so it runs as a regular Android app instead of translating x86 instructions on the fly.

Looking for **Silent Hill 2 Android**, **original Xbox port**, **native ARM64 static recompilation**, **Vulkan 1.1**, **Mali-G57 / Unisoc T7250 60 FPS**, or **no-emulator Xbox gaming**? You're in the right place.

<!--
  DEMO PLACEHOLDER: drop a 10–20s gameplay clip + 2 screenshots here to boost conversions, e.g.
  ![Gameplay on Unisoc T7250](docs/demo-t7250.gif)
  See CONTRIBUTING / Docs section before committing large media (keep GIF < 10 MB).
-->

> **Disclaimer**: No copyrighted game files, ISOs, or recompiled binaries are distributed here. You must supply your own legally dumped original Xbox **`Silent Hill 2 - Restless Dreams.iso` (USA)**.
> Source code is kept closed-source during early development.

---

## Quick Start (TL;DR)

1. Download the latest APK from [**Releases**](https://github.com/luhaouyu/SilentHill2-Port/releases).
2. Put your own legally dumped USA ISO at `/storage/emulated/0/SilentHill2/Silent Hill 2 - Restless Dreams.iso`.
3. Launch, grant **All files access**, and play. Full steps below.

---

## Download

Get the latest APK from the [**Releases**](https://github.com/luhaouyu/SilentHill2-Port/releases) page. Give the repo a **★ Star / Watch** if you want to be notified when new builds drop.

---

## Key Features

### Performance & Rendering
- **Native ARM64 Static Recompilation** — Zero x86 dynamic translation overhead.
- **30 / 60 / 90 FPS & Unlimited Modes** — Unlocks the original 30 FPS cap while keeping game physics, animations, and cutscenes at exact **100% real-time speed** (no fast-forward at 60/90 FPS), with 90Hz/120Hz display refresh rate support.
- **Vulkan 1.1+ Mobile TBDR Optimizations (Mali & Adreno)**:
  - Pre-pass dedicated texture upload command buffer (eliminates mid-frame render-pass breaks and tile flushes when entering new rooms/buildings).
  - Triple-buffered render queue pipelining & nanosecond-synced VBlank pacing to minimize micro-stutters.
  - Persistent per-frame descriptor sets, 256-slot vertex/index buffer caching, 24 MB staging ring with overflow buffers, and asynchronous SPIR-V / Vulkan pipeline disk caching.
  - Fast internal-storage routing for Xbox scratch cache partitions (`X:/Y:/Z:`) for faster building transitions while keeping save games safely on external storage.
  - Full-screen room/door transition fades, volumetric fog support, and hardware-safe YUY2 FMV cutscene decoding.
- **Resolution Scaling & Aspect Ratio** — Adjustable render scale (`50%–250%`), Original `4:3`, Widescreen `16:9`, and Fullscreen Stretch.

### Camera & FOV
- **Default Over-The-Shoulder (Free TPP) Camera**:
  - Enabled by default on fresh installs, and switchable live anytime in `SETTINGS → CONTROLS` between **Free TPP** and **Classic (Fixed)**.
  - Smooth touch-swipe (right side of screen) and right-stick camera look with natural body steering, plus `L2` to smoothly re-center behind James.
  - Full **5-layer collision wall/fence/gate raycasting** + lateral near-plane guard to prevent wall clipping in narrow hallways and tight rooms.
  - Constant TPP lens framing (no sudden zoom-in/zoom-out across hallway camera zones) and smooth ease-in transitions returning from door checks, item pickups, and cutscenes.
  - Automatically yields back to original cinematic angles during cutscenes, maps, and examine screens.
- **Custom Field of View (FOV)** — Live FOV slider (`Default`, `40°–100°`) working in both Free TPP and Classic Fixed camera modes.

### Controls & UI
- **Minimalist Black & Red Settings Overlay** — In-game pause/settings menu with 5 tabs (`PERFORMANCE`, `CONTROLS`, `AUDIO`, `SYSTEM`, `LOGS`), fully navigable by touch or physical controller.
- **Custom Minimalist Touch Controls**:
  - White ink-icon action buttons tailored for Silent Hill 2:
    - **`Y`** — Map
    - **`X`** — Run
    - **`B`** — Flashlight
    - **`A`** — Action / Examine
  - Switchable between **SH2 Icons** and **Clean Letters**, adjustable **Button Opacity (`< >`)**, and a built-in **Touch Layout Editor** (drag & resize).
- **Physical Gamepad Support** — Full Bluetooth / USB controller support (Xbox, PlayStation, generic Android HID gamepads).
- **Audio & Saves** — Multi-core safe Criware ADX/Sofdec audio & FMV playback, plus full native Xbox save-game support.

---

## Tested Devices & Performance

Performance varies depending on environment (open foggy streets, indoor apartments, heavy lighting/shadows, render scale):

| Device / Chipset | GPU | Render Scale | Typical FPS | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Unisoc T7250** (TECNO KN3) | **Mali-G57** | 100% | **50 – 60 FPS** (up to 60 FPS) | Smooth indoors & outdoors depending on environment |
| **MediaTek Helio G99** (MT6789) | **Mali-G57 MC2** | 100% | **55 – 60 FPS** (up to 60 FPS) | Near-locked 60 FPS across streets & Wood Side Apartments |
| **Snapdragon 439** | **Adreno 505** (Vulkan 1.1) | 50% – 75% | **30 – 45 FPS** | Playable with 30 FPS cap / lower render scale |
| **Mid-Range / Flagship** (Snapdragon 7xx/8xx, Dimensity) | **Adreno 6xx/7xx / Mali-G7x+** | 100% – 200% | **60 – 90 FPS** | Supports 90 FPS mode on 90Hz/120Hz screens |

> **Tip for low-end / budget GPUs**: If you experience drops in heavy areas, lower **Render Scale** to `75%` or enable **30 FPS** cap in `SETTINGS → PERFORMANCE`.

---

## Installation

1. Download the latest **`SilentHill2-*.apk`** from [**Releases**](https://github.com/luhaouyu/SilentHill2-Port/releases) and install it.
2. Dump your own copy of ***Silent Hill 2: Restless Dreams*** (USA, Original Xbox) as an XISO (`.iso`).
3. Create the folder `/storage/emulated/0/SilentHill2/` and place your ISO inside:
   ```text
   /storage/emulated/0/SilentHill2/Silent Hill 2 - Restless Dreams.iso
   ```
4. Launch the app and grant **All files access** permission when prompted.

### Save Data & Updates
- Your save games are stored safely on external storage at:
  ```text
  /storage/emulated/0/SilentHill2/hdd/E/
  ```
- Updating or reinstalling the APK **will not delete your save files**.

---

## Controls Quick Reference

| Action | Touch Button | Gamepad |
| :--- | :--- | :--- |
| Move | Left Virtual Stick / D-Pad | Left Stick / D-Pad |
| Look / Aim Camera *(Free TPP)* | Swipe right side of screen | Right Stick |
| Re-Center Camera / Search View | `L2` | `LT` / `L2` |
| Action / Examine / Attack | `A` *(Hand Icon)* | `A` / `Cross` |
| Run / Cancel | `X` *(Boot Icon)* | `X` / `Square` |
| Flashlight On / Off | `B` *(Flashlight Icon)* | `B` / `Circle` |
| Map | `Y` *(Map Icon)* | `Y` / `Triangle` |
| Ready Weapon (Aim) | `R2` | `RT` / `R2` |
| Strafe Left / Right | `L1` / `R1` | `LB` / `RB` |
| In-Game Settings Menu | Center Gear Button | Menu / Back + Start |

---

## Bug Reports & Feedback

This is an **Early Release** — if you encounter any crash, freeze, graphical glitch, or performance issue, please open an [Issue](https://github.com/luhaouyu/SilentHill2-Port/issues) and include:
1. Your **device model**, **SoC/GPU**, and **Android version**.
2. The **APK version** you tested (e.g. `v1.0.3-early`).
3. Diagnostic log files from your phone:
   - `/storage/emulated/0/SilentHill2/silenthill2.log`
   - `/storage/emulated/0/SilentHill2/logs/crash_latest.log` or `freeze_latest.log` *(if present)*
4. Screenshots or a short screen recording if it is a visual/camera bug.

---

## Community & Device Reports

- **Discussions**: share your FPS numbers, screenshots, and settings in [GitHub Discussions](https://github.com/luhaouyu/SilentHill2-Port/discussions).
- **Found a bug?** Open an [Issue](https://github.com/luhaouyu/SilentHill2-Port/issues) with the logs listed above.
- **Testing on a new chipset?** Post your **device / SoC / Android version / render scale / average FPS** in Discussions — it goes straight into the compatibility table above.

## FAQ

**Is this an emulator?** No. It is a static recompilation of the original Xbox XBE into native ARM64 C++/machine code — no x86 emulator layer, no dynamic JIT at runtime, no BIOS required.

**Do I need an ISO? Where do I get one?** Yes, you must dump your own legally owned original Xbox USA disc as an XISO (`.iso`). No game files are included or linked here.

**Why 50–60 FPS on the Unisoc T7250?** The native ARM64 recompile removes x86 translation overhead, and the Vulkan 1.1+ TBDR path avoids mid-frame tile flushes with cached pipelines and staging buffers. If your device is slower, set **Render Scale** to `75%` or enable the **30 FPS** cap in `SETTINGS → PERFORMANCE`.

**Will updating the APK erase my saves?** No — saves live in `/storage/emulated/0/SilentHill2/hdd/E/` and are untouched by updates.

## More Native Android Ports

| Port | Platform | Link |
| :--- | :--- | :--- |
| **Bloody Roar: Extreme** | Original Xbox | [BloodyRoarExtreme-Port](https://github.com/luhaouyu/BloodyRoarExtreme-Port) |
| **Beat Down: Fists of Vengeance** | Original Xbox | [BeatDown-Port](https://github.com/luhaouyu/BeatDown-Port) |
| **NBA Street V3** | Original Xbox | [NBAStreetV3-Port](https://github.com/luhaouyu/NBAStreetV3-Port) |
| **Jet Set Radio Future** | Original Xbox | [JSRF-Port](https://github.com/luhaouyu/JSRF-Port) |
| **Gods Eater Burst** | PSP | [GodsEaterBurst-Port](https://github.com/luhaouyu/GodsEaterBurst-Port) |
| **The Simpsons: Road Rage** | Original Xbox | [RoadRage-Android](https://github.com/luhaouyu/RoadRage-Android) |
| **Resident Evil 4 Wii Edition** | Wii | [RE4Wii-Android](https://github.com/luhaouyu/RE4Wii-Android) |

---

## Credits & Acknowledgements
- ***Silent Hill 2: Restless Dreams*** © Konami / Team Silent.
- Inspired by static Xbox recompilation tooling ([XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp)).
