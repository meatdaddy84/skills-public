---
name: android-apk-builder
description: Build, sign, and install local Android APKs offline on Pixel 10 Pro XL using Termux and Shizuku/rish.
---
# Android Local APK Build & Shizuku Install
1. Build inside Termux native storage (`$HOME`), never `/storage/emulated/0`.
2. Sign the APK with `apksigner` before installing.
3. Stage to `/data/local/tmp/app.apk` via `rish`, run `pm install -r /data/local/tmp/app.apk`, and log results in `02-Projects/Android-Apps/`.
