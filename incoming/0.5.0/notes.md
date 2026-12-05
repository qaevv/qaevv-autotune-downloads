**QAEVV Autotune 0.5.0** — now on **Windows** too.

| Download | For |
|---|---|
| `QAEVV-Autotune-macOS-0.5.0.zip` | macOS 11+, Apple Silicon + Intel — VST3 + AU |
| `QAEVV-Autotune-Windows-0.5.0.zip` | Windows 10/11, 64-bit — VST3 + standalone app |

### New
- **Windows build:** 64-bit VST3 plus a standalone app. Includes a one-click installer (`install-windows.bat`).
- Feedback button wired to the feedback form (from 0.4.2).

### Install — macOS
Unzip, open Terminal in the folder, run:
```
xattr -dr com.apple.quarantine . && bash install.command
```

### Install — Windows
Unzip, double-click `install-windows.bat`, click **Yes** when Windows asks. If SmartScreen warns about an unknown publisher: **More info → Run anyway** (the build isn't code-signed yet). Then rescan plugins in your DAW.
