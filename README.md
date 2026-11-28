# QuestTodo Android

QuestTodo is a gamified To-Do app packaged as an Android application.

## Build APK
The GitHub Actions workflow `.github/workflows/build-apk.yml` runs on pushes to `main` and can also be started manually from the **Actions** tab. It builds a debug APK and uploads it as the `QuestTodo-debug-APK` artifact.

## App details
- Application ID: `com.kmt.questtodo`
- Minimum Android version: Android 6.0 (API 23)
- Tasks and progress are stored locally on the device using WebView local storage.
- Debug APKs are for testing. A signed release APK requires a release signing key.
