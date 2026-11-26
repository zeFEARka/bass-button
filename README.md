# BASS BUTTON — Android APK project

Native Android wrapper for the existing BASS BUTTON music picker. The track catalogue is bundled locally and displayed in a WebView using AndroidX WebKit's WebViewAssetLoader.

## Build
Run `gradle :app:assembleDebug` with JDK 17 and Android SDK 35 installed.

The GitHub Actions workflow `.github/workflows/build-apk.yml` builds a debug APK and publishes it as the `BASS-BUTTON-APK` artifact.
