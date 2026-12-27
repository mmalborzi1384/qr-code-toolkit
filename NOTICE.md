# Third-Party Notices & Attribution

`qr-code-toolkit` combines two open-source projects in a single monorepo with unified CI/CD workflows and bilingual (English & Persian) documentation.

## Upstream Components

| Directory | Project | Author | License | Version Imported | Upstream Commit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`desktop/`](desktop/) | [emendir/QR-ScanGen](https://github.com/emendir/QR-ScanGen) | Emendir | MIT-0 OR CC0-1.0 ([`LICENSE`](desktop/LICENSE), [`LICENSE-CC0`](desktop/LICENSE-CC0)) | `2.3.0` | `161b51676ef0ce1661cf47b6a7127759ae71a3b7` |
| [`mobile/`](mobile/) | [markusfisch/BinaryEye](https://github.com/markusfisch/BinaryEye) | Markus Fisch | MIT ([`LICENSE`](mobile/LICENSE)) | `1.77.4` (`versionCode 189`) | `8806e31d0e814bad80680fb0253a74541669eb98` |

## Modifications Made

### `desktop/`
- Kept identical to upstream `emendir/QR-ScanGen` with no runtime logic modifications.

### `mobile/`
- Added `applicationId "io.github.mmalborzi1384.qrcodetoolkit"` in [`mobile/app/build.gradle`](mobile/app/build.gradle) so it installs side-by-side with upstream Binary Eye.
- Guarded `signingConfig signingConfigs.release` behind `ANDROID_KEYFILE` in [`mobile/app/build.gradle`](mobile/app/build.gradle).
- Updated `rootProject.name` in [`mobile/settings.gradle`](mobile/settings.gradle) to `QR Code Toolkit`.
- Updated `app_name` and `project_url` in [`mobile/app/src/main/res/values/donottranslate.xml`](mobile/app/src/main/res/values/donottranslate.xml).
- Removed `android:autoVerify="true"` from the upstream `markusfisch.de` intent filters in [`mobile/app/src/main/AndroidManifest.xml`](mobile/app/src/main/AndroidManifest.xml).
- Updated `android:targetPackage` in [`mobile/app/src/main/res/xml/shortcuts.xml`](mobile/app/src/main/res/xml/shortcuts.xml) to match the new `applicationId`.
- Preserved [`mobile/LICENSE`](mobile/LICENSE) (`Copyright (c) Markus Fisch`) and all existing source licenses unchanged.

## Key Runtime Libraries

- **Desktop (`desktop/`):** Python 3, PyQt6, `pyzbar` / `libzbar`, `qrcode`, `Pillow`, `opencv-python`, `pywifi`, `sdbus-networkmanager` (Linux), `comtypes` (Windows).
- **Mobile (`mobile/`):** Kotlin, AndroidX CameraX, Material Components, `com.github.markusfisch:zxing-cpp`, `ScalingImageView`, `vdstools`, Bouncy Castle.
