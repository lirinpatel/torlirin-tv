# TorLirin for Google TV

A full-screen Android TV / Google TV app that opens https://TorLirin.com.
Remote: D-pad moves between links, OK clicks, Back goes back, Rewind goes home, Fast-forward reloads.

Test APK: `TorLirin-TV.apk` (debug-signed, for sideloading only).

## Install on a Google TV
1. On the TV: Settings > System > About, press OK on "Android TV OS build" 7 times to turn on Developer options.
2. Install "Downloader" from the Play Store and allow it to install unknown apps, or turn on USB debugging.
3. Open the APK with Downloader, or from a computer on the same Wi-Fi run `adb connect <tv-ip>:5555` then `adb install TorLirin-TV.apk`.

## Change the site or name
- `app/src/main/res/values/strings.xml`: `app_name` and `home_url`.
- `app/build.gradle`: `applicationId` (must be unique per app, or the TV replaces the other one).

## Build
`echo sdk.dir=/path/to/android-sdk > local.properties && ./gradlew assembleDebug`
(APK ends up in `app/build/outputs/apk/debug/`.)
