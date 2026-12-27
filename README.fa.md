<div dir="rtl">

<div align="center">

# QR Code Toolkit

**ابزار یکپارچه، متن‌باز و کراس‌پلتفرم اسکن و تولید QR Code و بارکد برای لینوکس، ویندوز و اندروید**

[🇮🇷 فارسی](README.fa.md) · [🇬🇧 English](README.md)

[![CI](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/ci.yml)
[![Release](https://github.com/mmalborzi1384/qr-code-toolkit/actions/workflows/release.yml/badge.svg)](https://github.com/mmalborzi1384/qr-code-toolkit/releases)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20Android-blue)](#قابلیت‌ها)
[![License](https://img.shields.io/badge/license-MIT%20%7C%20MIT--0%20%7C%20CC0-green)](NOTICE.md)

</div>

---

## معرفی

پروژه **QR Code Toolkit** دو پروژه متن‌باز، بالغ و حریم‌خصوصی‌محور را در یک مخزن یکپارچه (Monorepo) با بیلد، انتشار (Release) و مستندات دوزبانه فارسی و انگلیسی گرد هم آورده است:

- **نسخه دسکتاپ (Linux و Windows):** بر پایه [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) (نسخه `2.3.0`) — یک ابزار سبک با پایتون و PyQt6 و رابط کاربری تک‌پنجره‌ای برای اسکن و تولید سریع QR Code.
- **نسخه موبایل (Android):** بر پایه [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) (نسخه `1.77.4`) — اپلیکیشن نیتیو و سریع Kotlin با موتور `ZXing-C++`، کاملاً آفلاین، **بدون تبلیغات**، **بدون نیاز به سرویس‌های گوگل (Google Play Services)** و با **پشتیبانی کامل از زبان فارسی**.

نسخه اندروید دارای شناسه بسته مستقل (`io.github.mmalborzi1384.qrcodetoolkit`) و نام `QR Code Toolkit` است؛ بنابراین بدون هیچ تداخلی در کنار نسخه اصلی Binary Eye روی گوشی نصب می‌شود.

---

## قابلیت‌ها

| قابلیت | لینوکس | ویندوز | اندروید |
| :--- | :---: | :---: | :---: |
| اسکن با دوربین | ✅ | ✅ | ✅ |
| خواندن QR از فایل تصویر / گالری | ✅ | ✅ | ✅ |
| تولید QR Code | ✅ | ✅ | ✅ |
| پشتیبانی از انواع بارکدهای ۱بعدی و ۲بعدی (EAN، Code 128، Aztec، PDF417 و...) | — | — | ✅ |
| کپی خودکار متن اسکن‌شده در کلیپ‌بورد | ✅ | ✅ | ✅ (قابل تنظیم) |
| تولید خودکار QR از کلیپ‌بورد هنگام باز شدن برنامه | ✅ | ✅ | — |
| باز کردن لینک‌ها در مرورگر | ✅ | ✅ | ✅ (همراه با هشدار فیشینگ) |
| اتصال به شبکه‌های Wi-Fi از طریق QR Code | ✅ (NetworkManager / D-Bus) | ✅ (PyWiFi / `netsh`) | ✅ (WPA/WPA2/WPA3 با تایید سیستم) |
| تاریخچه اسکن و خروجی گرفتن | — | — | ✅ |
| عملکرد ۱۰۰٪ آفلاین | ✅ | ✅ | ✅ |
| رابط کاربری فارسی داخلی | — | — | ✅ |
| بدون تبلیغات و کاملاً متن‌باز | ✅ | ✅ | ✅ |

---

## ساختار مخزن

<div dir="ltr">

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
├── README.md               # English overview
├── README.fa.md            # Persian overview (این فایل)
├── NOTICE.md               # Third-party attribution & exact upstream commits
├── CHANGELOG.md            # Release history
├── CONTRIBUTING.md         # Contribution guide
└── LICENSE                 # Root repository license
```

</div>

---

## دانلود و نصب

فایل‌های اجرایی آماده برای هر نسخه تگ‌شده (`v*`) به همراه فایل `SHA256SUMS.txt` در [صفحه Releases](https://github.com/mmalborzi1384/qr-code-toolkit/releases) منتشر می‌شوند.

### لینوکس (Linux)

- **فایل اجرایی پرتابل:** فایل `QR-Code-Toolkit-linux-x86_64` (یا `.tar.gz`) را دانلود کنید، در صورت نبود `libzbar0` آن را نصب کرده و اجرا کنید:

<div dir="ltr">

```bash
sudo apt install -y libzbar0
chmod +x QR-Code-Toolkit-linux-x86_64
./QR-Code-Toolkit-linux-x86_64
```

</div>

- **اجرا از سورس:**

<div dir="ltr">

```bash
sudo apt install -y python3-zbar libzbar0
git clone https://github.com/mmalborzi1384/qr-code-toolkit.git
cd qr-code-toolkit/desktop
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 src/main.py
```

</div>

### ویندوز (Windows)

- **فایل پرتابل `.exe`:** فایل `QR-Code-Toolkit-windows-x86_64.exe` را از صفحه Releases دانلود و اجرا کنید. اگر خطای نبود DLL مربوط به `zbar` نمایش داده شد، بسته [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784) را نصب کنید.
- **اجرا از سورس:**

<div dir="ltr">

```powershell
git clone https://github.com/mmalborzi1384/qr-code-toolkit.git
cd qr-code-toolkit\desktop
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python src\main.py
```

</div>

### اندروید (Android)

- فایل `QR-Code-Toolkit-android-*.apk` را از [صفحه Releases](https://github.com/mmalborzi1384/qr-code-toolkit/releases) دانلود و نصب کنید.
- به‌دلیل شناسه مستقل (`io.github.mmalborzi1384.qrcodetoolkit`)، کنار نسخه اصلی Binary Eye نصب می‌شود.
- این نسخه به صورت داخلی از **زبان فارسی** پشتیبانی می‌کند (از طریق زبان سیستم یا تنظیمات داخل برنامه).

---

## مستندات تکمیلی

| راهنما | فارسی | English |
| :--- | :--- | :--- |
| **معماری و طراحی** | [docs/fa/architecture.md](docs/fa/architecture.md) | [docs/en/architecture.md](docs/en/architecture.md) |
| **راهنمای دسکتاپ (لینوکس و ویندوز)** | [docs/fa/desktop-guide.md](docs/fa/desktop-guide.md) | [docs/en/desktop-guide.md](docs/en/desktop-guide.md) |
| **راهنمای موبایل (اندروید و امضای APK)** | [docs/fa/mobile-guide.md](docs/fa/mobile-guide.md) | [docs/en/mobile-guide.md](docs/en/mobile-guide.md) |
| **همگام‌سازی با پروژه‌های اصلی (Upstream)** | [docs/fa/upstream-sync.md](docs/fa/upstream-sync.md) | [docs/en/upstream-sync.md](docs/en/upstream-sync.md) |

همچنین ببینید: [NOTICE.md](NOTICE.md) · [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

---

## قدردانی و لایسنس‌ها

این پروژه با تکیه بر زحمات توسعه‌دهندگان دو پروژه متن‌باز زیر ساخته شده است:

- **بخش دسکتاپ ([`desktop/`](desktop/)):** برگرفته از [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) اثر **Emendir** با لایسنس دوگانه **MIT-0 یا CC0-1.0** ([`desktop/LICENSE`](desktop/LICENSE)، [`desktop/LICENSE-CC0`](desktop/LICENSE-CC0)).
- **بخش موبایل ([`mobile/`](mobile/)):** برگرفته از [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) اثر **Markus Fisch** با لایسنس **MIT** ([`mobile/LICENSE`](mobile/LICENSE)).
- **اسکریپت‌های بیلد، مستندات و ساختار یکپارچه مخزن:** تحت لایسنس **MIT** ([`LICENSE`](LICENSE)).

برای مشاهده هش دقیق کامیت‌های مرجع و فهرست تغییرات اعمال‌شده، به فایل [NOTICE.md](NOTICE.md) مراجعه کنید.

</div>
