# How To Build Visibility Render Control

HarmonyOS smart watch codelab with one scrollable "Perf Optimizer" page that demonstrates ArkUI render-control attributes: enable/disable (`enabled`), `visibility` (Visible, Hidden, None), `zIndex` between two stacked cards plus a floating overlay badge, `reuseId` on `List` items, and a list of settings rows (toggle, select, slider) that drive those states. A header shows frame time, render time and memory delta figures, which are simulated from a 1 s timer, not measured. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`window` for the page rounding toggle) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole demo: struct `WearablePerformanceDashboard`, sections 1 to 9, state handlers and the simulated metrics timer |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## What the code really does

The README describes `RenderNode`, drawing, circular safe-area clipping and batched redraws; none of that is in the code. What is there:

| Section | Mechanism |
|---|---|
| 1. Enable/Disable | `if` branch swaps an active chip and a chip with `.enabled(false)` |
| 2. Visibility | `.visibility(this.visibilityState)`; height forced to 0 for `None` |
| 3+4. Z-order + Overlay | `.zIndex()` on two cards in a `Stack`, optional badge with `zIndex(3)` and `position` |
| 5+6. Reuse ID + Cache | `ListItem.reuseId('reusable_item_0/1')`; cache size slider only changes the simulated memory figure |
| 7+8. Pixel Rounding | Labels only; the page toggle calls `window.setWindowLayoutFullScreen(true)`, no `pixelRound` is set |
| 9. ItemState Controls | Settings rows bound to the states above |

The metrics timer is cleared in `aboutToDisappear`; keep that if you add more intervals.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
