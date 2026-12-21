# LW Optimizer v2.2.2 Beta

**[Download Setup for Windows 10 and 11 x64](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.2.2-beta/LW-Optimizer-v2.2.2-Beta-Setup-x64.exe)**

Download just the setup file. It includes .NET and the offline WebView2 installer. No account, license key or PowerShell commands required.

1. Run Setup, finish the wizard and open **LW Optimizer** from the Start menu.
2. Choose **Create restore point** and wait for confirmation. If it fails, check Windows System Protection before changing settings.
3. Select **I understand, continue**. Review a tweak or Game Mode preset, then apply it when you're ready.

**Prefer no installation?** [Download the portable EXE](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.2.2-beta/LWOptimizer.exe) and run it directly. If Microsoft Edge WebView2 Runtime is missing, use Setup instead.

![LW Optimizer dashboard](https://raw.githubusercontent.com/Eron-xyz/Lw-Tweaker/main/dashboard.png)

## Before you change Windows

This unsigned beta requests administrator access. Windows may show an unknown publisher warning. Only run the app if you trust the download.

LW Optimizer monitors system usage, detects running games and filters available tweaks by Windows version and hardware. Performance varies. Some settings can affect stability, security or connectivity. Windows 11 was tested on AMD hardware. Windows 10 compatibility was simulated.

Back up important files and test one change at a time. Use **Undo** before uninstalling if you want to restore saved settings. Some changes require a restart. Undo cannot recover deleted files or uninstalled apps.

<details>
<summary>Optional download verification and ZIP</summary>

The [.sha256 files in the release](https://github.com/Eron-xyz/Lw-Tweaker/releases/tag/v2.2.2-beta) let you check whether your download matches the published file. To verify a download in PowerShell, run `Get-FileHash .\LWOptimizer.exe -Algorithm SHA256` using the filename you downloaded. Compare the result with the matching checksum. Stop if they differ.

The [portable ZIP](https://github.com/Eron-xyz/Lw-Tweaker/releases/download/v2.2.2-beta/LW-Optimizer-v2.2.2-Beta-win-x64.zip) contains the same portable EXE. GitHub's source archives contain only documentation and the screenshot.

</details>

[Report a beta issue](https://github.com/Eron-xyz/Lw-Tweaker/issues) with your Windows build, CPU, GPU and the steps to reproduce it. Remove personal information first.
