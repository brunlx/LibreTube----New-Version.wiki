# Architecture

The authoritative, always-updated document is
[`ARCHITECTURE.md`](https://github.com/brunlx/LibreTube----New-Version/blob/master/ARCHITECTURE.md)
in the repository. This page is a short summary.

## Media source selection

`OnlinePlayerService` picks a stream source through a **pure function**
`selectStreamSource(...)` (unit-tested in
`StreamSourceSelectorTest.kt`):

| Case | Result |
| --- | --- |
| Non-live + SABR available | `SABR` |
| DASH present and non-empty (non-live, or live with a real `dashUrl`) | `DASH` |
| Live with empty/blank/`null` DASH | `HLS` (fallback) |
| Valid HLS (`!hlsUrl.isNullOrBlank()`) | `HLS` |
| Nothing usable | `NONE` → `no_streams_found` |

> Regression fixed in v32.0: a live stream could ship `dash=""` (not `null`),
> which produced `Uri.EMPTY` and a `FileNotFoundException (ENOENT)` from
> Media3's `FileDataSource`, causing a blank screen. The selector now rejects
> empty DASH for livestreams and falls back to HLS.

## Key layers

- **Network/instances**: Retrofit + OkHttp with a retry interceptor, instance
  failover and instance pool.
- **Player**: Media3 `ExoPlayer` with SABR (`SabrMediaSource`/`SabrClient`)
  for non-live streams, DASH and HLS otherwise.
- **Database**: Room (`AppDatabase`), migrations 23→26 covered by
  `MigrationInstrumentedTest` (device/emulator run).
- **Service**: `AbstractPlayerService` with a scoped `serviceScope` on IO.

See `ARCHITECTURE.md` for the full reproduction flow, validation waves,
security decisions and outstanding debt.