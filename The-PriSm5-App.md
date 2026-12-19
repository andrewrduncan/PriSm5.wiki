# The PriSm5 app

PriSm5 is one app on Linux, Windows and macOS. Point it at a folder of your games and it shows them like a console's home screen. From there you play, install, add to Steam, prepare shaders, look after saves and choose the display settings, all with a controller, the keyboard or the mouse. When a game ends, PriSm5 comes back.

The screenshots are from the Mac version. The other systems look the same; the only differences are noted below.

**Contents:** [Home screen](#the-home-screen) · [A game's options](#a-games-options) · [Playing](#playing) · [Install](#install-as-an-app) · [Shaders](#prepare-shaders) · [Saves](#saves) · [Convert](#convert-to-zar) · [Settings](#settings) · [Display settings](#display-settings) · [This computer](#this-computer) · [Buttons](#buttons-and-keys)

## The home screen

![The home screen: a row of game tiles, the selected game's background, title, version and size, and Play](images/app-home.jpg)

- **The row of tiles** is every game in your games folder: folders, `.zar` archives and `.pkg` packages. Their names, icons and backgrounds come from your own copies; nothing is downloaded. The games you played last come first.
- Under the tiles: the selected game's **name, version, size**, and whether PriSm5 has **fixes made for it** ("Made for PriSm5") or it's untested.
- **Play** starts it. **⋯** opens its options.
- **A greyed-out tile** is a game PriSm5 can't use yet, with the reason ([[Troubleshooting#a-game-is-greyed-out]]).
- The hints in the bottom right always show what the buttons do on the current screen.

![The home screen with God of War Sons of Sparta selected](images/app-home-gow.jpg)

## A game's options

Press **Triangle / Y** (or **Tab**, or click **⋯**) on a game.

![A game's options: the game check's result, then Play, Install as an app, Add to Steam, Prepare shaders, Saves, and the ownership switches](images/app-options.jpg)

The note at the top is the result of the **game check**: which release it is, where it was found, and whether PriSm5 has fixes for it. If something is missing, it says what.

| Option | What it does |
|---|---|
| **Play** | Starts the game |
| **Install as an app** | Makes the game an app of your computer ([below](#install-as-an-app)) |
| **Add to Steam** | Puts it in your Steam library with its art ([[Add a Game to Steam]]). Greyed out, with *Steam not found*, when Steam isn't installed |
| **Prepare shaders** | Compiles its shaders ahead of time ([below](#prepare-shaders)) |
| **Saves** | Its saves and backups ([below](#saves)) |
| **Convert to .zar** | For folders and packages: makes a compact archive ([below](#convert-to-zar)) |
| **I own this game** / **I own its add-on content** | Tells PriSm5 what you own, for games that check ([[Add-ons and Owned Content]]) |

## Playing

The first time you play a game, PriSm5 asks once whether you own it and whether your copy was made from it:

![PriSm5 runs only games you own: Cancel, or Yes, I own it. Play](images/app-confirm.jpg)

While the game runs, PriSm5 waits behind it and lets go of the controllers, so only the game reads them:

![Playing: PriSm5 comes back when the game ends](images/app-playing.jpg)

Inside the game, the **PS / Guide** button (or holding **View + Menu**, or **F2**) opens PriSm5's overlay, where you change settings or quit back to PriSm5: see [[In-Game Overlay]].

![The in-game overlay's Settings tab](images/overlay-settings.jpg)

## Install as an app

![Install Demon's Souls: location, format, where it installs, room needed](images/app-install.jpg)

Makes the game an app of your computer with its own icon, for your user only:

- **Location:** where it goes, by default your user's Applications folder (Mac), `~/.local/share/PriSm5/Games` (Linux) or `%LOCALAPPDATA%\Programs\PriSm5` (Windows). Choose another folder or an external drive here.
- **Format:** **Compact** (a `.zar`, about two-thirds of a folder) or **Folder copy**.
- **Room needed** and the free space there. **Install** is greyed out until there's room, and until you've said you own the game.

More: [[Install a Game as an App]].

## Prepare shaders

![Prepare shaders: compiler threads, the level tour, prepare automatically after an update](images/app-shaders.jpg)

Compiles the game's shaders ahead, so it doesn't stutter the first time a place or effect shows. Already prepared work is skipped, so a stopped preparation continues where it was.

- **Compiler threads:** fewer leaves more of the computer free.
- **Extra: the level tour (an hour or more):** PriSm5 plays the game's levels by itself, hidden and silent, with its own save, for games that have a tour.
- **Prepare automatically after an update.**

Games can't be played while it runs. More: [[Prepare Shaders]].

## Saves

![Saves: where they're kept, the saves and backups, Import saves, and the folders](images/app-saves.jpg)

- The top line says where the saves are kept.
- **Saves** and **Backups** list what's there. Pick a backup to **restore** it (PriSm5 asks first). A backup is made before a session first changes a save, and before an import or a restore.
- **Import saves…** takes saves made elsewhere, such as a decrypted PS5 save. The saves they replace are backed up first.
- **Open the save folder / backups folder / PS5 Saves folder.**

More: [[Saves and Backups]].

## Convert to .zar

![Convert to .zar: makes an archive beside the package, checked byte for byte](images/app-convert.jpg)

Makes one `.zar` file beside the game, which PriSm5 reads in place, faster than a package. It's checked byte for byte against the original, which is kept until you choose. **Stop** cancels it and removes the unfinished archive. More: [[Your Game Files#convert-to-zar]].

## Settings

Press **Options / Menu** (or **F1**) on the home screen.

![Settings: games folder, saves folder, start games fullscreen, display settings, this Mac, PriSm5 program, open logs, look for games again, quit](images/app-settings.jpg)

| Setting | What it does |
|---|---|
| **Games folder** | Where your games are |
| **Saves folder** | Where every game's saves go, shared by the app, installed games and Steam entries |
| **Start games fullscreen** | On by default |
| **Display settings** | How games start ([below](#display-settings)) |
| **This Mac** / **This computer** | Your processor and memory, with advice ([below](#this-computer)) |
| **PriSm5 program** | The game runner the app starts. By default, the one beside the app |
| **Open logs** | The logs folder, for [[Report a Bug]] |
| **Look for games again** | Re-reads the games folder |
| **Quit PriSm5** | |

**Windows only:** **Shader cache folder** (move prepared shaders to another drive) and **Uninstall PriSm5…** here, and **Download NVIDIA's DLSS file** in Display settings.

## Display settings

![Display settings: window mode, output resolution, upscaler, render resolution, frame rate cap, and the settings suggested for this Mac](images/app-display.jpg)

How games start: one set of defaults for every game. In a game, the [[In-Game Overlay]] changes the same values.

- **Window mode:** windowed or fullscreen (exclusive fullscreen too, on Windows).
- **Output resolution** (and refresh rate on Windows).
- **Upscaler:** the game's own TAA, or MetalFX on a Mac; DLSS, FSR or XeSS on Windows.
- **Render resolution:** the size the game draws at.
- **Frame rate cap.**
- **Suggested for this computer:** PriSm5's suggestions, with the reason for each. **Use suggested** applies them, and **Reset settings…** goes back to the defaults.

## This computer

![This Mac: processor, memory and Rosetta 2](images/app-computer.jpg)

Your processor, memory and, on a Mac, whether Rosetta 2 is installed, with advice where something is short.

## Buttons and keys

| | Controller | Keyboard |
|---|---|---|
| Move between games and rows | D-pad or left stick | Arrow keys |
| Play, choose | Cross (A) | Enter |
| Change a value | Left and right | Left and right |
| A game's options | Triangle (Y) | Tab |
| Settings | Options / Menu | F1 |
| Back | Circle (B) | Esc |

The mouse works too. Only one copy of the app runs at a time: starting it again brings the open one to the front.

## From the command line (optional)

Everything above works without a terminal. For scripts and shortcuts, `prism5-os` also takes:

```
prism5-os --play <game>        play a game without the home screen
prism5-os --check <game>       the game check (exit code 0 when it passes)
prism5-os --prepare <game>     prepare its shaders
prism5-os --convert <game>     make a .zar
prism5-os --list [folder]      list the games found
```
