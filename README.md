# MODUS Studio

MODUS is a free standalone creative studio app for Windows and Linux. It runs locally on your own computer. Every person gets their own private studio, data folder and files. Nothing connects to the computer of the publisher.

## Download

Open the latest release:

- Release page: https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest
- Windows 10 / 11 (64-bit): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-windows-x64.zip
- Linux (x86_64): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/modus-linux-x64.tar.gz
- Update feed (used by the app): https://github.com/twitchtvchemicalvalleygaming-source/modus-studio/releases/latest/download/latest.json

## Run it on your PC

Windows:

1. Download `modus-windows-x64.zip` and extract all files to a folder, for example `C:\MODUS`.
2. Double-click `MODUS.exe`. The app starts its own local server, opens in its own window and adds a tray icon.
3. Use the tray menu to open MODUS again or quit it.

Linux:

1. Download `modus-linux-x64.tar.gz`.
2. Run `tar -xzf modus-linux-x64.tar.gz`, then `cd MODUS`.
3. Run `bash start-modus.sh`.

Each install uses only this computer:

- The app opens at `http://127.0.0.1:8787/` (local address).
- Sharing is off by default. No access key is needed and no account is needed.
- Your projects, uploads, settings and backups stay in the `data` folder inside your MODUS folder.
- No dedicated server from the publisher is needed to use the app.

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
- `MODUS.exe` is unsigned, so Windows SmartScreen may show a warning. Choose **More info -> Run anyway** if you trust the source.
- The download files are built releases. The MODUS application source code is not published in this repository.
