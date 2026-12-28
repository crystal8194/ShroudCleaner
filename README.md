# ShroudCleaner

A client-side [Nexus](https://raidcore.gg/) addon for Guild Wars 2. It removes the Necromancer's Shroud fullscreen tint and audio muffle and keeps the green screen-edge border.

> Use at your own risk, and check that it fits the current third-party policy for your region.

## Features

- Removes the Shroud tint; the green border stays.
- Removes the Shroud audio muffle by restoring the normal audio values.
- Both can be switched independently, even inside the Shroud.
- Optional mode that removes all generic screen tints, such as the red down-state overlay.
- Updates through Nexus from GitHub releases.

Tested with Reaper and Ritualist in open world, cities and fractals. Harbinger is untested.

## Installation

1. Download `ShroudCleaner.dll` from the [latest release](https://github.com/crystal8194/ShroudCleaner/releases/latest).
2. Put it directly into `Guild Wars 2\addons\`.
3. Start the game, or load the addon in Nexus.

The addon creates `addons\ShroudCleaner\` for its settings and log.

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `Remove Shroud tint` | on | Removes the fullscreen tint in the Shroud. |
| `Remove all tints (e.g. down-state)` | off | Also removes the red down-state overlay. The drunk effect and map/weather color changes are separate and are not affected. |
| `Remove Shroud audio muffle` | on | Restores normal audio values in the Shroud. |
| `Refresh default audio` | button | Re-reads the normal audio values. Only outside the Shroud. |
| `Scan again` | button | Shown outside the Shroud after the automatic audio scan gave up; retries the scan without reloading. |

| Status | Meaning |
| --- | --- |
| `active` / `ready` | Working in the Shroud / waiting for the next Shroud. |
| `active (all tints)` / `ready (all tints)` | The same, with the all-tints option on. |
| `preparing` | Still reading the normal sound values. |
| `preparing (baseline not ready)` | The normal sound values read so far are not usable yet. Retried automatically. |
| `unavailable (scan failed)` | The sound values were not found after six tries; use `Scan again` or reload the addon. |
| `unavailable (game update)` | The sound part does not support the current game build; tint removal still works. |
| `disabled` | Switched off. |

Settings are saved immediately in `addons\ShroudCleaner\ShroudCleaner.ini` (`fix_tint`, `fix_all_tints`, `fix_audio`; `0` or `1`).

## Known behavior

- **First Shrouds after entering a map or fractal:** sound values are refreshed automatically. If a Shroud still sounds wrong, leave it and press **Refresh default audio**.
- **Leaving the Shroud while another tint is active:** exit is decided only by the Shroud state, so other tints such as the drunk effect do not keep ShroudCleaner active.
- **Game updates:** ShroudCleaner checks at startup whether it still supports the current game build. If not, it switches the affected part off and shows a message in its options. After a large game update, check the options panel or log if something looks wrong.
- **Changed map or audio settings:** normal audio values are refreshed automatically. If the Shroud still sounds wrong, leave it and press **Refresh default audio**.
- **Loading the addon inside the Shroud:** audio removal starts after you leave the Shroud once.
- **Underwater (known behavior):** no water detection. Diving or surfacing outside the Shroud updates the saved sound values automatically. Inside an underwater Shroud, the normal underwater muffle remains; ShroudCleaner removes only the extra Shroud muffle. After leaving the Shroud, the game resets the sound to normal land audio. A land/water change during an active Shroud keeps the previous sound until you leave.

## Documentation

- [Changelog](docs/changelog.md)

## Credits

- ImGui 1.80 (Nexus fork), MIT: `licenses/ImGui-LICENSE.txt`
- Nexus API, MIT: `licenses/Nexus-API-LICENSE.txt`
- Author: crystaL

Guild Wars 2 is a trademark of NCSOFT Corporation / ArenaNet. This is an unofficial project, not affiliated with or endorsed by either.
