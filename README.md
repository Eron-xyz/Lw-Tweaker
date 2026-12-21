# LW Optimizer v2.2.2 Beta

[Download the Windows x64 beta](https://github.com/Eron-xyz/Lw-Tweaker/releases/tag/v2.2.2-beta)

![LW Optimizer dashboard showing live CPU, GPU and memory usage, quick tweaks and system information](https://raw.githubusercontent.com/Eron-xyz/Lw-Tweaker/main/dashboard.png)

LW Optimizer is a Windows utility for monitoring CPU, GPU and memory use, detecting running games and adjusting Windows settings. It filters tweaks by Windows version and hardware. No account, license key or database is required.

**This is an unsigned beta that runs as administrator.** Some settings can affect stability, security, battery life or device connectivity. Performance depends on your hardware and workload. An FPS increase is not guaranteed.

## What's new

- A first-launch warning explains the risks before you change Windows.
- **Create restore point** asks Windows to create a restore point and checks that it appeared.
- Game Mode presets leave boot flags, critical process priorities, network settings and Windows services alone.

## Choose a download

| Download | Best for |
| --- | --- |
| [Offline setup for Windows x64](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.2.2-beta/LW-Optimizer-v2.2.2-Beta-Setup-x64.exe) | A new PC or a PC without WebView2. Setup includes the Microsoft WebView2 Runtime, checks for it, installs the app in Program Files and adds a Start menu shortcut. |
| [Portable ZIP for Windows x64](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.2.2-beta/LW-Optimizer-v2.2.2-Beta-win-x64.zip) | A PC with WebView2 already installed. Extract and run the single EXE. |

Both downloads include .NET. Use one download. The GitHub source archives contain the public documentation and screenshot only.

## Getting started

1. Download the file you want and its matching `.sha256` checksum. This beta was repackaged to remove local build-path metadata. Use the current checksum.
2. In PowerShell, run `Get-FileHash .\LW-Optimizer-v2.2.2-Beta-Setup-x64.exe -Algorithm SHA256` from the download folder. For the portable download, substitute the ZIP filename. Stop if the hash differs from the checksum file.
3. Run the setup wizard and open **LW Optimizer** from Start, or extract the portable ZIP and run `LWOptimizer.exe`. Windows may show an unknown publisher warning. Only run software you trust.
4. Back up important files. On first launch, select **Create restore point** and wait for confirmation. If creation fails, check Windows System Protection and recent restore points before making changes.
5. Select **I understand, continue** to open the dashboard. Review one tweak at a time and test your usual workload before changing anything else.

## Recovery and limitations

Use **Undo** or turn off an applied toggle to restore saved settings. Some changes require a restart. **Restore & Fixes** lists Windows restore points. Cleanup and app removal cannot be reversed with Undo. A restore point does not replace a file backup.

Use Undo before uninstalling if you want to revert changes. Uninstalling the app leaves your settings and the shared WebView2 Runtime in place.

Designed for Windows 10 and 11 x64 with Microsoft Edge WebView2 Runtime. Live testing covered Windows 11 on AMD hardware. Windows 10 compatibility was simulated. Some tweaks and hardware combinations remain untested.

[Report a beta issue](https://github.com/Eron-xyz/Lw-Tweaker/issues) with your Windows build, CPU, GPU, the exact action and what happened. Remove personal information from screenshots and logs.
