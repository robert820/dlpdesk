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

Download the latest release from [GitHub Releases](https://github.com/robert820/dlpdesk/releases/latest) (Updated: `2026-12-15`, Version: `v1.0.0`).

| File | Size | VirusTotal |
| --- | --- | --- |
| [DLPDesk-v1.0.0.exe](https://github.com/robert820/dlpdesk/releases/download/v1.0.0/DLPDesk-v1.0.0.exe) | `12.17 MB` | [View Report](https://www.virustotal.com/gui/file/fbe4f3e63ebd2b1298f6afa18c3ab8907c914c713d7717b66208db3ccc5958ab) |
| `dlpdesk-extension-chromium.zip` | `31,501` B | — |
| `dlpdesk-extension-firefox.zip` | `31,562` B | — |

<details>
<summary><strong>SHA-256 Checksums & Verification Command</strong></summary>

```text
DLPDesk-v1.0.0.exe: fbe4f3e63ebd2b1298f6afa18c3ab8907c914c713d7717b66208db3ccc5958ab
dlpdesk-extension-chromium.zip: 3C2AA597621A147E6A248D7A10B7732D34A70267B66CCC1D7600E23CC31FDB84
dlpdesk-extension-firefox.zip: 615F73E5E563A97C92C87FD5E11C9FB1D3D5885EB12E40CE8023B26E0644BCC4

certutil -hashfile DLPDesk-v1.0.0.exe SHA256
```

</details>

## Quick Start & Extensions

1. Double-click `DLPDesk-v1.0.0.exe` (portable single executable for 32/64-bit Windows 7–11) and click "One-click Install" on first launch to fetch core tools.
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
