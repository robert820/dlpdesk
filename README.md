<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | DLPDesk" width="300" />
</a>

# DLPDesk

單檔免安裝的 Windows 桌面影片與音訊下載器（搭配 yt-dlp 與 FFmpeg 本機獨立執行）

**繁體中文** · [简体中文](docs/readme/README_zh-CN.md) · [English](docs/readme/README_en.md)

[![Release](https://img.shields.io/github/v/release/robert820/dlpdesk?style=flat-square&label=Release)](https://github.com/robert820/dlpdesk/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square)](https://github.com/robert820/dlpdesk/releases/latest)
[![License](https://img.shields.io/badge/License-Closed--Source%20Freeware-4C1?style=flat-square)](LICENSE)

</div>

> [!NOTE]
> DLPDesk 為閉源免費軟體（Closed-Source Freeware），本倉庫僅提供 Releases 與 Issues，不含原始碼。`yt-dlp`、`FFmpeg`、`Deno`、`QuickJS` 皆於首次使用時自官方管道下載至本機獨立執行；本工具僅供個人合法授權內容之離線備份，不支援規避 DRM 加密保護串流。

<p align="center">
  <img src="docs/assets/ui-main.png" alt="DLPDesk 主視窗" width="720" />
</p>

## 主要功能

- **影片與 6 種純音訊格式**：支援最高 4K MP4／MKV（含僅畫面無音訊模式）；純音訊支援 `MP3 320K / M4A / FLAC / OPUS / OGG / WAV`，自動寫入封面與中繼資料（WAV／WebM 自動防錯略過封面）。
- **支援 1,000+ 主流影音與社群平台**：詳見 [yt-dlp 官方支援網站清單](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)；支援分享文案自動抽取網址、外鏈跳轉解包、B 站純 BV 號與彈幕、無水印串流優先，以及 DRM／登入限制白話提示。
- **播放清單與分 P 批次勾選**：快速預覽前 200 集，支援全選／取消全選／反選、`01 - ` 序號前綴與建立同名子資料夾。
- **進階下載工具箱（預設收合）**：提供片段剪輯下載（含精準切點）、內嵌軟字幕、HTTP／SOCKS5 Proxy、下載限速、本機工具目錄覆寫，以及最高 16 執行緒 FFmpeg 硬體加速（NVENC／QSV／AMF）。
- **四合一「網站 Cookie」管理**：支援瀏覽器擴充單次用完即焚、自動讀取 Firefox 登入狀態、`cookies.txt` 匯入與 B 站掃碼登入，所有憑證僅存本機絕不上傳。
- **瀏覽器擴充套件（Chrome／Edge／Firefox）**：支援可垂直拖曳懸浮鈕、Popup 全站一鍵送件，以及冷門站被動串流嗅探（`.m3u8` / `.mpd` / `.mp4`）並自動過濾廣告與無效切片。
- **穩定落盤與個人化介面**：支援斷點續傳、Windows Defender／OneDrive 鎖檔自動重試、同名檔案自動編號、4 色主題、深淺模式與三語系介面。

## 下載與驗證

請前往 [GitHub Releases](https://github.com/robert820/dlpdesk/releases/latest) 下載最新版本（更新日期：`2026-12-31`，版本：`v1.0.1`）。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [DLPDesk-v1.0.1.exe](https://github.com/robert820/dlpdesk/releases/download/v1.0.1/DLPDesk-v1.0.1.exe) | `12.51 MB` (13,120,000 bytes) | [查看報告](https://www.virustotal.com/gui/file/d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7)（1/69） |
| `dlpdesk-extension-chromium.zip` | `31,655` B | — |
| `dlpdesk-extension-firefox.zip` | `31,750` B | — |

<details>
<summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

```text
DLPDesk-v1.0.1.exe: d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7
dlpdesk-extension-chromium.zip: 9EF6E491FCE90ABB0FC615575392ADEC39D93B7CF0A49C7D6E615A9259FDBE60
dlpdesk-extension-firefox.zip: 69CE9CECCE26FB1769493F2489EEC8BC944F535EBE2BB51B6A8172941740EE6C

certutil -hashfile DLPDesk-v1.0.1.exe SHA256
```

</details>

## v1.0.1 更新紀錄（2026-12-31）

- 補齊英文與簡體中文介面的關閉確認視窗翻譯。
- 改善程式結束流程，修正測試中 Windows 8.1 退出時出現「已停止運作」的問題。
- 修正標題列小圖示在部分系統未顯示的問題。
- 新增 Bilibili DASH 分段下載路徑（實驗性，條件不符或失敗時自動退回 yt-dlp）。
- 瀏覽器擴充套件：調整按鈕圖示產生方式與 Firefox manifest 設定。
- 升級方式：程式內「檢查更新」會通知新版本並開啟下載頁，下載後以新檔取代舊檔即可，原有設定會保留。

## 快速上手與擴充套件

1. 雙擊 `DLPDesk-v1.0.1.exe`（單檔免安裝，Windows 7–11 32/64 位元通用），首次使用點擊「一鍵安裝」下載核心元件。
2. 貼上影片連結（支援分享文案與純 BV 號）、選擇畫質或音訊格式，點擊「開始下載」。
3. （選用）解壓縮對應瀏覽器擴充 zip 並載入擴充套件，從 DLPDesk「設定」頁複製並貼入配對碼（Edge 已於 Windows 11 實機驗證；Firefox 版僅完成靜態相容性檢查）。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10（64 位元） | 支援 | 自動下載 64 位元 `yt-dlp`＋FFmpeg＋Deno |
| Windows 10（32 位元） | 支援 | 使用相容 32 位元工具鏈＋QuickJS |
| Windows 8.1 / 8 | 支援 | 使用相容工具鏈＋QuickJS（需已安裝 UCRT KB2999226） |
| Windows 7 SP1 | 支援 | 使用相容工具鏈＋QuickJS（需已安裝 UCRT KB2999226） |

## 常見問題

<details>
<summary><strong>Windows SmartScreen 警告或防毒／VirusTotal 少數誤報怎麼辦？</strong></summary>

> 本軟體未購買商業 EV 程式碼簽章，部分機器學習引擎可能產生低置信度誤報。請先核對上方 SHA-256 與即時 VirusTotal 報告，確認無誤後點擊「其他資訊」→「仍要執行」。

</details>

<details>
<summary><strong>需要登入、會員或年齡驗證的影片如何下載？</strong></summary>

> 可透過右上角「網站 Cookie」選擇四種方式：瀏覽器擴充單次送件（用完即焚）、自動讀取 Firefox 登入狀態、匯入 `cookies.txt` 或 B 站掃碼登入，所有憑證僅存於本機。

</details>

<details>
<summary><strong>同時下載數與並行分片數建議設定多少？</strong></summary>

> 建議同時下載數設為 3 以下（批量或已登入帳號建議 1–2），並行分片數設為 4–8，避免過高觸發平台限流或暫時封鎖。

</details>

<details>
<summary><strong>支援 DRM 加密或付費版權保護串流嗎？</strong></summary>

> 不支援。本工具僅供個人合法授權內容之離線備份，不規避任何 DRM 加密保護機制。

</details>

## 問題回報與支援

- 問題回報：[GitHub Issues](https://github.com/robert820/dlpdesk/issues)（回報時建議附上程式內「詳情 → 複製除錯報告」，已自動去除使用者名稱與 Cookie）
- 官方專頁：[DLPDesk 圖文介紹（得翼科技 DEI 3C）](https://blog.dei3c.com/2026/12/dlpdesk.html)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
