# Intl & Temporal on Hermes

React Native Android and iOS example app verifying all twelve FormatJS
Rust-backed `Intl` APIs on Hermes. Packaging lives in
[FormatJS](https://github.com/formatjs/formatjs/tree/main/native/hermes/package).

## Drop-in React Native packages (recommended)

For React Native 0.76+ apps using New Architecture and Hermes, install the
autolinked wrapper packages instead of wiring CMake, Podfile symlinks, or
TurboModule glue by hand:

```sh
npm install @formatjs/react-native-hermes-intl @formatjs/react-native-hermes-temporal
cd ios && pod install
```

Omit `@formatjs/react-native-hermes-temporal` if you only need `Intl`. Import
Intl first, then Temporal, at the top of your entry point (`index.js` /
`index.ts`) before application code:

```ts
import '@formatjs/react-native-hermes-intl'
import '@formatjs/react-native-hermes-temporal'
```

Gradle and CocoaPods automatically download, SHA-256 verify, and cache the
matching prebuilt `formatjs-hermes-intl_v<version>` archive (Android:
`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`; iOS: `arm64` device,
`arm64`/`x86_64` simulator). The Temporal wrapper reads the device's IANA
timezone automatically and installs `globalThis.Temporal` and
`Date.prototype.toTemporalInstant`. Set `FORMATJS_HERMES_SDK_LOCALES=all` to
download the prebuilt all-locales archive instead of the default Chromium locale
set, or set `FORMATJS_HERMES_SDK` to point either wrapper at a local or
custom-locale SDK build.

## Running this example repo

This repo demonstrates direct native SDK integration (CMake on Android,
CocoaPods on iOS) and custom-locale E2E testing. Download and extract
`formatjs-hermes-intl-android.tar.gz` or `formatjs-hermes-intl-apple.tar.gz`
(or the `*-all-locales.tar.gz` variants for all 657 CLDR locales) from a
[FormatJS SDK release](https://github.com/formatjs/formatjs/releases?q=formatjs-hermes-intl),
then export `FORMATJS_HERMES_SDK` as its absolute path.

### Android

Requires Node 22+, Java 17, Android SDK 36, NDK 27.1.12297006 (`ANDROID_HOME`,
`ANDROID_NDK_HOME`), and an arm64 device or x86_64 emulator.

```sh
export FORMATJS_HERMES_SDK=/absolute/path/to/extracted-android-sdk
npm ci
npm start
# in another terminal (with the same FORMATJS_HERMES_SDK):
npm run android
```

### iOS

Requires macOS, Xcode with an iOS simulator, Node 22+, Ruby 3.3, and CocoaPods.

```sh
export FORMATJS_HERMES_SDK=/absolute/path/to/extracted-apple-sdk
npm ci
bundle install
(cd ios && bundle exec pod install)
npm start
# in another terminal:
npm run ios
```

## Locales

Prebuilt SDK archives ship in two variants:

- **Default (`chromium`, 351 locales):** compiles Chromium desktop's UI language
  set with lossless compression (~8.55 MB compiled locale packs per ABI).
- **All locales (`all`, 657 CLDR locales):** prebuilt `*-all-locales.tar.gz`
  archives (~19.95 MB compiled locale packs per ABI). With the drop-in wrappers,
  opt in via `FORMATJS_HERMES_SDK_LOCALES=all`:

```sh
# iOS
FORMATJS_HERMES_SDK_LOCALES=all pod install
# Android
FORMATJS_HERMES_SDK_LOCALES=all npx react-native run-android
```

To ship a smaller custom subset (for example `en,fr`), pass
`--//crates/intl_data:locales=en,fr` using the
[SDK build-from-source guide](https://github.com/formatjs/formatjs/tree/main/native/hermes/package#build-from-source),
extract the archive, and point `FORMATJS_HERMES_SDK` at it.

## Test

Android (typecheck, instrumented test, and screenshot diff against
`vrt/intl-screen.png`):

```sh
npm run typecheck
(cd android && ./gradlew connectedDebugAndroidTest)
adb pull /sdcard/Pictures/FormatJS/intl-screen.png /tmp/intl-screen.png
npm run vrt -- /tmp/intl-screen.png
```

iOS (Release build + XCTest on simulator; set `IOS_SIMULATOR_ID` to pick a
device):

```sh
npm run test:ios
```
