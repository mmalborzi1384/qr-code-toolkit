<div dir="rtl">

# راهنمای موبایل (اندروید)

[فارسی](mobile-guide.md) · [English](../en/mobile-guide.md)

نسخه اندروید در پوشه [`mobile/`](../../mobile/) بر پایه [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) (نسخه `1.77.4`، زبان Kotlin + CameraX + موتور `ZXing-C++`) قرار دارد.

## ویژگی‌های کلیدی

- **اسکن سریع و کاملاً آفلاین:** مبتنی بر `ZXing-C++`، بدون نیاز به Google Play Services، بدون اینترنت و بدون تبلیغات.
- **پشتیبانی گسترده از فرمت‌ها:** QR Code، Micro QR، rMQR، Data Matrix، Aztec، PDF417، EAN-8/13، UPC-A/E، Code 39/93/128، Codabar، ITF، RSS-14 و موارد دیگر.
- **اتصال به شبکه‌های Wi-Fi:** پشتیبانی از WPA/WPA2/WPA3/WEP با استفاده از روش استاندارد پیشنهاد شبکه اندروید (در اندروید ۱۰ به بالا، سیستم‌عامل برای امنیت تایید کاربر را می‌خواهد).
- **پشتیبانی داخلی از زبان فارسی:** فایل ترجمه کامل `values-fa/strings.xml` به صورت پیش‌فرض در برنامه وجود دارد.
- **نصب همزمان کنار Binary Eye:** به‌دلیل استفاده از `applicationId` اختصاصی (`io.github.mmalborzi1384.qrcodetoolkit`) هیچ تداخلی با نسخه اصلی ایجاد نمی‌شود.

## پیش‌نیازهای بیلد محلی

- **JDK 21** (مورد نیاز برای Gradle 9.x / AGP 9.x)
- **Android SDK** با `compileSdk 37` و پذیرش لایسنس‌های SDK

## تست و بیلد محلی

<div dir="ltr">

```bash
cd mobile
chmod +x gradlew
./gradlew testDebugUnitTest assembleDebug
```

</div>

فایل APK دیباگ در مسیر زیر ایجاد می‌شود:

<div dir="ltr">

```text
mobile/app/build/outputs/apk/debug/app-debug.apk
```

</div>

### بیلد Release بدون امضا (محلی)
به‌دلیل شرط `if (System.getenv('ANDROID_KEYFILE'))` در فایل [`mobile/app/build.gradle`](../../mobile/app/build.gradle)، می‌توانید بیلد Release را بدون کلید امضا هم تست کنید:

<div dir="ltr">

```bash
cd mobile
./gradlew assembleRelease
```

</div>

## امضای خودکار APK در GitHub Actions

به‌صورت پیش‌فرض، ورک‌فلو [`.github/workflows/release.yml`](../../.github/workflows/release.yml) اگر کلیدهای امضا تنظیم نشده باشند، یک **APK دیباگ قابل نصب** می‌سازد. برای انتشار **APK امضاشده Release** روی تگ‌های `v*`، این ۴ Secret را در مسیر **Settings → Secrets and variables → Actions** مخزن تنظیم کنید:

| نام Secret | مقدار |
| :--- | :--- |
| `ANDROID_KEYSTORE_BASE64` | محتوای فایل `.jks` یا `.keystore` تبدیل‌شده به Base64 (`base64 -w0 release.keystore`) |
| `ANDROID_KEY_ALIAS` | نام Alias کلید داخل keystore |
| `ANDROID_KEY_PASSWORD` | رمز عبور کلید |
| `ANDROID_STORE_PASSWORD` | رمز عبور فایل keystore |

پس از تنظیم این مقادیر، جاب `build-android` به‌صورت خودکار keystore را رمزگشایی کرده، دستور `./gradlew assembleRelease` را اجرا می‌کند و فایل `QR-Code-Toolkit-android-release.apk` را منتشر می‌کند.

## ساخت Keystore جدید (در صورت نیاز)

<div dir="ltr">

```bash
keytool -genkeypair -v \
  -keystore release.keystore \
  -alias qr-code-toolkit \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

</div>

> **نکته امنیتی:** هرگز فایل `release.keystore` یا هیچ فایل `*.jks` را در Git کامیت نکنید. این پسوندها از قبل در `.gitignore` ریشه پروژه مسدود شده‌اند.

</div>
