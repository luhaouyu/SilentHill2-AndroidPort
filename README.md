# Silent Hill 2: Restless Dreams — Native Android ARM64 Port

Native Android (`arm64-v8a`, Vulkan 1.1+) static recompilation port of the original Xbox game ***Silent Hill 2: Restless Dreams*** (USA).

> **Disclaimer**: No commercial game assets or ISO files are distributed here. You must provide your own legally dumped `Silent Hill 2 - Restless Dreams.iso` (USA Original Xbox).
> Source code is currently closed-source during early development.

## Features (`v1.0.0-early`)
- **Native ARM64 + Vulkan 1.1+**: Runs natively on Android (Mali & Adreno GPUs) with 60 FPS and 90 FPS modes at true real-time speed.
- **Over-The-Shoulder (Free TPP) Camera & Classic Fixed Camera**:
  - Defaults to Free TPP over-the-shoulder camera with touch-swipe & right-stick look, wall-collision protection, smooth door/cutscene transitions, and optional custom FOV slider (`Default`, `40°–100°`).
  - Switchable live anytime in `SETTINGS → CONTROLS` back to Original Classic Fixed Camera.
- **Custom Minimalist UI & Touch Controls**:
  - Minimalist Black & Red in-game settings overlay (`PERFORMANCE`, `CONTROLS`, `AUDIO`, `SYSTEM`, `LOGS`) with touch & physical gamepad support.
  - Custom minimalist white + icon touch buttons (`Map`, `Run`, `Flashlight`, `Action`) with adjustable button opacity and layout editor.
- **Audio & FMV**: Full stereo audio, Criware ADX/Sofdec playback, and full-screen transition fades.

## Installation
1. Download **`SilentHill2-1.0.0-early.apk`** from [Releases](https://github.com/luhaouyu/SilentHill2-Port/releases).
2. Install the APK on your Android ARM64 device.
3. Place your legally dumped `Silent Hill 2 - Restless Dreams.iso` into `/storage/emulated/0/SilentHill2/`.
4. Launch the app and grant **All files access** permission when prompted.

## Bug Reports
Please include `/storage/emulated/0/SilentHill2/silenthill2.log` (and `logs/freeze_latest.log` or `logs/crash_latest.log` if present) along with your device model and GPU.
