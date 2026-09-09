# Home

Welcome to the **LibreTube** wiki — a privacy-first, ad-free YouTube client
for Android, hardened and maintained by [@brunlx](https://github.com/brunlx).

## Highlights

- No ads, no tracking — only the minimum data needed to play videos.
- Hardened media engine: **SABR / DASH / HLS** source selection through a
  pure and unit-tested selector, with livestreams falling back to HLS when a
  DASH manifest is empty or missing.
- Instance failover, SponsorBlock, ReturnYouTubeDislike, DeArrow, background
  playback and downloads.
- CodeQL + multi-workflow CI and a fully unit-tested playback-source layer.

## Current release

[**v32.0**](https://github.com/brunlx/LibreTube----New-Version/releases) — live
streaming fix (blank screen / `FileNotFoundException`), hardened source
selection and 10 new tests.

## Contents

- [Building](Building-from-source)
- [Architecture](Architecture)
- [Release process](Release-process)
- [Contributing](Contributing)
- [Testing on a real device](Testing-on-device)

## Links

- Repository: https://github.com/brunlx/LibreTube----New-Version
- Upstream project: https://github.com/libre-tube/LibreTube
- Privacy policy: `PRIVACY_POLICY.md`