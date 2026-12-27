# Contributing to QR Code Toolkit

Thank you for contributing to **QR Code Toolkit**!

## Repository Layout

- `desktop/` — Linux & Windows desktop app (based on `emendir/QR-ScanGen`, Python/PyQt6).
- `mobile/` — Android mobile app (based on `markusfisch/BinaryEye`, Kotlin/ZXing-C++).
- `docs/en/` — English documentation.
- `docs/fa/` — Persian (فارسی) documentation.
- `.github/workflows/` — Unified CI and multi-platform release pipelines.

## Guidelines

1. **Keep upstream changes minimal:** Both `desktop/` and `mobile/` track active upstream projects. If a fix belongs in `QR-ScanGen` or `BinaryEye`, consider contributing it upstream too, and document any local patch in `NOTICE.md`.
2. **Preserve licenses:** Never remove or alter `desktop/LICENSE`, `desktop/LICENSE-CC0`, or `mobile/LICENSE`.
3. **Update both languages:** When changing user-facing features, installation steps, or workflows, update both English (`README.md` / `docs/en/`) and Persian (`README.fa.md` / `docs/fa/`) documentation.
4. **Verify before opening a PR:**
   - Desktop Python syntax check:
     ```bash
     python3 -m py_compile desktop/src/main.py desktop/src/qr_scangen/*.py
     ```
   - Mobile unit tests and debug APK build:
     ```bash
     cd mobile && ./gradlew testDebugUnitTest assembleDebug
     ```
   - Docs links check: ensure all relative markdown links point to existing files.

## Pull Request Process

1. Fork the repository and create a branch from `main`.
2. Make focused, well-described commits.
3. Ensure GitHub Actions CI passes on your branch.
4. Open a Pull Request describing what changed and why.
