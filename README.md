# MODUS Studio

MODUS is a free standalone creative studio app for Windows and Linux. It runs locally on your own computer. Every person gets their own private studio, data folder and files. Nothing connects to the computer of the publisher.

**Current release: v1.21.1** — Windows and Linux downloads are on the [latest release page](https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest).

## Install on Windows (3 steps)

1. Download **[modus-windows-x64.zip](https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-windows-x64.zip)** (about 100 MB).
2. Extract all files to a folder, for example `C:\MODUS`. In Windows Explorer, right-click the ZIP, choose **Extract All**, then **Extract**. Do not run `MODUS.exe` from inside the ZIP.
3. Open the `MODUS` folder and double-click **`MODUS.exe`**.

MODUS starts its own local server, opens in its own app window and adds a tray icon. The first start creates the `data` folder and a demo workspace. No installer and no admin rights are needed. To stop MODUS, right-click the tray icon and choose **Quit MODUS**.

**SmartScreen warning:** `MODUS.exe` is not signed. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.

**Do you already have v1.21.0?** Open **Download -> Updates** in the app (or tray -> Check for updates). Press **Check for updates**, then **Download update** and **Install and restart**. Your projects, files and settings stay in your `data` folder.

## Install on Linux

1. Download **[modus-linux-x64.tar.gz](https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-linux-x64.tar.gz)** (about 104 MB).
2. Run `tar -xzf modus-linux-x64.tar.gz`, then `cd MODUS`.
3. Run `bash start-modus.sh`. MODUS opens your browser when `xdg-open` is available.

## Download links

- Latest release page: https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest
- Windows 10 / 11 (64-bit): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-windows-x64.zip
- Linux (x86_64): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-linux-x64.tar.gz
- Update feed (used by the app): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/latest.json

Each install uses only this computer:

- The app opens at `http://127.0.0.1:8787/` (local address).
- Sharing is off by default. No access key is needed and no account is needed.
- Your projects, uploads, settings and backups stay in the `data` folder inside your MODUS folder.
- No dedicated server from the publisher is needed to use the app.

## What is new in v1.21.1

- **Toolbar fix:** tabs in the top command deck no longer slide under the project switch and action buttons at medium window widths. Lower-priority tabs hide earlier, and every tool stays in the More menu.
- **Projector dialog:** the Projector button in Streaming Studio opens a dialog. Choose the source (Program, or Preview with Studio Mode) and how to show it: Pop-out window or This window - full screen.
- **Screen picker:** the pop-out lists connected monitors with a Refresh screens button. Allow display access when the browser asks. If display access is not allowed, use This screen or drag the pop-out window to the monitor you want.
- **Pop-out projector:** a separate window with its own Full screen / Exit full screen and Close projector buttons. F and double-click toggle full screen. Esc leaves full screen first, then closes the window.
- **Full screen exit fixed:** in-window full screen shows an Exit projector button at the top right. Esc leaves full screen. The Projector button changes to Exit.
- The pop-out mirrors the live Program or Preview canvas and does not change what is streamed or recorded. Keep Streaming Studio open while a projector is open.

## Updates

Each package has this GitHub release as its default update feed. On start, MODUS checks the online file `latest.json` for a newer version. Open **Download -> Updates** (or tray -> Check for updates), press **Check for updates**, then **Download update** and **Install and restart**.

- Downloads use HTTPS from this repository's latest release.
- The package is checked with SHA-256 before it is installed.
- Updates replace app files only. They never overwrite your `data` folder, `.env`, runtime, launcher or start scripts.
- If an update fails its check, the update is not installed and your current version keeps working.

Internet access is needed only to download the app and to check for or download updates. The app itself works offline on your computer.

## Requirements and honest limits

- Windows 10 or Windows 11, 64-bit, or x86_64 Linux with glibc or musl.
- A modern browser (Edge or Chrome is used for the Windows app window; other browsers work with the local address).
- FFmpeg is not included. Video, audio, GIF, captions, rendering and streaming tools need FFmpeg installed on your computer or `FFMPEG_PATH` set in `.env`. Libraries, Projects, Design Studio, Photo Studio, Image Studio and the core server work without it.
- The projector screen list needs display access permission from the browser (Window Management API). Without it, use This screen or drag the pop-out to the monitor you want.
- `MODUS.exe` is unsigned, so Windows SmartScreen may show a warning. Choose **More info -> Run anyway** if you trust the source.
- The download files are built releases. The MODUS application source code is not published in this repository.
