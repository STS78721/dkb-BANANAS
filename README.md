<div align="center">

<img src="runtime/dkb.png" width="128" alt="SteelTemple Donkey Kong Bananza icon">

# 🍌 SteelTemple Donkey Kong Bananza

### Donkey Kong Bananza, running natively on Windows PC

*A 100% Pure-Rust static recompilation of the Nintendo Switch 2 game, not an emulator.*

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-requirements)
[![Toolchain](https://img.shields.io/badge/toolchain-Pure%20Rust%200.3.0-CE422B?style=for-the-badge&logo=rust&logoColor=white)](#-under-the-hood)
[![Vulkan](https://img.shields.io/badge/Vulkan-1.3-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](#-under-the-hood)
[![Game version](https://img.shields.io/badge/game-1.0.0-FFD426?style=for-the-badge&labelColor=0E0A12)](#-quick-start)
[![Release](https://img.shields.io/badge/release-0.3.0-EC2E34?style=for-the-badge&labelColor=0E0A12)](https://github.com/STS78721/dkb-BANANAS/releases/tag/0.3.0)
[![License](https://img.shields.io/badge/license-GPL--3.0%2B-blue?style=for-the-badge)](#-credits--licence)

**[Quick start](#-quick-start)** · **[Upgrading](#-upgrading-from-alpha-1g-or-earlier)** · **[Features](#-highlights)** · **[Status](#-status-030)** · **[How it works](#-under-the-hood)** · **[Changelog](CHANGELOG.md)** · **[Credits](#-credits--licence)**

</div>

---

> [!IMPORTANT]
> **No copyrighted game files are included.** You need your own legally obtained copy of **Donkey Kong Bananza (1.0.0)** (a `.nup` container or `ExeFS` and `RomFS` dump folders) dumped from your own Nintendo Switch 2 console. No Nintendo binaries, ROMs, game assets, or cryptographic keys are distributed with this repository or its releases.

> [!NOTE]
> **Clean Zero-Config Defaults:** Fresh installs always start on a safe, hardware-agnostic baseline (`1920x1080` windowed, Original internal resolution, Bananza Gold & Obsidian `F1` menu, upscaling Off, Frame Generation Off, Reflex Off, `60 FPS` cap, Auto system language, Auto Vulkan GPU). Adjust resolution up to native `4K (2160p)`, upscaling, frame generation, themes, and controls anytime in **DKBLauncher** or in-game (`F1`).

## ✨ Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🦀 100% Pure-Rust Recompilation & SM86 Shader Compiler
Zero Python runtime, zero `.NET` / C# shader translator. All 180,032 ARM64 functions across `main` and `sdk` are statically lifted by **`st-recomp`** in ~1.1 s, and Switch 2 Ampere (`SM86`) shaders compile natively to Vulkan 1.3 SPIR-V via **`st-sm86-spirv`** for dramatically faster load and shader translation times.

### 🖼️ Native 720p–4K Rendering, DLSS / FSR / SMRS & Low Latency
Run at native **1080p**, **1440p**, or **4K (2160p)** with Graphics Pipeline Libraries, passthrough geometry shaders for full destructible voxel terrain, optional **NVIDIA DLSS**, **AMD FSR**, **Nodix SMRS**, Frame Generation, and **NVIDIA Reflex** (`VK_NV_low_latency2`) / **AMD Anti-Lag 2**.

### 🕹️ PlayStation 5 DualSense & Full Controller Support
Supports **PS5 DualSense** (native USB & Bluetooth haptics and adaptive triggers), **Xbox Series X|S**, **Nintendo Switch / Switch 2 Pro**, and keyboard/mouse out of the box, with selectable button prompt layouts and all **15 official game languages** (`Auto` + `en-US`, `en-GB`, `ja`, `fr`, `fr-CA`, `de`, `it`, `es`, `es-419`, `nl`, `pt-BR`, `ru`, `ko`, `zh-Hans`, `zh-Hant`).

</td>
<td width="50%" valign="top">

### 💎 Bananza Themed F1 Settings Menu & Theme Switcher
Press **F1** or **Esc** (or **Select + Start** on a controller) for the redesigned sidebar settings overlay featuring the **Bananza (Gold & Obsidian)** Banandium Crystal theme by default, with live switching between **Light (White)**, **Dark (Black)**, **Emerald Forest**, **Cosmic Space**, **Tactical Navy**, and **Championship Turf** palettes plus a live telemetry HUD (`F10`).

### 🖥️ Native Setup Wizard, DKBLauncher & 1-Click Updates
Install cleanly with **`SteelTemple-DKB-0.3.0-Full-Setup-Wizard.exe`** or the portable archive. **DKBLauncher** verifies your `1.0.0` `.nup` or `ExeFS`/`RomFS` dump, packs RomFS, lifts and compiles `dkb.exe` locally with bundled LLVM & Ninja, pre-warms shaders, and checks GitHub Releases for 1-click updates.

### 🛡️ Hardware-Agnostic & Upgrade-Safe
No developer `.ini` settings, personal GPU pins, or stale caches are ever shipped. Upgrading automatically syncs the Pure-Rust `ns2_xlate` shader compiler, clears stale pipeline caches, and preserves your saves (`profile/`), `dkb.ini`, dumps, and mods.

</td>
</tr>
</table>

## 📊 Status (`0.3.0`)

| Area | State |
|---|---|
| Boot, title screen, menus & cutscenes | ✅ Working |
| 3D destructible terrain, lighting & gameplay | ✅ Playable (60+ FPS capable) |
| Pure-Rust `st-sm86-spirv` SM86 shader pipeline | ✅ Working (zero validation errors) |
| Native internal resolution (`1080p` – `2160p` 4K) | ✅ Working |
| Bananza F1 menu & 7 selectable themes (incl. Light & Dark) | ✅ Working |
| DualSense, Xbox & Switch Pro controllers, audio & saves | ✅ Working |
| All 15 localized languages (including `pt-BR`) | ✅ Working |
| Online play | ❌ Not supported, by design |

## 🚀 Quick start

**1. Install SteelTemple DKB `0.3.0`**

Download **`0.3.0`** from the **[Releases page](https://github.com/STS78721/dkb-BANANAS/releases/tag/0.3.0)**:
- Run **`SteelTemple-DKB-0.3.0-Full-Setup-Wizard.exe`** (no administrator rights required), or extract **`SteelTemple-DKB-0.3.0-Portable-StandAlone.zip`**.

**2. Build `dkb.exe` from your Donkey Kong Bananza 1.0.0 dump**

Open **DKBLauncher** → **Setup & Build**, select your **`.nup`** container or dump folder containing **`exefs/`** and **`romfs/`**, and click **RUN SETUP & BUILD GAME**.
DKBLauncher verifies all `1.0.0` ExeFS SHA-256 hashes, packs RomFS, lifts `main` and `sdk` via `st-recomp`, and links `dkb.exe` locally using the bundled LLVM & Ninja toolchain.

**3. Play:** click **PLAY DONKEY KONG BANANZA** (or run `dkb.exe`).

## 🔄 Upgrading from Alpha-1g or Earlier

1. Run **`SteelTemple-DKB-0.3.0-Full-Setup-Wizard.exe`** pointed at your existing Donkey Kong Bananza folder (or extract **`SteelTemple-DKB-0.3.0-Update.zip`** over it).
2. Your existing saves (`profile/`), custom `dkb.ini`, `exefs/`, `romfs/` (including existing `romfs/romfs.bin` + `romfs-index.bin`), and `mods/` are **preserved untouched**. Legacy `dkb_xlate.exe` and stale caches are cleaned automatically.
3. Open **`DKBLauncher.exe`** and click **`UPDATE & RELINK v0.3.0`** to relink `dkb.exe` with the new Bananza F1 menu and Pure-Rust `0.3.0` runtime — no need to re-dump or re-pack RomFS.
4. From `0.3.0` onward, click **Check Updates** directly inside **DKBLauncher** for 1-click updates.

## 🖥️ Requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
| CPU | x86-64 with AVX2 | 8 cores or more |
| GPU | Vulkan 1.3, 6 GB VRAM | NVIDIA RTX 30/40/50, AMD RX 6000/7000/9000, or Intel Arc (8+ GB VRAM) |
| RAM | 16 GB | 32 GB |
| Disk | ~15 GB free during setup | NVMe SSD |

## ⚙️ Controls & Settings

| Action | Controller Shortcut | Keyboard Shortcut |
|---|---|---|
| Open / Close F1 Settings Menu | **Select + Start** (`Share + Options` / `View + Menu`) | **`F1`** or **`Esc`** |
| Cycle Performance Overlay | **L3 + R3** | **`F10`** |
| Toggle Fullscreen / Windowed | — | **`F11`** or **`Alt + Enter`** |

Settings save cleanly to `dkb.ini` next to `dkb.exe` and synchronize with **DKBLauncher**. Any option can also be overridden with `DKB_` / `TOTK_` environment variables.

## 🔧 Under the hood

```mermaid
flowchart LR
    A["Your 1.0.0 dump<br/>.nup or ExeFS + RomFS"] --> B["st-recomp (Pure Rust)<br/>SHA-256 verify + ARM64 → C lifter"]
    B --> C["Generated C<br/>main + sdk (180,032 fns)"]
    C --> D["Bundled LLVM Clang + Ninja<br/>links locally on your PC"]
    E["runtime/<br/>NVN 2 on Vulkan 1.3,<br/>Horizon OS, Bananza F1 menu"] --> F["dkb.exe 🍌"]
    D --> F
    A --> G["st-recomp pack-romfs<br/>16-byte aligned RomFS"] --> F
    H["st-sm86-spirv (Pure Rust)<br/>Ampere SM86 → Vulkan 1.3 SPIR-V"] --> F
```

- **CPU:** `main` and `sdk` (180,032 ARM64 functions) are statically lifted to portable C by **`st-recomp`** with guard patch and setjmp/longjmp support; [`runtime/`](runtime/) provides the Horizon OS kernel, virtual memory, audio, DualSense/SDL3 HID input, and the themed `F1` settings overlay.
- **GPU:** Switch 2 NVN 2 commands execute on **Vulkan 1.3** with Graphics Pipeline Libraries, native passthrough geometry stages, and **`st-sm86-spirv`** (Pure-Rust Ampere SM86 → SPIR-V compiler) for fast, low-overhead shader translation.
- **Launcher & Packaging:** **`DKBLauncher.exe`** (native Rust / egui) and the native MSVC SDL3/ImGui Setup Wizard ship with zero Python and zero `.NET` dependencies.

## 🙏 Credits & licence

Part of the SteelTemple recomp family alongside **[SkywardTears](https://github.com/STS78721/SkywardTears)**, **[WildWinds](https://github.com/STS78721/WildWinds)**, **[MKW-THWOMP](https://github.com/STS78721/MKW-THWOMP)**, **[YATMB](https://github.com/STS78721/YATMB)**, **[MTF-ShadowRacket](https://github.com/STS78721/MTF-ShadowRacket)**, **[SlowSeparation](https://github.com/STS78721/SlowSeparation)**, **[OOT-MASTERSWORD](https://github.com/STS78721/OOT-MASTERSWORD)**, **[ORBIT](https://github.com/STS78721/ORBIT)**, **[SUNHOUND](https://github.com/STS78721/SUNHOUND)**, **[SMBWONDERBLOOM](https://github.com/STS78721/SMBWONDERBLOOM)**, **[BYEGUIDE](https://github.com/STS78721/BYEGUIDE)**, **[SteelTempleSanctum](https://github.com/STS78721/SteelTempleSanctum)**, and **[totk-pc-recomp-SteelTempleBuild](https://github.com/STS78721/totk-pc-recomp-SteelTempleBuild)**. Built on **SteelTemple-RS** (`st-recomp`, `st-sm86-spirv`, `st-launcher`), **SDL3**, **Dear ImGui**, **Vulkan Memory Allocator (VMA)**, **libopus**, **libvpx**, **dav1d**, **zstd**, **FidelityFX FSR**, and optional vendor SDK support for NVIDIA DLSS / Reflex and Intel XeSS.

Licensed under the **GNU GPL v3 or later** (see [`LICENSE`](LICENSE)); permissive and third-party notices are preserved in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

<div align="center">

<sub>Donkey Kong Bananza is a trademark of Nintendo. This is an unofficial non-commercial fan research project, not affiliated with or endorsed by Nintendo. Please support the official release.</sub>

</div>
