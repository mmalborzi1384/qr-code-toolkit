<div dir="rtl">

# همگام‌سازی با پروژه‌های اصلی (Upstream Sync)

[فارسی](upstream-sync.md) · [English](../en/upstream-sync.md)

این راهنما توضیح می‌دهد چگونه نسخه‌های جدید [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) و [`markusfisch/BinaryEye`](https://github.com/markusfisch/BinaryEye) را وارد مخزن کنید، در حالی که تغییرات حداقلی ما حفظ شوند.

کامیت‌های پایه در فایل [`NOTICE.md`](../../NOTICE.md) ثبت شده‌اند:
- `desktop/`: مخزن `emendir/QR-ScanGen` روی کامیت `161b51676ef0ce1661cf47b6a7127759ae71a3b7` (نسخه `2.3.0`)
- `mobile/`: مخزن `markusfisch/BinaryEye` روی کامیت `8806e31d0e814bad80680fb0253a74541669eb98` (نسخه `1.77.4`)

## به‌روزرسانی `desktop/` (`QR-ScanGen`)

چون پوشه `desktop/` هیچ تغییر منطقی نسبت به نسخه اصلی ندارد، همگام‌سازی آن بسیار ساده است:

1. یک برنچ جدید بسازید:

<div dir="ltr">

```bash
git checkout -b chore/sync-desktop-upstream
```

</div>

2. آخرین نسخه را در `/tmp` کلون کنید:

<div dir="ltr">

```bash
rm -rf /tmp/qr-scangen-sync
git clone --depth=1 https://github.com/emendir/QR-ScanGen.git /tmp/qr-scangen-sync
```

</div>

3. فایل‌ها را جایگزین کنید (بدون `.git/`):

<div dir="ltr">

```bash
rsync -a --delete --exclude='.git' /tmp/qr-scangen-sync/ desktop/
git -C /tmp/qr-scangen-sync rev-parse HEAD
rm -rf /tmp/qr-scangen-sync
```

</div>

4. سینتکس پایتون و مسیر فایل‌های آیکون (`Icon.svg` و `qr-scangen.ico`) را بررسی کنید:

<div dir="ltr">

```bash
python3 -m py_compile desktop/src/main.py desktop/src/qr_scangen/*.py
```

</div>

5. نسخه و هش کامیت جدید را در `NOTICE.md`، `CHANGELOG.md` و READMEها به‌روز کنید و یک PR باز کنید.

## به‌روزرسانی `mobile/` (`BinaryEye`)

1. یک برنچ جدید بسازید:

<div dir="ltr">

```bash
git checkout -b chore/sync-mobile-upstream
```

</div>

2. آخرین نسخه را در `/tmp` کلون کنید:

<div dir="ltr">

```bash
rm -rf /tmp/binaryeye-sync
git clone --depth=1 https://github.com/markusfisch/BinaryEye.git /tmp/binaryeye-sync
```

</div>

3. فایل‌ها را جایگزین کنید (بدون `.git/`):

<div dir="ltr">

```bash
rsync -a --delete --exclude='.git' /tmp/binaryeye-sync/ mobile/
git -C /tmp/binaryeye-sync rev-parse HEAD
rm -rf /tmp/binaryeye-sync
```

</div>

4. این ۵ تغییر حداقلی ثبت‌شده در [`NOTICE.md`](../../NOTICE.md) را مجدداً اعمال کنید:
   - `mobile/app/build.gradle`: افزودن `applicationId "io.github.mmalborzi1384.qrcodetoolkit"` و قرار دادن شرط `if (System.getenv('ANDROID_KEYFILE'))` دور `signingConfig signingConfigs.release`.
   - `mobile/settings.gradle`: تنظیم `rootProject.name = "QR Code Toolkit"`.
   - `mobile/app/src/main/res/values/donottranslate.xml`: تنظیم `app_name` روی `QR Code Toolkit` و `project_url` روی `https://github.com/mmalborzi1384/qr-code-toolkit`.
   - `mobile/app/src/main/AndroidManifest.xml`: حذف `android:autoVerify="true"` از intent-filterهای `markusfisch.de`.
   - `mobile/app/src/main/res/xml/shortcuts.xml`: تغییر `android:targetPackage` به `io.github.mmalborzi1384.qrcodetoolkit`.

5. تست‌ها و بیلد اندروید را اجرا کنید:

<div dir="ltr">

```bash
cd mobile && ./gradlew testDebugUnitTest assembleDebug
```

</div>

6. فایل‌های `NOTICE.md` و `CHANGELOG.md` را به‌روز کنید و یک PR باز کنید.

</div>
