# Quiet — Minimal Android Reminder App

This folder contains the Android wrapper project for the **Quiet** minimal reminder app.

## Option 1: Build APK automatically with GitHub Actions (no Android Studio needed)
1. Create a new GitHub repository and upload these files.
2. Open the **Actions** tab and run **Build Android APK** (or push to `main`).
3. Download `quiet-reminders-apk` from the workflow run artifacts to get `app-debug.apk`.

## Option 2: Build locally in Android Studio
1. Open this folder in Android Studio.
2. Let Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
