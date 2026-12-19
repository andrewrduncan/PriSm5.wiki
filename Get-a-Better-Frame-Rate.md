# Get a better frame rate

Most of a game's speed depends on your processor's single-core speed and your graphics card. These settings help, roughly in order of how much.

## In the in-game overlay (PS / Guide button, View + Menu, or F2)

See [[In-Game Overlay]]. The same settings are in the app's **Settings > Display settings**, which also suggests values for your computer.

- **Render Scale:** the size the game draws at. Lower is faster. On a 4K screen, 100% is native 4K. Some games choose their own size and scale up themselves.
- **Upscaler:** draw smaller and let an upscaler fill in to your screen's size. **Performance** is faster and **Quality** looks sharper. On a Mac that's MetalFX; on Windows, DLSS, FSR or XeSS. Linux has no upscaler yet, so use Render Scale there.
- **Frame Rate Limit:** **Automatic** gives 60 where your machine holds it, else 30. A steady 30 often feels better than a frame rate that swings around 45.
- **Shadow Distance** and **Geometry Detail** lower the GPU's work in busy places (in games where PriSm5 offers them).

## Frame generation

- **macOS:** MetalFX frame generation.
- **Linux:** FSR3 frame generation, experimental and off by default ([guide](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-frame-generation.md)).

## Before you play

- **[[Prepare Shaders]].** Most first-run stutter is shaders being compiled.
- **Linux on AMD:** raise the dma-buf limit ([[Install on Linux#before-the-first-start]]). Without it the game runs at a few frames a second.
- **Windows:** in a window on a 144 or 165 Hz screen, the game shows an even 48 or 55 fps. Use borderless or exclusive fullscreen with G-SYNC or FreeSync, or set the screen to 120 Hz, to get 60.

## Things that make it slower

- Debug and diagnostic switches in the environment or in `diagnostics.txt`. Remove them before comparing speeds ([[Settings Files and Switches]]).
- Other heavy programs, and a hot laptop. Under heat, processor speed drops and so does the frame rate.
- On a Mac, Rosetta's translation costs processor time. The Mac is slower than a PC with a similar GPU.

## What to expect

The [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md) has the best frame rate measured for each game, with the machine and scene. Treat them as best cases, not averages.
