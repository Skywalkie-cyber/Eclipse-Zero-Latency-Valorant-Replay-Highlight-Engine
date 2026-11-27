<div align="center">

<img src="src/assets/eclipse-banner-transparent.png" alt="Eclipse — Valorant Replay Engine" width="460" />

### Hardware-Accelerated, Zero-Latency Replay Buffer & Highlight Studio for VALORANT

[![Version](https://img.shields.io/badge/Version-0.1.3-7C3AED?style=for-the-badge)](latest.json)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#prerequisites--build)
[![Rust](https://img.shields.io/badge/Rust-Tauri%20v2-DEA584?style=for-the-badge&logo=rust&logoColor=black)](https://v2.tauri.app/)
[![SolidJS](https://img.shields.io/badge/SolidJS-TypeScript-2C4F7C?style=for-the-badge&logo=solid&logoColor=white)](https://www.solidjs.com/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Compliant-10B981?style=for-the-badge&logo=riotgames&logoColor=white)](#security--vanguard-compliance)

<p>
  <img src="src/assets/eclipse-icon-transparent.png" alt="Eclipse Icon" width="48" />
  &nbsp;&nbsp;&nbsp;
  <img src="src/assets/eclipse-wordmark-transparent.png" alt="Eclipse Wordmark" height="44" />
</p>

</div>

---

## Overview

**Eclipse** is a strictly local, Vanguard-compliant Windows desktop replay buffer and highlight studio engineered specifically for competitive **VALORANT**. Built with a native **Rust (Tauri v2)** capture engine and a frameless cyber-neon **SolidJS** UI, Eclipse captures directly from the GPU framebuffer via **Direct3D 11 DXGI Desktop Duplication**, encodes exclusively on dedicated GPU silicon (**NVENC / AMF / Intel QuickSync**), and spools to a circular NVMe disk ring buffer using **< 16 MB of RAM** in low-memory mode.

---

## Capture & Highlight Pipeline

```mermaid
flowchart LR
    Game["VALORANT GPU Framebuffer"] -->|Zero-Copy D3D11 DXGI| Encoder["Hardware MFT (NVENC / AMF / QSV)"]
    Audio["WASAPI Game + System + Mic"] --> Muxer["MP4 / AAC Sink Writer"]
    Encoder --> Muxer
    Muxer --> Spooler["Circular NVMe Ring Buffer (<16 MB RAM)"]
    Events["Hotkey F8 / Kill Medallion Detector / ShooterGame.log"] --> Manager["Recorder Manager"]
    Spooler --> Manager
    Manager --> Studio["SolidJS Highlight Studio (Trim / 9:16 Shorts / Montage)"]
    Manager --> Share["Discord Clipboard / Webhook / LAN Web Server (:4545)"]
```

---

## Key Features

### Zero-Copy Capture & Hardware Encoding
- **Direct3D 11 DXGI Capture (`capture.rs`, `encoder.rs`):** Zero CPU software-encoding overhead; supports **NVIDIA NVENC**, **AMD AMF**, and **Intel QuickSync** across Native, 720p, 1080p, 1440p, and 4K at `30 / 60 / 120 / 144 FPS` (`5,000–100,000 kbps` VBR).
- **Dual Recording Modes (`disk_spooler.rs`):** Instant Replay (`15s–120s` rolling buffer) and Full Match VOD recording with `faststart` MP4 muxing, configurable storage caps, and auto-retention cleanup.
- **Game-Only Focus Guard (`game_detect.rs`):** Automatically detects `VALORANT-Win64-Shipping.exe` and pauses capture whenever the game is minimized or tabbed out.
- **Multi-Channel WASAPI Audio (`audio.rs`):** Independent volume sliders for game audio, Windows system audio, and microphone input with push-to-talk and optional separate tracks.

### Smart Auto-Clipping & Combat Telemetry
- **Frame-Accurate Kill Medallion Detection (`kill_detect.rs`):** Scans the VALORANT kill medallion teal progress bar in saved clips for exact media-time kill markers, hardened against ability icons, buy menus, and scoreboards (v0.1.3).
- **Configurable Auto-Clip Triggers:** Trigger clips automatically on Kills, Headshots, Multikills, Deaths, and Spike events with customizable post-roll duration.
- **Post-Match Riot Sync (`match_sync.rs`, `riot_auth.rs`):** Reconciles clip timestamps (`*.timing.json`) with Riot match details to tag kills, deaths, headshots, clutches, rounds, and active Agent.
- **Vanguard-Safe Log Tailer (`game_events.rs`):** Non-invasively tails `%LOCALAPPDATA%\VALORANT\Saved\Logs\ShooterGame.log`.

### Highlight Studio, Overlay & Sharing
- **Interactive Timeline Reviewer (`TimelineReviewer.tsx`):** Thumbnail timeline scrubber, combat event bookmarks, lossless **Clip Trimming**, **Vertical 9:16 Short Export**, **Multi-Clip Montage Creator**, and inverted-clip repair.
- **Non-Intrusive In-Game HUD Overlay (`overlay.html`, `src/overlay.tsx`):** Transparent, click-through, always-on-top Tauri window (`WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW`) that slides in for 3 seconds with a subtle Web Audio harmonic chime (`audioChime.ts`).
- **One-Click Sharing & LAN Web Player (`web_server.rs`, `ShareModal.tsx`):** Copy MP4 straight to the Windows clipboard (`Ctrl+V` into Discord), post to Discord webhooks, export to Downloads, or stream over a built-in Tokio HTTP server on **port `4545`** (`eclipse-web-player.html`) with `anyone` / `restricted` access controls.

---

## Security & Vanguard Compliance

- **100% Riot Vanguard & ToS Compliant:** Zero memory reading/writing (`PROCESS_VM_READ`/`WRITE`) and zero DLL injection.
- **AEAD Credential Protection (`security.rs`):** AES-256-CTR + HMAC-SHA256 authenticated encryption and anti-interception guards for local Riot lockfile credentials and cached payloads.
- **Cryptographically Signed Auto-Updater (`updater.rs`):** Ed25519 Minisign-verified updates via `tauri-plugin-updater` checking GitHub Releases (`latest.json`).

---

## Reviewer Hotkeys

| Key | Action |
| :--- | :--- |
| `F8` *(configurable)* | Save Instant Replay clip globally |
| `Space` | Play / Pause video |
| `J` / `L` or `←` / `→` | Seek backward / forward |
| `[` / `]` | Set trim In / Out points |
| `F` | Toggle fullscreen |
| `M` | Mute / Unmute audio |

---

## Project Structure

```text
Eclipse/
├── index.html                      # Main desktop app entry
├── overlay.html                    # Transparent in-game HUD overlay entry
├── eclipse-web-player.html         # Built-in LAN clip sharing web player
├── latest.json                     # Tauri signed updater manifest (v0.1.3)
├── docs/                           # GitHub Pages landing site & branding assets
├── src/                            # SolidJS + TailwindCSS frontend
│   ├── App.tsx                     # Frameless shell, tabs & tray controls
│   ├── overlay.tsx                 # Click-through overlay renderer
│   ├── assets/                     # eclipse-banner/icon/wordmark PNGs
│   ├── utils/audioChime.ts         # Harmonic clip confirmation chime
│   └── components/                 # TimelineReviewer, SettingsPanel, ShareModal, UpdateModal, reviewer/*
└── src-tauri/                      # Rust Native Engine (Tauri v2)
    ├── Cargo.toml                  # Rust dependencies & Windows API crates
    ├── tauri.conf.json             # Dual-window config, updater pubkey & NSIS bundle
    └── src/
        ├── main.rs                 # Tray daemon & 30+ Tauri IPC commands
        ├── capture.rs / encoder.rs # Zero-copy D3D11 DXGI capture & Hardware MFT encoding
        ├── sink_writer.rs / mp4_muxer.rs
        ├── audio.rs                # WASAPI loopback & mic capture
        ├── disk_spooler.rs         # Circular NVMe ring buffer
        ├── recorder_manager.rs     # Clip saving, trimming, 9:16 shorts, montages
        ├── game_detect.rs / game_events.rs / kill_detect.rs / match_sync.rs
        ├── riot_auth.rs / security.rs / updater.rs / hotkey.rs / web_server.rs / config.rs
```

---

## Prerequisites & Build

### Prerequisites
- **Windows 10 / 11 (x64)** with DirectX 11 GPU (NVENC / AMF / QuickSync)
- **Node.js 18+** and **Rust 1.78+** (stable toolchain)
- **Visual Studio C++ Build Tools** (Windows 10/11 SDK)

### Development
```bash
npm install
npm run tauri dev
```

### Production Signed NSIS Build (PowerShell)
```powershell
$env:TAURI_SIGNING_PRIVATE_KEY = (Get-Content "src-tauri/eclipse-updater.key" -Raw).Trim()
npx tauri build --bundles nsis
```
Installer output: `src-tauri/target/release/bundle/nsis/Eclipse_0.1.3_x64-setup.exe`
