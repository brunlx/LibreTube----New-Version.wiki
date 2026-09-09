# Release process

Releases follow `RELEASE.md` in the repository root. The short version:

## Steps

1. **Bump the version** in `app/build.gradle.kts`:
   - `versionCode` incremented
   - `versionName` bumped (e.g. `32.0`)
2. **Add a changelog file** for the fastlane store listing:
   `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`
3. **Commit and push** to `master`.
4. **Tag the release** — push accepts `v*.*` tags:
   ```bash
   git tag -a v32.0 -m "LibreTube 32.0"
   git push origin v32.0
   ```

## What the tag does

Pushing the tag triggers `.github/workflows/build-release.yml`:

1. Builds `assembleRelease` (R8).
2. Signs the APK with the keystore secrets
   (`ANDROID_RELEASE_SIGNING_KEY`, `ANDROID_RELEASE_KEY_ALIAS`,
   `ANDROID_RELEASE_KEYSTORE_PASSWORD`, `ANDROID_RELEASE_KEY_PASSWORD`).
3. Generates a semantic changelog between tags and a summary from the latest
   fastlane changelog file.
4. Publishes a GitHub Release with `app-release.apk` and
   `make_latest: true`.

Check the run with:

```bash
gh run watch
gh release view v32.0
```