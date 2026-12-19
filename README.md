<div align="center">

# 🎬 OmniClip Studio v1.0

**Automated AI Content Factory for YouTube Shorts, TikTok, Instagram Reels & Long-Form (16:9)**

Turn raw footage or ideas into viral videos on autopilot — complete with keyframe-based AI visual analysis, a built-in Critic Pass, neural voiceovers, dynamic animated captions, multi-platform SEO, and scheduled auto-publishing.

[![Download Win64](https://img.shields.io/badge/DOWNLOAD-WIN64_V1.0.0-00b4d8?style=for-the-badge)](https://github.com/OmniClipStudio/OmniClip-Studio/releases/latest/download/OmniClip_Studio_Release.zip)
[![Releases](https://img.shields.io/badge/ALL_RELEASES-GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OmniClipStudio/OmniClip-Studio/releases)
[![Free Trial](https://img.shields.io/badge/FREE_TRIAL-3_DAYS_VIA_TELEGRAM-24A1DE?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/OmniClipStudio_bot)

</div>

---

## ⚡ Key Features

- 🧠 **AI Frame-by-Frame Analysis (VLM):** Keyframe-based 8-frame scene scanning filters out `MENU_OR_HUD`, `EMPTY_OR_BLACK`, and ranking/transition cards (`#1–#10`) across universal niche presets (Universal, Gaming, Wildlife & Facts, Storytelling/History).
- 🛡️ **Built-in Critic Pass:** Fact-checks generated scripts against actual on-screen frames and runs targeted regeneration on mismatches before rendering.
- ☁️ **Cloud AI Free Tier & Fallback:** Works out of the box with a free **Google Gemini API** key, featuring automatic cooldown handling (`ReadTimeout` / `503` / `429`), model-to-model fallback, JSON validation, and optional **OpenRouter `:free`** backup.
- 🎞️ **Shorts (9:16) & Long-Form (16:9) Pipelines:** Strict duration control, pre-TTS word-budget filtering, consistent clip-wide framing (`crop` or `blur_bg` with no mid-clip jumps), beat-synced narration, and automatic opening-hook de-duplication on the final beat.
- 🎙️ **Neural Voiceover & BGM Rotation:** Built-in free **Edge-TTS** narration (plus optional custom Voice Studio / OpenAI TTS) with auto-ducking and automatic background music rotation when multiple tracks are placed in `assets/bgm/`.
- 💬 **Dynamic Word-by-Word Captions:** High-contrast, customizable animated subtitles and hook headlines rendered directly via FFmpeg (`libx264`).
- 📈 **Multi-Platform SEO & Trend Radar:** One-click titles, descriptions, timestamps, tags, and hashtags for YouTube, TikTok, and Instagram, plus a built-in Trend Radar & AI Channel Analyzer synced with your UI language (`EN` / `RU`).
- 🚀 **Multi-Account Auto-Publishing:** Built-in isolated browser engine (no external anti-detect software required) to schedule and publish directly to **YouTube**, **TikTok**, and **Instagram**.
- 📦 **Standalone Win64 Build (CPU-Only):** Zero Python, Node.js, local LLM, or GPU setup required — extract, activate your license key, and launch.

---

## 📸 Screenshots

| Trend Radar & Viral Analytics | Pipeline & Ready Clips |
| --- | --- |
| ![Trend Radar](docs/screenshots/01_trend_radar.png) | ![Ready Clips](docs/screenshots/02_pipeline_ready_clips.png) |

| AI Cartoon & Story Generator | System Settings |
| --- | --- |
| ![AI Cartoon](docs/screenshots/03_pipeline_ai_cartoon.png) | ![Settings](docs/screenshots/04_settings_general.png) |

<p align="center">
  <img src="docs/screenshots/05_settings_preview_ai.png" alt="Safe Zone Preview & AI Providers" width="480" />
</p>

---

## 🛠️ Quick Start (4 Steps)

1. **Download & Extract:** Grab the latest release archive ([`OmniClip_Studio_Release.zip`](https://github.com/OmniClipStudio/OmniClip-Studio/releases/latest/download/OmniClip_Studio_Release.zip)) and extract it to any folder (e.g., `C:\OmniClip_Studio`).
2. **Launch & Copy HWID:** Run `OmniClipStudio.exe` and copy your unique **HWID** (`CF-XXXX-XXXX-XXXX-XXXX`) from the activation window.
3. **Get Your Free 3-Day Trial:** Open [@OmniClipStudio_bot](https://t.me/OmniClipStudio_bot) in Telegram, tap **🎁 Try Free (3 Days)**, and paste your HWID — your license key will be generated and delivered instantly.
4. **Configure AI & Start Generating:** Add your free **Google Gemini API Key** (`AIza...`) in **Settings** (or optionally add an **OpenRouter `:free`** key — switch the active provider to **OpenRouter** before clicking **Test AI**), drop source MP4 files into `input/`, or use **Trend Radar**.

---

## 💻 System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **CPU / GPU:** Any modern x64 CPU (runs on CPU-only `libx264` — dedicated GPU not required)
- **RAM:** 8 GB minimum (16 GB recommended for 16:9 Long-Form rendering)
- **AI Provider:** Free **Google Gemini API** key (recommended) + optional **OpenRouter `:free`** backup key
- **Disk Space:** 2 GB free space for the app and rendered clips

---

## 🔐 Latest Release Checksum

- **File:** `OmniClip_Studio_Release.zip` (`292,887,616` bytes / `279.32 MiB`)
- **SHA-256:** `F725D7E255B93711FBB1DCA31B5ED9B9EB4C7E5735480BDF4035A578B094D3C1`

---

## 💬 Support & Updates

- **Telegram Bot (Trial & Licenses):** [@OmniClipStudio_bot](https://t.me/OmniClipStudio_bot)
- **Official Support:** Available directly inside the dashboard via the **Telegram support** button.
- **Releases & Changelog:** [GitHub Releases](https://github.com/OmniClipStudio/OmniClip-Studio/releases)

