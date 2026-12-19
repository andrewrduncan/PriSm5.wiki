# PriSm5 wiki

PriSm5 runs PS5 games on a PC, Linux first, with Windows and an experimental Mac version. A game's own x86-64 code runs directly on your processor (on a Mac, through Rosetta 2). Its graphics are translated to Vulkan, or Metal on a Mac, and the PS5's system libraries are written anew. You supply your own games: PriSm5 contains no game data, no keys, and decrypts nothing.

![PriSm5's home screen](images/app-home.jpg)

This wiki holds the how-to guides, the FAQ and the troubleshooting. The [README](https://github.com/andrewrduncan/PriSm5#readme) and the [`docs`](https://github.com/andrewrduncan/PriSm5/tree/main/docs) folder in the code hold the reference pages, which change together with the code.

## Start here

| I want to… | Read |
|---|---|
| Play a game for the first time | [[Getting Started]] |
| Learn the PriSm5 app, screen by screen | [[The PriSm5 App]] |
| Change settings or quit while playing (PS / Guide button) | [[In-Game Overlay]] |
| Install PriSm5 on my computer | [[Install on Linux]], [[Install on Windows]], [[Install on macOS]] |
| Know what my game files need to be | [[Your Game Files]] |
| Fix something that doesn't work | [[Troubleshooting]] |
| Find a quick answer | [[FAQ]] |
| Know which games run | [Compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md) |

## How-to guides

Everything here is done in the PriSm5 app with a controller or the keyboard; the command line is optional.


- [[Add a Game to Steam]], SteamOS Gaming Mode included
- [[Install a Game as an App]]
- [[Prepare Shaders]] so the first play doesn't stutter
- [[Saves and Backups]]: back up, restore and import saves, PS5 saves included
- [[Add-ons and Owned Content]]
- [[Controllers and Keyboard]]
- [[Get a Better Frame Rate]]
- [[Report a Bug]]

## Reference

- [[Files and Folders]]: where settings, saves, logs and shaders live on each system
- [[Settings Files and Switches]]: `pcsettings.txt`, `diagnostics.txt` and the environment switches players use
- [[Platform Status]]: what works on Linux, Windows and macOS
- [[Glossary]]: the words used in PriSm5, its logs and its code
- [[For Developers]]: building from source and the design documents

## About this wiki

The [[Wiki Log]] lists every change to these pages. [[Maintaining This Wiki]] has the rules for editing them, for people and for AI agents.

PriSm5 is not affiliated with, endorsed or sponsored by Sony Interactive Entertainment or any game's developer, publisher or other rights holder. Please don't share game files, keys, decrypted files or download links in the issues, the wiki or on the Discord.
