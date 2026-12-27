<div dir="rtl">

# معماری و طراحی

[فارسی](architecture.md) · [English](../en/architecture.md)

## چرا یک مخزن یکپارچه از دو پروژه بالغ؟

برای پوشش همزمان **لینوکس، ویندوز و اندروید** در حوزه اسکن و تولید QR Code، دو راهکار ساده وجود دارد که هیچ‌کدام از نظر فنی و نگهداری به‌صرفه نیستند:

1. **پورت کردن `QR-ScanGen` (PyQt6 + `libzbar`) به اندروید:** ویجت‌های دسکتاپ Qt برای صفحه‌های لمسی طراحی نشده‌اند، خروجی آن بسیار حجیم (۴۰ تا ۱۰۰ مگابایت) می‌شود و مدیریت دوربین و فوکوس در موبایل پیچیده و شکننده است.
2. **پورت کردن `BinaryEye` (Kotlin + XML اندروید) به لینوکس/ویندوز:** تمام رابط کاربری آن وابسته به `Activity` و فایل‌های `res/layout` اندروید، APIهای دوربین اندروید و سرویس‌های سیستمی اندروید است. انتقال آن به دسکتاپ عملاً نیازمند بازنویسی ۸۵ تا ۹۰ درصد برنامه از صفر است.

به همین دلیل **QR Code Toolkit** بهترین ابزار متن‌باز، آفلاین و سبک هر پلتفرم را در یک مخزن واحد (Monorepo) با بیلد، Release و مستندات دوزبانه یکپارچه کرده است:

- **بخش دسکتاپ (`desktop/`):** حفظ کامل [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) برای لینوکس و ویندوز.
- **بخش موبایل (`mobile/`):** استفاده از [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) برای اندروید با حداقل تغییرات (فقط هویت برنامه) تا بدون تداخل کنار نسخه اصلی نصب شود و آپدیت گرفتن از پروژه اصلی ساده بماند.

## نمودار کلی معماری

<div dir="ltr">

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

</div>

## ساختار پوشه‌ها

| مسیر | مسئولیت |
| :--- | :--- |
| `desktop/` | اپلیکیشن کامل دسکتاپ با پایتون و PyQt6 (`src/`، `packaging/`، `pyproject.toml`، `requirements.txt` و لایسنس‌ها). |
| `mobile/` | پروژه کامل اندروید با Gradle و Kotlin (`app/`، `gradle/`، `gradlew` و لایسنس MIT). |
| `docs/fa/` | مستندات فارسی (راست‌به‌چپ) درباره معماری، نصب، بیلد و نگهداری. |
| `docs/en/` | مستندات انگلیسی معادل. |
| `.github/workflows/ci.yml` | بررسی سینتکس پایتون، اجرای تست‌های اندروید و بیلد APK دیباگ، و اعتبارسنجی لینک‌های مستندات. |
| `.github/workflows/release.yml` | بیلد موازی لینوکس، ویندوز و اندروید و انتشار Release یکپارچه روی تگ‌های `v*`. |

## اصول طراحی

- **حداقل تغییر روی کد پروژه‌های مرجع:** بخش `desktop/` بدون تغییر باقی می‌ماند و در `mobile/` فقط شناسه بسته (`applicationId`)، نام نمایشی، آدرس پروژه، `targetPackage` میانبرها و شرط اختیاری امضای Release تغییر کرده‌اند.
- **کاملاً آفلاین و احترام به حریم خصوصی:** هیچ‌کدام از دو اپ نیازی به اینترنت، ردیابی یا Google Play Services ندارند.
- **پایبندی به لایسنس‌ها:** فایل‌های `desktop/LICENSE`، `desktop/LICENSE-CC0` و `mobile/LICENSE` (`Copyright (c) Markus Fisch`) دست‌نخورده حفظ شده‌اند.
- **برابری دوزبانه:** تمامی راهنماهای اصلی در هر دو زبان فارسی (`docs/fa/`) و انگلیسی (`docs/en/`) موجود هستند.

</div>
