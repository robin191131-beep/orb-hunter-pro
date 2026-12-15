ORB HUNTER PRO — ANDROID APK BUILD

This is a native Android WebView wrapper around the included mobile preview.
It builds an installable DEBUG APK named app-debug.apk.

IMPORTANT: This build is DEMO / PREVIEW ONLY. It does not connect to Dhan,
fetch live NSE market data, generate server-backed live alerts, or place orders.
The Dhan API and a secured backend must be configured separately before live use.
Never place Dhan API secrets in the APK or HTML.

BUILD ON GITHUB (no Android Studio required)
1. Create an empty GitHub repository named ORB-Hunter-Pro.
2. Upload all files and folders from this ZIP to the repository root.
   The .github/workflows folder must be included.
3. Open the repository's Actions tab.
4. Select “Build ORB Hunter Pro APK” and click “Run workflow”.
5. When the run succeeds, open it and download the artifact
   “ORB-Hunter-Pro-debug-apk”.
6. Extract app-debug.apk, transfer it to the Android phone, and install it.
   Android may ask you to allow installation from that file manager/browser.

The workflow uses Java 17, Gradle 8.9, Android SDK 35, and uploads the APK
artifact for 14 days. This debug APK is for personal testing, not Play Store release.
