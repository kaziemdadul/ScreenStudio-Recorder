<div align="center">

<img src="./assets/screenstudio-banner-v4.svg" alt="ScreenStudio Recorder — Capture. Create. Share." width="100%" />

**Fast, private Windows screen & window recorder with live on-screen annotations, seekable MP4/WebM export, snipping tools, and 1-click full web page capture.**

[![Latest Release](https://img.shields.io/github/v/release/kaziemdadul/ScreenStudio-Recorder?style=for-the-badge&color=2563eb)](https://github.com/kaziemdadul/ScreenStudio-Recorder/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0ea5e9?style=for-the-badge)](#system-requirements)
[![Installer Size](https://img.shields.io/badge/Installer-81.9%20MiB%20(85.9%20MB)-1e293b?style=for-the-badge)](#download--checksum)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%7C%20No%20Tracking-16a34a?style=for-the-badge)](#privacy--offline-guarantee)

<br />

<a href="https://github.com/kaziemdadul/ScreenStudio-Recorder/releases/download/v1.3.9/ScreenStudio.Recorder.Setup.1.3.9.exe">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_ScreenStudio_Recorder_v1.3.9_(Windows_x64)-2563eb?style=for-the-badge" alt="Download ScreenStudio Recorder v1.3.9 for Windows x64" height="44" />
</a>

</div>

<p align="center">
  <strong><a href="https://github.com/kaziemdadul/ScreenStudio-Recorder/releases">All Releases</a></strong> &nbsp;·&nbsp;
  <strong><a href="#installation">Install Guide</a></strong> &nbsp;·&nbsp;
  <strong><a href="#browser-extension-setup-full-web-page-capture">Browser Extension</a></strong> &nbsp;·&nbsp;
  <strong><a href="#updating--uninstalling">Update & Uninstall</a></strong> &nbsp;·&nbsp;
  <strong><a href="https://github.com/kaziemdadul/ScreenStudio-Recorder/issues">Report a Bug</a></strong>
</p>

> **Privacy First:** Recordings and screenshots stay on your PC. No account, no cloud uploads, no analytics, and no tracking.

---

## Everything you need to capture your screen

| Record | Annotate | Capture |
| :--- | :--- | :--- |
| **Screen & window recording** | **Live drawing tools** | **Desktop screenshots** |
| Seekable MP4 / WebM export | Arrows, highlights and step numbers | Full screen or selected area |
| **Audio mixing** | **Local capture library** | **Full-page web capture** |
| Microphone and system audio | Open and manage saved captures | Chrome and Edge extension |

## Live Preview & Screenshots

<div align="center">
  <img src="./assets/demo.gif" alt="ScreenStudio Recorder v1.3.9 Demo Walkthrough" width="840" />
  <br />
  <sub>Workflow walkthrough: Record Tab → Live Annotations & Floating Toolbar → Saved Video Toast → Screenshot & Library Tabs</sub>
</div>

<br />

| Record Tab (Source Preview & Audio Mix) | Live Annotation Canvas & Floating Toolbar |
| :---: | :---: |
| ![ScreenStudio Recorder - Record Tab](./assets/screenshot-record.png) | ![ScreenStudio Recorder - Floating Annotation Toolbar](./assets/screenshot-toolbar.png) |
| Choose **Entire Screen** or **App Window**, toggle **Mic + System Audio**, and pick **MP4** or **WebM**. | Draw arrows, shapes, step badges (`1, 2, 3`), highlights, and text live — toolbar stays hidden in video. |

| Screenshot & Bundled Extension Setup | Recent Captures Library |
| :---: | :---: |
| ![ScreenStudio Recorder - Screenshot Tab](./assets/screenshot-screenshot.png) | ![ScreenStudio Recorder - Library Tab](./assets/screenshot-library.png) |
| Area snip (`Alt+Shift+A`), Full Screen PNG, Auto Clipboard, and 1-click Chrome/Edge extension loader. | Quickly open, copy PNGs to clipboard, or locate saved MP4 & PNG captures in Explorer. |

---

## Quick Start (3 Steps)

1. Open the **Record** tab → choose **Entire screen** or an **App Window** (toggle **Microphone** / **System Audio** as needed).
2. Press **`Alt + Shift + R`** (or click **Start Recording**) — draw arrows, steps, boxes, highlights, or text from the floating bar *(hidden from the exported video)*.
3. Press **`Alt + Shift + R`** (or click **Stop**) → pick a save folder or open directly from the **Library** tab (`Videos\ScreenStudio`).

---

## Download & Checksum

Installers are distributed via **GitHub Releases** (removed from the git source tree so repository clones stay lightweight).

> ### [Download `ScreenStudio.Recorder.Setup.1.3.9.exe` (v1.3.9 — Latest)](https://github.com/kaziemdadul/ScreenStudio-Recorder/releases/download/v1.3.9/ScreenStudio.Recorder.Setup.1.3.9.exe)

| Field | Details |
| --- | --- |
| **Version** | `v1.3.9` (includes Chrome/Edge extension `v3.0.4`) |
| **File Name** | `ScreenStudio.Recorder.Setup.1.3.9.exe` |
| **File Size** | `85,878,881` bytes (`81.9 MiB` / `85.9 MB`) |
| **SHA-256** | `E1AA0ACDCBC53C6AF9C69253833CB09C078F672D94032437D3B4F0BE3E64958B` |
| **Releases Archive** | [GitHub Releases (`v1.3.4` – `v1.3.9`)](https://github.com/kaziemdadul/ScreenStudio-Recorder/releases) |

Verify the installer integrity in **PowerShell** before running:

```powershell
Get-FileHash ".\ScreenStudio.Recorder.Setup.1.3.9.exe" -Algorithm SHA256
```

Expected output hash: `E1AA0ACDCBC53C6AF9C69253833CB09C078F672D94032437D3B4F0BE3E64958B`

---

## Installation

1. **Download:** Grab `ScreenStudio.Recorder.Setup.1.3.9.exe` from the download link above and optionally verify its SHA-256 hash.
2. **Install:** Double-click the `.exe` installer. You can keep the default folder or choose a custom install directory; Desktop and Start Menu shortcuts are created automatically.
3. **SmartScreen Notice (Unsigned Installer):** This installer is unsigned and Windows Defender SmartScreen may show **"Windows protected your PC"**. Verify the download source and SHA-256 above before deciding whether to proceed. Do not run an installer you do not trust.
4. **First Run:** Launch **ScreenStudio Recorder** from your Desktop or Start Menu. The **Record** tab opens with live display/window previews ready to capture.

---

## Updating & Uninstalling

- **Updating over an existing version:** Run the newer `ScreenStudio.Recorder.Setup.*.exe` installer directly—app files upgrade cleanly while preserving your local preferences (`%APPDATA%\screen-studio-recorder\settings.json`), **Library** capture list, and saved files in `Videos\ScreenStudio` & `Pictures\ScreenStudio`. *(If you installed to a custom directory and moved it, re-click **Screenshot → Open `chrome://extensions`** once to point Chrome to the new `resources\extension` folder.)*
- **Uninstalling:** Open **Windows Settings → Apps → Installed apps → ScreenStudio Recorder → Uninstall** to remove application binaries and shortcuts; your existing videos and screenshots in `Videos\ScreenStudio` and `Pictures\ScreenStudio` remain untouched on your PC. *(If you loaded the browser extension, remove it separately from `chrome://extensions`.)*

---

## Privacy & Offline Guarantee

- **Recordings stay on your PC.** Video files save locally to `Videos\ScreenStudio` (or your chosen `Save As` folder) and screenshots save to `Pictures\ScreenStudio`.
- **No account, no cloud uploads, no analytics, and no tracking.** Neither the desktop app nor the bundled browser extension sends usage telemetry, crash beacons, or media data to any remote server. Settings and capture history are stored locally in your user profile (`settings.json`).

---

## Browser Extension Setup (Full Web Page Capture)

ScreenStudio Recorder bundles a lightweight Chrome / Microsoft Edge Manifest V3 extension (`v3.0.4`, inside `resources\extension`) strictly for **1-click full-length scrollable webpage PNG screenshots**—working on logged-in sites such as Facebook, GitHub, and private dashboards.

1. Open **ScreenStudio Recorder** and go to the **Screenshot** tab.
2. Click **Open `chrome://extensions`** *(this automatically copies the bundled `extension` folder path to your clipboard — or click **Open Extension Folder** to inspect it in Explorer)*.
3. In Chrome or Edge, turn ON **Developer mode** (top-right toggle).
4. Click **Load unpacked**, paste the copied path (`Ctrl + V`) into the folder address bar, and click **Select Folder**.
5. Pin **ScreenStudio Full-Page Capture**, then click its toolbar icon (or press **`Alt + Shift + S`**) on any webpage to auto-scroll, stitch, and download a lossless full-page PNG.

### Extension Permissions Explained

All permissions in `manifest.json` (`v3.0.4`) stay strictly local:

| Permission | Why It Is Needed |
| --- | --- |
| `activeTab` | Temporary access to the current tab only when you click the extension icon or press `Alt+Shift+S`. |
| `scripting` | Scrolls down the active page and hides fixed/sticky Shadow DOM sidebars after slice 0 so content does not repeat. |
| `downloads` | Saves the final stitched lossless `.png` screenshot into your browser Downloads folder. |
| `offscreen` | Uses an off-screen Chromium canvas to stitch captured viewport slices cleanly without blocking the page UI. |
| `tabs` | Queries active tab state and calls `captureVisibleTab` across scroll steps. |

> No `<all_urls>` background host access, no background telemetry, and no external network requests.

---

## Key Features

- **Screen & App Window Recording (`Record` Tab):** Capture **Entire Screen** or any single **App Window** with live preview and a quick `Switch to Entire Screen` action.
- **Microphone + System Audio Mixing:** Record USB/built-in microphone input (with device picker and real-time level meter) alongside Windows desktop & browser loopback sound (`48 kHz` AAC / Opus).
- **Seekable MP4 & WebM Export:** Powered by WebCodecs (`VideoEncoder` + `AudioEncoder`) with `mp4-muxer` and `webm-muxer`, outputting non-fragmented **MP4 (`avc1` H.264 + AAC)** and **WebM (`VP9`/`VP8` + Opus)** with **1-second keyframes** for smooth scrubbing in Windows Media Player, Movies & TV, VLC, and browsers.
- **Save Location Prompt:** Toggle **Ask Save Location** to pick your output folder after stopping, or auto-save to `Videos\ScreenStudio`.
- **Floating Annotation Toolbar (Excluded from Video):** Uses Windows capture exclusion (`setContentProtection(true)`) so the toolbar remains visible while recording but **completely invisible in saved videos**. Includes:
  - **Mouse Mode (`Esc`)**, **Pen**, **Highlighter**, **Line**, **Arrow**, **Circle / Oval**, **Square / Box**, **Text (`T`)**, **Step Number Badge (`1, 2, 3...`)**, **5 Color Swatches**, **Size (`S / M / L`)**, **Undo (`Ctrl + Z`)**, **Clear**, and **Snapshot**.
  - Drawings are composited in both **Entire Screen** and **App Window** recordings.
- **Quick Desktop Screenshots (`Screenshot` Tab):** Drag-to-snip **Select Area (`Alt + Shift + A`)**, native-resolution **Full Screen**, and **Auto Clipboard** copy.
- **Recent Captures (`Library` Tab):** Open, copy images to clipboard, or reveal saved MP4/PNG files in File Explorer.

---

## Global Shortcuts

| Shortcut | Action | Scope |
| --- | --- | --- |
| `Alt + Shift + R` | Start / Stop Recording | Desktop App (Global) |
| `Alt + Shift + P` | Pause / Resume Recording | Desktop App (Global) |
| `Alt + Shift + H` | Show / Hide Floating Annotation Bar | Desktop App (Global) |
| `Alt + Shift + A` | Region Area Snip | Desktop App (Global) |
| `Alt + Shift + S` | Full Web Page Capture | Browser Extension |
| `Esc` / `Ctrl + Z` | Switch to Mouse Mode / Undo Last Shape | Annotation Overlay |

---

## System Requirements

| Requirement | Details |
| --- | --- |
| **Operating System** | Windows 10 or Windows 11 (**64-bit / `x64`**) |
| **Disk Space** | `~367 MiB` for installer (`81.9 MiB`) + installed app (`284.6 MiB` unpacked), plus storage for saved videos and PNGs |
| **RAM** | `4 GB+` recommended for smooth live preview and real-time WebCodecs encoding *(no artificial installer block)* |
| **Video Encoding** | Chromium WebCodecs support for H.264 (`avc1`) MP4 or VP9/VP8 WebM |
| **Audio** | Optional microphone (`WASAPI` input) and Windows audio output device for system loopback capture |
| **Browser (Optional)** | Google Chrome or Microsoft Edge (only needed if loading the Full-Page Capture extension) |

---

## Changelog

### `v1.3.9` (Latest)
- Bundled 1-click Chrome/Edge extension **`v3.0.4`**: hides Shadow DOM fixed sidebars (such as YouTube's guide drawer) after slice `0` and waits up to `700ms` for lazy-loaded images/thumbnails.
- Updated repository documentation, screenshots, demo walkthrough, and SHA-256 verification.

### `v1.3.8`
- Extension `v3.0.3`: switched to visible viewport scroll-and-stitch to eliminate debugger infobars and Chromium compositor viewport duplication bugs.

### `v1.3.7`
- Extension `v3.0.2`: made the toolbar icon 1-click instant capture with zero popup UI.

### `v1.3.5` – `v1.3.6`
- Bundled `ScreenStudio Full-Page Capture` directly into the Windows installer (`resources\extension`) and added 1-click `Open chrome://extensions` / `Open Extension Folder` helpers to the **Screenshot** tab.

### `v1.3.4`
- Initial desktop release featuring WebCodecs seekable MP4/WebM export, Mic + System Audio mixing, Screen & App Window live annotation compositing, capture-excluded floating toolbar, snipping tools, and Library history.

---

## Troubleshooting

- **Microphone not working / dropdown shows "No microphone detected":**
  1. Open **Windows Settings → Privacy & security → Microphone** and ensure **Microphone access** and **Let desktop apps access your microphone** are **On**.
  2. Verify the microphone is unmuted in Windows Sound settings, then switch away from and back to the **Record** tab (or restart ScreenStudio) so devices refresh.
  3. Confirm the live audio level bar moves when you speak before starting a recording.
- **System audio is missing in the recording:**
  - Make sure **System Audio** is toggled **On** before clicking **Start Recording**, and ensure sound is playing through an active Windows playback device (`loopback` captures active Windows audio output).
- **Captured App Window appears black:**
  - DRM-protected content (e.g., streaming video tabs) and certain hardware-accelerated GPU windows restrict direct window capture on Windows. Keep the window restored (not minimized), disable hardware acceleration in the target app if applicable, or switch to **Entire Screen** mode.
- **Global shortcuts (`Alt + Shift + R / P / H / A`) do not trigger:**
  - Another background tool (NVIDIA/AMD overlays, Microsoft PowerToys, Xbox Game Bar, etc.) may already claim the hotkey. Use the in-app **Start / Stop** buttons or floating toolbar controls (`Pause`, `Stop`), or rebind the conflicting hotkey in the other app.

---

## License & Support

**Copyright © 2026 Kazi Emdadul Haque. All rights reserved.**

ScreenStudio Recorder installers are distributed via GitHub Releases as pre-built binaries for desktop use. Source code is not published under an open-source license in this repository.

- **Bug Reports & Feature Requests:** [Open an issue on GitHub Issues](https://github.com/kaziemdadul/ScreenStudio-Recorder/issues)
