# Checksmith for Android

A thin native shell around the game. `index.html` at the repository root is
still the whole game; this module bundles that one file into an APK so it
installs, gets a launcher icon, and runs offline.

- **Package:** `com.bluespindash.checksmith`
- **Min SDK:** 24 (Android 7.0) · **Target SDK:** 35 (Android 15)
- **Permissions:** none. The app never touches the network.
- **Size:** ~1.2 MB

## Installing the APK on a phone

1. Copy `app-release.apk` to the device (USB, Drive, email to yourself).
2. Open it with the device's file manager. Android will ask to allow installs
   from that app — allow it, then tap Install.
3. Or, with USB debugging on and `adb` available:
   `adb install -r app-release.apk`

If Play Protect warns that the app is from an unknown developer, that is
expected for any sideloaded build that was not signed with a Play upload key.

## Building

```sh
cd android
./gradlew assembleRelease     # app/build/outputs/apk/release/app-release.apk
./gradlew assembleDebug       # app/build/outputs/apk/debug/app-debug.apk
```

Requires a JDK 17+ and the Android SDK (platform 35, build-tools 35.0.0). Point
Gradle at the SDK with `ANDROID_HOME`, or create `android/local.properties`:

```properties
sdk.dir=/path/to/Android/sdk
```

The build copies `../index.html` into the APK's assets every time, so there is
one source of truth: **edit the game at the repository root, rebuild, done.**
Never edit a copy inside `android/`.

## Signing

Every APK is signed with one fixed key, so each build installs over the one
before it and keeps the save. Debug and release builds both use it.

- **Key:** `checksmith` in `android/signing/checksmith-sideload.keystore`
  (PKCS12), certificate SHA-256
  `34:EE:50:EA:7D:32:AB:EA:85:D5:54:CB:B2:4D:63:AD:B7:F4:47:6D:1D:EB:30:7E:AE:F5:64:F0:76:3F:9A:65`.
  It is the key that signed 1.52.0 to 1.55.0, kept as it was, so those
  installs update in place with nothing to uninstall.
- **Never in git.** The repository is public, and anyone holding the key could
  sign an APK that installs over the app. `android/keystore.properties` and
  `android/signing/` are gitignored. The owner keeps the two files and puts
  them back before building:

```text
android/keystore.properties
android/signing/checksmith-sideload.keystore
```

`keystore.properties` holds the password and points at the keystore
(`storeFile` is absolute, or relative to `android/`):

```properties
storeFile=signing/checksmith-sideload.keystore
storePassword=...
keyAlias=checksmith
keyPassword=...
```

Without `keystore.properties` the build still works, signed with that
machine's own debug key, and Gradle prints a warning: that APK will **not**
install over the app on the phone. If `keystore.properties` names a keystore
that is not there, the build stops rather than sign with the wrong key. Check
any APK before sending it out:

```sh
apksigner verify --print-certs app/build/outputs/apk/debug/app-debug.apk
# Signer #1 certificate SHA-256 digest: 34ee50ea7d32abea...
```

The sideloaded app is the debug variant, `com.bluespindash.checksmith.debug`.
A release build (`com.bluespindash.checksmith`) is signed with the same key
but is a separate app with its own save. The certificate's name is the
Android debug one, which Play does not accept: for Play, make a separate upload
key with `keytool -genkeypair` and build `bundleRelease` (an `.aab`).

## The launcher icon

`icon-source.png` is the source artwork. Regenerate every density from it with:

```sh
python3 android/tools/make-icons.py        # needs Pillow
```

That writes legacy square icons, round icons and adaptive-icon foregrounds for
all five density buckets, samples the artwork's dark edge for the adaptive
background colour, and exports `play-store-icon-512.png` for the store listing.
The adaptive foreground is full bleed: launchers mask it to their own shape and
the rook sits inside the guaranteed-visible centre, so it survives circular,
squircle and rounded-square masks. A `monochrome` layer is declared so Android
13+ themed icons work.

## What the shell does

`MainActivity` is deliberately small:

- loads `file:///android_asset/index.html` into a WebView
- enables JavaScript and DOM storage (best scores and audio settings persist)
- pins text zoom to 100% so the system font-size setting cannot break the fixed
  board layout
- keeps the screen on — the puzzle has no timer and invites long pauses
- locks to portrait and blocks long-press text selection and overscroll glow
- hands the back gesture to the page: it closes the results, how-to-play or
  discard dialog first, and only exits once nothing is open
- refuses to navigate anywhere except the bundled page
- pauses WebView timers when backgrounded

## Verified, and not

Checked here: the APK builds, is signed (v2) and parses; manifest declares
min SDK 24 / target SDK 35 and **zero permissions**; the adaptive icon XML
resolves to background, foreground and monochrome layers with all 15 icon PNGs
packaged; the bundled `assets/index.html` is byte-identical to the repository
root copy; AGP's `lintVitalRelease` passes. The back-gesture snippet is
exercised against the real page in `tools/verify-ui.mjs` (128 browser checks).

**Not checked: the app has never been run.** This build environment has no KVM,
so no emulator could be started and no physical device was attached. Launch,
WebView rendering, audio through the Android audio stack, and `localStorage`
persistence on the `file://` origin are all unverified on-device. Treat the
first install as a smoke test.

One known sensitivity: the board's tile sizing prefers CSS container queries
(Chrome 105+, 2022). A vw-based fallback keeps glyphs sensible on older
WebViews, but a device with a very old, never-updated Android System WebView
will not look as intended.
