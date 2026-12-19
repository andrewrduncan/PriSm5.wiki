# Saves and backups

## Where saves are

| System | Saves folder |
|---|---|
| Linux | `~/.local/share/PriSm5/saves` |
| macOS | `~/.local/share/PriSm5/saves` |
| Windows | `%APPDATA%\PriSm5` (type it into File Explorer's address bar) |

The PriSm5 app, games installed as apps and Steam entries all use the same saves. In PriSm5, **Settings > Saves folder** moves them somewhere else (another drive, a synced folder). **Use PriSm5's own saves folder** goes back to the default.

## Automatic backups

![A game's Saves page in the PriSm5 app](images/app-saves.jpg)

Before a session first changes a save, PriSm5 copies it to `save-backups`. To go back to one:

1. Open the game's options (**Triangle / Y**, or **Tab**) and choose **Saves**.
2. Pick a backup and **Restore** it. PriSm5 asks first.

The same page opens the saves, backups and PS5 saves folders.

## Bring saves from another program

On the game's **Saves** page, **Import saves…** asks for the folder that holds them, such as the other program's own save folder. The saves it replaces go to `save-backups` first.

Save folders copied into the saves folder by hand are found the next time the game starts.

## Bring a save from your PS5

PriSm5 doesn't decrypt saves. You need a **decrypted** PS5 save.

1. In PriSm5's settings folder (`~/.local/share/PriSm5` on Linux and macOS, `%APPDATA%\PriSm5` on Windows), make a folder named `PS5 Saves`.
2. **Copy** the save's folders into it. Each `SAVEDATA…` (or `sdimg_SAVEDATA…`) folder must hold a `USR-DATA` file. An enclosing folder named after the title ID, such as `PPSA01341`, is fine.
3. In `pcsettings.txt` in the settings folder, set `Setting_PC_ImportSaves = 1` (Advanced Settings offers it too).
4. Start the game. The saves it replaces are kept in `save-backups`, and the import folder is renamed once it succeeds.

PS5 backup folders (`sdimg_sce_bu_…`) and symbolic links are skipped. Keep your original export somewhere else.

## Back up everything yourself

Copy the whole settings folder: it holds your saves, `save-backups`, settings and key bindings. Prepared shaders and logs are separate, in the cache folder, and don't need backing up ([[Files and Folders]]).

## Quitting safely

Quit through the game's own menu when you can. Closing the window writes finished saves first, but closing *during* a save can't guarantee the save completes.
