# How To Create a Radial Menu on SportWatch

SportWatch codelab for a radial menu. One page with a center button; tapping it moves eight colored icon buttons from the center to a circle around it, and tapping again moves them back. The animation is done in JavaScript by changing `left` and `top`. The eight menu buttons have no click action. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.0.0(20) target, 5.1.0(18) compatible (`build-profile.json5`) |
| System modules | None: the code has no imports |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | `toggleMenu`, `animateButtons` and the open and closed positions |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | `stack` with eight `menu-button` blocks and the center button |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Fixed pixel sizes and one color per button |
| `entry/src/main/js/MainAbility/icons/` | PNG icons, used as `/icons/<name>.png` |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the menu works

- Each button has an X and a Y field in `data` (`topX`, `topY`, `topRightX`, ...) bound to its inline `left` and `top`.
- `getClosedPositions()` puts all buttons at 187,187 (center of the 454 px screen minus half of the 80 px button). `getOpenPositions()` uses a radius of 140 px, with a diagonal offset of 99 px.
- `animateButtons` interpolates between the two sets with `setInterval`: 300 ms, 18 frames, cubic ease out to open and ease in to close.
- `isAnimating` blocks taps during the animation; it is reset only by the last frame, so an error inside the interval callback locks the menu.
- To change the number of buttons, update `data`, both position functions, the HML and the CSS together.
- Known bug: `currentFrame` in `animateButtons` is declared with `const` and then incremented. It must be `let`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). The layout is fixed to a 454 x 454 round screen; other sizes need new coordinates.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components.
- Clear the animation interval when the page is destroyed.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
