# FAQ

## About PriSm5

**Is it an emulator?**
It's somewhere between emulation and translation. The PS5's processor is x86-64 like a PC's, so a game's own code runs directly on your processor, without emulating the CPU (on a Mac, Rosetta 2 translates it). The graphics commands and shaders are translated to Vulkan or Metal, and the PS5's system libraries are written anew. That work is shared by every game.

**Is it a port of each game?**
No. One codebase runs every game. A game PriSm5 has been tested with gets a small *profile*: its title IDs, the version tested and any fixes it needs. Any other PS5 game can be tried too, and runs on the shared layer alone.

**Does it change the games?**
No content is added: no new menu items, pop-ups or button prompts. PriSm5's settings live in its own panel, outside the game ([content policy](https://github.com/andrewrduncan/PriSm5/blob/main/docs/content-policy.md)). A few games get byte-checked compatibility fixes so they run correctly on a PC, and each one is named in the log.

**Where did it come from?**
It began as a fork of [Regaliant](https://github.com/SulphurS16/Regaliant), a Windows port of Demon's Souls, and builds on that work under the same license.

**Is it free?**
Yes: free software under the GPL version 3 or later.

## Games

**Does it come with games? Where do I get them?**
No. You supply a copy of a game you own, made from your own console, with its program decrypted ([[Your Game Files]]). This project never shares game files, keys or links, and asks you not to either.

**Which games work?**
See the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md). Demon's Souls is the furthest along. Several others reach gameplay on Linux.

**Why these games first?**
PS5 exclusives and the biggest titles come first: games you can't get on a PC any other way, and that use the most of what makes the console special (ray tracing, the GPU's own instructions, its sound and video). Fixes for them go into the shared layer, so other games benefit too.

**Can I try a game that isn't on the list?**
Yes. Add it to your games folder. The app says it's untested. Please file a [compatibility report](https://github.com/andrewrduncan/PriSm5/issues/new?template=compatibility_report.yml) either way.

**Does my game need to be a specific version?**
Games with a profile were tested at one version. Other versions may run, but the game-specific fixes may not apply.

**Why doesn't my retail .pkg work?**
Retail packages are encrypted with a key that isn't available. PriSm5 reads debug ("fake") packages of the full game, folders and `.zar` archives.

**Is a .zar slower than a folder?**
No. It's about two-thirds of the size and loads at least as fast from a drive. A reload from memory is about 0.3 s slower because of decompression. Frame rate is the same.

## Hardware

**Which graphics cards?**
PriSm5 is developed on AMD Radeon cards under Linux (RADV). NVIDIA and Intel should work through Vulkan but haven't been tested with the current work, and are likely slower: their 32-lane shader groups have to emulate the PS5's 64, and ray tracing runs in shader arithmetic instead of the card's ray hardware. Reports from NVIDIA owners are especially wanted.

**How much memory do I need?**
32 GB is recommended. Graphics cards with 12 GB or less are tight in busy places. Use the newest release, which handles them better than 0.3.0.

**Steam Deck?**
Not tested yet. SteamOS Gaming Mode is supported through [[Add a Game to Steam]].

**Does it use ray tracing?**
Yes, whenever the game asks for it. There's no switch to turn it off. On AMD with a patched RADV driver, ray tests use the card's own ray hardware; elsewhere they run in shader arithmetic ([ray tracing](https://github.com/andrewrduncan/PriSm5/blob/main/docs/ray-tracing.md)).

**Why is the Mac so much slower, and why do only some games run there?**
Rosetta has to translate the game's code, macOS keeps some memory addresses off-limits that some games need, and Metal handles GPU queues differently from the PS5. See [[Install on macOS]].

## Playing

**Why does the first run stutter?**
Shaders are compiled the first time they're used, then kept. [[Prepare Shaders]] does it ahead of time.

**Can I use a mouse?**
Not in games: PS5 games don't read one. The mouse works in PriSm5's own panels.

**Online play?**
No. Games play offline. Online play through a community server is on the roadmap, and is the furthest-off goal.

**Mods?**
Not yet. A mods folder whose files the game loads in place of its own is on the roadmap.

**Achievements?**
Trophies are recorded as achievements.

**Where are my saves? Can I bring my PS5 save?**
See [[Saves and Backups]]. PS5 saves must be decrypted; PriSm5 doesn't decrypt them.

## The project

**Can I contribute code?**
Not for now. Pull requests aren't accepted. Bug reports, compatibility reports and ideas are very welcome ([[Report a Bug]]).

**Is the Windows build tested?**
CI builds it from every change, but PriSm5's own changes haven't been tested on Windows hardware yet.

**Where can I ask questions?**
On the [Discord](https://discord.gg/rSr5JhxxtZ), or in an [issue](https://github.com/andrewrduncan/PriSm5/issues).

**What's next?**
The [roadmap](https://github.com/andrewrduncan/PriSm5#roadmap): a steady 60 fps, no shader preparation, every game on Linux, then the Mac, Windows testing, mods and online play.
