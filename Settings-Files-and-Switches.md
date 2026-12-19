# Settings files and switches

Most players never need this page: the PriSm5 app and the Advanced Settings panel set everything. It's for setting things by hand, for testing and for the occasional game that needs a switch.

## pcsettings.txt

PriSm5's settings for games, in the settings folder ([[Files and Folders]]). The app's **Settings > Display settings** and the in-game Advanced Settings panel both write it, and changes take effect at once. Editing it by hand works too, while no game is running. One setting worth knowing:

- `Setting_PC_ImportSaves = 1`: import the saves in `PS5 Saves` at the next start ([[Saves and Backups]]).

All settings: [Settings and saves](https://github.com/andrewrduncan/PriSm5/blob/main/docs/settings.md).

## diagnostics.txt

Optional, in the settings folder. One `DS_NAME=value` per line, `#` for comments. It's read at every start, as if those were set in the environment. Values set in the real environment win. Simulation switches (`DS_SIM_*`) are ignored here.

Remove anything you put here before comparing speeds or reporting a bug, or say in the report that it's there.

## Environment switches for players

| Switch | Effect |
|---|---|
| `DS_GTA_SLOT_FIX=1` | Grand Theft Auto VI: avoids a crash shortly after the title screen. It edits a few bytes of the game's code in memory, so it's off by default |
| `DS_OWNED_ADDONS=…` | Replaces `owned.txt` for one run |
| `DS_RT_HW=0` | Ray tests in shader arithmetic instead of the card's ray hardware (only matters with the patched RADV driver) |
| `DSPORT_HOME=/path` | Keep settings, saves, logs and caches in that one folder (a separate test setup) |
| `SDL_VIDEO_DRIVER=wayland` / `x11` | Linux: choose the display server |
| `SDL_AUDIO_DRIVER=dummy` | Silence (for unattended tests) |
| `DS_LINUX_PRESENT_MODE=mailbox` | Linux: MAILBOX presentation instead of the default FIFO, where the driver has it |

Switches for developers (tracing, profiling, simulation) are in the [Linux guide](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux.md) and the design documents ([[For Developers]]). Many of them make a game slower or less stable.

## Starting a game with a switch

- **Linux / macOS terminal:** `DS_GTA_SLOT_FIX=1 /path/to/prism5-os`. Games started from that app inherit it.
- **Steam:** in the entry's **Properties > Launch options**: `DS_GTA_SLOT_FIX=1 %command%`.
- **Any system:** put the line in `diagnostics.txt`.
