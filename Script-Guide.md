# Script Guide

This page explains the purpose and behavior of each script in the Windows Debloat & Optimization Suite.  
All scripts are **idempotent** (safe to re-run) and follow consistent naming and logging standards.

---

## SystemSetup.ps1

- Applies core system-wide settings.
- Tweaks Windows Update, telemetry, Defender, services, and power settings.
- Must be run as SYSTEM for full effect (SetupComplete or Task Scheduler recommended).
- Safe to run manually with elevated PowerShell.

---

## UI_Tweaks.ps1

- Adjusts File Explorer, taskbar, and privacy-related settings.
- Disables unwanted UI elements (widgets, news, Meet Now).
- Cleans autostart entries (e.g. SecurityHealth, EdgeAutoLaunch).
- Designed for use at first login (`FirstLogonCommands` or user login).

---

## SysPrep_Debloater.ps1

- Removes provisioned apps (PUWs) and built-in features.
- Uninstalls OneDrive, Microsoft Teams, Dev Home triggers.
- Works best when run early in the setup process (e.g. via `FirstLogonCommands`).
- Sysprep-safe.

---

## Winget_Apps.ps1

- Installs a curated list of applications via `winget`.
- Installs `AppInstaller`, `winget`, and required dependencies first if not present.
- Customizable list (modify inside script or use a JSON template).

---

## UserSetup.ps1

- Performs user-level interface adjustments and visual tweaks.
- Applies file type associations, Explorer views, and quick-access behavior.
- Intended to be run once per user after logon.

---

## WindowsOptimizer.ps1

- Downloads the latest version of [hellzerg/optimizer](https://github.com/hellzerg/optimizer).
- Injects version-specific JSON config (auto-detects Windows 10 vs 11). Consult their [Automation.md](https://github.com/hellzerg/optimizer/blob/master/AUTOMATION.md) to create your own.
- Runs it silently and cleans up afterward.
- Includes integration with previously selected tweaks.

---

## WindowsSpyBlocker.ps1

- Adds outbound firewall rules from [crazy-max/WindowsSpyBlocker](https://github.com/crazy-max/WindowsSpyBlocker).
- Blocks Microsoft telemetry endpoints.
- Logs rule names and avoids duplicates.

---

## CTT_Winutil.ps1

- Executes a patched version of [Chris Titus Tech’s WinUtil](https://github.com/ChrisTitusTech/winutil) that exists after applying Tweaks.
- Automatically skips software installation features bug. This is a direct implementation of by Obegg in [#1866](https://github.com/ChrisTitusTech/winutil/issues/1866#issuecomment-2072233020)
- Applies only safe system tweaks from your preconfigured JSON.

---

You can run these scripts individually or combine them for full deployment.
Each script logs actions in `%TEMP%` and is safe to execute in any order.
📄 See the [[Logging-Reference]] page for log file names and troubleshooting tips.
