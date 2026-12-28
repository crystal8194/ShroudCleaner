# ShroudCleaner

ShroudCleaner is a small, client-side [Nexus](https://raidcore.gg/) addon for Guild Wars 2. It removes the Necromancer's Shroud tint and muffled Shroud audio while keeping the green screen-edge border.

> Fan-made addon. Use at your own risk and check that it fits the current third-party policy for your region. Guild Wars 2 is a trademark of NCSOFT Corporation / ArenaNet; this project is unofficial and not affiliated with or endorsed by them.

## Why this addon exists

The Shroud is supposed to feel dramatic, but the full-screen color overlay and muffled sound can make it harder to see and hear what is happening. ShroudCleaner keeps the green border and the Shroud atmosphere, while making the screen and sound feel normal again.

It is intentionally lightweight and stays inside Nexus: no game files are modified, no separate overlay or updater is installed, and there is no water detection.

## What it does

- Removes the Shroud's full-screen tint while keeping the green screen-edge border.
- Removes the Shroud's audio muffle by restoring the normal audio values.
- Lets you switch tint removal and audio removal independently, even while inside the Shroud.
- Offers an optional **Remove all tints (e.g. down-state)** mode for the game's generic full-screen tint overlays, such as the red down-state overlay.
- Uses Nexus's normal options panel and GitHub update mechanism; there is no separate app to run.

Tested with Reaper and Ritualist in open world, cities and fractals. Other Shrouds (e.g. Harbinger) are untested.

## Requirements

- Guild Wars 2
- [Nexus](https://raidcore.gg/)

**Nexus is required.** Guild Wars 2 does not load arbitrary DLLs from `addons` by itself. ShroudCleaner is a Nexus addon and has no standalone loader, overlay UI or updater. Nexus provides the in-game options panel and checks GitHub releases for updates.

## Installation

1. Install and set up [Nexus](https://raidcore.gg/).
2. Download `ShroudCleaner.dll` from the [latest release](https://github.com/crystal8194/ShroudCleaner/releases/latest).
3. Put `ShroudCleaner.dll` directly into `Guild Wars 2\addons\`.
4. Start Guild Wars 2, or load the addon in Nexus.

The addon creates `Guild Wars 2\addons\ShroudCleaner\` for its settings and log. Settings are also stored in `ShroudCleaner.ini` (`fix_tint`, `fix_all_tints`, `fix_audio`); manual edits apply after reloading the addon or restarting the game.

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `Remove Shroud tint` | on | Removes the full-screen tint in the Shroud. |
| `Remove all tints (e.g. down-state)` | off | Also removes the red down-state overlay. The drunk effect and map/weather color changes are separate and are not affected. |
| `Remove Shroud audio muffle` | on | Restores the normal audio values in the Shroud. |
| `Refresh default audio` | button | Re-reads the normal audio values. Shown only outside the Shroud. |
| `Scan again` | button | Retries the audio scan after the automatic attempts stopped. Shown only outside the Shroud. |

The options panel also shows the current status (`ready`, `active`, `preparing`, `disabled`, or an `unavailable ...` reason with details in the log).

## Good to know

- **Underwater Shroud:** the Shroud muffle is removed, but the normal underwater muffle remains. There is no water detection and no separate water-muffle option.
- **Drunk effect:** the drunk blue tint and wobble are a separate effect and stay unchanged with `Remove all tints` on or off.
- **`baseline updated` log lines:** expected when the game changes sound values (map, water or audio changes); these lines are informational, not errors. The log is truncated on load.
- **Map or audio changes:** normal audio values are refreshed automatically. If the Shroud still sounds wrong after changing maps or audio settings, leave the Shroud and press `Refresh default audio`.
- **Game updates:** at load, ShroudCleaner checks that it supports the current game build. If not, it disables itself and shows a message in its options. After a major game update, check the panel or log if something looks wrong.

See [Troubleshooting and known behavior](docs/troubleshooting.md) for the full, plain-language list.

## Version history

The release history is documented in the [Changelog](docs/changelog.md). Versions from 1.5.1.0 on are available from the [releases page](https://github.com/crystal8194/ShroudCleaner/releases); versions before 1.5.1.0 have no download. Only the current release is intended for normal use; older versions are not supported.

## Documentation

- [Troubleshooting and known behavior](docs/troubleshooting.md)
- [Changelog](docs/changelog.md)

## License

ShroudCleaner is released under the [MIT License](LICENSE). Third-party licenses are in `licenses/`.

## Credits

- ImGui 1.80 (Nexus fork), MIT: `licenses/ImGui-LICENSE.txt`
- Nexus API, MIT: `licenses/Nexus-API-LICENSE.txt`
- Author: crystaL
