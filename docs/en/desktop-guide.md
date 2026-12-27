# Desktop Guide (Linux & Windows)

[English](desktop-guide.md) · [فارسی](../fa/desktop-guide.md)

The desktop application in [`desktop/`](../../desktop/) is based on [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) (`2.3.0`, written in Python with **PyQt6** and **`pyzbar`**).

## System Prerequisites

### Linux (Debian / Ubuntu)
- **`libzbar0` / `python3-zbar`** is required for decoding QR codes from the webcam or image files.
- For building standalone binaries locally, install the GUI/system libraries as well:
  ```bash
  sudo apt-get update
  sudo apt-get install -y \
    python3-zbar libzbar0 \
    libegl1 libgl1 libxkbcommon-x11-0 \
    libdbus-1-3 libsystemd-dev pkg-config build-essential
  ```
- **Wi-Fi auto-connect:** Uses NetworkManager via D-Bus (`sdbus-networkmanager`). If you ever run a Flatpak build, grant system bus access:
  ```bash
  flatpak override --user --socket=system-bus tech.emendir.QR-ScanGen
  ```

### Windows
- If running from source or if a DLL load error mentions `zbar`, install the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784) and restart if prompted.
- Wi-Fi auto-connect uses `pywifi` / `comtypes`.

## Running from Source

### Linux
```bash
cd desktop
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 src/main.py
```

### Windows (PowerShell)
```powershell
cd desktop
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python src\main.py
```

## Building Standalone Executables Locally

### Linux (`x86_64`)
```bash
cd desktop
pip install -r requirements.txt pyinstaller
pyinstaller \
  --name QR-Code-Toolkit \
  --windowed \
  --onefile \
  --hidden-import pywifi \
  --hidden-import pyzbar \
  --hidden-import qrcode \
  --hidden-import PyQt6 \
  --exclude-module PyQt5 \
  --add-data "src/qr_scangen/Icon.svg:." \
  src/main.py
```
The output binary is created at `desktop/dist/QR-Code-Toolkit`.

### Windows (`x86_64`, PowerShell)
```powershell
cd desktop
pip install -r requirements.txt pyinstaller
$pyzbarDir = python -c "import os, pyzbar; print(os.path.dirname(pyzbar.__file__))"
$libIconv = Join-Path $pyzbarDir "libiconv.dll"
$libZbar = Join-Path $pyzbarDir "libzbar-64.dll"
pyinstaller `
  --name QR-Code-Toolkit `
  --windowed `
  --onefile `
  --icon packaging/build_runners/share/qr-scangen.ico `
  --hidden-import pywifi `
  --hidden-import pyzbar `
  --hidden-import qrcode `
  --hidden-import PyQt6 `
  --exclude-module PyQt5 `
  --add-data "src/qr_scangen/Icon.svg;." `
  --add-binary "$libIconv;." `
  --add-binary "$libZbar;." `
  src/main.py
```
The output executable is created at `desktop/dist/QR-Code-Toolkit.exe`.

## Configuration Location

`QR-ScanGen` stores its JSON settings in the standard OS config directory via Qt's `QStandardPaths.AppConfigLocation` (on Linux, typically `~/.config/QR-ScanGen/config.json`).

## Troubleshooting

- **Camera not detected on Linux:** Ensure your user belongs to the `video` group and no other app is holding `/dev/video*`.
- **Wayland clipboard sync:** The app includes a small activation delay for Wayland compositors; focus the window if clipboard text doesn't update immediately.
- **`ImportError: Unable to find zbar shared library`:** Install `libzbar0` on Linux or the Visual C++ Redistributable on Windows.
