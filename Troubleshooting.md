# Troubleshooting

Find your symptom below. If it isn't here, [[Report a Bug]].

**Contents:** [Greyed-out game](#a-game-is-greyed-out) · [First run](#the-first-run) · [Picture and speed](#picture-and-speed) · [Controls and sound](#controls-and-sound) · [Steam](#steam) · [Saves](#saves) · [Specific games](#specific-games) · [Linux](#linux) · [Windows](#windows) · [macOS](#macos)

## A game is greyed out

The tile says why. The messages and their fixes:

| Message | What it means | Fix |
|---|---|---|
| *No PS5 game files were found in this folder* | PriSm5 didn't find `eboot.bin` and `sce_sys` there | Point it at the application folder, or the folder right above it |
| *No PS5 game files were found in this archive* | The `.zar` or `.pkg` doesn't hold a game folder at its top or one level down | Repack it, or use the folder |
| *The game's eboot.bin is encrypted* | The program is still encrypted | It must be decrypted: a plain ELF, or a SELF with decrypted segments, in the game folder or its `decrypted` folder ([[Your Game Files]]) |
| *libXYZ.prx is encrypted* / *is missing* | A library in `sce_module` is encrypted or absent | The libraries must be decrypted too |
| *The game's eboot.bin could not be read (…)* | The file is cut short (an interrupted copy) or has compressed segments | Copy it from your dump again |
| *The game's … folder is missing* | The copy is incomplete | Copy the game again |
| *This game file could not be read* | The archive is damaged or isn't one | Check the file; re-make the archive |
| A retail or patch package | Retail packages are encrypted with a key that isn't available; patch and update images aren't full games | Use a debug package of the full game, or a folder |

Run the same check from the command line with `prism5-os --check <game>`. It exits with 0 when the game passes.

**Version mismatch:** *"This is version X of the game. PriSm5's fixes for it were made for version Y."* The game may still run, but the fixes made for version Y may not apply. The tested versions are in the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md).

## The first run

**It stutters a lot, or shows a black screen for up to half a minute.** That's normal on a first run. Each shader is translated and compiled the first time it's used, and kept after that. [[Prepare Shaders]] does it ahead of time.

**The first start after updating PriSm5 or the graphics driver is slow.** Compiled shaders depend on both, so some are compiled again.

**The game asks me to buy something I own, or won't start without the base game.** Tell PriSm5 you own it: [[Add-ons and Owned Content]].

**It asks whether I own the game.** That's asked once per game, the first time you play. The answer can be changed in the game's options.

## Picture and speed

**Very low frame rate on Linux with AMD (a few fps).** The dma-buf limit is too low, or you can't open `/dev/udmabuf`. See [[Install on Linux#before-the-first-start]]. The log says `the kernel allows dma-bufs of 64 MiB…` when that's the cause.

**Low frame rate in general.** See [[Get a Better Frame Rate]].

**The picture breaks up, or the game stops after a while, on a card with 12 GB or less (Linux, version 0.3.0).** 0.3.0 could run out of graphics memory on such cards. Newer builds keep a reserve of video and system memory for the card. Use the newest release.

**48 or 55 fps instead of 60 (Windows, in a window on a 144 or 165 Hz screen).** Use borderless or exclusive fullscreen with G-SYNC or FreeSync, or a 120 Hz mode.

**A wide screen shows black bars.** Screens wider than 16:9 show 16:9 with bars. A wider view would need the game's own UI files changed, which PriSm5 doesn't do ([content policy](https://github.com/andrewrduncan/PriSm5/blob/main/docs/content-policy.md)).

**The game draws at a lower size than my screen.** Set **Render Scale** to 100% in Advanced Settings. Some games choose a lower size and scale up themselves.

**HDR isn't used.** The game is told about HDR only when the desktop drives the screen in HDR (Linux: KDE Plasma's HDR setting, or SteamOS Gaming Mode with HDR on). Many games only check at start-up, so restart the game after turning it on.

## Controls and sound

**Buttons press twice, or the wrong ones press.** You remapped buttons in Steam Input or DS4Windows. Turn the remapping off for this game ([[Controllers and Keyboard]]).

**The mouse does nothing in the game.** PS5 games don't read a mouse. Use a controller or the keyboard.

**The PS button doesn't open Advanced Settings (Mac).** macOS may have taken it. Hold **View + Menu** for a second instead.

**There's no key for attack.** Attack, strong attack and guard have no default key. Bind `r1`, `r2` and `l1` in `controls.txt`.

**Sound drops out in long sessions.** It's a known issue, worst where a game runs slowly. Mention it in a bug report with the log.

**Silent game on Linux.** Check that `SDL_AUDIO_DRIVER` isn't set to `dummy` in your environment or `diagnostics.txt`.

## Steam

**"Add to Steam" doesn't work from Gaming Mode or Big Picture.** PriSm5 can't close Steam when Steam started it. Add games from the desktop.

**My non-Steam games list changed in a way I didn't want.** PriSm5 kept a backup next to Steam's list: `shortcuts.vdf.prism5.bak`. It only changes entries it made itself.

## Saves

**I want my PS5 save.** It must be a decrypted save: [[Saves and Backups#bring-a-save-from-your-ps5]].

**A save went wrong.** The game's **Saves** page restores the automatic backup made before the session changed it.

## Specific games

**Grand Theft Auto VI crashes shortly after its title screen.** Start it with `DS_GTA_SLOT_FIX=1` in the environment. It's off by default because it edits a few bytes of the game's code in memory. See [the game's entry](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md#grand-theft-auto-vi).

**A game is too dark, slow, or missing effects.** Check its entry in the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md). Most games other than Demon's Souls are at an early stage.

## Linux

**The game dies while opening `.cani` files, or "too many open files".** Your hard limit on open files is below 65,536. Raise `nofile` in `/etc/security/limits.conf` or `DefaultLimitNOFILE` in systemd's `system.conf`. Check it with `ulimit -Hn`.

**Start-up fails with allocation or mapping errors.** Try `sudo sysctl vm.overcommit_memory=1`.

**The log warns about the write watch and `mprotect`.** Your kernel lacks asynchronous `uffd` write protection (it needs Linux 6.7 or later), so PriSm5 uses a slower fallback that's had problems. Update the kernel if you can.

**The window opens on the wrong display server.** Set `SDL_VIDEO_DRIVER=wayland` or `SDL_VIDEO_DRIVER=x11`.

**Building from source: `libSDL3.so` not found.** Install the SDL3 development package (Ubuntu and Debian: `libsdl3-dev`). The release package brings its own SDL3.

**Several GPUs.** PriSm5 prefers an NVIDIA card when it finds one.

## Windows

**"Windows protected your PC".** The programs aren't code-signed yet: **More info > Run anyway**.

**DLSS isn't offered.** DLSS needs NVIDIA's own file: **Settings > Display settings > Download NVIDIA's DLSS file**. If the file can't load, the game starts without DLSS and the log says why.

## macOS

**Only Demon's Souls runs.** Most other games need memory at addresses macOS won't give, or use AMD-only instructions Rosetta lacks: see [[Install on macOS#why-most-games-dont-run-on-a-mac-yet]]. A crash right at start-up, with the log showing `map Reserved at 0x… failed`, is the first case.

**The game won't start at all.** Check that Rosetta 2 is installed: `softwareupdate --install-rosetta --agree-to-license`.

**It's slower than on a PC.** Expected for now: see [[Install on macOS]].
