# Canon CR3 Native WIC Codec — Wiki

Welcome to the technical documentation for **Canon CR3 Native WIC Codec (Windows 10/11 x64)**.

## Pages
- [Troubleshooting](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Troubleshooting) — SmartScreen, cached pink thumbnails, Windows Store Photos app & `test_decoder.exe`
- [Registry Tuning](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Registry-Tuning) — Customize demosaicing quality, highlight recovery, exposure & high-ISO denoising
- [Building and Architecture](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Building-and-Architecture) — Architecture diagram, COM/WIC design, updater script & building from source

## Where It Works & Known Limitations
- **Works seamlessly in:** Windows Explorer (Thumbnails & Preview Pane via `Alt+P`), Paint, classic Win32 WIC viewers, and `test_decoder.exe`.
- **Auto-localized setup:** `Install.exe`, `Uninstall.exe`, `Setup.exe`, and all PowerShell scripts automatically adapt to your Windows language (German / English).
- **Known limitations:**
  - `IWICMetadataQueryReader` is not implemented yet (image & thumbnail decoding work normally, but WIC-only EXIF metadata queries return unsupported).
  - The UWP/Store **Microsoft Photos** app runs in an AppContainer sandbox and may prefer `Microsoft.RawImageExtension` if installed (see [Troubleshooting](https://github.com/felix-henry/windows-cr3-raw-codec/wiki/Troubleshooting)).

## Quick Links
- [Latest Release Downloads](https://github.com/felix-henry/windows-cr3-raw-codec/releases/latest)
- [Main README](https://github.com/felix-henry/windows-cr3-raw-codec#readme)