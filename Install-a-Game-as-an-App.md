# Install a game as an app

![Install as an app, in the PriSm5 app](images/app-install.jpg)

**Install as an app** (in a game's options) makes a game an app of your computer, with its own icon, that starts straight into the game. It installs for your user only, without administrator rights. You can choose another folder or an external drive.

| System | Where it goes | What it makes |
|---|---|---|
| macOS | `~/Applications/<Game name>.app` | A Mac app with the game, its own copy of `prism5` and the game's icon inside. Dragging it to the Trash removes it all. |
| Linux | `~/.local/share/PriSm5/Games/<TITLE ID>/` | The game, `prism5` and its libraries, plus an entry in your desktop's app menu |
| Windows | `%LOCALAPPDATA%\Programs\PriSm5\<Game name>\` | The game, `prism5.exe` and the upscalers, plus a Start menu shortcut `PriSm5\<Game name>` |

## Compact or folder copy

- **Compact** (the default): the game goes in as a `.zar` archive, about two-thirds of a folder's size. A `.zar` is copied as it is, and a `.pkg` always goes in Compact.
- **Folder copy:** a plain copy of the game folder.

The page shows how much room is needed and refuses when it doesn't fit, keeping 1 GB free. The install is built beside its target with progress and **Cancel**, moved into place when complete, then checked. A cancel or a failure removes all of it. Your original copy is only read.

**Also add it to Steam** adds the new app to Steam when the install finishes ([[Add a Game to Steam]]).

## Saves and settings are shared

An installed game uses PriSm5's shared settings and saves folders, so playing it from the app, from its own icon or from Steam continues the same save.

## Updating or removing

- An installed game's page offers **Show in Finder** (Explorer, Files) and **Uninstall**. Uninstall removes the install and its menu entry, never your saves.
- An installed game carries its own copy of `prism5`, made when it was installed. To give it a newer PriSm5, uninstall it and install it again. Your saves stay.
