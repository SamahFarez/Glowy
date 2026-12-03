# Glowly

Skincare and haircare tracker with an illustrated beauty guide (Arabic, French, English, light and dark modes). Works fully offline; data stays on the phone.

- App id: `com.samahfarez.glowly` (never change it, or updates will not install over the old app)
- The app itself is `www/index.html`.
- `android-res/` holds the launcher icon, copied into the Android project during the build.
- `keystore/debug.keystore` is the permanent signing key (alias `androiddebugkey`, passwords `android`). Never replace or delete it.
  SHA-256: 09:E2:3D:A9:BA:B4:87:79:D8:A4:DA:96:3A:39:55:3E:56:76:61:43:6A:DC:D1:4B:C9:CC:C0:53:C1:63:37:4D
- `athar.json` and `athar-icon.png` list the app in the Athar store. Raise `version` and update `changes` for notable releases; never change `id`.

## Build
The GitHub Actions workflow `.github/workflows/build.yml` builds the APK on every push to `main`, publishes it as a Release `v<run number>` (used by Athar), and keeps it under the run's Artifacts.

## Update the app
Replace `www/index.html` on GitHub. The build runs again automatically, and the new APK installs over the old one.
