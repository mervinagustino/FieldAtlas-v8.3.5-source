# FieldAtlas v8.3.4

FieldAtlas is an Android Flutter companion app for Field Atlas ESP32 scanners. This repository contains the Flutter application, a local Classic Bluetooth SPP plugin, and one TFT display header file.

## Repository layout

- `field_atlas_flutter/` — Flutter app, Dart tests, and Android project.
- `packages/bluetooth_serial_android/` — local Android Classic Bluetooth serial plugin.
- `firmware8.3.4/` — display header only; the complete Arduino/PlatformIO firmware project is not included.
- `.github/workflows/ci.yml` — formatting, analysis, tests, and Android debug APK build on pushes and pull requests.

## Build locally

Install Flutter, Android SDK platform/build-tools, and Java 17 or newer. From the repository root, run:

```bash
cd field_atlas_flutter
flutter pub get
dart format --output=none --set-exit-if-changed lib test
flutter analyze --fatal-infos
flutter test --reporter expanded
flutter build apk --debug
```

The APK is written to `field_atlas_flutter/build/app/outputs/flutter-apk/app-debug.apk`. The repository includes the Gradle wrapper. If a checkout omits the wrapper scripts, run `gradle wrapper --gradle-version 9.5.0` from `field_atlas_flutter/android`.

The app resolves `bluetooth_serial_android` from the sibling `packages/` directory through a path dependency override. Keep that directory in the repository when building the app.

## GitHub upload

Create a repository, extract this source bundle, and push the project files. Put the contents of `FieldAtlas-v8.3.4-source/` at the repository root for the simplest layout. The CI workflow also detects the folder when it remains nested. Do not upload the ZIP as the only file.

GitHub Actions runs formatting, analysis, Flutter tests, Android plugin unit tests, and an Android debug APK build. The workflow uploads the APK as a 14-day artifact after a successful run.

## Current validation

App analysis and formatting passed. Bluetooth plugin analysis and formatting passed. The plugin's Android Gradle unit-test task passed, and `flutter build apk --debug` produced an APK successfully.

Flutter tests could not be confirmed in this ARM64/FEX sandbox because the `flutter_tester` process crashed with signal 11, even with test concurrency set to 1. GitHub Actions must confirm the test suite on its hosted runner. Android Bluetooth discovery and SPP behavior still require device testing.

## Known limits

The firmware bundle lacks its Arduino/PlatformIO entry point, board configuration, and library manifests. Android Bluetooth discovery behavior also requires testing on supported Android versions.

The Android release build currently uses the debug signing key. Configure a private release keystore and protected signing before distributing release APKs/AABs or publishing to an app store. Do not commit keystores, passwords, API keys, or generated local SDK files.
