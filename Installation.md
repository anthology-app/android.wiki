Anthology runs on Android 11 or newer. The universal APK supports ARM64, ARMv7 and x86_64. Check [GitHub Releases](https://github.com/anthology-app/android/releases) for signed builds.

If there are no stable releases yet, Obtainium has no APK to offer. You can wait for the first release or [build Anthology Dev](https://github.com/anthology-app/android/blob/main/DEVELOPMENT.md) for testing. The development app has its own library and installs separately.

## Before upgrading

- Keep Anthology installed. An in-place update preserves the app’s local data.
- To make a backup, open **Settings → Library → Export library**. The JSON file excludes media files, download folders, and device pairing. See [Backups](https://github.com/anthology-app/android/wiki/Settings-and-Local-Data#backups).
- If you already track Anthology elsewhere, switch its source in Obtainium to the GitHub repository. If you need to add the entry again, remove only the tracking entry and keep the installed app.

## Install with Obtainium

[![Get it on Obtainium](https://raw.githubusercontent.com/anthology-app/android/main/assets/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%257B%2522id%2522%253A%2522com.vysp3r.anthology%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fgithub.com%252Fanthology-app%252Fandroid%2522%252C%2522author%2522%253A%2522Anthology%2522%252C%2522name%2522%253A%2522Anthology%2522%252C%2522additionalSettings%2522%253A%257B%2522apkFilterRegEx%2522%253A%2522%255Eanthology-%255B0-9%255D%252B%255C%255C.%255B0-9%255D%252B%255C%255C.%255B0-9%255D%252B-android%255C%255C.apk%2524%2522%252C%2522includePrereleases%2522%253Afalse%252C%2522includeDrafts%2522%253Afalse%257D%257D)

1. Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) and open the badge on your Android device.
2. Check that the source is **GitHub** and the app ID is `com.vysp3r.anthology`. Confirm the import.
3. Check for updates and choose **Install** or **Update**. If Android prompts, allow installation from Obtainium.

For manual setup, use **Add app** with these settings.

| Setting | Value |
| --- | --- |
| Source URL | `https://github.com/anthology-app/android` |
| Source | GitHub |
| APK filter | `^anthology-[0-9]+\.[0-9]+\.[0-9]+-android\.apk$` |
| Include drafts or prereleases | Off |

## Install an APK directly

1. Open [Releases](https://github.com/anthology-app/android/releases) and expand **Assets** on a stable version.
2. Download `anthology-VERSION-android.apk`. The accompanying `.apk.json` and `.apk.sha256` files contain metadata and the checksum.
3. Open the APK and confirm installation. If Android asks, allow installation from the app that opened the file.

To check the file on Linux, put the APK and checksum in the same directory and run `sha256sum -c anthology-VERSION-android.apk.sha256` with the actual version. If Android rejects the upgrade, keep your current installation and [check the package and signature](https://github.com/anthology-app/android/wiki/Troubleshooting#android-will-not-install-an-update).

[Getting started](https://github.com/anthology-app/android/wiki/Getting-Started) · [Home](https://github.com/anthology-app/android/wiki/Home)
