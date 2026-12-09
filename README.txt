Smart Window app (Android)
==========================
1. Install Android Studio (developer.android.com/studio). Accept its offer to install the Android SDK.
2. File -> Open -> choose this SmartWindowApp folder. Let Gradle sync finish (first time takes a few minutes and needs internet).
   If Studio asks to install "Android SDK Platform 34", click Install.
3. Build -> Build Bundle(s) / APK(s) -> Build APK(s). When it finishes, click "locate".
   The file is app/build/outputs/apk/debug/app-debug.apk
4. Copy app-debug.apk to your phone, open it, and allow "install unknown apps" when asked.
5. Start your server (python server.py), open the app, and type the address the server printed.
   Phone and server must be on the same Wi-Fi. The gear at the top right changes the address later.

No Android Studio? Build it online instead (free):
1. Create a free GitHub account and a new private repository.
2. Upload everything in this folder (including the hidden .github folder) to the repository's main branch.
3. Open the repository's Actions tab -> "Build APK" -> Run workflow. Wait a few minutes.
4. Open the finished run, scroll to Artifacts, download "smart-window-apk", unzip it, and install app-debug.apk on your phone.
