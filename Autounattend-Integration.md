# 💻 Autounattend Integration

This suite fully supports Windows automation using `Autounattend.xml`. You can run any script in the suite after first logon using `FirstLogonCommands`.

---

## 🗂 ISO Structure Example

To make your scripts available at install time, use this directory layout:

```
📁 ISO_ROOT/
├── Autounattend.xml               ← 🟢 Must be at the root of the ISO or USB
├── sources/
│   └── $OEM$/
│       └── $$/
│           └── Scripts/           ← 📁 Only needed if you want to run scripts locally
│               ├── SystemSetup.ps1
│               ├── UI_Tweaks.ps1
│               └── ...
```
> Anything inside `$$` is copied into `C:\Windows\` during installation.

---

## 🧪 Using the Provided XML

Instead of creating your own XML manually, just upload and use the one included in this repository:  
📄 [`autounattend.xml`](../autounattend.xml) 

If you're not familiar with XML structure to make one yourself, you can reuse the provided [`autounattend.xml`](../autounattend.xml) file by uploading it to [schneegans.de's generator](https://schneegans.de/windows/unattend-generator/) to modify the scripts and other things.

---

## 🛠 Repackaging Your ISO

You can apply changes to your Windows ISO using several methods.

### 🧰 Default Method: Manual ISO Editing (Windows 10/11)

This is the simplest way to inject `Autounattend.xml` and custom script folders.

1. **Right-click the Windows ISO → Mount**
2. Add or modify:
   - `Autounattend.xml` at the root of the folder
   - `$OEM$\$$\Scripts\` if running scripts locally (copied to `C:\Windows\Scripts`)
3. Use a tool like [Rufus](https://rufus.ie/) to recreate or burn the ISO/USB.

> ⚠️ Important: Keep original boot files and structure intact to ensure boot compatibility.

### 💡 Other Options

- **[NTLite](https://www.ntlite.com/)** — GUI tool for customizing and rebuilding Windows ISOs  
  Injects `Autounattend.xml`, registry keys, and integrates drivers or updates.