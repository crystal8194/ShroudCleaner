# Help and known behavior

## The addon does not appear

ShroudCleaner needs [Nexus](https://raidcore.gg/). Put `ShroudCleaner.dll` directly into the `addons` folder inside your Guild Wars 2 folder, then start the game or load the addon in Nexus.

## What the status lines mean

| Status | Meaning |
| --- | --- |
| `active` | You are in Shroud and the effect is being removed. |
| `ready` | Everything is fine. The addon is waiting for your next Shroud. |
| `active (all tints)`, `ready (all tints)` | Same as above, with **Remove all tints** turned on. |
| `preparing` | The addon is still reading the normal sound. This takes a few seconds after loading. |
| `preparing (baseline not ready)` | The sound values are not usable yet. The addon tries again by itself. |
| `unavailable (scan failed)` | The game's sound values were not found. Press **Scan again**. |
| `unavailable (game update)` | The sound part does not support the current game version. The tint is still removed. |
| `disabled` | You turned this option off. |

## Sound

- **Shroud sounds wrong:** leave Shroud, wait a few seconds and enter again. The addon reads your normal sound again each time you leave Shroud.
- **Your first Shroud is still muffled:** this happens if you load the addon while you are in Shroud, or enter it before the status shows `ready`. The next Shroud is clear.
- **It is still muffled underwater:** Guild Wars 2 always muffles sound underwater. ShroudCleaner only removes the extra Shroud muffle.
- **The underwater muffle is gone after leaving Shroud:** the game does this itself, also without ShroudCleaner. It returns the next time you dive.
- **You dive or surface while in Shroud:** the sound stays as it was until you leave Shroud.

## Tint

- **Remove all tints** also removes the red tint when you are downed, and any other tint that uses the same game effect. It does not change the drunk effect or the colors of maps and weather.
- **Game option Color Tint:** Turning it off in the post-processing settings also removes the warm map light, the underwater tint and the drunk tint; ShroudCleaner leaves those alone.
- **You turn an option off while in Shroud:** you may only notice it from your next Shroud on.

## After a game update

ShroudCleaner checks at startup whether it still recognizes the game. If not, it changes nothing and shows this in its options:

> Game update detected: this version does not support the new build yet. The addon is inactive.

You can leave it installed and wait for a new version. Nexus can install it for you.

This check cannot detect every change. If the game crashes or behaves strangely after an update, turn ShroudCleaner off in Nexus until there is a new version.

## Going back to an older version

The latest version is the better choice. If you still want an older one, you can download every version from 1.5.1.0 on from the [releases page](https://github.com/crystal8194/ShroudCleaner/releases).

1. Turn off automatic updates for ShroudCleaner in its Nexus addon settings. Otherwise Nexus installs the latest version again.
2. Close the game.
3. Replace `ShroudCleaner.dll` in the `addons` folder with the older one.

If the latest version gave you trouble, please [tell me what happened](https://github.com/crystal8194/ShroudCleaner/issues/new/choose), so I can fix it.

## Reporting a problem

[Open an issue](https://github.com/crystal8194/ShroudCleaner/issues/new/choose) and describe how to reproduce the problem, what you expected and what happened instead. Include your elite specialization, map, ShroudCleaner version and Guild Wars 2 build if you know them.
