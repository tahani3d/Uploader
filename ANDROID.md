# Android APK

The Android project wraps the shared responsive web app in an Android WebView and uses AndroidX WebKit asset loading for an offline-first local shell.

GitHub Actions builds a versioned debug APK on every relevant push or manual workflow dispatch. Open Actions, select **Build Android APK**, and download the APK artifact from the completed run. The app has a custom launcher icon.

Marketplace credentials are intentionally not accepted in the static client. A production server-side credential vault and verified marketplace API adapters are required before live publishing can be enabled.
