# AstraCam

Camera app experiment for Android, focused on the POCO X8 Pro.

## Build the current version

The repository's GitHub Actions workflow watches the root file `AstraCam-source.zip`. Replace that file with the latest source archive from the project conversation and commit it. The workflow extracts the Android Studio project, runs unit tests, assembles the debug APK, and publishes it as the `astracam-debug-apk` artifact.

Open the **Actions** tab and download the artifact after the workflow finishes successfully.

## Capability notes

AstraCam only offers HDR, Dolby Vision, Ultra HDR, RAW/DNG, frame rates and manual controls when the CameraX/Camera2 APIs report support for the selected camera and encoder. A feature on the phone's stock camera or display does not guarantee third-party app access. LUTs and color looks in 0.2.0 are applied to JPEG photos after capture; they are not yet rendered in live preview or video.

This remains an experimental development build. Test each lens and recording profile on the target phone before relying on it.
