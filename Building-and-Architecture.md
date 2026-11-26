# Architecture & Building from Source

## Decoding Flow
```mermaid
flowchart LR
    A["Windows Explorer / WIC App"] --> B["windowscodecs.dll (WIC Arbitration)"]
    B -->|"ISOBMFF 'ftypcrx ' + 'moov' match"| C["CR3WICCodec.dll (COM Decoder)"]
    C -->|"GetPreview() / FastEmbeddedThumb=1 (cached offset)"| J["Direct Embedded JPEG Decode (24bppBGR)"]
    C -->|"IStream* (4x 64 KB LRU cache)"| D["WicIStreamDatastream"]
    D --> E["libraw.dll (OpenMP Multi-Core)"]
    E -->|"GetThumbnail() / Transform <= 50%"| F["Fast Half-Size RAW (24bppBGR) or 2x2 RAM Reuse"]
    E -->|"CopyPixels(): AHD + sRGB / Wide Gamut"| G["Full 14-Bit RAW Image (24bppBGR / 48bppBGR)"]
    C -->|"ReadHeader() EXIF + GPS + XMP Rating"| H["WIC TIFF Metadata Reader (Explorer Details)"]
```

## Architecture Overview
- **COM / WIC Server (`CR3WICCodec.dll`):** Native x64 and ARM64 in-process COM DLL implementing `IWICBitmapDecoder`, `IWICBitmapFrameDecode`, `IWICBitmapSourceTransform` (full scaling + all rotations/flips in canonical Scale → Crop → Flip/Rotate order), `IWICMetadataBlockReader`, `IWICBitmapSource`, and `IClassFactory`.
- **WIC Arbitration:** Registered under `WICBitmapDecoders` (`{7ED96837-96F0-4812-B211-F13C24117ED3}`) with `WICComponentUnsigned`, `ArbitrationPriority = 20`, supported formats `24bppBGR` + `48bppBGR`, and 24-byte + 8-byte ISOBMFF `.CR3` patterns (`ftypcrx `).
- **Zero-Copy Buffer Sharing & Caching:** `CR3DecoderState` caches decoded `thumbnail`, `preview`, and `fullImage` buffers via `std::shared_ptr<const DecodedImageBGR>` and releases `state_->mutex` before pixel copies. If `fullImage` is already decoded, `GetThumbnail` reuses it via a fast 2×2 in-RAM box downsample.
- **Stream I/O (`WicIStreamDatastream`):** Implements `LibRaw_abstract_datastream` with a **4× 64 KB (256 KB) aligned LRU cache** over COM `IStream*` for fast random-access metadata/header parsing on NAS shares and SD cards, bypassing cache cleanly for contiguous reads `≥ 128 KB`.
- **Fast Probe & Preview Offset Cache:** `ProbeStream()` validates ISOBMFF `.CR3` headers directly without starting LibRaw; `ReadHeader()` caches the embedded JPEG preview stream offset (`thumbs_list`) so `GetPreview()` and `FastEmbeddedThumb = 1` decode previews directly via `IStream` without re-initializing LibRaw.
- **EXIF, GPS & Rating Metadata:** `GetMetadataQueryReader()` and `IWICMetadataBlockReader` expose camera make/model, lens make/model/serial, body serial, ISO, shutter speed, aperture, focal length (incl. 35 mm eq.), exposure bias, flash, white balance, `SubSecTimeOriginal`, copyright, in-camera `xmp:Rating`, and GPS IFD via an in-memory Windows WIC TIFF metadata reader.
- **Delay-Loaded LibRaw & Version Sync:** Linked with `/DELAYLOAD:libraw.dll`; `EnsureLibRawLoaded()` preloads sibling `vcomp140.dll` and `libraw.dll` using `LOAD_WITH_ALTERED_SEARCH_PATH`. Version metadata (`CR3_VER_*`) flows from `CMakeLists.txt` through `src/Version.h` to both `CR3Codec.rc` and `Registry.cpp`.
- **Native Setup & Updater:** `Install.exe` and `Uninstall.exe` are statically linked (`/MT`) Win32 apps with `requireAdministrator` UAC manifests, automatic DE/EN localization, in-app VC++ Redistributable download/install, lock-safe `MoveFileExW` DLL replacement, and `ALL APPLICATION PACKAGES` (`S-1-15-2-1`) ACLs.

## Manual PowerShell Install, Update & Uninstall
All scripts are installed under `C:\Program Files\CR3WICCodec\scripts\` (and bundled in portable ZIPs) and automatically adapt to German or English Windows UI language:
```powershell
# Install (Administrator PowerShell)
powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1

# Check or install latest release update from GitHub (arch-aware + SHA256-verified)
powershell -ExecutionPolicy Bypass -File "C:\Program Files\CR3WICCodec\scripts\update.ps1" -CheckOnly
powershell -ExecutionPolicy Bypass -File "C:\Program Files\CR3WICCodec\scripts\update.ps1" -FromGitHub

# Uninstall (Administrator PowerShell)
powershell -ExecutionPolicy Bypass -File .\scripts\uninstall.ps1
```
Optional `-RestartExplorer` on `install.ps1` / `uninstall.ps1` restarts `explorer.exe` cleanly in the normal user context (`runas /trustlevel:0x20000`).

## Building from Source
**Requirements:**
- Visual Studio 2022 or 2026 (Desktop development with C++, CMake & Ninja; ARM64 build tools if targeting ARM64)
- Git
- Optional: Inno Setup 6 (to build `CR3WICCodec-Setup-<arch>-v*.exe`)

**Build & Package:**
```powershell
# Auto-detect host architecture (x64 or arm64), or pass -Arch x64 / -Arch arm64
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Package
```
This automatically:
1. Clones `LibRaw` (`master`) into `third_party\LibRaw`
2. Builds `libraw.dll` with `/openmp` (universal x64/SSE2 or native ARM64)
3. Builds `CR3WICCodec.dll`, `test_decoder.exe`, `Install.exe`, and `Uninstall.exe`
4. Packages `dist\CR3WICCodec-<arch>-portable.zip`, `CR3WICCodec-Setup-<arch>-v*.exe` (if Inno Setup is installed), and `dist\SHA256SUMS.txt`

> **CI & Releases:** GitHub Actions builds both **x64** (`windows-latest`) and native **ARM64** (`windows-11-arm`), runs `test_decoder.exe --thumb --meta --preview --transform` on both architectures, merges a unified `SHA256SUMS.txt`, and publishes release notes automatically from `CHANGELOG.md`.