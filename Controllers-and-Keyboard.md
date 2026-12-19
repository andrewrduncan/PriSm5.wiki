# Controllers and keyboard

## Controllers

- **Xbox and other XInput controllers** work like the PS5 pad.
- **PlayStation controllers** (DualSense, DualSense Edge, DUALSHOCK 4) work over USB or Bluetooth, with the game's own button prompts, vibration and light bar. Adaptive triggers and motion sensors aren't mapped on Linux.
- Connect them at any time. **All connected controllers play as one pad.**
- The game always shows its own PlayStation button prompts.

### Steam Input and DS4Windows

Steam Input can stay on with its default layout. If you **remapped** buttons in Steam Input or DS4Windows, turn the remapping off for these games. The game also reads the controller directly, so both the remapped and the original button would press.

## Keyboard

The game reads no mouse, because the PS5 game doesn't support one. The mouse works only in PriSm5's own panels.

Keys are set in `controls.txt` in the settings folder ([[Files and Folders]]). The defaults are in the [controls page](https://github.com/andrewrduncan/PriSm5/blob/main/docs/controls.md#keyboard): W A S D move, I J K L turn the camera, Space dashes and rolls, Escape opens the menu. Attack, strong attack and guard have no default key: bind `r1`, `r2` and `l1` in `controls.txt`.

## PriSm5's own keys and buttons

| | Controller | Keyboard |
|---|---|---|
| Advanced Settings panel (in a game) | **PS / Guide**, or hold **View + Menu** (Create + Options) for a second | **F2**; **⌘,** on a Mac |
| Fullscreen on and off | | **F11**, **Alt+Enter**; **⌘F** on a Mac, **Ctrl+F** elsewhere |
| Record what a stuck game is waiting for | | **Ctrl+F10** ([[Report a Bug]]) |

**On a Mac, the PS button may do nothing:** macOS can take it for itself (System Settings > Game Controllers). Holding View + Menu always works.

## In the PriSm5 app

| | Controller | Keyboard |
|---|---|---|
| Move | D-pad or left stick | Arrow keys |
| Play, choose | Cross (A) | Enter |
| Game's options | Triangle (Y) | Tab |
| Settings | Options / Menu | F1 |
| Back | Circle (B) | Esc |

While a game runs, PriSm5 lets go of the controllers, so only the game reads them.
