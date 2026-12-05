# QAEVV Autotune — Downloads

Real-time pitch correction for macOS (VST3 + AU) and Windows (VST3 + standalone), by **QAEVV** · [adrianodavi.com](https://adrianodavi.com)

> Trial build. Expect bugs — and please tell me about them (see Feedback below).

## Download

Go to **[Releases](../../releases/latest)** and download the zip for your system:

- `QAEVV-Autotune-macOS-<version>.zip` — macOS 11 or newer, Apple Silicon or Intel. VST3 + AU.
- `QAEVV-Autotune-Windows-<version>.zip` — Windows 10/11, 64-bit. VST3 + standalone app.

Works in any DAW that loads VST3 (or AU on Mac): FL Studio, Ableton, Reaper, Logic, Cubase, …

## Install — Windows

1. Unzip the whole folder.
2. Double-click **install-windows.bat** and click **Yes** when Windows asks for permission. If SmartScreen warns about an unknown publisher, click **More info → Run anyway** (the build isn't code-signed yet).
3. Restart your DAW and rescan plugins.

It copies `QAEVV Autotune.vst3` to `C:\Program Files\Common Files\VST3`. To uninstall, delete it from there. `QAEVV Autotune.exe` runs without a DAW.

## Install — macOS

1. Unzip the download.
2. Open **Terminal**, type `cd ` (with a space), drag the unzipped folder into the Terminal window, press Return.
3. Paste this and press Return:

   ```
   xattr -dr com.apple.quarantine . && bash install.command
   ```

4. Restart your DAW and rescan plugins. It shows up as **QAEVV Autotune** (maker: QAEVV).

Step 3 is needed because the build isn't notarized by Apple yet — without it, macOS says the plugin "is damaged" or "can't be checked for malware".

The installer copies the plugin to `~/Library/Audio/Plug-Ins/VST3` and `~/Library/Audio/Plug-Ins/Components`. To uninstall, delete `QAEVV Autotune.vst3` and `QAEVV Autotune.component` from those folders.

## Feedback

Click the **speech-bubble button** in the plugin's top bar (or **Settings → About → Send feedback**). It opens a short form with your plugin version, DAW and settings already filled in, so I can reproduce the problem. No audio is ever sent.

## Changelog

See each release's notes.
