# ShroudCleaner

A client-side Nexus addon for Guild Wars 2 that removes the Necromancer's Shroud fullscreen tint and audio muffle while keeping the green screen-edge border.

> Client-side only. Use at your own risk and make sure it fits the current third-party policy for your region.

## Features

- Removes the fullscreen Shroud tint; the green screen-edge border stays.
- Removes the Shroud audio muffle and restores the normal audio values captured outside the Shroud.
- By default, only acts while the Shroud is active; outside the Shroud it stays idle. With the opt-in `Remove all tints (e.g. down-state)` mode enabled, generic tint overlays are cleared as well.
- Toggle tint removal and audio muffle removal independently, even while in the Shroud.
- Tested with Ritualist and Reaper; other Shrouds may also work. Tested in open world, multiple cities and fractals.
- By default, leaves other screen effects alone: map tint effects, winter/color grading, the red down-state overlay, the drunk effect and similar effects continue to play as they do in the base game. The opt-in all-tints mode intentionally clears generic tint overlays such as the red down-state overlay.
- Stays enabled across small game updates and disables itself safely if the current game build is not supported.
- Automatic updates through Nexus GitHub releases.
- English options panel with clear status lines and a manual **Refresh default audio** button.

## Installation

1. Download `ShroudCleaner.dll` from the [latest GitHub release](https://github.com/crystal8194/ShroudCleaner/releases/latest).
2. Place it directly in the Guild Wars 2 `addons` folder:
   `Guild Wars 2\addons\ShroudCleaner.dll`
3. Start Guild Wars 2 (or hot-load the addon in Nexus).
4. The addon creates its data folder:
   `Guild Wars 2\addons\ShroudCleaner\`

Nexus updates the addon automatically from the GitHub releases once it is installed with the GitHub update provider.

## Options

Open the addon options in Nexus.

| Control | Meaning |
| --- | --- |
| `Remove Shroud tint` | Removes the Shroud fullscreen tint; the green border stays. |
| `Remove all tints (e.g. down-state)` | Optional mode that removes generic screen tints, including the red down-state overlay. Off by default. |
| `Remove Shroud audio muffle` | Restores the normal non-Shroud audio values while in the Shroud. |
| `Tint removal` | `active` in the Shroud, `ready` outside; with the all-tints mode on: `active (all tints)` in the Shroud / `ready (all tints)` outside; `disabled` when both tint toggles are off. |
| `Audio muffle removal` | `active` in the Shroud, `ready` outside, `preparing` while the audio values are loading, `unavailable (reload addon)` after repeated failed scans, `disabled` when the toggle is off. |
| `Shroud` | Current Shroud state: `active` or `inactive`. |
| `Refresh default audio` | Re-learns how the game sounds normally outside the Shroud. Use it outside the Shroud after changing maps or audio settings, if the first Shroud afterwards sounds wrong. |

Configuration file: `addons\ShroudCleaner\ShroudCleaner.ini`

```ini
fix_tint=1
fix_all_tints=0
fix_audio=1
```

Changes in the options panel are saved immediately and logged as `config changed: fix_tint=… fix_all_tints=… fix_audio=…`.

## Known behavior and limitations

- **Brief muffle around Shroud transitions:** rarely a short muffled moment is audible when entering or leaving the Shroud. The baseline is applied immediately when you enter the Shroud as a mitigation, but a short race with the game's audio thread may remain. It clears within the same Shroud cycle.
- **Underwater effect:** underwater muffling and bubble ambience are separate game effects. Entering water is not a trigger for the addon and underwater audio is not specifically fixed. Entering the Shroud underwater can sometimes make the sound clearer and sometimes leave the underwater muffle in place. This is accepted as known behavior.
- **Drunk effect:** fixed in 1.2.1.0. The drunk effect now behaves like the base game and is no longer mistaken for Shroud.
- **Other tint and color effects:** by default, normal map tint, winter/color grading and similar effects are not disabled. Other effects are only affected while the Shroud is active. With the optional all-tints mode on, generic tint overlays such as the red down-state overlay are cleared as well.
- **Vista during the Shroud:** with the addon disabled, the default behavior is that the tint disappears but the audio muffle remains. With the addon enabled this has been normal in tests; one isolated complete audio loss at the Vista transition could not be reproduced and remains under observation.
- **Map or audio-setting changes:** tested across several cities and maps (including Mistlock Sanctuary, Fractal of the Mists and Lion's Arch); changing maps worked without needing the button. The normal audio values refresh automatically after the next Shroud exit. If the first Shroud after a map or audio-setting change sounds wrong, leave the Shroud and press **Refresh default audio**.
- **Fresh load / toggling while in the Shroud:** if the addon already has a captured baseline (the normal audio values), enabling `Remove Shroud audio muffle` while in the Shroud clears the muffle immediately, just like tint removal. A fresh load (or any reload where the baseline is not ready yet) has no usable baseline until the audio scan and first outside-Shroud capture finish. If you enter the Shroud before that capture completes, the first Shroud only removes tint; leaving the Shroud captures the baseline (after 1.5 s), and the next Shroud activates the audio fix (a brief dumpf moment may occur on that first audio-enabled Shroud and then clears).
- **Other tint overlays:** the red down-state overlay, the drunk effect and similar overlays keep working normally.
- **Game updates:** ShroudCleaner checks at startup whether it still supports the current game build. If not, it switches the affected part off and says so in its options.

## Documentation

- [Changelog](docs/changelog.md) — release history.

## Credits and licenses

- **ImGui 1.80 (Nexus fork):** MIT — see `licenses/ImGui-LICENSE.txt`.
- **Nexus API:** MIT — see `licenses/Nexus-API-LICENSE.txt`.
- Author: crystaL
- Copyright (c) 2026 Shroud Cleaner contributors.

## Disclaimer

Guild Wars 2 and all related names are trademarks of NCSOFT Corporation / ArenaNet. This project is an unofficial community addon and is not affiliated with or endorsed by ArenaNet or NCSOFT.
