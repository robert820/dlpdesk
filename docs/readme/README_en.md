<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI Tech | DLPDesk" width="300" />
</a>

# DLPDesk

Portable single-file Windows desktop video & audio downloader (powered by local yt-dlp and FFmpeg)

[繁體中文](../../README.md) · [简体中文](README_zh-CN.md) · **English**

[![Release](https://img.shields.io/github/v/release/robert820/dlpdesk?style=flat-square&label=Release)](https://github.com/robert820/dlpdesk/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square)](https://github.com/robert820/dlpdesk/releases/latest)
[![License](https://img.shields.io/badge/License-Closed--Source%20Freeware-4C1?style=flat-square)](../../LICENSE)

</div>

> [!NOTE]
> DLPDesk is Closed-Source Freeware. This repository hosts Releases and Issues only, without source code. `yt-dlp`, `FFmpeg`, `Deno`, and `QuickJS` are downloaded from official channels on first use and run locally. This tool is intended solely for offline backup of personally authorized content and does not bypass DRM-protected streams.

<p align="center">
  <img src="../assets/ui-main.png" alt="DLPDesk Main Window" width="720" />
</p>

## Key Features

- **Video & 6 Audio-Only Formats**: Up to 4K MP4/MKV (including video-only mode); audio-only supports `MP3 320K / M4A / FLAC / OPUS / OGG / WAV` with automatic cover art and metadata embedding (auto-skips cover art for WAV/WebM to prevent errors).
- **1,000+ Video & Social Platforms**: See the [yt-dlp supported sites list](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md); extracts URLs from share text, unwraps redirect links, supports Bilibili BV IDs and danmaku, prioritizes watermark-free streams, and provides plain-language DRM/login restriction notices.
- **Playlist & Multi-P Batch Selection**: Fast preview of up to 200 items with select all/none/invert, `01 - ` index prefix, and subfolder creation.
- **Advanced Download Toolbox (Collapsed by Default)**: Clipping by time range (with keyframe cut option), soft subtitle embedding, HTTP/SOCKS5 Proxy, rate limiting, custom local tools directory override, and up to 16-thread FFmpeg hardware acceleration (NVENC/QSV/AMF).
- **4-in-1 Website Cookie Management**: One-shot browser extension cookies (deleted after task), auto-read Firefox login state, `cookies.txt` import, and Bilibili QR login; all credentials stay local.
- **Browser Extensions (Chrome / Edge / Firefox)**: Vertically draggable floating button, one-click popup enqueue, and passive stream sniffing (`.m3u8` / `.mpd` / `.mp4`) for niche sites with ad and segment filtering.
- **Reliable Disk Output & Personalization**: Resume support, automatic retry on Windows Defender/OneDrive file locks, collision-safe naming, 4 accent themes, light/dark mode, and 3-language UI.

## Download & Verification

Download the latest release from [GitHub Releases](https://github.com/robert820/dlpdesk/releases/latest) (Updated: `2026-12-31`, Version: `v1.0.1`).

| File | Size | VirusTotal |
| --- | --- | --- |
| [DLPDesk-v1.0.1.exe](https://github.com/robert820/dlpdesk/releases/download/v1.0.1/DLPDesk-v1.0.1.exe) | `12.51 MB` (13,120,000 bytes) | [View Report](https://www.virustotal.com/gui/file/d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7) (1/69) |
| `dlpdesk-extension-chromium.zip` | `31,655` B | — |
| `dlpdesk-extension-firefox.zip` | `31,750` B | — |

<details>
<summary><strong>SHA-256 Checksums & Verification Command</strong></summary>

```text
DLPDesk-v1.0.1.exe: d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7
dlpdesk-extension-chromium.zip: 9EF6E491FCE90ABB0FC615575392ADEC39D93B7CF0A49C7D6E615A9259FDBE60
dlpdesk-extension-firefox.zip: 69CE9CECCE26FB1769493F2489EEC8BC944F535EBE2BB51B6A8172941740EE6C

certutil -hashfile DLPDesk-v1.0.1.exe SHA256
```

</details>

## v1.0.1 Changelog (2026-12-31)

- Completed the English and Simplified Chinese translations of the close confirmation dialog.
- Improved the shutdown path, fixing a "has stopped working" error seen on exit in Windows 8.1 testing.
- Fixed the title bar icon not appearing on some systems.
- Added a segmented download path for Bilibili DASH (experimental; falls back to yt-dlp when unavailable or failing).
- Browser extension: changed how button icons are built and updated the Firefox manifest.
- Upgrading: "Check for updates" notifies you and opens the download page; replace the old file with the new one. Your settings are kept.

## Quick Start & Extensions

1. Double-click `DLPDesk-v1.0.1.exe` (portable single executable for 32/64-bit Windows 7–11) and click "One-click Install" on first launch to fetch core tools.
2. Paste a video URL (share text and BV IDs supported), choose your format, and click "Download".
3. (Optional) Extract and load the corresponding browser extension zip, then paste the pairing code from DLPDesk Settings (Edge verified on Windows 11; Firefox build verified statically).

## System Requirements

| OS | Status | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | Supported | Automatically downloads 64-bit `yt-dlp` + FFmpeg + Deno |
| Windows 10 (32-bit) | Supported | Uses compatible 32-bit toolchain + QuickJS |
| Windows 8.1 / 8 | Supported | Uses compatible toolchain + QuickJS (requires UCRT KB2999226) |
| Windows 7 SP1 | Supported | Uses compatible toolchain + QuickJS (requires UCRT KB2999226) |

## FAQ

<details>
<summary><strong>What if Windows SmartScreen or VirusTotal shows a few false positives?</strong></summary>

> This app does not use a commercial EV code-signing certificate, so a few ML-based engines may flag it with low confidence. Please verify the SHA-256 hash and live VirusTotal report above, then click "More info" -> "Run anyway".

</details>

<details>
<summary><strong>How do I download videos requiring login, membership, or age verification?</strong></summary>

> Use "Website Cookies" in the top-right corner: one-shot browser extension cookies, auto-read Firefox login state, `cookies.txt` import, or Bilibili QR login. All credentials remain local.

</details>

<details>
<summary><strong>Recommended parallel downloads and fragments?</strong></summary>

> Keep parallel downloads <= 3 (1–2 for batch or logged-in tasks) and concurrent fragments at 4–8 to avoid rate-limiting.

</details>

<details>
<summary><strong>Does it support DRM-protected streams?</strong></summary>

> No. DLPDesk is for offline backup of personally authorized content only and does not bypass DRM.

</details>

## Support & Feedback

- Issues: [GitHub Issues](https://github.com/robert820/dlpdesk/issues) (attach the in-app "Details -> Copy Debug Report", which automatically redacts usernames and cookies)
- Official Page: [DLPDesk Overview (DEI 3C)](https://blog.dei3c.com/2026/12/dlpdesk.html)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
