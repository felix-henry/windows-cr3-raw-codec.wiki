# Canon CR3 Native WIC Codec — Wiki

Welcome to the technical documentation for **Canon CR3 Native WIC Codec (Windows 10/11 x64 & ARM64)**.

## Pages
- [Troubleshooting](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Troubleshooting) — SmartScreen, cached pink thumbnails, Windows Store Photos app, read-only RAW rotation & `test_decoder.exe`
- [Registry Tuning](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Registry-Tuning) — Customize demosaicing quality, highlight recovery, high-ISO denoising, 16-bit output, color space & fast embedded thumbnails
- [Building and Architecture](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Building-and-Architecture) — Architecture diagram, COM/WIC design, updater script & building from source (x64 & ARM64)

## Where It Works & Key Capabilities
- **Works seamlessly in:** Windows Explorer (Thumbnails, Preview Pane via `Alt+P`, and EXIF/GPS/Rating Details columns), Paint, classic Win32 WIC viewers, and `test_decoder.exe`.
- **Native x64 & ARM64:** Official releases include native builds and installers for standard **x64** (Intel/AMD) PCs as well as **ARM64** (Snapdragon / Copilot+ Windows 11 PCs).
- **Zero-hassle Setup (Admin or Standard Account):** `Setup.exe` (`CR3WICCodec-Setup-*-v*.exe`) is a self-contained single-EXE installer with no `%TEMP%` extraction stub, supporting both **per-user installs without Administrator rights** (`%LocalAppData%\Programs\CR3WICCodec` / `HKCU`) and **system-wide Admin installs** (`C:\Program Files\CR3WICCodec` / `HKLM`). Both `Setup.exe` and `Install.exe` automatically localize to German / English, verify architecture (`x64` vs. `ARM64`), auto-install missing Microsoft VC++ 2015–2022 Redistributable runtimes, clean up leftover files from older versions before writing new files, clean up shadowing per-user overrides on system installs, and support lock-safe in-place upgrades without closing Explorer. *(Use **`v1.6.0+`** for the Explorer `RTWorkQ` stack-overflow fix.)*
- **Notes / Limitations:**
  - **Read-only RAW design:** `.CR3` files are decoded non-destructively (no WIC encoder). Rotating `.CR3` files directly inside Windows Explorer / Photos cannot overwrite the RAW file—use Canon DPP, Lightroom, or darktable (`.xmp` sidecars) for persistent RAW edits.
  - The UWP/Store **Microsoft Photos** app runs in an AppContainer sandbox and may still prefer `Microsoft.RawImageExtension` if installed (see [Troubleshooting](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Troubleshooting)).

## Quick Links
- [Latest Release Downloads](https://github.com/felix-henry/windows-cr3-raw-codec/releases/latest)
- [Main README](https://github.com/felix-henry/windows-cr3-raw-codec#readme)