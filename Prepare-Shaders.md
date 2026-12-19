# Prepare shaders

## Why

A PS5 game ships its shaders compiled for the PS5's GPU. PriSm5 translates each one to Vulkan or Metal and your driver compiles it, the first time the game uses it. That causes the stutter, or a black screen for a while, in a game's first minutes or on a level's first visit. Everything compiled is kept, so later runs don't compile it again.

Preparing does that work ahead of time.

## How

![Prepare shaders in the PriSm5 app](images/app-shaders.jpg)

1. In PriSm5, open the game's options (**Triangle / Y**, or **Tab**) and choose **Prepare shaders**.
2. Choose the number of compiler threads. Fewer threads leave more of the computer free.
3. Where the game supports it, turn on the **level tour**: PriSm5 then plays the game's levels by itself, hidden and silent, with its own separate save, to meet the shaders it would otherwise meet only while you play. Your saves aren't touched.
4. Start it. It runs in the background with its progress shown, and can be stopped and continued later.

**Prepare automatically after an update** prepares again by itself after an update, so you don't have to remember.

Optional, from the command line: `prism5-os --prepare <game> [--threads N] [--tour]`.

## How long

- **Compiling** what the game's store already knows: minutes.
- **The level tour:** about an hour on a fast PC, and several hours where the processor is slower or kept cool. Only some games have a tour (Demon's Souls does).
- **After a driver or PriSm5 update:** only the compiling runs again, without the tour.

Don't prepare while you play the same game.

## What it doesn't cover

Shaders the preparation never met (rare effects, some spells) still compile the first time they appear, and a level's first visit can pause briefly. Those are kept for later too.

## On Linux, by script

From a source checkout, `python3 scripts/linux-prepare-shaders.py --app /path/to/game` runs the full tour with limits on processor use and a temperature guard. It pauses above 103 °C and stops after a minute at 105 °C. See [Prepare shaders in the Linux guide](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux.md#prepare-shaders).
