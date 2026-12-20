# How To Play Videos From URL

HarmonyOS smart watch codelab: an `ArcList` menu with one "Network Video" entry opens a page where the user types a video URL into a `TextInput` and taps "Play Video"; the URL is passed to an ArkUI `Video` component with a `VideoController` and the built-in play/pause controls. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), round screen, `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`); hvigor model 5.1.1 |
| Kits | ArkUI (`ArcList`, `ComponentContent`, `Video`) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `VideoPlayer` entry: `ArcList` with a header built through `ComponentContent`, provides `pathStack`, routes `NetworkVideo` to `Player` |
| `entry/src/main/ets/pages/NetworkVideo.ets` | `Player`: URL input and "Play Video" button, then shows `VideoP` |
| `entry/src/main/ets/view/Video.ets` | `VideoP`: `Video` component with `onPrepared`, `onError`, `onStop` logging |
| `entry/src/main/resources/base/media/url.svg` | Menu icon |

## Before it runs

- No URL is bundled: type a direct, publicly reachable video URL (for example an `.mp4` over HTTPS) on the watch. The watch needs internet access.
- The button does not validate the input; an empty or broken URL only logs "Video error.".

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Layout is fixed to `watchSize` (466 px); use percentages for other watch sizes.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
