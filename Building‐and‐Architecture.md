# Architecture & Building from Source

## Architecture Overview
- **COM / WIC Server (`CR3WICCodec.dll`):** x64 in-process COM DLL implementing `IWICBitmapDecoder`, `IWICBitmapFrameDecode`, `IWICBitmapSource`, and `IClassFactory`.
- **WIC Arbitration:** Registered under `WICBitmapDecoders` (`{7ED96837-96F0-4812-B211-F13C24117ED3}`) with `WICComponentUnsigned`, `ArbitrationPriority = 20`, and 24-byte + 8-byte ISOBMFF `.CR3` patterns (`ftypcrx `).
- **Stream I/O (`WicIStreamDatastream`):** Implements `LibRaw_abstract_datastream` with a 64 KB read-ahead buffer over COM `IStream*`.
- **Delay-Loaded LibRaw:** Linked with `/DELAYLOAD:libraw.dll`; `EnsureLibRawLoaded()` preloads sibling `vcomp140.dll` and `libraw.dll` using `LOAD_WITH_ALTERED_SEARCH_PATH`.
- **Fast RAW Thumbnails:** `IWICBitmapFrameDecode::GetThumbnail` runs LibRaw with `half_size = 1` and `user_qual = 0`.
- **Native Setup Tools:** `Install.exe` and `Uninstall.exe` are statically linked (`/MT`) Win32 apps with embedded `requireAdministrator` UAC manifests and grant `ALL APPLICATION PACKAGES` (`S-1-15-2-1`) read/execute permissions.

## Manual PowerShell Install / Uninstall
```powershell
# Install (Administrator PowerShell)
powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1

# Uninstall (Administrator PowerShell)
powershell -ExecutionPolicy Bypass -File .\scripts\uninstall.ps1
```
Optional parameter `-RestartExplorer` restarts `explorer.exe` cleanly in normal user context (`runas /trustlevel:0x20000`).

## Building from Source
**Requirements:**
- Visual Studio 2022 (Desktop development with C++, CMake & Ninja)
- Git
- Optional: Inno Setup 6 (to build `CR3WICCodec-Setup-x64-v*.exe`)

**Build & Package:**
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Package
```
This automatically:
1. Clones `LibRaw` (`master`) into `third_party\LibRaw`
2. Builds `libraw.dll` with `/openmp` (universal x64/SSE2, no AVX2 requirement)
3. Builds `CR3WICCodec.dll`, `test_decoder.exe`, `Install.exe`, and `Uninstall.exe`
4. Packages `dist\CR3WICCodec-x64-portable.zip` (and the Inno Setup `.exe` if installed)