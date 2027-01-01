<div align="center">

<img src="icon.png" width="96" alt="Zajil icon: a pigeon carrying a file">

# Zajil · زاجل

**Send photos, videos and files between your Android phone and your TV, over Wi-Fi.**

![Newest version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAW5X%2FZajil%2Fmain%2Fversion.json&query=%24.name&label=version&color=0C7A5E)
![Android 7.0 or later](https://img.shields.io/badge/Android-7.0%2B-0C7A5E)
![Android TV](https://img.shields.io/badge/Android_TV-supported-0C7A5E)
![Arabic and English](https://img.shields.io/badge/language-Arabic_%7C_English-0C7A5E)

### [Download the APK](https://github.com/AW5X/Zajil/raw/main/Zajil-1.4.apk)

[Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Use](#use) · [Permissions](#permissions) · [Changelog](CHANGELOG.md) · [بالعربية](#بالعربية)

</div>

![A phone sending four files to a TV, both showing the pigeon 64% of the way](screenshots/preview.jpg)

*Zajil* is Arabic for a homing pigeon. In the app, a pigeon carries your file from one device to the other, and its path is the progress bar.

## Features

- **Both ways:** phone to TV, and TV to phone.
- **Direct:** uses Wi-Fi Direct between the two devices, and falls back to your shared network when that is not possible.
- **Any file type:** photos, videos, music, APK, PDF and more, up to 1000 files at a time.
- **Nothing arrives without your approval:** accept once, or always from a device you trust.
- **Made for the remote:** the TV version works fully with the arrow keys and OK, and opens pictures, video and music by itself.
- **Arabic and English:** follows the device's language, or the one you choose in the settings.
- **Updates inside the app:** a new version shows up by itself, on the phone and on the TV, and installs with one button.
- **One small APK** for both phone and TV, under 1 MB.

## Screenshots

### On the TV

<p align="center">
  <img src="screenshots/tv-1-home.jpg" width="49%" alt="TV home screen with the files received last">
  <img src="screenshots/tv-3-arrived.jpg" width="49%" alt="Four files have arrived, with a button to show them on screen">
</p>

### On the phone

<p align="center">
  <img src="screenshots/phone-1-home.jpg" width="32%" alt="Home screen with a TV found and ready to receive">
  <img src="screenshots/phone-2-sending.jpg" width="32%" alt="Files on their way from the phone to the TV">
  <img src="screenshots/phone-3-approval.jpg" width="32%" alt="Question asking whether to accept files from the TV">
  <img src="screenshots/phone-4-options.jpg" width="32%" alt="Options for a received picture">
  <img src="screenshots/phone-5-dark.jpg" width="32%" alt="Searching for the TV in dark mode">
</p>

Names and numbers in the pictures are examples.

## Requirements

- Android 7.0 or later on both devices.
- An Android TV or a TV box, such as a Xiaomi TV box.
- Both devices on the same network, so they can find each other.

## Install

1. [Download the APK](https://github.com/AW5X/Zajil/raw/main/Zajil-1.4.apk) and open it on your phone.
2. On the TV, install the same APK. If the TV has a browser or the Downloader app, open Zajil on the phone and type the address it shows, such as `192.168.1.7:7070`, to get the app straight from your phone.

Android may ask you to allow installing apps from this source.

From version 1.4 on, Zajil updates itself: it looks for a newer version when you open it, at most every six hours. You can also look in the settings, under the gear. Versions before 1.4 need this one installed by hand, over the old one. The [changelog](CHANGELOG.md) lists what each version brought.

## Use

1. Open Zajil on both devices.
2. When the other device appears, choose **Gallery** or **Files** on the phone, or **Send files** on the TV.
3. Accept the request on the receiving device.

Received files are saved in `Download/Zajil`.

If the TV does not appear by itself, choose **Add by address** and type the address shown at the top of the TV's screen.

To change the language, tap the gear at the top of the screen.

## Permissions

| Permission | Why |
| --- | --- |
| Nearby devices (Location on Android 12 and earlier) | Required by Android for Wi-Fi Direct. Zajil does not read your location. |
| Notifications | To show progress and requests while the app is in the background. |
| Files and media | To choose files on the TV, where Android has no file picker of its own, and to save received files on Android 9 and earlier. |
| Install apps | To install Zajil's own updates, and to open an APK you have received. |
| Internet | To move files between your devices, and to ask this repository for a newer version. |

## Privacy

There is no account and no server, and files go only from one of your devices to the other. The app goes online only to ask this repository for a newer version. Zajil does not add encryption of its own, so on a shared network use it only where you trust the network.

## Problems and ideas

Open an [issue](https://github.com/AW5X/Zajil/issues) and say which phone, TV and Android versions you use. This repository holds the app's releases and guide; the source code is not published here.

---

<div dir="rtl">

## بالعربية

**زاجل** تطبيق لنقل الصور والفيديو والملفات بين هاتف أندرويد والتلفاز عبر الواي فاي، بالاتجاهين. بلا سلك وبلا حساب، ولا يصلك شيء من دون موافقتك.

1. [نزّل ملف APK](https://github.com/AW5X/Zajil/raw/main/Zajil-1.4.apk)، وثبّته على الهاتف وعلى التلفاز.
2. افتح زاجل على الجهازين، وهما على الشبكة نفسها.
3. اختر الملفات، ثم وافق على الطلب من الجهاز الآخر.

تُحفظ الملفات المستلمة في مجلد `Download/Zajil`. يعمل التطبيق على أندرويد 7 فأحدث، بالعربية والإنكليزية، ويمكنك تغيير اللغة من رمز الترس أعلى الشاشة.

ابتداءً من النسخة 1.4، تظهر النسخ الجديدة داخل التطبيق على الهاتف والتلفاز، وتثبّتها بضغطة.

</div>

<!-- Installed apps read version.json and Zajil-*.apk from this folder to update themselves, and the Orion store shows icon.png: do not move them. -->
