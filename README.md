# THE TIPESE

Cross-platform symbolic card-reading application.

## Android APK

The Android game source is stored in `android-source.tar.gz`. GitHub Actions
extracts it, runs the offline regression tests, then builds a debug APK on a
hosted Ubuntu runner. No Android SDK/NDK is required on your personal Windows PC.

1. Open **Actions → Build THE TIPESE Android APK**.
2. Select **Run workflow** on the `main` branch.
3. Wait for the workflow to complete.
4. Open the successful run and download the
   **THE-TIPESE-Android-APK** artifact. It contains the installable `.apk`.

A push to `main` also triggers the build. Pushing a tag like `v4.3.1` builds
the APK and attaches it to a GitHub Release.

The hosted workflow verifies the APK path and fails if Buildozer did not produce
a real `.apk`. The source archive itself is not a compiled installer.
