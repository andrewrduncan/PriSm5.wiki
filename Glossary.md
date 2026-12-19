# Glossary

Words you'll meet in PriSm5, its logs, its issues and its code. For the developer terms in depth, see the [chronicle's glossary](https://github.com/andrewrduncan/PriSm5/blob/main/docs/chronicle/06-glossary.md).

## Games and files

| Term | Meaning |
|---|---|
| **Dump** | A copy of a game's files, made from your own console |
| **Application folder** (`app0`) | The game's folder: `eboot.bin`, `sce_sys`, `sce_module` and the data |
| **eboot.bin** | The game's program |
| **sce_module / .prx** | The game's own libraries |
| **sce_sys** | The game's metadata: `param.json` (name, title ID, version), icon and background |
| **ELF / SELF** | ELF is a plain program file. SELF is the console's container around it, with encrypted or decrypted segments. PriSm5 needs plain ELFs or SELFs with decrypted segments |
| **Title ID** | A game's ID, such as `PPSA01341`. Regions have different IDs |
| **.zar** | A compressed archive of a game folder that PriSm5 reads in place |
| **Debug / fake .pkg** | A PS5 package made for development consoles, readable without the retail key |
| **Retail .pkg** | A store package, encrypted with a key that isn't available. Not supported |
| **Profile** | What PriSm5 knows about one game: title IDs, tested version and the fixes it needs |
| **Title fix** | A byte-checked change to a game's code in memory so it runs correctly on a PC, listed in the log as `title fixes:` |
| **Translation variable** | A setting PriSm5 controls without changing the game's content: render size, upscaler, frame rate limit, window mode… |

## Running a game

| Term | Meaning |
|---|---|
| **Guest / host** | The guest is the game and the console it expects. The host is your computer |
| **HLE** | High-level emulation: a PS5 system library rewritten in PriSm5, rather than the console's own code |
| **Rosetta 2** | Apple's translator for x86-64 code on Apple silicon Macs |
| **SSE4A** (`extrq`, `insertq`) | AMD-only processor instructions some PS5 games use. Rosetta lacks them, so PriSm5 rewrites them |
| **Recompiler** | A work-in-progress native ARM version of a game's code for Macs, without Rosetta |
| **Shader preparation** | Compiling a game's shaders ahead of time ([[Prepare Shaders]]) |
| **Tour** | Preparation's self-play: PriSm5 plays a game's levels hidden and silent to meet its shaders |
| **Translation store** | PriSm5's cache of shaders already translated for your machine |

## Graphics

| Term | Meaning |
|---|---|
| **RDNA** | The AMD GPU architecture of the PS5. Its shaders are RDNA machine code |
| **SPIR-V** | The shader format PriSm5 translates RDNA code to, for Vulkan (and through SPIRV-Cross for Metal) |
| **Vulkan / Metal** | The graphics APIs PriSm5 draws with: Vulkan on Linux and Windows, Metal on macOS |
| **RADV** | Mesa's open-source Vulkan driver for AMD cards on Linux, PriSm5's main test driver |
| **Wave (wave64 / wave32)** | A group of shader lanes that run together. The PS5 uses 64; many PC cards run 32 and emulate 64 |
| **BVH / ray tests** | The ray-tracing structure games build and the instruction that tests rays against it |
| **Agc / PM4 / CP** | The PS5's graphics interface, the command packets it sends, and PriSm5's command processor that reads them |
| **Mirror / residency** | How PriSm5 keeps the game's GPU buffers in one large GPU buffer, backed only where they're used |
| **dma-buf / udmabuf** | Linux's way of sharing memory with the GPU. PriSm5 uses it so AMD cards read the game's memory in place |
| **uffd** | Linux's userfaultfd, which PriSm5 uses to see which memory the game wrote |
| **MetalFX** | Apple's upscaler and frame generation |
| **FSR3 frame generation** | AMD's frame generation, available experimentally on Linux |
| **TAA** | The game's own temporal anti-aliasing |

## Project

| Term | Meaning |
|---|---|
| **Regaliant** | The Windows port of Demon's Souls that PriSm5 began as a fork of |
| **PriSm5 app** (`prism5-os`) | The home-screen app: games, installs, Steam, shaders, saves, settings. Called PriSm5 OS in earlier builds |
| **prism5** | The program that runs one game |
| **Advanced Settings** | PriSm5's settings panel inside a game's window (F2, ⌘, or PS / Guide) |
