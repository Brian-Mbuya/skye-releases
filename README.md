# Skye releases

The Android APK of Skye and `update.json`, the one file Skye reads (every three hours, and when opened) to see whether a
newer Skye is out. No source code lives here.

`update.json`: `versionCode`, `versionName`, `apk` (the download), `sha256` (Skye checks the download against it, and
Android installs it only if the same release key signed it).
