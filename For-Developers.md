# For developers

The developer documents live in the code, next to what they describe, so they change in the same commits. This page points to them.

> PriSm5 doesn't accept pull requests for now. Issues, bug reports and compatibility reports are how to help.

## Build

- [Building from source](https://github.com/andrewrduncan/PriSm5/blob/main/docs/building.md): the Windows build, the three release packages and the CI workflows.
- [Linux guide](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux.md): building, running, preparation scripts, troubleshooting and test relays.
- [Metal backend](https://github.com/andrewrduncan/PriSm5/blob/main/docs/metal-native.md): the macOS port.
- [GPU backends](https://github.com/andrewrduncan/PriSm5/blob/main/docs/gpu-backends.md): how Vulkan and Metal share the GPU layer.

## How it works

- [How it works](https://github.com/andrewrduncan/PriSm5/blob/main/docs/how-it-works.md): the one-page overview.
- [PS5 GPU coverage](https://github.com/andrewrduncan/PriSm5/blob/main/docs/gpu-coverage.md): which RDNA instructions and GPU features are translated.
- [Ray tracing](https://github.com/andrewrduncan/PriSm5/blob/main/docs/ray-tracing.md) and the [patched RADV driver](https://github.com/andrewrduncan/PriSm5/tree/main/drivers/radv-bvh).
- [The chronicle](https://github.com/andrewrduncan/PriSm5/tree/main/docs/chronicle): a guided reading of the code and its history, from a game executable to a displayed frame (written up to 26 November 2026, under the old name Regaliant).

## Design documents

In [`docs/design`](https://github.com/andrewrduncan/PriSm5/tree/main/docs/design):

- `async-compute.md`: the PS5's compute queues on separate host queues (measured; most stages not built).
- `recomp.md`: running games' x86-64 code natively on Apple silicon, without Rosetta.
- `texture-residency.md`: streaming textures instead of a cache that fills.
- `memory-16gb.md`: memory on 16 GB Macs.
- `opt-in-plugins.md`: render shortcuts for one game, off by default (design draft).

## Linux diagnostics

- [Control and automation](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-control.md): `--control`, `--rpc` and the MCP server for scripted runs.
- [Play diagnostics](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-play-diagnostics.md), [exposure check](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-exposure-check.md), [Nexus check](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-nexus-check.md), [maintainer notes](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-notes.md).

## Code map

| Crate | What it is |
|---|---|
| `crates/runtime` | The game runner (`prism5`): loader, HLE libraries, memory, GPU command processor, Vulkan and Metal backends |
| `crates/rdna` | The RDNA shader decoder and translator to SPIR-V, with a reference interpreter |
| `crates/os` | The PriSm5 app (egui) |
| `crates/setup-core` | The app's logic without UI: game check, install, Steam, shaders, saves, settings |
| `crates/dsconfig` | What the app and runner share: paths, archives, packages, `.zar` conversion |
| `crates/ps5pkg` | The PS5 package reader |
| `crates/sce-elf` | ELF/SELF and NID handling |
| `crates/recomp` | The x86-64 to ARM recompiler for Macs (in progress) |
