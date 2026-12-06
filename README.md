# SP125 TFT Companion — Android starter project

A phone-first Android companion dashboard for the 2026 Honda SP125 4.2-inch TFT.

## Included in this first build
- Dashboard-style speed, RPM, gear, mileage, trip, odometer and range display.
- Manual dashboard reading entry.
- Fuel refill log stored locally on the phone.
- Mileage between refill entries and estimated fuel cost per kilometre.
- Connection status screen showing that live ECU/Bluetooth integration is not yet verified.

## Important
This starter app does **not** connect to the motorcycle ECU, Honda RoadSync, or the TFT. The dashboard uses demo/manual readings. Real live values require identifying the bike's supported communication interface, protocol, permissions and available data fields. Do not treat demo values as actual riding data.

## Build an APK using only your Android phone
1. Download and extract this ZIP.
2. Create a GitHub repository and upload the extracted project files (keep the `.github` folder).
3. Open the repository's **Actions** tab.
4. Select **Build SP125 TFT Companion APK** and tap **Run workflow**. A push to the `main` branch also starts a build.
5. Open the completed workflow run, scroll to **Artifacts**, and download `SP125-TFT-Companion-debug`.
6. Extract the artifact ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that source.

## Project details
- Android application, Java Activity with local HTML/CSS/JavaScript dashboard.
- Minimum Android version: Android 6.0 (API 23).
- Build: Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17.
