# LW Optimizer v2.5.0 Beta

A free, closed-source gaming utility for Windows 10 and 11 x64. Monitor performance, detect games and review compatible Windows settings. No account required.

| Download | Choose this if |
| --- | --- |
| [Setup EXE](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.5.0-beta/LW-Optimizer-v2.5.0-Beta-Setup-x64.exe) · 346 MiB | You want a Start menu shortcut or need the included WebView2 runtime. |
| [Portable EXE](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.5.0-beta/LWOptimizer.exe) · 157 MiB | You have WebView2 and want to run the app directly. |

## What's new since v2.3.1

- **Smart Full Optimization** reviews your hardware, power status and existing settings. Open **Optimize → Presets → Smart Full Optimization → Review changes**. Smart skips conflicts and settings already in place. If nothing qualifies, no changes are needed.
- **Restore and Undo**. Smart verifies a new Windows restore point before applying changes. Use **Undo** on the same preset to restore its saved settings. Smart leaves installed apps and services alone.
- **Hardware checks** filter incompatible tweaks and presets. Smart now explains when the active power plan differs from a saved change and keeps the current plan.
- **Game profiles and benchmarks** let you compare sessions and manage per-game power plans.

![LW Optimizer v2.3 dashboard showing ROS Origin with Boost inactive](dashboard.png)

## Before you start

Close older versions, back up important files and enable Windows System Protection. This unsigned beta requires administrator access. Windows may show an unknown publisher warning. Only run software you trust.

On first launch, review the warning and create a restore point. If Windows limits repeated requests, LW Optimizer temporarily changes the restore point interval and restores it after retrying. Keep the app open until it finishes.

Some changes require a restart. Review service changes carefully. Disabling services can affect printing, Bluetooth and Windows Search. Undo cannot recover removed apps or deleted files. Undo changes before uninstalling.

**Testing** covered live restore point creation, transparency changes and Undo on one Windows 11 AMD desktop. No measurable speedup was demonstrated. Gaming FPS gains and broad hardware compatibility remain unverified.

[Report an issue](https://github.com/Eron-xyz/Lw-Tweaker/issues) with your Windows build, hardware and steps to reproduce. Remove personal details first.

[Previous releases](https://github.com/Eron-xyz/Lw-Tweaker/releases)
