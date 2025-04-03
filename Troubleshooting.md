# Troubleshooting

This page provides tips and checks if a script doesn't seem to work as expected.

---

## Script Doesn’t Run?

- Make sure you’re using:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File .\ScriptName.ps1
  ```

- If you downloaded the script, **right-click → Properties → Unblock** before running.
- Double-check file extensions: it must be `.ps1`, not `.txt`.

---

## Script Runs but Has No Effect?

- Some scripts (e.g. `SystemSetup.ps1`) require **SYSTEM context** for full effect.
  - Run via `SetupComplete.cmd` or Task Scheduler with elevated permissions.
- Reboot after running `SystemSetup.ps1` to apply all power and performance changes.

---

## Logs Not Showing?

Each script writes its own log to the `%TEMP%` folder. Look for files like:

```
%TEMP%\00_SystemSetup.log
%TEMP%\01_UI_Tweaks.log
%TEMP%\05_WindowsOptimizer.log
```

---

## Optimizer Didn’t Apply Settings?

- Make sure the script downloaded the correct version of `Optimizer.exe`.
- Ensure the tweaks are supported by your Windows version.
- Re-run `WindowsOptimizer.ps1`.

---

## WinUtil Closes Instantly?

This is expected. The script patches WinUtil to **skip installs** and auto-close when tweaks are finished.  
You can run it manually for testing via:

```powershell
irm christitus.com/win | iex
```

---

## Winget Apps Not Installing?

- Ensure you have internet access
- If `winget` is not installed, the script will attempt to install the required `AppInstaller` package. If it fails the install check, it will skip app installation.

---

## Still Having Issues?

File a GitHub Issue with logs and OS version info.
