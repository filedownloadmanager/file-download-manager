# File Download Manager (FDM)

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/filedownloadmanager)

**File Download Manager** is a fast, modern, ad-free desktop download manager for Windows with an Apple-inspired frosted glass interface, hardware-accelerated Direct3D 12 / OpenGL rendering, multi-connection download acceleration, 4K/HLS video & clip downloading, BitTorrent support, and browser + Adobe Premiere Pro extensions.

- 🌐 **Official Website & Tutorials:** https://filedownloadmanager.github.io
- ⬇️ **Direct Windows Installer:** [Download FileDownloadManager-0.1.0-beta-setup.exe](https://github.com/filedownloadmanager/file-download-manager/releases/latest/download/FileDownloadManager-0.1.0-beta-setup.exe)
- 🧩 **Browser Extension:** [Chrome / Edge / Brave (.zip)](https://github.com/filedownloadmanager/file-download-manager/releases/latest/download/FileDownloadManager-0.1.0-beta-browser-extension-chromium.zip) · [Firefox (.xpi)](https://github.com/filedownloadmanager/file-download-manager/releases/latest/download/FileDownloadManager-0.1.0-beta-browser-extension-firefox.xpi)
- 🎬 **Premiere Pro Extension:** [Download Extension (.zip)](https://github.com/filedownloadmanager/file-download-manager/releases/latest/download/FileDownloadManager-0.1.0-beta-premiere-pro-extension.zip)
- 🐛 **Report a Problem:** [Open a Bug Report](https://github.com/filedownloadmanager/file-download-manager/issues/new?template=bug.yml)
- ☕ **Support Development:** https://ko-fi.com/filedownloadmanager

---

## Key Features

- **16× Multi-Connection Acceleration:** Dynamic segment splitting with HTTP/1.1, FTP/FTPS, automatic resume recovery, speed limiter, and smart queue scheduling.
- **4K Video & Part-of-Video Clip Trimmer:** Download full videos or trim an exact In/Out time range with live muted/unmuted loop preview, subtitles, and original/dubbed audio track selection. Powered by bundled, verified `yt-dlp`, `deno`, `ffmpeg`, and `gallery-dl` (checked automatically for updates).
- **BitTorrent & Magnet Links:** Built-in torrent engine with selective file downloads, sequential streaming, per-torrent rate limits, and RSS feed auto-download rules.
- **Modern Frosted Glass UI:** Light & Dark themes, customizable glass opacity & blur intensity, smooth high-refresh animations, and automatic GPU / RAM hardware scaling (`Auto`, `Smooth & Rich`, `Lightweight`).
- **Browser Integration:** Capture downloads and video pages from **Chrome, Edge, Brave, Vivaldi, Opera, and Firefox** with real-time extension status dot and clean Apple-style popup.
- **Adobe Premiere Pro Integration:** Import downloaded videos, clips, and audio tracks straight into your editing workflow.
- **100% Free & Clean:** No ads, no spyware, no paywalls.

---

## How to Install & Use

### 1. Windows Installer (Recommended)
1. Download **`FileDownloadManager-0.1.0-beta-setup.exe`** directly from the [Windows Installer link](https://github.com/filedownloadmanager/file-download-manager/releases/latest/download/FileDownloadManager-0.1.0-beta-setup.exe).
2. Run the installer and select your preferred setup options:
   - **Browser Integration:** Automatically registers native messaging host and browser extension support for Chrome, Edge, Brave, and Firefox.
   - **File Associations:** Open `.torrent` files and `magnet:` links with File Download Manager.
   - **Launch on Windows Startup** & **Desktop Shortcut**.
3. The installer includes verified copies of **`yt-dlp`**, **`deno`**, **`ffmpeg`**, and **`gallery-dl`** out of the box—no manual setup required.

### 2. Portable / Standalone ZIP
- **`FileDownloadManager-0.1.0-beta-portable.zip`**: Keeps settings and download list inside its own `data/` folder next to the executable (zero registry writes).
- **`FileDownloadManager-0.1.0-beta-x64.zip`**: Standard standalone archive storing settings in `%APPDATA%`.

### 3. Adding the Browser Extension (Chrome / Edge / Brave)
If you didn't install via the store yet:
1. Open **`chrome://extensions`** (or `edge://extensions` / `brave://extensions`).
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the installed `extension\chromium` folder (or run `Install-Extension.bat` from the installation directory).
4. Once loaded, the toolbar icon shows a **green dot** when connected to File Download Manager, **amber** when browser capture is paused, and **red** when disconnected.

### 4. Quick Shortcuts & Tips
| Shortcut | Action |
|---|---|
| `Ctrl + N` | Add new download URL |
| `Ctrl + F` | Find in download list |
| `Delete` / `Shift + Delete` | Remove entry / Remove with disk files |
| `Alt + Click` in browser | Bypass FDM and let the browser download directly |

Full tutorials and documentation are available on the official site: https://filedownloadmanager.github.io/help/

---

## Verifying Downloads (SHA-256)

Every release ships with `SHA256SUMS.txt` so you can verify file integrity in PowerShell before running:

```powershell
Get-FileHash .\FileDownloadManager-0.1.0-beta-setup.exe -Algorithm SHA256
```

Compare the output hash against `SHA256SUMS.txt` on the [Releases page](https://github.com/filedownloadmanager/file-download-manager/releases).

---

## Licensing & Distribution Notice

**File Download Manager** is distributed as proprietary, closed-source binary software. Source code is not published in this repository; this repository hosts official releases, documentation, and issue tracking. *(Note: GitHub automatically generates "Source code" archive links on every Release containing only these documentation and issue-template files — never application source code.)*

Third-party open-source tools and libraries bundled or utilized by the software are credited with their respective licenses in [ATTRIBUTION.md](ATTRIBUTION.md).
