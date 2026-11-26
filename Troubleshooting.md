# Troubleshooting & Verification

## 1. Windows Defender SmartScreen ("Windows protected your PC")
Because `CR3WICCodec-Setup-x64-v*.exe`, `CR3WICCodec-Setup-arm64-v*.exe`, and `Install.exe` are unsigned open-source builds, Windows SmartScreen may show a warning on first launch:
1. Click **More info** (*Weitere Informationen*).
2. Click **Run anyway** (*Trotzdem ausführen*).

All binaries are built transparently from source via GitHub Actions in this repository and include a `SHA256SUMS.txt` file on each release:
```powershell
Get-FileHash .\CR3WICCodec-Setup-x64-v1.4.0.exe -Algorithm SHA256
```

## 2. Offline Installation Without Visual C++ Redistributable
When online, both `Setup.exe` and `Install.exe` automatically download and install the required **Microsoft Visual C++ 2015–2022 Redistributable** (`x64` or `ARM64`).
On offline PCs, install it manually first:
- **x64:** `https://aka.ms/vs/17/release/vc_redist.x64.exe`
- **ARM64:** `https://aka.ms/vs/17/release/vc_redist.arm64.exe`

## 3. Old pink thumbnails still appear in Explorer
Windows caches previously generated thumbnails in `%LOCALAPPDATA%\Microsoft\Windows\Explorer\thumbcache_*.db`.
1. Open **Disk Cleanup** (`cleanmgr.exe`) on drive `C:`.
2. Uncheck everything except **Thumbnails**.
3. Click **OK** → **Delete Files**.

## 4. Windows 11 Store "Photos" app still shows a pink tint
The UWP/Store **Microsoft Photos** app runs in an AppContainer sandbox and may directly invoke `Microsoft.RawImageExtension` instead of external WIC codecs. Windows Explorer, Paint, and classic Win32 WIC viewers use `CR3WICCodec`.

To remove Microsoft's Store Raw Image Extension (run in **Administrator PowerShell**):
```powershell
Get-AppxPackage *RawImageExtension* | Remove-AppxPackage
```

## 5. Why is "Rotate" greyed out / not saved for `.CR3` files?
Windows treats camera RAW formats as **read-only**—unlike `.JPG` files, Windows does not rewrite EXIF orientation or pixel blocks inside `.CR3` containers to protect your original RAW data. You can rotate the view temporarily in Microsoft Photos (or export a rotated copy), or use Canon DPP / Lightroom / darktable (which store lossless rotations in `.xmp` sidecar files).

## 6. Verify which WIC decoder Windows selects (`test_decoder.exe`)
`test_decoder.exe` uses **only** the Windows WIC subsystem (`IWICImagingFactory`) to decode a `.CR3` file, inspect metadata, preview, and transform scaling/rotation, and save output as `.png` or `.jpg`:
```powershell
.\test_decoder.exe "C:\Path\To\Photo.CR3" "output.png" --thumb --meta --preview --transform
```
Expected output:
```text
WIC Decoder selected : Canon CR3 WIC RAW Decoder
WIC Decoder CLSID    : {D7E4A3B1-5C8F-4A9E-9B2D-6F1A8E3C4D50} (CR3WICCodec MATCH)
```
To test an unregistered local build directly without touching the registry:
```powershell
.\test_decoder.exe "C:\Path\To\Photo.CR3" "output.png" --thumb --meta --preview --transform --dll ".\CR3WICCodec.dll"
```