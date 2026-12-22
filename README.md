# LW Optimizer v2.3.1 Beta

A free Windows 10 and 11 x64 gaming utility. See which game is running, monitor usage and review compatible settings. No account required.

| Download | Choose this if |
| --- | --- |
| [Setup EXE](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.3.1-beta/LW-Optimizer-v2.3.1-Beta-Setup-x64.exe) · 345 MB | You want a Start menu shortcut or need the included WebView2 runtime. |
| [Portable EXE](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.3.1-beta/LWOptimizer.exe) · 156 MB | You already have WebView2 and want to run the app directly. |

## What’s new in v2.3.1

- **Create multiple restore points on the same day.** Open **Backup & Restore**, optionally name the point, then select **Create restore point**. Wait for confirmation before creating another. Each new point is checked against the Windows restore list.
- **See local times and clearer errors.** Restore points now show your local time. A short message explains what to check when creation fails.
- **Review changes in the center of the app.** Confirmation prompts open with **Cancel** selected. Routine notifications stay in the lower-right corner.

If Windows skips a request because a recent restore point exists, LW Optimizer temporarily sets the system-wide creation interval to zero, retries once, then restores the previous setting. Keep the app running until the operation finishes. System Protection must be enabled.

![LW Optimizer v2.3 dashboard showing ROS Origin with Boost inactive](https://raw.githubusercontent.com/Eron-xyz/Lw-Tweaker/main/dashboard.png)

## Earlier in v2.3

- See detected games, Boost status, recommendations and live usage on the dashboard.
- Search Optimize by category or filter by applied and available settings.
- Track recent CPU, GPU and RAM readings in Monitor.
- Resize the window, reduce motion and choose the refresh interval. Startup now shows the LW logo and placeholders while data loads.

## Before you start

This unsigned beta requests administrator access. Windows may show an unknown publisher warning. Only run software you trust. Close older versions first.

Back up important files. On first launch, choose **Create restore point** and wait for confirmation. If it fails, check Windows System Protection before changing settings. Choose **I understand, continue** to open the dashboard. Game detection alone does not activate Boost.

Review one change at a time. Results vary by hardware and workload. Some changes can affect stability, connectivity or security and may require a restart. Use **Undo** before uninstalling to restore saved settings. Undo cannot restore deleted files or removed apps.

The v2.3 interface was tested on Windows 11 with AMD hardware in read-only mode. Repeated restore-point creation and Windows 10 compatibility were tested in simulation. Full hardware testing is still pending.

[Report a beta issue](https://github.com/Eron-xyz/Lw-Tweaker/issues) with your Windows build, CPU, GPU and reproduction steps. Remove personal information first.

