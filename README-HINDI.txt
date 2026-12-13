DAIUAP ANDROID — APK BUILD GUIDE
================================

PROJECT STATUS
- Android WebView app source is included.
- APK is NOT precompiled in this ZIP. The build needs Android SDK packages and Gradle, which are fetched during the build.
- Minimum Android: 6.0 (API 23). Target SDK: 34.

APP FEATURES
- DaiUap dashboard, Health & Activity, Tasks, Finance, Digital Locker, Find Services.
- GPS permission through Android.
- Online map tiles: Esri World Street Map with OpenStreetMap fallback.
- Destination lookup using OpenStreetMap Nominatim.
- In-app route line via Valhalla routing service.
- Walk, Bike, Car routing modes, destination pin and animated moving marker.
- Voice maneuver announcements where Android WebView speech synthesis supports it.
- Full-screen map hides Android system bars; Android Back exits map full-screen.
- Personal task, expense, wellness and locker entries are stored locally on the phone.

IMPORTANT MAP LIMITATIONS
- Map tiles, destination search, routing and service search need internet.
- GPS may determine the phone position without internet if the device has a satellite fix.
- This build does NOT contain offline India map data.
- Public map/search/routing endpoints may be rate-limited or unavailable.
- Route instructions are advisory, not certified turn-by-turn navigation.

BUILD APK WITH GITHUB ACTIONS (EASIEST)
1. Create/sign in to a GitHub account and create a new repository.
2. Extract this ZIP on your PC.
3. Open the 'daiuap-android' folder. Upload the CONTENTS of that folder to the root of the GitHub repository (including the hidden .github folder).
4. Commit/push to the 'main' branch. The workflow starts automatically. Or open Actions > Build DaiUap APK > Run workflow.
5. When the run is green, open that run and download the 'DaiUap-Android-APK' artifact.
6. Extract the downloaded artifact ZIP. It contains app-debug.apk and its SHA-256 checksum.
7. Send app-debug.apk through WhatsApp as a Document. On the receiving Android phone, allow installation from that source if Android asks.

BUILD WITH ANDROID STUDIO
1. Install Android Studio and JDK 17.
2. Open the extracted 'daiuap-android' folder in Android Studio.
3. Allow Gradle sync and Android SDK Platform 35 installation. Internet is required for first setup.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The APK is created at app/build/outputs/apk/debug/app-debug.apk.

APP DATA & PERMISSIONS
- Location permission is requested when GPS is used.
- Entries are stored in the app's local WebView storage on that phone. They do not automatically sync to another phone.
- Reinstalling/clearing app data can remove local entries.

SAFETY
Do not operate the phone while driving or cycling. Use a safe mount and obey local traffic laws. Verify route and road conditions independently.
