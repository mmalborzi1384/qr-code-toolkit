<div align="center">

# QR Code Toolkit

**Unified cross-platform QR & barcode scanner and generator for Linux, Windows, and Android.**

[🇬🇧 English](README.md) · [🇮🇷 فارسی](README.fa.md)

[![CI](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/ci.yml)
[![Release](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/release.yml/badge.svg)](https://github.com/mmalborzi1384/qr-code-toolkit/releases)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20Android-blue)](#features)
[![License](https://img.shields.io/badge/license-MIT%20%7C%20MIT--0%20%7C%20CC0-green)](NOTICE.md)

</div>

---

## Overview

**QR Code Toolkit** brings together two mature, privacy-friendly open-source projects inside a single monorepo with unified builds, releases, and bilingual (English & Persian) documentation:

- **Desktop (Linux & Windows):** Powered by [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) (`2.3.0`) — lightweight Python + PyQt6 utility with a single-window scan-and-generate workflow.
- **Mobile (Android):** Powered by [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) (`1.77.4`) — fast native Kotlin app using `ZXing-C++`, completely offline with **no ads**, **no Google Play Services required**, and built-in **Persian (`فارسی`) UI support**.

The Android build uses its own package ID (`io.github.mmalborzi1384.qrcodetoolkit`) and app name (`QR Code Toolkit`) so it installs cleanly side-by-side with the upstream Binary Eye app.

---

## Features

| Feature | Linux | Windows | Android |
| :--- | :---: | :---: | :---: |
| Scan from camera | ✅ | ✅ | ✅ |
| Decode from image file / gallery | ✅ | ✅ | ✅ |
| Generate QR codes | ✅ | ✅ | ✅ |
| Generate & read 1D/2D barcodes (EAN, Code 128, Aztec, PDF417, etc.) | — | — | ✅ |
| Auto-copy scanned text to clipboard | ✅ | ✅ | ✅ (configurable) |
| Generate QR from clipboard on startup | ✅ | ✅ | — |
| Open URLs in browser | ✅ | ✅ | ✅ (with phishing checks) |
| Connect to Wi-Fi QR codes | ✅ (NetworkManager / D-Bus) | ✅ (PyWiFi / `netsh`) | ✅ (WPA/WPA2/WPA3, system confirmation) |
| Scan history & export | — | — | ✅ |
| Works 100% offline | ✅ | ✅ | ✅ |
| Built-in Persian (`فارسی`) UI | — | — | ✅ |
| No ads / open source | ✅ | ✅ | ✅ |

---

## Repository Structure

```text
qr-code-toolkit/
├── desktop/                # Linux & Windows app (emendir/QR-ScanGen, Python / PyQt6)
├── mobile/                 # Android app (markusfisch/BinaryEye, Kotlin / ZXing-C++)
├── docs/
│   ├── en/                 # English guides
│   └── fa/                 # Persian guides (مستندات فارسی)
├── .github/workflows/
│   ├── ci.yml              # Continuous integration (Python, Gradle, Markdown links)
│   └── release.yml         # Multi-platform release (Linux, Windows, Android)
├── README.md               # English overview (this file)
├── README.fa.md            # Persian overview (راهنمای فارسی)
├── NOTICE.md               # Third-party attribution & exact upstream commits
├── CHANGELOG.md            # Release history
├── CONTRIBUTING.md         # Contribution guide
└── LICENSE                 # Root repository license
```

---

## Download & Installation

Prebuilt binaries for every tagged release (`v*`) are published on the [Releases page](https://github.com/mmalborzi1384/qr-code-toolkit/releases) along with `SHA256SUMS.txt`.

### Linux

- **Portable binary:** Download `QR-Code-Toolkit-linux-x86_64` (or `.tar.gz`), install `libzbar0` if not present, make it executable, and run:
  ```bash
  sudo apt install -y libzbar0
  chmod +x QR-Code-Toolkit-linux-x86_64
  ./QR-Code-Toolkit-linux-x86_64
  ```
- **From source:**
  ```bash
  sudo apt install -y python3-zbar libzbar0
  git clone https://github.com/mmalborzi1384/qr-code-toolkit.git
  cd qr-code-toolkit/desktop
  python3 -m venv .venv && source .venv/bin/activate
  pip install -r requirements.txt
  python3 src/main.py
  ```

### Windows

- **Portable `.exe`:** Download `QR-Code-Toolkit-windows-x86_64.exe` from Releases and run it directly. If `zbar` reports a missing DLL, install the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784).
- **From source:**
  ```powershell
  git clone https://github.com/mmalborzi1384/qr-code-toolkit.git
  cd qr-code-toolkit\desktop
  python -m venv .venv
  .venv\Scripts\activate
  pip install -r requirements.txt
  python src\main.py
  ```

### Android

- Download `QR-Code-Toolkit-android-*.apk` from the [Releases page](https://github.com/mmalborzi1384/qr-code-toolkit/releases) and install it on your device.
- Installs side-by-side with upstream Binary Eye (`applicationId: io.github.mmalborzi1384.qrcodetoolkit`).
- To switch to Persian inside the app, follow your Android system language or select **فارسی** in **Settings**.

---

## Documentation

| Guide | English | فارسی |
| :--- | :--- | :--- |
| **Architecture & Design** | [docs/en/architecture.md](docs/en/architecture.md) | [docs/fa/architecture.md](docs/fa/architecture.md) |
| **Desktop Guide (Linux & Windows)** | [docs/en/desktop-guide.md](docs/en/desktop-guide.md) | [docs/fa/desktop-guide.md](docs/fa/desktop-guide.md) |
| **Mobile Guide (Android & Signing)** | [docs/en/mobile-guide.md](docs/en/mobile-guide.md) | [docs/fa/mobile-guide.md](docs/fa/mobile-guide.md) |
| **Syncing Upstream Updates** | [docs/en/upstream-sync.md](docs/en/upstream-sync.md) | [docs/fa/upstream-sync.md](docs/fa/upstream-sync.md) |

See also: [NOTICE.md](NOTICE.md) · [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Credits & Licensing

This repository would not exist without the excellent work of both upstream authors:

- **[`desktop/`](desktop/)** — [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) by **Emendir**, dual-licensed under **MIT-0 OR CC0-1.0** ([`desktop/LICENSE`](desktop/LICENSE), [`desktop/LICENSE-CC0`](desktop/LICENSE-CC0)).
- **[`mobile/`](mobile/)** — [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) by **Markus Fisch**, licensed under the **MIT License** ([`mobile/LICENSE`](mobile/LICENSE)).
- **Root packaging, workflows & documentation** — **MIT License** ([`LICENSE`](LICENSE)).

For exact imported commit hashes and a list of minimal modifications, see [NOTICE.md](NOTICE.md).
