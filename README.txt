ANUPAM NC COLOUR MATCHER — ANDROID PROJECT

This is the Android Studio source project for the app. It wraps the existing Anupam NC Colour Matcher interface in an Android WebView.

BUILD AN APK USING GITHUB ACTIONS
1. Create a GitHub repository and upload the contents of this folder (not the outer folder).
2. Open the repository's Actions tab.
3. Run "Build Anupam NC Colour Matcher APK" (or push to main).
4. Open the completed workflow run and download the artifact named:
   Anupam-NC-Colour-Matcher-APK
5. Extract the artifact and install app-debug.apk on your Android phone.
   You may need to allow installation from your browser/file manager.

BUILD LOCALLY
Open this folder in Android Studio, let Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).

APP FEATURES
- Camera/photo colour sampling (RGB, HEX, HSL)
- Ten Angelcoat NC colour ingredient fields
- Batch-size scaling for manually tested formulas
- Saved formula notebook using local browser storage

IMPORTANT LIMITATION
This app does not infer a real paint recipe from camera RGB values. It scales formulas you have physically tested. Lighting, camera processing, pigment strength, undertone, gloss and substrate affect matching. Always make a test spray-out and verify before customer use.

Package: com.anupamcolour.ncmatcher
Version: 1.0 (debug build workflow)
