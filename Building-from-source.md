# Building from source

Requirements:

- JDK 17+
- Android Studio (recommended) or the Android SDK command line tools
- Network access to Maven Central / Google Maven

## Android Studio

1. Open the repository as a project (`File > Open`).
2. Let Gradle sync.
3. Run the `app` configuration, or:
   `Build > Build Bundles/APKs > Build APK(s)`.

## Command line

```bash
./gradlew assembleDebug --no-daemon
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Full verification (tests + lint):

```bash
./gradlew clean testDebugUnitTest assembleDebug lintDebug
```

- 39 unit tests across upstream + playback-source selector tests.
- `lintDebug` baseline: 602 errors / 252 warnings (legacy
  `MissingTranslation` debt inherited from upstream — no new issues).

## Debug APK with CI-like versioning

The debug pipeline names the artifact dynamically from `versionName`
(see `.github/workflows/build-debug-apk.yml`).