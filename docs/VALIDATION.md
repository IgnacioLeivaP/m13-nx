# Validation of the public source release

## v1.1 — complete installation from scratch (2026-12-06)

A clone of this repository, with the Xbox 360 packages copied unmodified into `input/` (base XBLA
package, Title Update #1 package and the five DLC packages), built with `build.bat` from a plain
`cmd.exe`. Every dependency was downloaded by `tools/fetch_thirdparty.py`; nothing came from the
development tree.

Toolchain: Windows 11, Visual Studio 2022 Build Tools (its CMake, Ninja and clang 19), devkitPro
(devkitA64, libnx, deko3d, uam), Python 3.9, Git for Windows.

| Check | Result |
|---|---|
| Packages found in `input/` by SHA-256; game and TU extracted | Passed |
| Downloaded plume/uam/imgui/XenosRecomp + overlay, compared with the tree the port was built with | Identical (2751 files) |
| Downloaded SDK libraries (submodules pinned to rexglue-sdk v0.10.0) + this repository's FFmpeg files | Passed |
| Menu scripts | Passed: the three Lua files are byte-identical to the tested console build |
| Button icons and asset pack | Passed: 127 files; the original entries are kept and the six regenerated button textures differ slightly from the development copy |
| Code generation from the user's XEX/TU | Passed (TU 0.0.0.1 → 0.0.1.1, 329 files) |
| Shaders: SPIRV-Cross build, extraction, translation, deko3d package | Passed: 737 of 737 shaders; `deko3d_glsl.bin` byte-identical to the tested build |
| Switch NRO compile and link, SD folder and SHA256 manifest | Passed (`READY`) |
| DLC packages copied to the SD folder | Passed: byte-identical |
| NRO metadata from `settings.ini` | Passed: name, author, version 0.1.0 and icon read back from the NRO |
| Changing name (with ñ/accents), author and icon, then running `build.bat` again | Passed: only the NRO is relinked (about one minute); UTF-8 name read back |
| The author is fixed (2026-12-06): `settings.ini` has no author line and an old `author = ...` line is ignored | Passed: `build.bat` relinked the NRO and every language entry of its NACP reads `Nispero` |
| Source audits (`tools/check_clean.py`, `tools/check_includes.py`) | Passed |

Problems found and fixed by this test (all present in v1.0.0): missing FFmpeg fork files, undocumented
`--thirdparty` sources, a shader-tool script that needed an MSYS2 clang64 that devkitPro does not
install, the missing `tools/deko3d_host_shader.py` (the Switch build of the renderer's host shaders
needs it), the asset pack's missing output folder and `fnv64.c`, the SDK taking the port repository's
Git tags as its own version, PC builds without the Visual Studio environment, MSYS2 tools being picked
from `PATH`, and names with accents garbled in the NRO.

## Known gaps

- This NRO has not been played on hardware yet; the development build with the same shaders, menu
  scripts and DLC handling was.
- Built with Visual Studio's clang 19; the current official LLVM release was not tried.

## v1.0.0 (2026-11-17)

The first release was checked piece by piece with host tools, shaders and dependencies from the
development environment; a complete installation from an empty tree was not run, and it would have
failed for the reasons above.
