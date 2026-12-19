# Install on macOS

> **Experimental.** On a Mac, Demon's Souls plays, at about 25 fps at 2560x1440 on an M4 Max. God of War Sons of Sparta has reached its Cyclops fight at about 60 fps in a development test. Most other games can't start yet, for reasons explained below.

## What you need

- A Mac with Apple silicon.
- **Rosetta 2.** PS5 games are x86-64 code, and Rosetta translates it. If it isn't installed yet, run `softwareupdate --install-rosetta --agree-to-license` in Terminal. PriSm5's **Settings > This computer** shows whether Rosetta is there.
- As much memory as you can get. The game's memory and the GPU's share it.

## Install

1. Download `PriSm5-<version>-macos.dmg` from the [latest release](https://github.com/andrewrduncan/PriSm5/releases/latest).
2. Open it and drag **PriSm5.app** to **Applications**. The app is signed and notarized by Apple, so it opens without a warning.
3. Start PriSm5, choose your games folder, then a game.

The app itself is native (arm64). The game runner inside it, `prism5`, is x86-64 and runs under Rosetta, with its graphics going straight to Metal (no MoltenVK). PriSm5 sets what Rosetta needs (`ROSETTA_ADVERTISE_AVX=1`) when it starts a game.

## Mac extras

- **MetalFX** upscaling and frame generation.
- **Install as an app** makes a real Mac app of a game in `~/Applications`, with everything inside it: dragging it to the Trash removes it ([[Install a Game as an App]]).
- Advanced Settings opens with **⌘,** (or **Settings…** in the app menu). Fullscreen is **⌘F**.

## Why most games don't run on a Mac yet

These are limits of macOS and Rosetta. They're problems to work around, not settings you can change:

- **Fixed memory addresses.** Some games ask for their memory at an exact address. macOS keeps the addresses from about **63 GiB to 448 GiB** off-limits in every program (measured on an M4 Max). Under Rosetta, it also puts the program's main stack at 12 GiB, where the PS5's own C library puts its heap. A game that needs either range can't start. Grand Theft Auto VI is one: it needs memory at 64 GiB.
- **AMD-only instructions.** PS5 games may use AMD's SSE4A instructions (`extrq`, `insertq`). Rosetta doesn't have them, so PriSm5 must rewrite each one before the game reaches it. `insertq` is rewritten; some `extrq` forms aren't yet. Astro Bot is one game that uses them.
- **Speed.** Rosetta's translation costs processor time, and Metal's way of making GPU queues wait for each other, not raw GPU power, sets the frame rate today.

The way around the first limit is a native ARM version of the game's code that can place its memory elsewhere. That work is in progress.

## Update and uninstall

- **Update:** replace PriSm5.app with the new one. Settings and saves are in `~/.local/share/PriSm5`, so they carry over.
- **Uninstall:** move PriSm5.app to the Trash. To remove settings and saves too, delete `~/.local/share/PriSm5` (holds your saves) and `~/.cache/PriSm5`.

Problems? [[Troubleshooting#macos]].
