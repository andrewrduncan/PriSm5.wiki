# Platform status

Last updated 2026-12-19. The [README](https://github.com/andrewrduncan/PriSm5#platform-status) has the current detail; this page summarises it for choosing a platform.

| | Linux | Windows | macOS |
|---|---|---|---|
| **Status** | Main platform, furthest along | Built by CI, PriSm5's changes untested on Windows hardware | Experimental |
| **Graphics** | Vulkan | Vulkan | Metal |
| **Game code runs** | Directly | Directly | Under Rosetta 2 |
| **Tested on** | AMD RX 9070 XT, Radeon 8060S (RADV) | (Regaliant: RTX 4090) | Apple M4 Max |
| **Games** | Every game in the [compatibility list](https://github.com/andrewrduncan/PriSm5/blob/main/docs/compatibility.md) | Demon's Souls (from Regaliant) | Demon's Souls; God of War Sons of Sparta in a development test |
| **Upscaling** | None yet (Render Scale) | DLSS, FSR, XeSS | MetalFX |
| **Frame generation** | FSR3, experimental | — | MetalFX |
| **HDR** | Through KDE Plasma or SteamOS Gaming Mode | Yes (not yet seen on an HDR screen) | — |
| **Fullscreen** | Windowed, borderless | Windowed, borderless, exclusive | Windowed, borderless |
| **Ray tracing** | Card's ray hardware with patched RADV, else shader arithmetic | Shader arithmetic | Shader arithmetic |
| **Package** | `.tar.gz` | `.zip`, unsigned | `.dmg`, signed and notarized |

## Graphics cards

- **AMD Radeon:** developed and tested here, on Linux.
- **NVIDIA:** should work through Vulkan; not tested with the current work. Expect bugs and lower speed. Reports wanted.
- **Intel:** not tested.
- **12 GB of video memory or less:** use the newest release; 0.3.0 could run out on such cards.
- **Apple silicon:** Metal. Games that need certain memory addresses or AMD-only instructions can't run yet ([[Install on macOS]]).
