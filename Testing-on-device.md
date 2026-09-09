# Testing on a real device

The v32.0 live-streaming fix was validated on real hardware (not just unit
tests). Method used:

## Procedure

1. Build the debug APK and install:
   ```bash
   ./gradlew assembleDebug
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   adb devices   # note the serial: e.g. IVS45HHIINHIZPSK
   ```
2. Open the app with live logs attached from the device:
   ```bash
   adb logcat | grep -Ei 'OnlinePlayerService|StreamSource|PlaybackState|PlayerError|ENOENT'
   ```
3. Reproduce your case from the app UI: a **live stream**, a second **different
   live stream**, and a regular **VOD** for regression.
4. Confirm:
   - `state=PLAYING`, `error=null`
   - position `-1` for livestreams, advancing for VOD
   - video+audio codecs active (e.g. `c2.mtk.avc.decoder` + `c2.android.aac.decoder`)
   - no `FileNotFoundException` / `ENOENT` / `Uri.EMPTY`
   - ≥60 s of continuous playback without drops
   - entry present in the watch history (Room)

## Reference results (v32.0, Xiaomi · Android 16)

| Case | Video | Result |
| --- | --- | --- |
| Live #1 (`mWwayBhXmu8`) | Boca Juniors × São Paulo | PASS — PLAYING, 0 errors |
| Live #2 (`1On8XErWJtU`) | CNN Brasil | PASS — PLAYING, 0 errors |
| VOD (`dQw4w9WgXcQ`) | Rick Astley | PASS — PLAYING, no regression |

All three entries persisted in `watchHistoryItem`; livestream items have
`duration=0`.

## Automated checks

- `app/src/test/.../services/StreamSourceSelectorTest.kt` — 10 tests covering
  empty/blank/null DASH, valid DASH, VOD+SABR preference, VOD/HLS/NONE fallbacks.
- Room migration tests require a device/emulator
  (`app/src/androidTest/.../MigrationInstrumentedTest.kt`, migrations 23→26).