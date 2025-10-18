# EV Charging System App 
Android application for managing EV charging reservations and station operations.

## Project overview

This repository contains an Android app built with Gradle (Kotlin DSL) that appears to implement an EV charging reservation and station management system. The app module is located in the `app/` directory and contains source code, resources, and Android manifests.

Key features (based on project files):
- User authentication and profile management
- QR code scanning for bookings
- Reservation creation, listing, and details
- Operator views for bookings and station management
- UI resources and layouts for the app screens

## Repository structure

- `app/` - Main Android module (Gradle Kotlin DSL)
  - `src/main/java/...` - Java source files (package `com.ead.sparkpoint`)
  - `src/main/res/` - Android resources (layouts, drawables, menus, values)
  - `build.gradle.kts` - Module build file
  - `proguard-rules.pro` - ProGuard rules
- `gradle/`, `gradle/wrapper` - Gradle wrapper and version catalog
- `build.gradle.kts`, `settings.gradle.kts` - Top-level Gradle configuration

## Prerequisites

- Java JDK 11 or newer (project configured for Gradle; adjust if needed)
- Android SDK (API levels required by the project)
- Android Studio or command-line Gradle
- Gradle wrapper (`gradlew`) included in the repo

## Build and run

Using Android Studio:
1. Open the project folder (`EVChargingSystemApp`) in Android Studio.
2. Let Gradle sync and install missing SDK components if prompted.
3. Build and run on an emulator or connected device.

Using command line (Git Bash / WSL / bash.exe):

```bash
# From repository root
./gradlew assembleDebug
# Install on a connected device (requires adb)
./gradlew installDebug
```

If you're on Windows and prefer the batch wrapper, use `gradlew.bat`.

## Tests

This project contains Android instrumented and local unit tests under `app/src/androidTest` and `app/src/test`. Run them with:

```bash
./gradlew test
./gradlew connectedAndroidTest
```

## Common tasks

- Clean build: `./gradlew clean`
- Lint: `./gradlew lint`
- Assemble release: `./gradlew assembleRelease`

## Contributing

Contributions are welcome. Suggested steps:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/name`).
3. Run tests and ensure builds succeed.
4. Open a PR with a clear description and screenshots if UI changes.

## Notes

- This README is generated automatically. Please update the "Prerequisites" and SDK/Java versions to match the project's Gradle configuration.
- If any modules or CI settings exist, add them to this README for developer onboarding.

---

If you'd like, I can also create a `CONTRIBUTING.md`, add badges, or extract exact SDK/JDK versions from Gradle files and update the README. Let me know which you'd prefer.
