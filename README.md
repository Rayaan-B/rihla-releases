# Rihla — Android builds

Rihla is a Qibla compass, prayer times and Islamic calendar app for Android. This repo holds the install files only. The source code is private.

## Current version

| | |
|---|---|
| File | `rihla-1.0.0.apk` |
| Version | 1.0.0 (version code 1) |
| Size | 73.6 MB |
| Needs | Android 7.0 (API level 24) or newer |
| SHA-256 | `bf4a4e78d220c56bbf7b8fa4f6537c8912cf3c2762d7e8015cddaa93462619a1` |

Get the file from the [latest release](../../releases/latest). Each release also attaches `rihla-1.0.0.apk.sha256`.

## Install

1. Download `rihla-1.0.0.apk` to your phone.
2. Tap the file. If Android asks, allow installs from this app: **Settings → Apps → Special access → Install unknown apps**, then pick your browser or file manager.
3. Tap **Install**, then **Open**.
4. On the first start, allow location. Rihla uses it for the Qibla direction and the prayer times. The app also asks for notification and alarm permission. The adhan alarm is optional.

Play Protect may warn you that the app comes from outside the Play Store. Tap **More details → Install anyway**.

## Check the file

Do this before you install. It proves the download is complete and not changed.

Linux or macOS:

    sha256sum rihla-1.0.0.apk

Windows PowerShell:

    Get-FileHash rihla-1.0.0.apk -Algorithm SHA256

The output must match the SHA-256 value above.

## Updates

Rihla does not update itself. When a new release appears here, install it over the old one. Your settings are kept.

Open **Settings → About** in Rihla and tap **Check for updates**. The app looks here once a day on its own, and shows the new version when there is one. It opens the release page in your browser; you install the file yourself.

**Moving to Google Play later:** the Play version is signed with a different key. If you install from Play on a phone that has this APK, uninstall Rihla first. That erases your saved settings.

## Privacy

No account, no ads, no tracking. Policy: https://rayaan-b.github.io/rihla-privacy/

## Problems

Open an [issue](../../issues) and give the phone model, the Android version and the app version (Settings → About in Rihla).

## Licence

All rights reserved. The APK is for personal use. The source code is not published.
