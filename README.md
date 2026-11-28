# Divine Wallpapers - Android project

A starter Android project for Divine Wallpapers, using a WebView wrapper to load the local app interface from `app/src/main/assets/index.html`.


## Build APK without installing Android Studio locally

This project includes a GitHub Actions cloud build workflow at `.github/workflows/android-build.yml`.

1. Create a GitHub account if needed and create a **new repository** (public or private).
2. Upload/push the contents of this folder to the repository's `main` branch.
3. Open the repository's **Actions** tab. If prompted, enable Actions.
4. Select **Build Divine Wallpapers APK** and click **Run workflow** (or wait for the automatic push build).
5. When the workflow succeeds, open that run and download the artifact named **Divine-Wallpapers-debug-apk**.
6. Extract the ZIP artifact to find `app-debug.apk`, then transfer it to your Android phone and install it. You may need to allow installation from your browser/file manager.

The generated APK is a debug/test build, not a Play Store release. A signed release App Bundle (`.aab`) still requires release signing configuration.
