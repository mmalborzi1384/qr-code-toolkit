# Mobile Guide (Android)

[English](mobile-guide.md) · [فارسی](../fa/mobile-guide.md)

The Android application in [`mobile/`](../../mobile/) is based on [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) (`1.77.4`, Kotlin + CameraX + `ZXing-C++`).

## Highlights

- **Fast offline scanning:** Powered by `ZXing-C++` — no Google Play Services, no internet, no ads.
- **Wide format support:** QR Code, Micro QR, rMQR, Data Matrix, Aztec, PDF417, EAN-8/13, UPC-A/E, Code 39/93/128, Codabar, ITF, RSS-14, and more.
- **Wi-Fi QR support:** Parses WPA/WPA2/WPA3/WEP credentials and uses Android's standard network suggestion / confirmation flow (Android 10+ requires user confirmation for security).
- **Persian (`فارسی`) localization:** Built-in `values-fa/strings.xml` translation included out of the box.
- **Side-by-side install:** Uses `applicationId "io.github.mmalborzi1384.qrcodetoolkit"` so it does not conflict with upstream Binary Eye (`de.markusfisch.android.binaryeye`).

## Local Requirements

- **JDK 21** (required by the current Gradle 9.x / AGP 9.x toolchain)
- **Android SDK** with `compileSdk 37` and accepted licenses

## Building & Testing Locally

```bash
cd mobile
chmod +x gradlew
./gradlew testDebugUnitTest assembleDebug
```

The debug APK is written to:
```text
mobile/app/build/outputs/apk/debug/app-debug.apk
```

### Unsigned Release Build (Local)
Because `signingConfig signingConfigs.release` in [`mobile/app/build.gradle`](../../mobile/app/build.gradle) is guarded behind `ANDROID_KEYFILE`, you can also verify release compilation without a keystore:
```bash
cd mobile
./gradlew assembleRelease
```

## Signing Release APKs in GitHub Actions

By default, [`.github/workflows/release.yml`](../../.github/workflows/release.yml) builds an **installable debug APK** when signing secrets are not set. To ship a **signed release APK** on tagged releases (`v*`), add these 4 repository secrets under **Settings → Secrets and variables → Actions**:

| Secret Name | Value |
| :--- | :--- |
| `ANDROID_KEYSTORE_BASE64` | Base64-encoded `.jks` / `.keystore` file (`base64 -w0 release.keystore`) |
| `ANDROID_KEY_ALIAS` | Key alias inside the keystore |
| `ANDROID_KEY_PASSWORD` | Password for the key |
| `ANDROID_STORE_PASSWORD` | Password for the keystore |

Once configured, the `build-android` job automatically decodes the keystore, runs `./gradlew assembleRelease`, and publishes `QR-Code-Toolkit-android-release.apk`.

## Generating a Keystore (If Needed)

```bash
keytool -genkeypair -v \
  -keystore release.keystore \
  -alias qr-code-toolkit \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

> **Security:** Never commit `release.keystore` or any `*.jks` file to git. Both are already excluded in the root `.gitignore`.
