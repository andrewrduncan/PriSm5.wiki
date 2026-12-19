# Getting started

From nothing to playing, in five steps. Each step links to the page with the details.

## 1. Check that your computer can run it

| | Linux (main platform) | Windows | macOS (experimental) |
|---|---|---|---|
| Processor | x86-64 with AVX2 | x86-64 with AVX2 (Intel Haswell or later, AMD Ryzen) | Apple silicon, with Rosetta 2 |
| Graphics | Vulkan 1.3. Tested on AMD Radeon with Mesa's RADV driver | Vulkan 1.3 | Metal (Apple silicon GPU) |
| Memory | 32 GB recommended | 32 GB recommended | |
| Disk | Room for the game, plus up to a few GB of prepared shaders | the same | the same |

AMD Radeon cards on Linux are what PriSm5 is developed and tested on. NVIDIA and Intel cards should work through Vulkan, but haven't been tested with the current work (see [[Platform Status]]). On a Mac, only Demon's Souls runs so far ([[Install on macOS]] explains why).

## 2. Get your game files ready

You need your own dump of a game you own, with its executable (`eboot.bin`) and its libraries in `sce_module` decrypted. PriSm5 takes:

- a game **folder** (the one holding `eboot.bin` and `sce_sys`),
- a **.zar** archive of that folder,
- a **debug ("fake") .pkg** package of the full game.

Retail packages and patch images don't work. Put them all in one games folder. Details: [[Your Game Files]].

## 3. Install PriSm5

Download the package for your system from the [latest release](https://github.com/andrewrduncan/PriSm5/releases/latest):

- **Linux:** `PriSm5-<version>-linux-x86_64.tar.gz` → [[Install on Linux]] (read its "before the first start" list: two settings there make or break the first run)
- **Windows:** `PriSm5-<version>.zip` → [[Install on Windows]]
- **macOS:** `PriSm5-<version>-macos.dmg` → [[Install on macOS]]

## 4. Point the app at your games

Start the **PriSm5** app: **PriSm5.app** on a Mac, `prism5-os.exe` on Windows, `prism5-os` on Linux. The first time, choose your games folder.

![PriSm5's home screen, with three games](images/app-home.jpg)
 Each game shows as a tile with its own icon and background, read from your copy. A greyed-out tile tells you what's wrong with it; [[Troubleshooting#a-game-is-greyed-out]] lists the reasons.

The first time you play a game, PriSm5 asks whether you own it and whether the copy was made from it. It asks once per game.

## 5. Play

Choose the game and press **Cross / A** (or **Enter**). **Triangle / Y** (or **Tab**) opens the game's options instead: install it as an app, add it to Steam, prepare its shaders, look after its saves. [[The PriSm5 App]] walks through every screen.

![A game's options](images/app-options.jpg)
 Expect the first minutes of the first run to stutter, or even show a black screen for a while: the game's shaders are being translated and compiled as they first appear. They're kept for later runs. To do that work ahead of time, see [[Prepare Shaders]].

Inside a game, the controller's **PS / Guide** button (or holding **View + Menu**, or **F2**) opens PriSm5's overlay: quit back to PriSm5, or change the window mode, frame rate limit, render scale and upscaler while you play. See [[In-Game Overlay]].

## Next

- Play from Steam or SteamOS Gaming Mode: [[Add a Game to Steam]]
- Bring over a save: [[Saves and Backups]]
- Something went wrong: [[Troubleshooting]], or [[Report a Bug]]
