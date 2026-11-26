# Kandel Family — Android WebView project

This Android Studio project wraps the website below in a simple Android app:

- Website: https://www.kadelkp.com.np/?m=1
- App name: Kandel Family
- Package ID: `np.com.kadelkp.kandelfamily`
- Minimum Android version: Android 6.0 (API 23)

## Build the APK

1. Install the latest stable Android Studio.
2. Open Android Studio and choose **Open**, then select this `KandelFamilyWebView` folder.
3. Allow Gradle sync to finish. Install Android SDK Platform 35 if Android Studio asks.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. When the build finishes, choose **locate** to find the APK (usually `app/build/outputs/apk/debug/app-debug.apk`).
6. Transfer the APK to your Android phone and install it. You may need to allow installation from that file manager.

## Website logo

The supplied image has been added as the app launcher logo. It is square-cropped to fit Android launcher icon formats; the original supplied image is not modified outside this project. Density-specific PNG icons are in the `mipmap-*` folders, and the square source is `app/src/main/assets/kandel_family_logo.png`.

## Notes

- Internet permission is included.
- JavaScript and DOM storage are enabled for modern website features.
- The Android back button navigates backward through website history.
- This is a WebView wrapper; it requires an internet connection and does not make the website available offline.
- This starter project does not yet implement push notifications or advanced file-upload handling.
