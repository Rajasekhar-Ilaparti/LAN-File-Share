<p align="center">
  <img src="docs/logo.png" width="96" alt="LAN File Share logo">
</p>

<h1 align="center">LAN File Share</h1>

<p align="center">
  Share a folder from your Windows PC with any phone, tablet or computer on the same Wi-Fi.<br>
  No app to install on the phone, no cable, no cloud — just scan a QR code.
</p>

<p align="center">
  <a href="https://github.com/Rajasekhar-Ilaparti/LAN-File-Share/releases/latest/download/LAN-File-Share-Setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;<a href="https://github.com/Rajasekhar-Ilaparti/LAN-File-Share/releases/latest"><img src="https://img.shields.io/github/v/release/Rajasekhar-Ilaparti/LAN-File-Share?label=latest&color=5850ec" alt="Latest version" align="absmiddle"></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Rajasekhar-Ilaparti/LAN-File-Share/releases/latest">All releases</a>
</p>

<p align="center">
  <img src="docs/app-dark.png" width="760" alt="LAN File Share on Windows (dark theme)">
</p>

## Features

- **Scan and go** — a QR code opens the shared folder in the phone's browser (iPhone, Android, any PC or Mac).
- **Switch folders without stopping** — press **Change folder…** or **Recent** while sharing. The new folder is shared on the same link, QR code and PIN, and open pages on phones move to it by themselves.
- **Modern file browser** — list and grid views, photo thumbnails, search, sorting, light and dark themes.
- **Preview before downloading** — photos (swipe between them), videos with seeking, music, PDFs and text files.
- **Download anything** — single files, several selected files, or whole folders as one ZIP.
- **Receive files from your phone** — optional uploads with drag-and-drop, folder uploads, progress, speed and automatic retries. Each received file gets a **Show in folder** button on the PC.
- **Optional PIN** — only people who know the 6-digit PIN can see your files; scanning the QR code signs them in.
- **Fixes connection problems** — picks the right network, avoids busy ports, and offers one-click Windows Firewall setup (for local-network devices only). Phones show a banner and reconnect automatically if the PC goes away.
- **Safe to close** — the app asks before closing while phones are connected, and warns if the shared folder is moved, renamed or deleted.
- **Private by design** — files go directly over your own network and never leave it.
- **Updates itself** — when a new version is out, an **Update** button appears; one click downloads and installs it. The check only asks GitHub for the latest version number and can be turned off under **Settings → Check for updates**.

<p align="center">
  <img src="docs/web-desktop.jpg" width="560" alt="Shared folder in a desktop browser">
  &nbsp;
  <img src="docs/web-phone.jpg" width="220" alt="Shared folder on a phone">
</p>

## Install

1. Download the latest **[LAN-File-Share-Setup.exe](https://github.com/Rajasekhar-Ilaparti/LAN-File-Share/releases/latest/download/LAN-File-Share-Setup.exe)**.
2. Run it. Windows may show **"Windows protected your PC"** because the installer isn't code-signed — click **More info → Run anyway**.
3. Tick **"Let phones on my network connect"** during setup (recommended), then finish.

No administrator password is needed unless you choose the firewall option or "install for all users".
Uninstall any time from **Settings → Apps**.

### System requirements

| | |
|---|---|
| Windows | 11, 10 or 8.1 — 64-bit |
| Phone / other device | Any modern browser on the same Wi-Fi or Ethernet network |

## How to use

1. Connect your phone to the **same Wi-Fi** as your PC.
2. Open LAN File Share, choose a folder and press **Start sharing**.
3. Scan the QR code with your phone's camera (or type the address shown).
4. To share a different folder, press **Change folder…** (or pick one from **Recent**) at any time. If you're already sharing, the app asks before switching; phones keep the same link.

The version you have is shown next to the app name and at the bottom of the window.

### If a phone can't connect

- Make sure both devices are on the same network (not mobile data, not a guest Wi-Fi).
- Press **Fix connection** in the app if it warns about Windows Firewall.
- Turn off VPN apps on the PC and phone.
- Type the address exactly as shown, starting with `http://`.
- On public or guest Wi-Fi, turn on **Mobile hotspot** on the PC and connect the phone to it.

## Phone to phone (web app)

Send photos, files and folders straight between two phones, or a phone and a PC, with nothing to install.

**Open: <https://rajasekhar-ilaparti.github.io/LAN-File-Share/>**

1. Open the link on both devices, connected to the same Wi-Fi or hotspot.
2. On one device, scan the QR code with the other device's camera, or type the 6-digit code.
3. Pick **Photos & videos**, **Files** or **Folder** to send. The receiver taps **Save**, or **Save all as ZIP** to keep folders.

Files go directly from device to device over WebRTC. The internet is used only to pair the two devices, through the free PeerJS server. Good to know:

- iPhones can receive folders but can't send them, because Safari can't pick folders.
- Received files are held in memory until saved, so very large files (over about 1 GB) may fail on phones.
- Keep the page open with the screen on until transfers finish.

The whole app is one file, [`docs/index.html`](docs/index.html), served by GitHub Pages.

## Build from source

Requirements: Python 3.11, then

```bash
pip install pyinstaller pillow qrcode
```

Run the app directly:

```bash
python file_share_app.py
```

Build `dist\LAN File Share.exe` and the installer `installer\Output\LAN-File-Share-Setup.exe` (needs [Inno Setup 6](https://jrsoftware.org/isinfo.php), e.g. `winget install JRSoftware.InnoSetup`):

```bash
build_installer.bat
```

## What's new in 5.2

- Change the shared folder while sharing, without stopping. Phones follow automatically.
- New dialogs that match the app, in light and dark themes.
- The version number is shown in the app and on the web page.
- The app asks before closing while devices are connected, and warns if the shared folder disappears.
- Fixed: scanning the QR code didn't open folders with spaces in their name when a PIN was on.

## Releasing a new version

1. Change `APP_VERSION` at the top of `file_share_app.py` (for example to `"5.3"`) and commit.
2. Tag that commit with the same version and push the tag:

   ```bash
   git tag v5.3
   git push origin v5.3
   ```

GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)) then builds the app and installer on Windows and publishes a release with `LAN-File-Share-Setup.exe`. Installed copies of the app see the new version and offer to update. The build stops if the tag and `APP_VERSION` don't match.

## License

[MIT](LICENSE)
