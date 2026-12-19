# Your game files

PriSm5 contains no game data, no game code and no keys, and it decrypts nothing. You supply a copy of a game you own, made from your own console, with its program decrypted. This wiki doesn't explain how to make one, and please don't share game files, keys or links anywhere in this project.

## What a game needs

A PS5 game's application folder holds:

| Part | What it is | Must be decrypted? |
|---|---|---|
| `eboot.bin` | The game's program | **Yes** |
| `sce_module/*.prx` | Its libraries (for example `libc.prx`) | **Yes** |
| `sce_sys/` | Its name, title ID, version, icon and background (`param.json`, pictures) | No |
| Everything else | The game's data folders | No |

**Decrypted** means a plain ELF file, or a SELF container whose segments are decrypted. The decrypted files can sit in the game folder itself or in its `decrypted` folder. SELFs with compressed segments aren't supported.

## The three forms PriSm5 reads

Put any mix of these in your games folder. PriSm5 looks at the folder and one level down.

| Form | What it is | Notes |
|---|---|---|
| **Folder** | The application folder as dumped: `eboot.bin`, `sce_sys` and the data | Simplest. Largest on disk. |
| **.zar archive** | One compressed file of that folder | About two-thirds of the folder's size, read in place, loads at least as fast. PriSm5 makes one for you (below). An archive from another tool works if the game folder is at its top or one folder down. |
| **Debug .pkg** | A debug ("fake") package of the full game, program decrypted | Read in place without unpacking. **Retail packages** (encrypted with a key that isn't available) and **patch or update images** aren't supported, and show greyed out with the reason. |

## Convert to .zar

In the game's options (**Triangle / Y**, or **Tab**), **Convert to .zar** makes `<name>.zar` beside the game. It's checked byte for byte against the original before it gets its name.

- **Space:** the drive needs free room for the archive, about two-thirds of a folder's size. From a .pkg, the archive can be **larger** than the package. A package stores repeated and empty blocks once; the archive holds every file whole.
- **Time:** a few minutes for a large game on a fast drive. **Stop**, or quitting PriSm5, cancels it and removes the unfinished archive.
- **After:** PriSm5 asks whether to keep or delete the original, and asks once more before deleting anything. Saves, settings and prepared shaders carry over.

![Convert to .zar, in the PriSm5 app](images/app-convert.jpg)

Optional, from the command line: `prism5-os --convert <game> [--out <file.zar>]`.

## Versions

Each game PriSm5 has a profile for was tested at one version, listed in the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md). Another version may still run, but fixes made for the tested version may not apply. The app tells you: *"This is version X of the game. PriSm5's fixes for it were made for version Y."*

A game with no profile runs on the shared layer alone. The app says it's untested.

## Ownership questions

The first time you play a game, PriSm5 asks whether you own it and whether your copy was made from it. Some games also check for add-ons or for the base game itself; see [[Add-ons and Owned Content]].

## What the check says

The game check runs when PriSm5 lists your games, and from the command line with `prism5-os --check <game>`. What each message means is in [[Troubleshooting#a-game-is-greyed-out]].
