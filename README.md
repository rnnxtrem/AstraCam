# AstraCam

Camera app experiment for Android, focused on the POCO X8 Pro.

The complete Android Studio project is provided in `AstraCam-source.zip`. Extract it and open the project folder in Android Studio, or use the GitHub Actions workflow to build a debug APK.

## Current state

This is an experimental 0.1.0 development build, not a finished replacement for Xiaomi Camera. Features are limited to what the Android CameraX/Camera2 APIs and the device firmware expose. Dolby Vision/HDR10+, RAW/DNG capture, real Live Photo, portrait depth processing, real-time LUT preview/video, and guaranteed 50 MP mode are not implemented or guaranteed.

## Build

The workflow in `.github/workflows/android.yml` extracts the project archive, runs unit tests, assembles the debug APK, and uploads it as the `astracam-debug-apk` artifact.

For local development, extract `AstraCam-source.zip` and follow the included `README.md`.
