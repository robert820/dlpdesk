<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | DLPDesk" width="300" />
</a>

# DLPDesk

单文件免安装的 Windows 桌面视频与音频下载器（搭配 yt-dlp 与 FFmpeg 本地独立运行）

[繁體中文](../../README.md) · **简体中文** · [English](README_en.md)

[![Release](https://img.shields.io/github/v/release/robert820/dlpdesk?style=flat-square&label=Release)](https://github.com/robert820/dlpdesk/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square)](https://github.com/robert820/dlpdesk/releases/latest)
[![License](https://img.shields.io/badge/License-Closed--Source%20Freeware-4C1?style=flat-square)](../../LICENSE)

</div>

> [!NOTE]
> DLPDesk 为闭源免费软件（Closed-Source Freeware），本仓库仅提供 Releases 与 Issues，不含源代码。`yt-dlp`、`FFmpeg`、`Deno`、`QuickJS` 均于首次使用时从官方渠道下载至本地独立运行；本工具仅供个人合法授权内容之离线备份，不支持规避 DRM 加密保护流。

<p align="center">
  <img src="../assets/ui-main.png" alt="DLPDesk 主窗口" width="720" />
</p>

## 主要功能

- **视频与 6 种纯音频格式**：支持最高 4K MP4／MKV（含仅画面无音频模式）；纯音频支持 `MP3 320K / M4A / FLAC / OPUS / OGG / WAV`，自动写入封面与元数据（WAV／WebM 自动防错跳过封面）。
- **支持 1,000+ 主流影音与社交平台**：详见 [yt-dlp 官方支持网站列表](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)；支持分享文案自动抽取网址、外链跳转解包、B 站纯 BV 号与弹幕、无水印流优先，以及 DRM／登录限制白话提示。
- **播放列表与分 P 批量勾选**：快速预览前 200 集，支持全选／取消全选／反选、`01 - ` 序号前缀与创建同名子文件夹。
- **高级下载工具箱（默认折叠）**：提供片段剪辑下载（含精准切点）、内嵌软字幕、HTTP／SOCKS5 Proxy、下载限速、本地工具目录覆盖，以及最高 16 线程 FFmpeg 硬件加速（NVENC／QSV／AMF）。
- **四合一“网站 Cookie”管理**：支持浏览器扩展单次用完即焚、自动读取 Firefox 登录状态、`cookies.txt` 导入与 B 站扫码登录，所有凭证仅存本地绝不上传。
- **浏览器扩展（Chrome／Edge／Firefox）**：支持可垂直拖拽悬浮按钮、Popup 全站一键发送，以及冷门站被动流媒体嗅探（`.m3u8` / `.mpd` / `.mp4`）并自动过滤广告与无效分片。
- **稳定落盘与个性化界面**：支持断点续传、Windows Defender／OneDrive 锁文件自动重试、同名文件自动编号、4 色主题、深浅模式与三语界面。

## 下载与校验

请前往 [GitHub Releases](https://github.com/robert820/dlpdesk/releases/latest) 下载最新版本（更新日期：`2026-12-31`，版本：`v1.0.1`）。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| [DLPDesk-v1.0.1.exe](https://github.com/robert820/dlpdesk/releases/download/v1.0.1/DLPDesk-v1.0.1.exe) | `12.51 MB` (13,120,000 bytes) | [查看报告](https://www.virustotal.com/gui/file/d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7)（1/69） |
| `dlpdesk-extension-chromium.zip` | `31,655` B | — |
| `dlpdesk-extension-firefox.zip` | `31,750` B | — |

<details>
<summary><strong>SHA-256 哈希值与校验命令</strong></summary>

```text
DLPDesk-v1.0.1.exe: d1e33220ccfc98c36887bf43af625934ab5d949ccbb06bca75673db5846135c7
dlpdesk-extension-chromium.zip: 9EF6E491FCE90ABB0FC615575392ADEC39D93B7CF0A49C7D6E615A9259FDBE60
dlpdesk-extension-firefox.zip: 69CE9CECCE26FB1769493F2489EEC8BC944F535EBE2BB51B6A8172941740EE6C

certutil -hashfile DLPDesk-v1.0.1.exe SHA256
```

</details>

## v1.0.1 更新记录（2026-12-31）

- 补齐英文与简体中文界面的关闭确认窗口翻译。
- 改进程序退出流程，修复测试中 Windows 8.1 退出时出现“已停止工作”的问题。
- 修复标题栏小图标在部分系统不显示的问题。
- 新增 Bilibili DASH 分段下载路径（实验性，条件不符或失败时自动退回 yt-dlp）。
- 浏览器扩展：调整按钮图标生成方式与 Firefox manifest 设置。
- 升级方式：程序内“检查更新”会提示新版本并打开下载页，下载后用新文件替换旧文件即可，原有设置会保留。

## 快速上手与扩展

1. 双击 `DLPDesk-v1.0.1.exe`（单文件免安装，Windows 7–11 32/64 位通用），首次使用点击“一键安装”下载核心组件。
2. 粘贴视频链接（支持分享文案与纯 BV 号）、选择画质或音频格式，点击“开始下载”。
3. （可选）解压对应浏览器扩展 zip 并加载扩展，从 DLPDesk“设置”页复制并填入配对码（Edge 已在 Windows 11 实机验证；Firefox 版仅完成静态兼容性检查）。

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 / 10（64 位） | 支持 | 自动下载 64 位 `yt-dlp`＋FFmpeg＋Deno |
| Windows 10（32 位） | 支持 | 使用兼容 32 位工具链＋QuickJS |
| Windows 8.1 / 8 | 支持 | 使用兼容工具链＋QuickJS（需已安装 UCRT KB2999226） |
| Windows 7 SP1 | 支持 | 使用兼容工具链＋QuickJS（需已安装 UCRT KB2999226） |

## 常见问题

<details>
<summary><strong>Windows SmartScreen 警告或杀毒／VirusTotal 少数误报怎么办？</strong></summary>

> 本软件未购买商业 EV 代码签名，部分机器学习引擎可能产生低置信度误报。请先核对上方 SHA-256 与实时 VirusTotal 报告，确认无误后点击“更多信息”→“仍要运行”。

</details>

<details>
<summary><strong>需要登录、会员或年龄验证的视频如何下载？</strong></summary>

> 可通过右上角“网站 Cookie”选择四种方式：浏览器扩展单次发送（用完即焚）、自动读取 Firefox 登录状态、导入 `cookies.txt` 或 B 站扫码登录，所有凭证仅存于本地。

</details>

<details>
<summary><strong>同时下载数与并行分片数建议设置多少？</strong></summary>

> 建议同时下载数设为 3 以下（批量或已登录账号建议 1–2），并行分片数设为 4–8，避免过高触发平台限流或暂时封锁。

</details>

<details>
<summary><strong>支持 DRM 加密或付费版权保护流吗？</strong></summary>

> 不支持。本工具仅供个人合法授权内容之离线备份，不规避任何 DRM 加密保护机制。

</details>

## 问题反馈与支持

- 问题反馈：[GitHub Issues](https://github.com/robert820/dlpdesk/issues)（反馈时建议附上程序内“详情 → 复制调试报告”，已自动去除用户名与 Cookie）
- 官方专页：[DLPDesk 图文介绍（得翼科技 DEI 3C）](https://blog.dei3c.com/2026/12/dlpdesk.html)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
