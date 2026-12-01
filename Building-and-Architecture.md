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
- **COM / WIC Server (`CR3WICCodec.dll`):** Native x64 and ARM64 in-process COM DLL implementing `IWICBitmapDecoder`, `IWICBitmapFrameDecode`, `IWICBitmapSourceTransform` (full scaling + all rotations/flips in canonical Scale → Crop → Flip/Rotate order), `IWICMetadataBlockReader`, `IWICBitmapSource`, and `IClassFactory`. All COM entry points guard against C++ exceptions (`GuardComBoundary`) and ensure thread COM initialization (`ComInitGuard` in `src/ComUtil.h`), while `LibRaw` (`~750 KB`) is allocated on the heap (`std::unique_ptr`) so tight Windows `RTWorkQ` worker thread stacks never overflow (`max frame = 1,472 bytes`).
- **WIC Arbitration:** Registered under `WICBitmapDecoders` (`{7ED96837-96F0-4812-B211-F13C24117ED3}`) with `WICComponentUnsigned`, `ArbitrationPriority = 20`, supported formats `24bppBGR` + `48bppBGR`, and 24-byte + 8-byte ISOBMFF `.CR3` patterns (`ftypcrx `).
- **Zero-Copy Buffer Sharing & Caching:** `CR3DecoderState` caches decoded `thumbnail`, `preview`, and `fullImage` buffers via `std::shared_ptr<const DecodedImageBGR>` and releases `state_->mutex` before pixel copies. If `fullImage` is already decoded, `GetThumbnail` reuses it via a fast 2×2 in-RAM box downsample.
- **Stream I/O (`WicIStreamDatastream`):** Implements `LibRaw_abstract_datastream` with a **4× 64 KB (256 KB) aligned LRU cache** over COM `IStream*` for fast random-access metadata/header parsing on NAS shares and SD cards, bypassing cache cleanly for contiguous reads `≥ 128 KB`.
- **Fast Probe & Preview Offset Cache:** `ProbeStream()` validates ISOBMFF `.CR3` headers directly without starting LibRaw; `ReadHeader()` caches the embedded JPEG preview stream offset (`thumbs_list`) so `GetPreview()` and `FastEmbeddedThumb = 1` decode previews directly via `IStream` without re-initializing LibRaw.
- **EXIF, GPS & Rating Metadata:** `GetMetadataQueryReader()` and `IWICMetadataBlockReader` expose camera make/model, lens make/model/serial, body serial, ISO, shutter speed, aperture, focal length (incl. 35 mm eq.), exposure bias, flash, white balance, `SubSecTimeOriginal`, copyright, in-camera `xmp:Rating`, and GPS IFD via an in-memory Windows WIC TIFF metadata reader.
- **Delay-Loaded LibRaw & Version Sync:** Linked with `/DELAYLOAD:libraw.dll`; `EnsureLibRawLoaded()` preloads sibling `vcomp140.dll` and `libraw.dll` using `LOAD_WITH_ALTERED_SEARCH_PATH`. Version metadata (`CR3_VER_*`) flows from `CMakeLists.txt` through `src/Version.h` to `CR3Codec.rc`, `tools/Tools.rc`, `Setup.exe`, and `Registry.cpp`.
- **Dual-Scope COM/WIC Registration (`HKLM` & `HKCU`):** `Registry.cpp` and `DllInstall` (`src/DllMain.cpp` / `src/CR3Codec.def`) support both machine-wide registration (`regsvr32 /s` → `HKLM`) and per-user registration without admin privileges (`regsvr32 /s /n /i:user` → `HKCU`). Registry tuning values also check `HKCU\SOFTWARE\CR3WICCodec` before `HKLM\SOFTWARE\CR3WICCodec`.
- **Self-Contained Native Setup & Tools (`tools/`):** `Setup.exe` (`tools/setup_app.cpp`), `Install.exe` (`tools/install_app.cpp`), and `Uninstall.exe` (`tools/uninstall_app.cpp`) share `tools/SetupUi.cpp`/`SetupUi.h`, `tools/InstallCore.h`, `tools/UninstallCore.h`, and `tools/SetupCommon.h` (statically linked `/MT`, `asInvoker` manifest, native `x64`/`ARM64` host guard, DE/EN localization, hardware-accelerated Direct2D/DirectWrite dark-mode wizard with Maintenance Mode & in-place Uninstall switch, lock-safe target folder cleanup via `CleanInstallDirectoryLockSafe`, shadowing `HKCU` cleanup on system installs, and **Windows Settings → Apps** `Uninstall` registration). `Setup.exe` embeds all files compressed with Windows `LZMS` (`scripts/pack_payload.ps1` + `Cabinet.dll`) inside `RCDATA` and extracts them directly from memory—eliminating `%TEMP%` `.tmp` extraction stubs.

## Manual PowerShell Install, Update & Uninstall
All scripts are bundled under `scripts\` (automatically adapting to German or English Windows UI language). `update.ps1` auto-detects both per-user (`%LocalAppData%\Programs\CR3WICCodec`, no admin needed) and system-wide (`C:\Program Files\CR3WICCodec`) installs:
```powershell
# Install system-wide (Administrator PowerShell)
powershell -ExecutionPolicy Bypass -File .\scripts\install.ps1

# Check or install latest release update from GitHub (arch-aware + SHA256-verified)
powershell -ExecutionPolicy Bypass -File .\scripts\update.ps1 -CheckOnly
powershell -ExecutionPolicy Bypass -File .\scripts\update.ps1 -FromGitHub

# Uninstall (cleans per-user and, if Admin, system-wide installs)
powershell -ExecutionPolicy Bypass -File .\scripts\uninstall.ps1
```
Optional `-RestartExplorer` on `install.ps1` / `uninstall.ps1` restarts `explorer.exe` cleanly in the normal user context (`runas /trustlevel:0x20000`).

## Building & Testing from Source
**Requirements:**
- Visual Studio 2022 or 2026 (Desktop development with C++, CMake & Ninja; ARM64 build tools if targeting ARM64)
- Git

**Build, Test & Package:**
```powershell
# Auto-detect host architecture (x64 or arm64), or pass -Arch x64 / -Arch arm64
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Package

# Run local test suite (PowerShell AST, RELEASES.md check, binary stack audit, low-stack/concurrency/contract checks, ZIP/SHA256)
powershell -ExecutionPolicy Bypass -File .\tests\run_tests.ps1
```
`build.ps1` automatically:
1. Clones `LibRaw` (`master`) into `third_party\LibRaw`
2. Builds `libraw.dll` with `/openmp` (universal x64/SSE2 or native ARM64)
3. Builds `CR3WICCodec.dll`, `test_decoder.exe`, `Install.exe`, and `Uninstall.exe`
4. Packages `dist\CR3WICCodec-<arch>-portable.zip` (forward-slash `/` ZIP layout), compresses the `LZMS` payload (`scripts\pack_payload.ps1`), builds standalone `dist\CR3WICCodec-Setup-<arch>-v*.exe`, and writes `dist\SHA256SUMS.txt`

> **CI & Releases:** GitHub Actions runs a 4-stage pipeline (**Checks** → **Build** → **Test** → **Publish GitHub Release**) for both **x64** (`windows-latest`) and native **ARM64** (`windows-11-arm`), skips `Build` & `Test` automatically on docs-only commits, runs `.\tests\run_tests.ps1 -IncludeInstallTests` (PowerShell AST, `tests/test_releases.ps1`, `dumpbin` stack-frame audit `< 4 KB`, 4×256 KB low-stack/concurrency/contract decoder checks, and live Setup/WIC/HKCU-tuning/locked-DLL upgrade/Uninstall E2E tests), merges a unified `SHA256SUMS.txt`, and builds release notes dynamically by combining the tagged `## vX.Y.Z` section with the single `## Release Downloads Template` in `RELEASES.md`.