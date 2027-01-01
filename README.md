# MODUS Studio

MODUS is a free standalone creative studio app for Windows and Linux. It runs locally on your own computer. Every person gets their own private studio, data folder and files. Nothing connects to the computer of the publisher.

**Current release: v1.22.0** — Windows and Linux downloads are on the [latest release page](https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest).

**Feedback and ratings:** use the **Rate MODUS** button in the app Dashboard, or open an issue in the [MODUS feedback repository](https://github.com/twitchtvchemicalvalleygaming-source/modus-feedback).

## Install on Windows (3 steps)

1. Download **[modus-windows-x64.zip](https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-windows-x64.zip)** (about 100 MB).
2. Extract all files to a folder, for example `C:\MODUS`. In Windows Explorer, right-click the ZIP, choose **Extract All**, then **Extract**. Do not run `MODUS.exe` from inside the ZIP.
3. Open the `MODUS` folder and double-click **`MODUS.exe`**.

MODUS starts its own local server, opens in its own app window and adds a tray icon. The first start creates the `data` folder and a demo workspace. No installer and no admin rights are needed. To stop MODUS, right-click the tray icon and choose **Quit MODUS**.

**SmartScreen warning:** `MODUS.exe` is not signed. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.

**Do you already have v1.21.x?** Open **Download -> Updates** in the app (or tray -> Check for updates). Press **Check for updates**, then **Download update** and **Install and restart**. Your projects, files and settings stay in your `data` folder.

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

## What is new in v1.22.0

- **Dashboard hero rebuilt:** the old Creative Core "Plan it" prompt bar and example chips are removed from the Dashboard. Four Featured Modules tiles now sit beside the headline: Streaming Studio, Video Studio Pro, Music Studio Pro and Image Studio Pro. Creative Core stays in the page header and in All modules.
- **Rate MODUS button and rating popup:** pick 1 to 5 stars, quick tags and an optional comment. The popup opens once per app version; the Rate MODUS button opens it again at any time.
- **Feedback goes to GitHub:** Send feedback on GitHub opens a prefilled issue draft in the public [MODUS feedback repository](https://github.com/twitchtvchemicalvalleygaming-source/modus-feedback). Nothing is posted until you press Submit new issue on GitHub. No GitHub account? Press Copy feedback and share the text directly.
- **Local rating memory:** your rating stays in this browser only and shows on the Rate MODUS button. Press Not now to hide the popup until the next version.
- **Small-screen layout:** the hero stacks on narrow windows, the featured tiles stack on phones and the popup footer wraps on small screens.

Limits: sending feedback needs a GitHub account, and GitHub issues are public. Do not include private information.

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
- Sending rating feedback needs a GitHub account, and GitHub issues are public. Do not include private information in your comment.
- `MODUS.exe` is unsigned, so Windows SmartScreen may show a warning. Choose **More info -> Run anyway** if you trust the source.
- The download files are built releases. The MODUS application source code is not published in this repository.
