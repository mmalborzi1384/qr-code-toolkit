<div dir="rtl">

# راهنمای دسکتاپ (لینوکس و ویندوز)

[فارسی](desktop-guide.md) · [English](../en/desktop-guide.md)

نسخه دسکتاپ در پوشه [`desktop/`](../../desktop/) بر پایه [`emendir/QR-ScanGen`](https://github.com/emendir/QR-ScanGen) (نسخه `2.3.0`) ساخته شده و از **Python 3**، **PyQt6** و **`pyzbar`** استفاده می‌کند.

## پیش‌نیازهای سیستمی

### لینوکس (Debian / Ubuntu)
- کتابخانه **`libzbar0` / `python3-zbar`** برای رمزگشایی QR Code از دوربین و تصویر ضروری است.
- برای بیلد فایل اجرایی مستقل روی سیستم خودتان، این بسته‌ها را نصب کنید:

<div dir="ltr">

```bash
sudo apt-get update
sudo apt-get install -y \
  python3-zbar libzbar0 \
  libegl1 libgl1 libxkbcommon-x11-0 \
  libdbus-1-3 libsystemd-dev pkg-config build-essential
```

</div>

- **اتصال خودکار به Wi-Fi:** از طریق NetworkManager و D-Bus (`sdbus-networkmanager`) انجام می‌شود. اگر از نسخه Flatpak استفاده می‌کنید، دسترسی `system-bus` را فعال کنید:

<div dir="ltr">

```bash
flatpak override --user --socket=system-bus tech.emendir.QR-ScanGen
```

</div>

### ویندوز
- اگر هنگام اجرا خطای نبود فایل DLL مربوط به `zbar` نمایش داده شد، بسته [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=40784) را نصب کنید.
- اتصال خودکار به Wi-Fi از طریق `pywifi` و `comtypes` انجام می‌شود.

## اجرا از سورس

### لینوکس

<div dir="ltr">

```bash
cd desktop
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 src/main.py
```

</div>

### ویندوز (PowerShell)

<div dir="ltr">

```powershell
cd desktop
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python src\main.py
```

</div>

## بیلد فایل اجرایی مستقل (PyInstaller)

### لینوکس (`x86_64`)

<div dir="ltr">

```bash
cd desktop
pip install -r requirements.txt pyinstaller
pyinstaller \
  --name QR-Code-Toolkit \
  --windowed \
  --onefile \
  --hidden-import pywifi \
  --hidden-import pyzbar \
  --hidden-import qrcode \
  --hidden-import PyQt6 \
  --exclude-module PyQt5 \
  --add-data "src/qr_scangen/Icon.svg:." \
  src/main.py
```

</div>

فایل خروجی در مسیر `desktop/dist/QR-Code-Toolkit` ساخته می‌شود.

### ویندوز (`x86_64`، PowerShell)

<div dir="ltr">

```powershell
cd desktop
pip install -r requirements.txt pyinstaller
$pyzbarDir = python -c "import os, pyzbar; print(os.path.dirname(pyzbar.__file__))"
$libIconv = Join-Path $pyzbarDir "libiconv.dll"
$libZbar = Join-Path $pyzbarDir "libzbar-64.dll"
pyinstaller `
  --name QR-Code-Toolkit `
  --windowed `
  --onefile `
  --icon packaging/build_runners/share/qr-scangen.ico `
  --hidden-import pywifi `
  --hidden-import pyzbar `
  --hidden-import qrcode `
  --hidden-import PyQt6 `
  --exclude-module PyQt5 `
  --add-data "src/qr_scangen/Icon.svg;." `
  --add-binary "$libIconv;." `
  --add-binary "$libZbar;." `
  src/main.py
```

</div>

فایل خروجی در مسیر `desktop/dist/QR-Code-Toolkit.exe` ساخته می‌شود.

## محل ذخیره تنظیمات

برنامه تنظیمات خود را به صورت JSON در مسیر استاندارد تنظیمات سیستم‌عامل (در لینوکس معمولاً `~/.config/QR-ScanGen/config.json`) ذخیره می‌کند.

## عیب‌یابی

- **شناخته نشدن دوربین در لینوکس:** مطمئن شوید کاربر شما عضو گروه `video` است و برنامه دیگری دستگاه `/dev/video*` را اشغال نکرده است.
- **همگام‌سازی کلیپ‌بورد در Wayland:** اگر متن کلیپ‌بورد بلافاصله نمایش داده نشد، یک بار روی پنجره برنامه کلیک کنید تا فوکوس بگیرد.
- **خطای `Unable to find zbar shared library`:** در لینوکس بسته `libzbar0` و در ویندوز Visual C++ Redistributable را نصب کنید.

</div>
