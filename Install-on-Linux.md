# Install on Linux

Linux is PriSm5's main platform. It runs natively, with Vulkan graphics and SDL3 for the window, input and sound. Wine and Proton aren't involved.

## What you need

- An x86-64 PC with AVX2.
- A Vulkan 1.3 driver. AMD Radeon with Mesa's **RADV** is what PriSm5 is tested on (RX 9070 XT, Radeon 8060S). NVIDIA's driver should work but is untested with the current work.
- A recent kernel. Linux **6.7 or later** gives the fast way of watching game memory (`uffd`). Older kernels fall back to a slower method, which PriSm5 warns about at start-up.
- 32 GB of memory is recommended.

## Install from the release

1. Download `PriSm5-<version>-linux-x86_64.tar.gz` from the [latest release](https://github.com/andrewrduncan/PriSm5/releases/latest). `SHA256SUMS.txt` beside it has the checksums: `sha256sum -c SHA256SUMS.txt --ignore-missing`.
2. Unpack it wherever you like, for example `~/Applications/PriSm5`:
   ```sh
   mkdir -p ~/Applications/PriSm5
   tar -xzf PriSm5-*-linux-x86_64.tar.gz -C ~/Applications/PriSm5
   ```
3. Do the steps under **Before the first start** below.
4. Start **`prism5-os`** from that folder (double-click it in your file manager, or run `./prism5-os`). Choose your games folder, then a game. From then on everything is in the app ([[The PriSm5 App]]). To get a game into your desktop's app menu, use **Install as an app** in its options.

The package brings its own SDL3 (`lib/libSDL3.so.0`), built on Ubuntu 22.04 (glibc 2.35), so it runs on most current distributions without extra packages.

## Before the first start

These are one-time system settings, done in a terminal. Everything else is done in the PriSm5 app.

Of these, the dma-buf limit matters most. Without it, the game runs at a few frames a second.

### 1. Let the GPU use the game's memory in place (AMD)

On AMD, the GPU reads the game's memory directly through `/dev/udmabuf`. Two things are needed:

- **Access.** Your user needs read and write access to `/dev/udmabuf`. Check with `ls -l /dev/udmabuf`. If it belongs to a group (often `kvm`), add yourself to that group (`sudo usermod -aG <group> $USER`, then log out and back in).
- **The size limit.** The kernel limits one dma-buf to 64 MiB by default. Games need more (Demon's Souls: 180 MiB and more). Raise it until the next boot:
  ```sh
  echo 1024 | sudo tee /sys/module/udmabuf/parameters/size_limit_mb
  ```
  To keep it after a reboot, create `/etc/tmpfiles.d/udmabuf.conf` with this line:
  ```
  w /sys/module/udmabuf/parameters/size_limit_mb - - - - 1024
  ```

If the limit is too low, the game's log says so: `the kernel allows dma-bufs of 64 MiB ... raise /sys/module/udmabuf/parameters/size_limit_mb`.

### 2. The open-file limit

Games open many files at once. PriSm5 raises its own limit to 65,536 when it starts, but it can't go above your system's **hard** limit. Check it with `ulimit -Hn`. If it's below 65,536, raise `nofile` in `/etc/security/limits.conf` or `DefaultLimitNOFILE` in systemd's `system.conf`. A game that dies while opening `.cani` files has hit this limit.

### 3. Memory overcommit (only if start-up fails)

One RADV system needed `sudo sysctl vm.overcommit_memory=1`. Try it only if the game fails at start-up with allocation or mapping errors.

## Wayland or X11

SDL picks one. To choose yourself, start PriSm5 with `SDL_VIDEO_DRIVER=wayland` or `SDL_VIDEO_DRIVER=x11` in the environment.

## HDR

The game is told the screen is HDR when the compositor drives it in HDR: KDE Plasma's HDR setting, or SteamOS Gaming Mode with HDR on. The game then renders its own HDR picture. A game may only check this when it starts.

## Not on Linux yet

- No upscalers (DLSS, FSR, XeSS). FSR3 **frame generation** is there, experimental and off by default ([its page](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux-frame-generation.md)).
- PriSm5 doesn't switch the display mode or control VRR. Choose the screen mode in your desktop's settings.
- Proton and the Steam Deck haven't been tested.

## Update and uninstall

- **Update:** unpack the new release over the old one, or into a new folder. Settings, saves and prepared shaders are kept in your home folder ([[Files and Folders]]), so every version uses them.
- **Uninstall:** delete the folder. To remove settings, saves and caches too, delete `~/.local/share/PriSm5` (holds your saves) and `~/.cache/PriSm5`.

## Building from source

See [the Linux guide](https://github.com/andrewrduncan/PriSm5/blob/main/docs/linux.md) and [[For Developers]].

Problems? [[Troubleshooting#linux]].
