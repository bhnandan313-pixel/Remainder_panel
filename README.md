# Quiet — Minimal Android Reminder App

This folder contains the Android wrapper project for the **Quiet** minimal reminder app.

## Option 1: Build APK automatically with GitHub Actions (no Android Studio needed)
1. Create a new GitHub repository and upload these files.
2. Open the **Actions** tab and run **Build Android APK** (or push to `main`).
3. Download `quiet-reminders-apk` from the workflow run artifacts to get `app-debug.apk`.
4. To publish an APK under **Releases**, create and push a version tag, for example:
   `git tag v1.0.0` then `git push origin v1.0.0`. The workflow builds the APK and attaches it to a GitHub Release for that tag.

## Option 2: Build locally in Android Studio
1. Open this folder in Android Studio.
2. Let Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.


---

## ðŸš€ Setup Guide

**Quiet** is a minimal native Android reminder app written in Kotlin, with a built-in web UI (`app/src/main/assets/index.html`) inside the APK. CI builds the APK automatically (`.github/workflows/build-apk.yml`).

### Prerequisites

- Android Studio (latest) with JDK 17+, **or** just a JDK 17+ for the command-line build
- An Android emulator or a physical phone with USB debugging

### Run locally

**Option A â€” Android Studio:**

1. Clone the repo and open it in Android Studio:

   ```powershell
   git clone https://github.com/bhnandan313-pixel/Remainder_panel.git
   ```

2. Let Gradle sync finish, select an emulator/device, and press **Run**.

**Option B â€” Command line:**

```powershell
git clone https://github.com/bhnandan313-pixel/Remainder_panel.git
cd Remainder_panel
.\gradlew.bat assembleDebug
```

The debug APK is created at `app\build\outputs\apk\debug\app-debug.apk` â€” install it with `adb install` or Android Studio.

### Get the APK from GitHub Actions

Push to `main` (or run the workflow manually from the **Actions** tab) â€” the `build-apk` workflow compiles the app and uploads the APK as a workflow artifact to download.
