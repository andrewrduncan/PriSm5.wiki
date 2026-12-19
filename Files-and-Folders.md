# Files and folders

PriSm5 keeps two folders per user: a **settings folder** (settings, key bindings, saves: back it up) and a **cache folder** (logs, prepared shaders: safe to delete, it's rebuilt).

| | Settings folder | Cache folder |
|---|---|---|
| Linux | `~/.local/share/PriSm5` (or `$XDG_DATA_HOME/PriSm5`) | `~/.cache/PriSm5` (or `$XDG_CACHE_HOME/PriSm5`) |
| macOS | `~/.local/share/PriSm5` | `~/.cache/PriSm5` |
| Windows | `%APPDATA%\PriSm5` | `%LOCALAPPDATA%\PriSm5` |
| Portable | `user` beside the programs (Windows, with `portable.txt`), or the `DSPORT_HOME` folder | the same |

## In the settings folder

| File or folder | What it holds |
|---|---|
| `saves/` | Your saves (Linux and macOS) |
| `save-backups/` | Copies made before a session first changes a save, and before an import |
| `pcsettings.txt` | PriSm5's settings for the game: render scale, upscaler, frame rate limit, window mode… Written by Advanced Settings and the app |
| `controls.txt` | Key and button bindings |
| `os.txt` | The PriSm5 app's own settings (games folder, saves folder…) |
| `owned.txt` | Games and add-ons you've said you own ([[Add-ons and Owned Content]]) |
| `diagnostics.txt` | Optional switches, one `DS_NAME=value` per line ([[Settings Files and Switches]]) |
| `Add-ons/` | Your add-on packages |
| `PS5 Saves/` | Decrypted PS5 saves waiting to be imported |
| `Games/` | Games installed as apps (Linux) |

## In the cache folder

| File or folder | What it holds |
|---|---|
| `os-logs/<game>.log` | The output of a game's last start from the app |
| `linux-runs/<date-time>/` | Each run's `prism5.log`, plus `crash.log` and `threads-N/` when there are any (Linux and macOS) |
| Shader stores, driver caches, `prepare/` | Prepared shaders and preparation progress |

**Never put saves, caches or logs inside a game folder.** PriSm5 treats game files as read-only and refuses to write there.

## Elsewhere

| | Where |
|---|---|
| Games installed as apps | macOS `~/Applications`, Linux `~/.local/share/PriSm5/Games`, Windows `%LOCALAPPDATA%\Programs\PriSm5` ([[Install a Game as an App]]) |
| Linux app-menu entries | `~/.local/share/applications/prism5-<titleid>.desktop` |
| Steam list backup | `shortcuts.vdf.prism5.bak` beside Steam's `shortcuts.vdf` |
