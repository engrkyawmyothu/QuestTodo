QUESTTODO APK BUILD

This ZIP contains the Android source project and a GitHub Actions workflow to compile a debug APK.
It does NOT contain a precompiled APK.

1. Sign in to GitHub and create a new repository named QuestTodo.
2. Upload all files and folders in this project to the repository root.
   Include the hidden .github/workflows/build-apk.yml file.
3. Open the repository's Actions tab.
4. Choose "Build QuestTodo APK" and press "Run workflow".
5. Wait for the run to finish successfully.
6. Open the completed run and download the artifact "QuestTodo-debug-APK".
7. Extract that artifact ZIP; it contains app-debug.apk.
8. Copy app-debug.apk to your Android phone and install it. Allow installation
   from that source if Android asks.

Alternative: Open this folder in Android Studio, sync Gradle, then choose
Build > Build Bundle(s) / APK(s) > Build APK(s).

Application ID: com.kmt.questtodo
Minimum Android: Android 6.0 (API 23)
