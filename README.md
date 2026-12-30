# ShroudCleaner

[![Latest release](https://img.shields.io/github/v/release/crystal8194/ShroudCleaner?label=latest%20release)](https://github.com/crystal8194/ShroudCleaner/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Requires Nexus](https://img.shields.io/badge/requires-Nexus-4c9a2a)](https://raidcore.gg/)

**Enjoy your deathly Shroud without the green tint and muffled sound effect.**

You play a Necromancer and enter your Shroud. Suddenly, everything is green and sounds like you have cotton in your ears.

<p align="center">
  <img src="docs/images/shroud-comparison.jpg" alt="Left: without addon, right: with addon" width="100%">
</p>

ShroudCleaner removes both effects, and you can switch each one on or off separately. The green screen border stays, so you always know when you're in Shroud.

| In Shroud | Without ShroudCleaner | With ShroudCleaner |
| --- | --- | --- |
| 👀 **Screen** | Green tint over everything | Tyria in its normal colors |
| 🔊 **Sound** | Voices, skills and effects are muffled | Loud and clear |
| 🟩 **Green screen border** | Visible | Still visible |

⬇️ **[Download the latest version](https://github.com/crystal8194/ShroudCleaner/releases/latest)** · [Help](docs/troubleshooting.md) · [What's new](docs/changelog.md)

## 🚀 Get started

You need Guild Wars 2 on Windows and the free addon loader [Nexus](https://raidcore.gg/).

1. Install [Nexus](https://raidcore.gg/) if you don't have it yet.
2. Download `ShroudCleaner.dll` from the [latest release](https://github.com/crystal8194/ShroudCleaner/releases/latest).
3. Drop it into the `addons` folder inside your Guild Wars 2 folder.
4. Start the game, enter Shroud and enjoy the view.

That's it, no setup needed. Nexus can also install new versions for you.

## 🎛️ Options

All options are in Nexus and can be changed at any time. If you turn one off while in Shroud, you may only notice it from your next Shroud on.

| Option | Default | What it does |
| --- | --- | --- |
| **Remove Shroud tint** | On | Removes the green tint in Shroud. |
| **Remove Shroud audio muffle** | On | Takes the cotton out of your ears. Sound stays clear. |
| **Remove all tints (e.g. down-state)** | Off | Requires **Remove Shroud tint**. Also removes other tints, like the red one when you're downed. You still have to get back up yourself. 😉 |

## 💡 Good to know

- **Which Shrouds work?** Reaper and Ritualist are tested in open world, cities, fractals and story instances. The others are still waiting for a brave volunteer.
- **Shroud sounds wrong?** Leave Shroud, wait a few seconds and go back in.
- **Loaded the addon while in Shroud?** The green tint disappears right away. Clear sound follows with your next Shroud.
- **After a game update,** ShroudCleaner checks at startup whether it still recognizes the game. If something doesn't match, it switches the affected part off and tells you in its options.
- **Other game effects stay as they are.** ShroudCleaner only removes what Shroud adds on top:
  - **Underwater still sounds like underwater.** Only the extra Shroud muffle is gone. 🐟
  - **Drunk is still drunk.** Blue tint and wobbly screen stay unchanged. 🍺
  - **Maps and weather keep their colors,** even with **Remove all tints** turned on. 🌦️

- **Isn't there a game option for this?** Partly. Turning off **Color Tint** in the post-processing settings removes the green tint, but also the warm light in Lion's Arch, the blue tint underwater and the one when you're drunk. It also doesn't help with the muffled sound. ShroudCleaner only removes the green and leaves the rest of Tyria as colorful as it is.

More answers: [Help and known behavior](docs/troubleshooting.md).

## 🧪 Testers wanted

Do you play Harbinger or another Shroud that isn't on the list?

Take ShroudCleaner for a spin and [send me a short test report](https://github.com/crystal8194/ShroudCleaner/issues/new?template=test_report.yml). "Works fine" is just as helpful as a bug report. I'd like to know:

- Which specialization did you play?
- Was the green tint gone?
- Was the sound clear?

## 🛡️ Is it safe to use?

ShroudCleaner is a fan project. It is not made, approved or supported by ArenaNet, and **you use it at your own risk**. Please check ArenaNet's current policy on third-party programs yourself.

What it does, technically:

- It changes a few display and sound values in game memory while you play. Game files and program code stay untouched.
- It does not automate anything and sends no data anywhere. Update checks are done by Nexus.
- It costs about one microsecond per frame in Shroud.
- The source code is currently not public.

## 🐛 Found a bug or have an idea?

[Open an issue](https://github.com/crystal8194/ShroudCleaner/issues/new/choose) and describe what you did, what happened and which elite specialization you played. Describe how to reproduce the problem instead.

## License and credits

Made by crystaL with the help of local AI tools. Every change is tested in-game by a real human (me).

Released under the [MIT License](LICENSE). ShroudCleaner uses the [Nexus API](licenses/Nexus-API-LICENSE.txt) and [Dear ImGui](licenses/ImGui-LICENSE.txt), both also MIT.

Guild Wars 2 is a trademark of NCSOFT Corporation / ArenaNet. This project is unofficial and not affiliated with either.
