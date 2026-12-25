VICE METRO VI — Android wrapper project

This project packages the supplied HTML game in a fullscreen, landscape Android WebView.
The HTML is copied unchanged to app/src/main/assets/index.html.

BUILD APK
1. Install Android Studio on a computer and install Android SDK Platform 35.
2. Open this folder (ViceMetroVI_Android) in Android Studio.
3. Allow Gradle sync and install any prompted Android build components.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the debug APK at app/build/outputs/apk/debug/app-debug.apk.
6. For Uptodown, create a signed release APK: Build > Generate Signed Bundle / APK > APK.
   Create and safely keep your own keystore; do not share its password.
7. Test the APK on multiple Android devices before submitting it to Uptodown.

NOTES
- This is a WebView wrapper, not a native 3D rewrite.
- The game is forced to landscape and fullscreen.
- Performance depends on the phone's GPU, RAM, and WebView version.
- Review all game assets, names, trademarks, privacy disclosures, and permissions before publishing.
