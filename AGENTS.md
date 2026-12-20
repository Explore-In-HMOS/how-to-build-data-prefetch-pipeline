# How To Build Data Prefetch Pipeline

HarmonyOS smart watch codelab for the ArkUI data prefetching API. A single page shows a news feed in a `List` with `LazyForEach`; `onScrollIndex` passes the visible range to a prefetcher, which asks the data source (`IDataSourcePrefetching`) to load article bodies ahead of the scroll and to cancel fetches that are no longer needed. A segment switch compares the adaptive `BasicPrefetcher` with a hand-written fixed look-ahead prefetcher, a status chip shows IDLE/FETCHING and the in-flight count, the list pages in 20 more items near the end, and "Reset" clears the loaded bodies. All data comes from a local mock service with simulated latency. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`BasicPrefetcher`, `IPrefetcher`, `IDataSourcePrefetching`), Performance Analysis Kit (`hilog`), Ability Kit, Core File Kit (backup template) |
| Permissions | None (no network; the feed is mocked) |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Strategy switch, Reset, `List` + `LazyForEach`, `onScrollIndex` wiring, status chip |
| `entry/src/main/ets/data/NewsDataSource.ets` | `IDataSourcePrefetching`: `prefetch`, `cancel`, `reset`, paging with `loadMoreIfNeeded` (margin 5) |
| `entry/src/main/ets/prefetch/FixedWindowPrefetcher.ets` | `IPrefetcher` that prefetches the visible range plus `LOOK_AHEAD = 3` |
| `entry/src/main/ets/service/MockNewsService.ets` | Deterministic headlines and bodies, 400 to 800 ms latency per index, `PAGE_SIZE = 20` |
| `entry/src/main/ets/model/NewsItem.ets` | `@Observed` item (`body`, `loading`, key `news-<index>`) |
| `entry/src/main/ets/model/PipelineState.ets` | `@Observed` `PipelineStatus`: state, in-flight, totals |
| `entry/src/main/ets/components/NewsCard.ets` | `@Reusable` card with headline, body or loading state |
| `entry/src/main/ets/components/StatusChip.ets` | Live pipeline chip |

## How the pipeline works

- `BasicPrefetcher` is created with the data source; `FixedWindowPrefetcher` gets it through `setDataSource`. Switching strategy replays the current visible range on the new prefetcher.
- `prefetch` skips items that already have a body or an in-flight fetch; the timer id is kept in `fetches` so `cancel` can `clearTimeout` it.
- `prefetch` starts the mock fetch but resolves at once (the inner promise is not awaited), so `BasicPrefetcher` cannot measure real fetch durations.
- New pages are announced with `onDatasetChange` and a `DataOperationType.ADD` operation carrying the item keys.
- `Reset` prefetches the first 6 items directly, because `BasicPrefetcher` only loads ahead of the visible area.
- The prefetcher APIs do not run in the Previewer; use the emulator or a watch.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (hvigor `modelVersion` 6.0.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS` (the file currently says 2025; the repo was created in 2026).
