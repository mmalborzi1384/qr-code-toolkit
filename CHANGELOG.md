# Changelog

All notable changes to **QR Code Toolkit** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-27

### Added
- Unified monorepo combining:
  - **Desktop (`desktop/`)**: `emendir/QR-ScanGen` `2.3.0` (`161b51676ef0ce1661cf47b6a7127759ae71a3b7`) for Linux & Windows.
  - **Mobile (`mobile/`)**: `markusfisch/BinaryEye` `1.77.4` (`8806e31d0e814bad80680fb0253a74541669eb98`) for Android (including full built-in Persian localization `values-fa`).
- Minimal Android rebranding (`io.github.mmalborzi1384.qrcodetoolkit` / `QR Code Toolkit`) for side-by-side installation with upstream Binary Eye.
- Unified GitHub Actions CI workflow (`.github/workflows/ci.yml`) for desktop Python checks, Android unit tests + debug APK build, and documentation link validation.
- Unified multi-platform GitHub Actions Release workflow (`.github/workflows/release.yml`) building Linux binary, Windows `.exe`, and Android APK with `SHA256SUMS.txt`.
- Comprehensive bilingual documentation in English (`README.md`, `docs/en/`) and Persian (`README.fa.md`, `docs/fa/`).
- Root `LICENSE`, `NOTICE.md`, and `CONTRIBUTING.md`.
