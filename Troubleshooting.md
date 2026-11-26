# Troubleshooting & Verification

## 1. Windows Defender SmartScreen ("Windows protected your PC")
Because `CR3WICCodec-Setup-x64.exe` and `Install.exe` are unsigned open-source builds, Windows SmartScreen may show a warning on first launch:
1. Click **More info** (*Weitere Informationen*).
2. Click **Run anyway** (*Trotzdem ausführen*).

All binaries are built transparently from source via GitHub Actions in this repository.

## 2. Old pink thumbnails still appear in Explorer
Windows caches previously generated thumbnails in `%LOCALAPPDATA%\Microsoft\Windows\Explorer\thumbcache_*.db`.
1. Open **Disk Cleanup** (`cleanmgr.exe`) on drive `C:`.
2. Uncheck everything except **Thumbnails**.
3. Click **OK** → **Delete Files**.

## 3. Windows 11 Store "Photos" app still shows a pink tint
The UWP/Store **Microsoft Photos** app runs in an AppContainer sandbox and may directly invoke `Microsoft.RawImageExtension` instead of external WIC codecs. Windows Explorer, Paint, and classic Win32 WIC viewers use `CR3WICCodec`.

To remove Microsoft's Store Raw Image Extension (run in **Administrator PowerShell**):
```powershell
Get-AppxPackage *RawImageExtension* | Remove-AppxPackage
```

## 4. Verify which WIC decoder Windows selects (`test_decoder.exe`)
`test_decoder.exe` uses **only** the Windows WIC subsystem (`IWICImagingFactory`) to decode a `.CR3` file and save it as PNG:
```powershell
.\test_decoder.exe "C:\Path\To\Photo.CR3" "output.png" --thumb
```
Expected output:
```text
WIC Decoder selected : Canon CR3 WIC RAW Decoder
WIC Decoder CLSID    : {D7E4A3B1-5C8F-4A9E-9B2D-6F1A8E3C4D50} (CR3WICCodec MATCH)
```
To test an unregistered local build directly without touching the registry:
```powershell
.\test_decoder.exe "C:\Path\To\Photo.CR3" "output.png" --thumb --dll ".\CR3WICCodec.dll"
```