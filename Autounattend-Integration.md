# 💻 Autounattend Integration

This suite fully supports Windows automation using `Autounattend.xml`. You can run any script in the suite after first logon using `FirstLogonCommands`.

---

## 🗂 ISO Structure Example


To make your scripts available at install time, use this directory layout:

```
📁 ISO_ROOT/
├── Autounattend.xml               ← 🟢 Must be at the root of the ISO or USB
├── $OEM$/
│   └── $$/
│       └── Scripts/               ← 📁 Only needed if you want to run scripts locally (e.g., from C:\Windows\Scripts)
│           ├── SystemSetup.ps1
│           ├── UI_Tweaks.ps1
│           └── ...
```

Anything inside `$$` is copied into `C:\Windows\` during installation.
l.

---

## 🧪 Using the Provided XML

Instead of creating your own XML manually, just upload and use the one included in this repository:  
📄 [`Autounattend.xml`](../Autounattend.xml) to 

If you're not familiar with XML structure, **you can simply upload this file into your ISO** as described above and customize the paths or behavior later using [schneegans.de's generator](https://schneegans.de/windows/unattend-generator/).

---

Yes — absolutely! If you're not trying to automate the process or preserve boot metadata exactly, **manually mounting and rebuilding the ISO works just fine**, especially for:

- Small edits (e.g. adding `Autounattend.xml`)
- Custom `\$OEM$\$$\Scripts` structure

---

## 🛠 Repackaging Your ISO

You can apply changes to your Windows ISO using several methods.

### 🧰 Default Method: Manual ISO Editing (Windows 10/11)

This is the simplest way to inject `Autounattend.xml` and custom script folders.

1. **Right-click the Windows ISO → Mount**
2. Add or modify:
   - `Autounattend.xml` at the root of the folder
   - `$OEM$\$$\Scripts\` if running scripts locally (copied to `C:\\Windows\\Scripts`)
3. Use a tool like [Rufus](https://rufus.ie/) or [UltraISO](https://www.ultraiso.com/) to recreate or burn the ISO/USB.

> ⚠️ Important: Keep original boot files and structure (e.g. `bootmgr`, `efi`) intact to ensure boot compatibility.

---

### 💡 Other Options

- **NTLite** — GUI tool for customizing and rebuilding Windows ISOs  
  Injects `Autounattend.xml`, registry keys, and integrates drivers or updates.

- **Rufus** — USB creation utility that can inject an `Autounattend.xml` into the ISO on burn  
  Great for quickly deploying a customized unattended Windows image to USB drives.

