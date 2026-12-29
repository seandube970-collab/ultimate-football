ULTIMATE FOOTBALL — GITHUB CLOUD BUILD

This folder is the Android Studio project root. It contains settings.gradle,
build.gradle, app/, and .github/workflows/android-apk.yml.

UPLOAD
1. Extract this ZIP on your phone.
2. In your GitHub repository, open Add file > Upload files.
3. Upload the CONTENTS of the ultimate_football_android folder (not the outer folder).
   Preserve folder paths. In particular upload .github/workflows/android-apk.yml.
4. Commit the upload to the main branch.

BUILD
The workflow runs automatically after the commit, or open Actions and run
"Build Ultimate Football APK" with Run workflow.
When complete, open the successful run, scroll to Artifacts, and download
ultimate-football-debug-apk. Extract the downloaded artifact ZIP to get app-debug.apk.

INSTALL
Open app-debug.apk on your Android phone and follow Android's install prompt.
Only install APKs you built and trust.

NOTES
This is a debug APK for testing, not a signed Play Store release.
The game is bundled in the app and is designed to run offline.
