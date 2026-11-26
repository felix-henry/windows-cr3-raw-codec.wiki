# Runtime Tuning via Registry

You can customize LibRaw processing without recompiling by creating `DWORD` values under:
`HKEY_LOCAL_MACHINE\SOFTWARE\CR3WICCodec`

> **Instant effect:** Changes take effect immediately the next time a `.CR3` file is decoded (no reboot required). Only already-cached Explorer thumbnails need a cache clear via `cleanmgr.exe` → **Thumbnails**.

| Value Name | Default | Options | Description |
|---|---|---|---|
| `DemosaicQuality` | `3` | `0` = Linear, `2` = PPG, `3` = AHD, `4` = DCB, `11` = DHT | Demosaicing algorithm (`11` = highest detail, slightly slower) |
| `HighlightMode` | `2` | `0` = Clip, `2` = Blend, `5` = Rebuild | `2` prevents magenta clipping; `5` reconstructs highlight detail |
| `NoAutoBright` | `0` | `0` = Auto (`0.1%` threshold), `1` = Fixed scaling | Set `1` for consistent brightness across photo series |
| `ChromaNoiseReduction` | `0` | `0` = Off, `1` = FBDD light, `2` = FBDD full | Useful for high-ISO shots (ISO 3200+) |

### Option A: PowerShell (Administrator)
Enable FBDD light denoising and highlight rebuild:
```powershell
New-Item -Path "HKLM:\SOFTWARE\CR3WICCodec" -Force | Out-Null
Set-ItemProperty -Path "HKLM:\SOFTWARE\CR3WICCodec" -Name "ChromaNoiseReduction" -Value 1 -Type DWord
Set-ItemProperty -Path "HKLM:\SOFTWARE\CR3WICCodec" -Name "HighlightMode" -Value 5 -Type DWord
```

To reset all options back to defaults:
```powershell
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
```