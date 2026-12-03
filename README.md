# AstraCam

Camera app experiment for Android, focused on the POCO X8 Pro.

## Add the source archive

Upload `AstraCam-source.zip` to the **root** of this repository using GitHub's **Add file → Upload files**. The archive is available in the ChatGPT conversation as `AstraCam-source.zip`. Keep that exact filename. Once the archive is committed, GitHub Actions will extract the project, run unit tests, build the debug APK, and publish the artifact as `astracam-debug-apk`.

## Current state

This is an experimental 0.1.0 development build, not a finished replacement for Xiaomi Camera. Features are limited to what the Android CameraX/Camera2 APIs and the device firmware expose. Dolby Vision/HDR10+, RAW/DNG capture, real Live Photo, portrait depth processing, real-time LUT preview/video, and guaranteed 50 MP mode are not implemented or guaranteed.

## Local build

Extract `AstraCam-source.zip`, open the `AstraCam` folder in Android Studio, or run `gradle --no-daemon clean testDebugUnitTest assembleDebug` with JDK 17, Android SDK Platform 36, Build Tools 36.0.0, and Gradle 8.13.
