# Install on Windows

> **Note:** the Windows build comes from Regaliant's mature Windows port and CI builds it from every change. PriSm5's own changes haven't been tested on a Windows PC yet. Reports are very welcome ([[Report a Bug]]).

## What you need

- Windows 10 or 11, 64-bit.
- A graphics card with a Vulkan 1.3 driver.
- A processor with AVX2: Intel Haswell (2013) or later, or AMD Ryzen.
- 32 GB of memory recommended. 16 GB hasn't been tested on a real PC; with 16 GB, keep Windows' page file on automatic and about 30 GB free on the system drive.

## Install

1. Download `PriSm5-<version>.zip` from the [latest release](https://github.com/andrewrduncan/PriSm5/releases/latest).
2. Right-click the zip, choose **Extract All…**, and pick a folder, for example `C:\Games\PriSm5`.
3. Start `prism5-os.exe`. The programs aren't code-signed yet, so Windows may say **"Windows protected your PC"**: click **More info**, then **Run anyway**.
4. Choose your games folder, then a game.

## Windows extras

- **Upscalers:** FSR, XeSS and NVIDIA Streamline come in the `upscalers` folder. NVIDIA's own DLSS file is under NVIDIA's license and isn't included: in PriSm5, **Settings > Display settings > Download NVIDIA's DLSS file** fetches it after you accept NVIDIA's license.
- **Exclusive fullscreen** with a choice of monitor, resolution and refresh rate.
- **DualSense** over USB or Bluetooth without Steam Input.
- A **performance overlay** (frame rate, lows, CPU, GPU, memory).
- **Shader cache folder:** **Settings > Shader cache folder** moves prepared shaders and logs to another drive.

## Portable mode

To keep everything in one folder, put an empty file named `portable.txt` next to `prism5.exe`. Settings, saves, logs and prepared shaders then go to a `user` folder beside it. To keep your existing saves, first copy what `%APPDATA%\PriSm5` holds into that `user` folder.

## Update

Unzip the new release over the old one, or into a new folder, and start its `prism5-os.exe`. Versions up to 0.2 had `prism5-launcher.exe`; delete it. Settings and saves in `%APPDATA%\PriSm5`, and prepared shaders in `%LOCALAPPDATA%\PriSm5`, carry over.

## Uninstall

In PriSm5, **Settings > Uninstall PriSm5…** removes its settings, logs and prepared shaders, and your saves too if you ask. Then it shows the folder to delete.

Problems? [[Troubleshooting#windows]].
