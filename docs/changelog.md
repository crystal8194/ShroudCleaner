# Changelog

Use the [latest release](https://github.com/crystal8194/ShroudCleaner/releases/latest). Older versions are listed on the [releases page](https://github.com/crystal8194/ShroudCleaner/releases) without a download.

## [1.6.1.1](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.6.1.1) — 2026-12-30 (current release)

- Reworked logging and made error messages clearer.
- **Remove all tints** can now only be enabled together with **Remove Shroud tint**.

## [1.6.1.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.6.1.0) — 2026-12-29

- Removed the **Refresh default audio** button, it's deprecated since 1.4.2.0.
- The audio status no longer shows `active` if the sound cannot be restored.
- Name and description in Nexus now match GitHub.

## [1.6.0.2](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.6.0.2) — 2026-12-29

Finished version of 1.6. Tint and sound work exactly as in 1.6.0.0.

- Windows shows version and author in the DLL file properties.
- The log names the build variant (`variant=normal`, `perf`, `diag` or `perf-diag`).

## [1.6.0.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.6.0.0) — 2026-12-29

- ShroudCleaner now only handles sound values that Shroud actually uses.
- Gliding, mount dashes, being drunk and similar effects change different sound values. Earlier versions saved those too and kept updating them for nothing. Now they are ignored.

## [1.5.1.2](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.5.1.2) — 2026-12-28

- Gliding, mount dashes, being drunk and similar effects no longer add log entries. They change different sound values that are not needed for the Shroud muffle effect.

## [1.5.1.1](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.5.1.1) — 2026-12-28

- Stricter checks before anything is written.
- Improved update compatibility: ShroudCleaner now finds moved values more reliably after a game update.
- The addon version is written to the log.
- New help page and MIT license.

## [1.5.1.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.5.1.0) — 2026-12-28

**The rework is complete.** This version combines the new core from 1.4 with protection against game updates.

- After a game update, ShroudCleaner searches for moved tint and sound values by itself. If it cannot find them safely, it switches the affected part off and shows you why. Earlier versions could not tell that a value had moved.
- The Shroud state is checked at startup too, but cannot be searched for.
- Searching for sound values runs in the background at low priority and is repeated if it fails or finds too little.
- New: **Scan again** button. It only appears when automatic scanning gives up.

## [1.4.2.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.4.2.0) — 2026-12-28

- Sound values are refreshed every 250 ms outside Shroud. Diving, surfacing and map changes are noticed before your next Shroud.

## [1.4.1.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.4.1.0) — 2026-12-28

**The big rework.** ShroudCleaner got a new core, with a new way to detect Shroud, remove the tint and restore your sound.

- **Simpler detection.** ShroudCleaner now just checks the Shroud state every frame.
- **Reliable detection.** Entering and leaving depend only on the Shroud state. Other screen tints, such as down-state, can no longer confuse it.
- **Fixed: muffled sound in your first Shroud after a map change.** The game fades its sound over about one second. Earlier versions saved values in the middle of such a fade and restored wrong ones. Now only the final target of each fade is saved.
- **Less work.** Values are written only when the game has changed them, usually once per Shroud instead of every frame.
- **Simpler and safer.** The detection logic is simpler and has fewer moving parts.
- **Checked sound values.** Incomplete or invalid values are rejected and read again automatically. A failed read no longer overwrites good values, and a search that finds too few sound objects counts as failed.

## [1.3.0.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.3.0.0) — 2026-12-27

- New option: **Remove all tints (e.g. down-state)**, off by default.
- Audio values are only restored on entry if the audio option is on.

## [1.2.1.1](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.2.1.1) — 2026-12-27

- The red down-state tint stays visible. Only the real Shroud state activates the addon.

## [1.2.1.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.2.1.0) — 2026-12-27

- Fixed: the drunk effect was mistaken for Shroud.

## [1.2.0.1](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.2.0.1) — 2026-12-27

- The addon stays active if the game build differs slightly from the known build. (Replaced by safer checks in 1.5.1.0.)

## [1.2.0.0](https://github.com/crystal8194/ShroudCleaner/releases/tag/1.2.0.0) — 2026-12-27

- First release on GitHub, with updates through Nexus.
- Nexus no longer disables the addon after a game update.

## Before 1.2.0.0

The 1.0.x and 1.1.0.x versions were local test versions from before this repository existed.

Missing numbers in between, such as 1.4.0.0 or 1.6.0.1, were test versions without changes of their own.
