# The in-game overlay (Advanced Settings)

While you play, PriSm5 has its own overlay: a panel drawn over the game's picture, never into the game's menus. From it you quit back to PriSm5, or change how the game is shown (frame rate limit, render scale, window mode, upscaler, sharpening) without restarting.

![The overlay's Settings tab over Demon's Souls on a Mac: Frame Rate Limit, Render Scale, Window Mode, Anti-Aliasing / Upscaler, Upscaling, Sharpening, Texture Memory, with the selected setting's description below](images/overlay-settings.jpg)

## Opening and closing it

| With | Open or close |
|---|---|
| **A controller** | Press the **PS** button (DualSense, DUALSHOCK 4) or the **Guide** / Xbox button |
| **Any controller** | Hold **View + Menu** together for a second (**Create + Options** on a PlayStation pad) |
| **Keyboard** | **F2** |
| **Mac** | **⌘,** or **Settings…** in the app menu (opens straight on the Settings tab) |

Holding **View + Menu** always works, even where the system takes the PS or Guide button for itself. On a Mac, for example, System Settings > Game Controllers can claim the PS button.

While the overlay is open, **the game keeps running but gets no input**, so your character won't move while you change things. Pause the game first if you need to.

## The two tabs

Switch between them with **L1 / R1** (LB / RB), **Tab** on the keyboard, or a click on the tab.

### Quit Game

The overlay opens on this tab.

![The overlay's Quit Game tab: Quit Game and Return to Game](images/overlay-quit.jpg)

- **Quit Game** ends the game and closes its window. When the game was started from the PriSm5 app it reads **Quit to PriSm5**, and you're back on the home screen. PriSm5 asks once more (**Cross** again quits, **Circle** goes back), then waits for any save being written before it closes. Progress since the game's last save is lost, as on a console.
- **Return to Game** closes the overlay.

### Settings

| Setting | Choices | What it does |
|---|---|---|
| **Frame Rate Limit** | 30 FPS, **60 FPS**, Uncapped, Automatic | 60 is the original. Uncapped shows frames as soon as they're ready. Automatic keeps 60 where your computer holds it and 30 where it doesn't, for even pacing |
| **Render Scale** | Visual Mode, percentages | The size the game draws at. Lower runs faster, higher looks sharper. With an upscaler, **Upscaling** sets it instead |
| **Window Mode** | Windowed, Borderless Fullscreen (Fullscreen too on Windows and Mac) | F11, Alt+Enter, Ctrl+F or ⌘F switch too |
| **Anti-Aliasing / Upscaler** | The game's TAA, or an upscaler | MetalFX on a Mac; DLSS, FSR or XeSS on Windows; the game's TAA or Off on Linux |
| **Upscaling** (with an upscaler) | Native AA, **Quality**, Balanced, Performance, Ultra Performance | How far below your screen's resolution the upscaler draws. Performance runs faster, Quality looks sharper |
| **Sharpening** | **Off**, 25% to 100% | Off is the original |
| **Texture Memory** | **Full**, Reduced, Low | Less memory for large textures, for computers with 16 GB. Reduced saves about 1.6 GB and Low about 2 GB; textures are a little softer up close. Applies to textures loaded from then on |

On **Windows** it also has the monitor, the fullscreen resolution and the refresh rate.

The selected setting's description shows under the list, and the bottom line shows the buttons and keys for this screen.

## Changing a setting

| | Controller | Keyboard and mouse |
|---|---|---|
| Choose a setting | D-pad or left stick up / down | Up / Down (W, S), mouse wheel, click a row |
| Change its value | D-pad or left stick left / right | Left / Right (A, D), click the arrows |
| **Apply** | **Cross / A** | Enter (Space, E), the Apply button |
| Close | Circle / B | Esc (Backspace), the Close button, right-click |

Changed values are marked until you apply them, and closing the overlay drops changes you didn't apply. Applied changes take effect at once, with no restart, and are saved in `pcsettings.txt`.

## Same settings everywhere

The overlay, the app's [Display settings](The-PriSm5-App#display-settings) and `pcsettings.txt` are the same settings. A change in one shows in the others. The game's own SETTINGS screen is untouched: it has only the game's own settings ([content policy](https://github.com/andrewrduncan/PriSm5/blob/main/docs/content-policy.md)).
