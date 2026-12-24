BEATFORGE DJ - ANDROID WRAPPER PROJECT

This is an Android Studio project that packages the existing BeatForge DJ interface as an Android app. It is not a compiled APK yet.

BUILD LOCALLY:
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Let Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.

BUILD IN THE CLOUD:
1. Create a GitHub repository and upload the contents of this folder.
2. Open the Actions tab and run “Build BeatForge DJ APK”.
3. Download the BeatForgeDJ-debug-apk artifact from the completed workflow.

NOTE: The Android shell provides local HTML app packaging and file picking. Audio processing and effects are currently implemented by the included Web Audio interface, so device/browser audio latency and support may vary. This project has not been compiled or device-tested in this environment.
