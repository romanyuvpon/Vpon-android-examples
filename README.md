# Vpon-android-examples

Sample Android projects demonstrating how to integrate the Vpon Android SDK (`com.vpon:vpadnSDK:5.8.+`) directly and via AdMob Mediation.

## Modules

- **`vponexample`**: Standalone Vpon SDK sample app (Banner, Interstitial, and Native ads) using `com.vpon:vpadnSDK:5.8.+`.
- **`admobexample`**: AdMob Mediation sample app (Banner, Interstitial, and Native ads) using Google Mobile Ads SDK (`play-services-ads:25.5.0`) and the Vpon AdMob adapter.
- **`admob-adapter`**: Local library module bundling `admob-adapter-2.3.4.aar` so the examples build out of the box.

## Vpon Adapter for AdMob

The Vpon AdMob mediation adapter is distributed from [AdMobMediationAdapterVpadn-Android](https://github.com/vpon-sdk/AdMobMediationAdapterVpadn-Android). Download the adapter from its [Releases](https://github.com/vpon-sdk/AdMobMediationAdapterVpadn-Android/releases), and see its README for requirements, installation, and version compatibility.

The `admob-adapter` module in this repository includes `admob-adapter-2.3.4.aar` so that the examples build as is.

## Requirements & Compatibility

- **Vpon SDK**: `com.vpon:vpadnSDK:5.8.+` from the Vpon Maven repository:
  ```groovy
  maven {
      url 'https://m.vpon.com/sdk/android/maven'
  }
  ```
- **`play-services-ads` / `minSdkVersion`**:
  - `admobexample` is configured with `play-services-ads:25.5.0` and `minSdkVersion 24`.
  - `play-services-ads:25.5.0` requires `minSdk 24+`. If your app's `minSdk` is `23`, use `play-services-ads:24.9.0`; if it is `21` or `22`, use `play-services-ads:23.6.0` (the last version supporting API 21).
  - `vponexample` uses `minSdkVersion 23` (Vpon SDK supports `minSdk 21+`).

## Before Release

- **`admobexample`**: Replace the Google sample AdMob App ID in `admobexample/src/main/AndroidManifest.xml` and the sample Ad Unit IDs in `admobexample/src/main/java/com/vpon/admobexample/MainActivity.java` with your own AdMob App ID and Ad Unit IDs.
- **`vponexample`**: Replace the sample Vpon License Keys in `vponexample/src/main/java/com/vpon/vponexample/MainActivity.java` with your own Vpon License Keys.

## Build

Ensure `ANDROID_HOME` (or Android Studio SDK configuration) and JDK 17 are available, then run:

```bash
./gradlew :admobexample:assembleDebug
./gradlew :vponexample:assembleDebug
```
