# TRAKL Family

TRAKL Family is the branded Android and iOS companion client for the TRAKL family location-tracking service.

The application is based on the open-source Traccar Client codebase and retains applicable upstream licensing and attribution. The tracking client is configured to communicate with a TRAKL-managed tracking server; service access, account provisioning, and family permissions are controlled by TRAKL.

## Current development status

- Android application ID / namespace: `com.bignicheinnovation.traklfamily`
- iOS bundle identifier: `com.bignicheinnovation.traklfamily`
- Display name: **TRAKL Family**
- Tracking functionality is based on the Traccar Client SDK.
- Firebase push registration and crash reporting are intentionally disabled pending creation and configuration of the TRAKL Family Firebase project.
- No automatic store publishing is configured in this repository.

## Build

This is a Flutter project.

```shell
flutter pub get
flutter analyze
flutter run
```

Android builds require the Android SDK and a configured Flutter toolchain. iOS builds require macOS and Xcode. Release signing credentials must be supplied locally and must never be committed.

## Upstream source and license

This project derives from [Traccar Client](https://github.com/traccar/traccar-client), by Anton Tananaev. Upstream source changes are reviewed and integrated deliberately; this repository is independently maintained.

The inherited source is distributed under the Apache License, Version 2.0. See [LICENSE.txt](LICENSE.txt) for the license text. Traccar names and marks remain the property of their respective owner; TRAKL Family is a separate product identity.
