# Logging Reference

Each script in the suite creates a log file in the `%TEMP%` directory at runtime.  
These logs are useful for verifying what actions were taken, which commands succeeded, and where something might have failed.

---

## 📝 Where to Find Logs

By default, logs are written to:

```
%TEMP%\
```

On most systems, that resolves to:

```
C:\Users\<YourUsername>\AppData\Local\Temp\
```

---

## 🗂 Log File Names by Script

| Script                    | Log Filename                     |
|---------------------------|----------------------------------|
| `SystemSetup.ps1`         | `00_SystemSetup.log`             |
| `UI_Tweaks.ps1`           | `01_UI_Tweaks.log`               |
| `SysPrep_Debloater.ps1`   | `02_SysPrep_Debloater.log`       |
| `Winget_Apps.ps1`         | `03_Winget_Apps.log`             |
| `UserSetup.ps1`           | `04_UserSetup.log`               |
| `WindowsOptimizer.ps1`    | `05_WindowsOptimizer.log`        |
| `WindowsSpyBlocker.ps1`   | `06_WindowsSpyBlocker.log`       |
| `CTT_Winutil.ps1`         | `07_CTT_Winutil.log`             |

> Log filenames are hardcoded at the top of each script via `Start-Transcript`.

---

## 🔍 What Gets Logged

Each script logs:

- Time started / total execution time
- Every PowerShell command attempted
- Whether each step succeeded or failed
- Any error messages from the system

---

## 🛠 Tips for Debugging

- Always check the matching log file if a script fails silently or exits early
- Search for `[ERROR]` or `[WARN]` inside the logs

---

## 📁 Clean-Up

The logs are not deleted automatically. You can clear them from `%TEMP%` manually or with:

```powershell
Remove-Item "$env:TEMP\*_*.log" -Force
```
