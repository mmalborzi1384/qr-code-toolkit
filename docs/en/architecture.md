# Architecture & Design

[English](architecture.md) · [فارسی](../fa/architecture.md)

## Why a Monorepo of Two Proven Apps?

When bringing QR scanning and generation to **Linux, Windows, and Android**, there are two naive alternatives that do not pay off:

1. **Porting `QR-ScanGen` (PyQt6 + `libzbar`) to Android:** Desktop Qt Widgets are not designed for touch screens, bundling Python + Qt + ZBar produces large binaries (40–100 MB), and mobile camera focus/lifecycle handling is fragile.
2. **Porting `BinaryEye` (Android Kotlin + XML layouts) to Linux/Windows:** BinaryEye uses traditional Android `Activity` and XML `res/layout` views, Android-specific camera APIs, and Android system services. Porting it to desktop would mean rewriting ~85–90% of the application from scratch.

Instead, **QR Code Toolkit** pairs the best lightweight, offline, open-source tool on each side inside a single repository with unified CI/CD and documentation:

- **`desktop/`** keeps [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) intact for Linux and Windows.
- **`mobile/`** uses [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) for Android with minimal rebranding so it installs side-by-side with the upstream app and remains easy to sync.

## High-Level Diagram

```mermaid
flowchart TB
    Repo["qr-code-toolkit (Monorepo)"]
    Repo --> Desktop["desktop/ (emendir/QR-ScanGen)\nPython 3 + PyQt6 + pyzbar"]
    Repo --> Mobile["mobile/ (markusfisch/BinaryEye)\nKotlin + CameraX + ZXing-C++"]
    Repo --> Docs["docs/ (en/ & fa/)\nREADME.md & README.fa.md"]
    Repo --> CI[".github/workflows/\nci.yml & release.yml"]

    Desktop --> Linux["Linux x86_64 Binary"]
    Desktop --> Windows["Windows x86_64 .exe"]
    Mobile --> Android["Android APK (incl. Persian UI)"]
    CI --> Release["Unified GitHub Release\n+ SHA256SUMS.txt"]
    Linux --> Release
    Windows --> Release
    Android --> Release
```

## Directory Map

| Path | Responsibility |
| :--- | :--- |
| `desktop/` | Complete Python/PyQt6 desktop application (`src/`, `packaging/`, `pyproject.toml`, `requirements.txt`, upstream licenses). |
| `mobile/` | Complete Android Gradle project (`app/`, `gradle/`, `gradlew`, upstream MIT `LICENSE`). |
| `docs/en/` | English architecture, platform, and maintenance documentation. |
| `docs/fa/` | Persian (RTL) architecture, platform, and maintenance documentation. |
| `.github/workflows/ci.yml` | Runs Python syntax checks, Android unit tests + debug APK assembly, and markdown link validation on pushes and PRs. |
| `.github/workflows/release.yml` | Builds Linux, Windows, and Android artifacts in parallel and publishes a single GitHub Release on `v*` tags. |

## Design Principles

- **Minimal upstream delta:** Keep `desktop/` untouched and restrict `mobile/` edits to identity (`applicationId`, `app_name`, `project_url`, shortcut `targetPackage`, and optional signing guard).
- **100% offline & privacy-first:** Neither app requires cloud APIs, telemetry, or Google Play Services.
- **License fidelity:** Preserve `desktop/LICENSE`, `desktop/LICENSE-CC0`, and `mobile/LICENSE` (`Copyright (c) Markus Fisch`).
- **Bilingual parity:** Every top-level guide exists in both English (`docs/en/`) and Persian (`docs/fa/`).
