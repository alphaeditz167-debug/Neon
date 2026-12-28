NEON RACING — ANDROID STUDIO PROJECT
====================================

This project packages both HTML games into ONE Android app:
1. NEON RUSH 3D — endless racing and 100-car garage
2. APEX GP — Formula championship

HOW TO BUILD THE APK
--------------------
1. Install Android Studio on a computer.
2. Open Android Studio and choose "Open".
3. Select this folder: NeonRacingAndroid
4. Allow Android Studio to sync/download the Android Gradle Plugin and SDK.
   This project uses Android Gradle Plugin 8.7.3 and compile SDK 35.
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. When the build completes, choose "locate" in the notification.
   The APK is normally at:
   app/build/outputs/apk/debug/app-debug.apk
7. Transfer that APK to your Android phone and install it.
   For a personal test build, Android may ask you to allow installs from
   the file manager/browser used to open the APK.

NOTES
-----
- This is an Android Studio source project, not a compiled APK.
- A working Android SDK/Gradle build environment is required to produce APK.
- Both games run locally in an Android WebView; no game-server connection
  or internet permission is included.
- The current game visuals are browser-rendered prototypes, not full
  photorealistic 3D simulators.
