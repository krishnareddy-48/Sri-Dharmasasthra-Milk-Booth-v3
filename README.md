# Sri Dharmasasthra Milk Booth Centre — Android project

This is an Android Studio project wrapping the supplied offline HTML application in an Android WebView.

## Build the APK
1. Install Android Studio (current stable) on a Windows, macOS, or Linux computer.
2. Open this folder (`SriDharmasasthraAndroid`) in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).
6. Copy the APK to the Android phone, allow installation from that source if Android asks, then install.

For a shareable release APK, use **Build → Generate Signed Bundle / APK → APK** and create a signing key.

## App behavior
- The supplied HTML, CSS and JavaScript are bundled locally; the app does not need internet to run.
- Records continue to use browser local storage on that device.
- SMS actions open the phone's messaging app for the user to review and send.
- Backup import uses Android's file picker. Backup export opens Android's Save As picker.
- Report and customer-bill printing use Android's system print service.

## Important data note
The current source stores records in WebView local storage on this device. Export JSON backups regularly. Uninstalling the app or clearing its app data can remove local records. Keep backups somewhere safe.

## Package details
- Application ID: `com.sridharma.milkbooth`
- Version: `1.0.0`
- Minimum Android: 6.0 (API 23)
- Target SDK: 35

This archive contains source code, not a precompiled APK. An Android SDK/Gradle build environment is required to produce the installable APK.


## Build on GitHub Actions
1. Upload this project to a GitHub repository on the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and click **Run workflow** (or push a commit to `main`).
4. When the run finishes, open it and download the artifact named **Sri-Dharmasasthra-Milk-Booth-APK**.
5. Extract the downloaded artifact ZIP to get `app-debug.apk`.

## Version 1.1.0 updates
- Uses the supplied milk logo inside the app and as the Android launcher icon.
- Adds separate **Send Morning report** and **Send Evening report** buttons in Milk Entry.
- Each supervisor SMS includes every saved entry for that date/session: customer name and ID, quantity, fat, rate per litre, amount, plus session totals.
- Set the supervisor mobile number under **Settings & Backup**. Sending opens the phone's SMS app; review and tap Send there.


## Version 1.2.0 fixes
- Android JSON backup uses the native Save As document picker; import continues through Android file picker.
- Report and customer bill PDF actions use Android WebView PrintManager when running in the APK. Choose “Save as PDF” in Android print options.
- Added supervisor 10-day cycle summary SMS.
- Added editable milk rate factor (default 9.2); it applies only to new entries. Historical entries and amounts are not recalculated.
- Corrected supervisor session SMS line breaks.

Data safety: the app keeps the existing localStorage key `sd_milk_booth_v1`, package/application ID `com.sridharma.milkbooth`, and does not clear or migrate customer/entry/settlement records. Back up data before installing an update. Install over the existing app only if signed with the same signing key.
