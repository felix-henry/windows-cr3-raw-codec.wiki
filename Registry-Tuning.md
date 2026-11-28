# Runtime Tuning via Registry

You can customize LibRaw processing without recompiling by creating `DWORD` values under:
- **Per-user (no admin rights needed, takes priority):** `HKEY_CURRENT_USER\SOFTWARE\CR3WICCodec` *(v1.6.0+)*
- **System-wide (all users):** `HKEY_LOCAL_MACHINE\SOFTWARE\CR3WICCodec`

> **Instant effect:** Changes take effect immediately the next time a `.CR3` file is decoded (no reboot required). Only already-cached Explorer thumbnails need a cache clear via `cleanmgr.exe` → **Thumbnails**.

| Value Name | Default | Options | Description |
|---|---|---|---|
| `DemosaicQuality` | `3` | `0` = Linear, `2` = PPG, `3` = AHD, `4` = DCB, `11` = DHT | Demosaicing algorithm (`11` = highest detail, slightly slower) |
| `HighlightMode` | `2` | `0` = Clip, `2` = Blend, `5` = Rebuild | `2` prevents magenta clipping; `5` reconstructs highlight detail |
| `NoAutoBright` | `0` | `0` = Auto (`0.1%` threshold), `1` = Fixed scaling | Set `1` for consistent brightness across photo series |
| `ChromaNoiseReduction` | `0` | `0` = Off, `1` = FBDD light, `2` = FBDD full | Useful for high-ISO shots (ISO 3200+) |
| `FastEmbeddedThumb` | `0` | `0` = Half-size RAW demosaic, `1` = Embedded camera JPEG preview | Set `1` for maximum Explorer folder thumbnail speed (uses RAW fallback if unavailable) |
| `OutputBps` | `8` | `8` = 8-bit (`24bppBGR`), `16` = 16-bit (`48bppBGR`) | Enables 16-bit per channel output for compatible WIC editing/imaging workflows (thumbnails remain fast 8-bit) |
| `OutputColorSpace` | `1` | `1` = sRGB, `2` = Adobe RGB, `3` = Wide Gamut, `4` = ProPhoto RGB, `5` = XYZ, `6` = ACES | Controls LibRaw output color space & gamma curve (`GetColorContexts` reports `sRGB` for `1`, `Adobe RGB` for `2+`) |

### Option A: PowerShell (no admin needed via `HKCU`, or use `HKLM:` as Administrator)
Example: Enable FBDD light denoising, highlight rebuild, and fast embedded Explorer thumbnails:
```powershell
New-Item -Path "HKCU:\SOFTWARE\CR3WICCodec" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\SOFTWARE\CR3WICCodec" -Name "ChromaNoiseReduction" -Value 1 -Type DWord
Set-ItemProperty -Path "HKCU:\SOFTWARE\CR3WICCodec" -Name "HighlightMode" -Value 5 -Type DWord
Set-ItemProperty -Path "HKCU:\SOFTWARE\CR3WICCodec" -Name "FastEmbeddedThumb" -Value 1 -Type DWord
```

To reset all options back to defaults:
```powershell
Remove-Item -Path "HKCU:\SOFTWARE\CR3WICCodec" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "HKLM:\SOFTWARE\CR3WICCodec" -Recurse -Force -ErrorAction SilentlyContinue
```

### Option B: `.reg` File (No PowerShell)
Save the snippet below as `tuning.reg` and double-click it:
```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\CR3WICCodec]
"DemosaicQuality"=dword:00000003
"HighlightMode"=dword:00000005
"NoAutoBright"=dword:00000000
"ChromaNoiseReduction"=dword:00000001
"FastEmbeddedThumb"=dword:00000000
"OutputBps"=dword:00000008
"OutputColorSpace"=dword:00000001
```