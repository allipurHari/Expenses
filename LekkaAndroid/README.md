# Lekka Android project

This project packages the supplied `lekka.html` as an offline Android application.

## Features included
- HTML/CSS/JavaScript application bundled in `app/src/main/assets/index.html`
- WebView DOM storage enabled so `localStorage` persists between launches
- No `INTERNET` permission and no remote runtime dependencies
- Android document picker for importing backup/CSV/TSV files
- Android Save As picker for JSON backup and CSV exports
- Minimum Android version: Android 6.0 (API 23)

## Build the APK
1. Install Android Studio (current stable) on a computer.
2. Open this `LekkaAndroid` folder in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will create the debug APK at:
   `app/build/outputs/apk/debug/app-debug.apk`

Alternatively, from a machine with JDK 17+ and Android SDK Platform 35:
`gradle assembleDebug`


## Build in the cloud (without Android Studio)
1. Create a private or public repository on GitHub and upload the contents of this project.
2. In the repository, open **Actions** and select **Build Lekka APK**.
3. Choose **Run workflow** (or push to the `main` branch to trigger a build).
4. When the run finishes, open it and download the **lekka-debug-apk** artifact.
5. Extract the downloaded artifact; it contains `app-debug.apk`. Transfer it to your Android phone and install it.

GitHub performs the build; you will need your own GitHub account and must upload the project. This workflow creates a debug APK, not a Play Store release-signed APK.

## Important data note
Lekka stores records in the app's private WebView local storage. They remain on the phone between launches, but uninstalling/clearing app data removes them. Use Lekka's **Export > Backup** regularly and keep the JSON backup somewhere safe.

## Package details
- App label: Lekka
- Application ID: `com.lekka.app`
- Version: 1.0
- Offline: yes (no network permission)
