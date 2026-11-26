# Runtime Tuning via Registry

You can customize LibRaw processing without recompiling by creating `DWORD` values under:
`HKEY_LOCAL_MACHINE\SOFTWARE\CR3WICCodec`

| Value Name | Default | Options | Description |
|---|---|---|---|
| `DemosaicQuality` | `3` | `0` = Linear, `2` = PPG, `3` = AHD, `4` = DCB, `11` = DHT | Demosaicing algorithm for full-resolution decode |
| `HighlightMode` | `2` | `0` = Clip, `2` = Blend, `5` = Rebuild | `2` prevents magenta clipping; `5` reconstructs highlight detail |
| `NoAutoBright` | `0` | `0` = Auto (`0.1%` threshold), `1` = Fixed scaling | Set `1` for consistent exposure across photo series |
| `ChromaNoiseReduction` | `0` | `0` = Off, `1` = FBDD light, `2` = FBDD full | Useful for high-ISO shots (ISO 3200+) |

### Example (Administrator PowerShell)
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