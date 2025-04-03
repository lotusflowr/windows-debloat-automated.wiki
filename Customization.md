# Customization Guide

This page explains how to customize the behavior of the Windows Debloat & Optimization Suite.

---

## Winget App Selection

You can modify which applications get installed by editing `Winget_Apps.ps1`.

```powershell
$apps = @(
    "7zip.7zip"
    "Notepad++.Notepad++"
    "Google.Chrome"
    # Add or remove package IDs as needed
)
```

You can find package IDs using:

```powershell
winget search <name>
```

Or browse to generate the entire list for you with a few clicks: 
- [winget.run](https://winget.run)
- [winstall.app](https://winstall.app)
- [winget.ragerworks.com](https://winget.ragerworks.com)

---

The script `WindowsOptimizer.ps1` automatically embeds a configuration file for Optimizer.

If you want to customize the settings:

1. Visit [hellzerg/optimizer – AUTOMATION.md](https://github.com/hellzerg/optimizer/blob/master/AUTOMATION.md)
2. Download or copy the appropriate template for your Windows version (Windows 10 or 11)
3. Open `WindowsOptimizer.ps1`
4. Replace the `$templateJson` block with your edited JSON content

Make sure to wrap your JSON as a multi-line string inside `@' ... '@`:

```powershell
$templateJson = @'
{
  "WindowsVersion": "11",
  "Tweaks": {
    "DisableTelemetry": true,
    "DisableNewsInterests": true
  }
}
'@
```

---

## WinUtil Tweaks

`CTT_Winutil.ps1` uses a patched version of Chris Titus Tech’s WinUtil.

To customize:

1. Open PowerShell and run: `irm 'https://christitus.com/win' | iex`
2. Go to the "Tweaks" tab and select the tweaks you want (avoid installing software here).
3. Click the ⚙️ gear icon in the top-right and export your config as JSON.
4. Replace the `$configJson` block below with your exported content.

Make sure to wrap your JSON as a multi-line string inside `@' ... '@`:
```powershell
$configJson = @'
{
  "WPFFeature": [
    "WPFFeatureDisableSearchSuggestions"
  ],
  "WPFInstall": [],
  "Install": [],
  "WPFTweaks": [
    "WPFTweaksRemoveHomeGallery",
    "WPFTweaksDVR",
    "WPFTweaksEdgeDebloat",
    "WPFTweaksConsumerFeatures",
    "WPFTweaksDisableipsix",
    "WPFTweaksHome",
    "WPFTweaksDisableBGapps",
    "WPFTweaksStorage"
  ]
}
'@
```
---

## Running Individual Scripts

You can run only specific scripts by referencing them individually. They’re modular and do not rely on each other.

Example:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\UI_Tweaks.ps1
```

---

## Notes

- `SystemSetup.ps1` is the only script that requires **SYSTEM-level privileges** for full effect. However, It can still be run as a normal one.
- Everything else can be run during `FirstLogon`, interactively, or in a scheduled task.
- Avoid running scripts meant for `AllUsers` context (like `SystemSetup`) under a regular user account unless required.

