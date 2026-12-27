# Syncing Upstream Updates

[English](upstream-sync.md) · [فارسی](../fa/upstream-sync.md)

This guide explains how to update `desktop/` from [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) and `mobile/` from [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) while preserving our minimal customizations.

Baseline imported commits are tracked in [`NOTICE.md`](../../NOTICE.md):
- `desktop/`: `emendir/QR-ScanGen` @ `161b51676ef0ce1661cf47b6a7127759ae71a3b7` (`2.3.0`)
- `mobile/`: `markusfisch/BinaryEye` @ `8806e31d0e814bad80680fb0253a74541669eb98` (`1.77.4`)

## Updating `desktop/` (`QR-ScanGen`)

Because `desktop/` carries zero runtime modifications, syncing is straightforward:

1. Create a branch:
   ```bash
   git checkout -b chore/sync-desktop-upstream
   ```
2. Clone the latest upstream into `/tmp`:
   ```bash
   rm -rf /tmp/qr-scangen-sync
   git clone --depth=1 https://github.com/emendir/QR-ScanGen.git /tmp/qr-scangen-sync
   ```
3. Replace `desktop/` (excluding `.git/`):
   ```bash
   rsync -a --delete --exclude='.git' /tmp/qr-scangen-sync/ desktop/
   git -C /tmp/qr-scangen-sync rev-parse HEAD
   rm -rf /tmp/qr-scangen-sync
   ```
4. Verify Python syntax and check whether asset paths (`Icon.svg`, `qr-scangen.ico`) changed:
   ```bash
   python3 -m py_compile desktop/src/main.py desktop/src/qr_scangen/*.py
   ```
5. Update the version and commit SHA in `NOTICE.md`, `CHANGELOG.md`, and READMEs, then open a PR.

## Updating `mobile/` (`BinaryEye`)

1. Create a branch:
   ```bash
   git checkout -b chore/sync-mobile-upstream
   ```
2. Clone the latest upstream into `/tmp`:
   ```bash
   rm -rf /tmp/binaryeye-sync
   git clone --depth=1 https://github.com/markusfisch/BinaryEye.git /tmp/binaryeye-sync
   ```
3. Replace `mobile/` (excluding `.git/`):
   ```bash
   rsync -a --delete --exclude='.git' /tmp/binaryeye-sync/ mobile/
   git -C /tmp/binaryeye-sync rev-parse HEAD
   rm -rf /tmp/binaryeye-sync
   ```
4. Re-apply the 5 minimal edits listed in [`NOTICE.md`](../../NOTICE.md):
   - `mobile/app/build.gradle`: add `applicationId "io.github.mmalborzi1384.qrcodetoolkit"` and guard `signingConfig signingConfigs.release` behind `if (System.getenv('ANDROID_KEYFILE'))`.
   - `mobile/settings.gradle`: set `rootProject.name = "QR Code Toolkit"`.
   - `mobile/app/src/main/res/values/donottranslate.xml`: set `app_name` to `QR Code Toolkit` and `project_url` to `https://github.com/mmalborzi1384/qr-code-toolkit`.
   - `mobile/app/src/main/AndroidManifest.xml`: remove `android:autoVerify="true"` from the `markusfisch.de` intent filters.
   - `mobile/app/src/main/res/xml/shortcuts.xml`: set `android:targetPackage="io.github.mmalborzi1384.qrcodetoolkit"`.
5. Run tests and build:
   ```bash
   cd mobile && ./gradlew testDebugUnitTest assembleDebug
   ```
6. Update `NOTICE.md` and `CHANGELOG.md`, then open a PR.
