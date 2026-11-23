# Building from Source

## Toolchain

| | Windows | Linux | macOS |
| --- | --- | --- | --- |
| Qt | **6.8.3** MSVC 2022 64-bit | 6.8.3 (match your OpenRGB) | 6.8.3 `clang_64` |
| Compiler | MSVC 2022 (VS 2022 or 2026) | GCC / Clang | Xcode clang |
| CMake (for Assimp, once) | Qt Maintenance Tool → *Build Tools* → CMake, or VS → *C++ CMake tools* | distro `cmake` | `brew install cmake` |

On VS 2026, use a CMake that knows the `Visual Studio 18 2026` generator (VS's own CMake tools, or CMake 4.x).

## Build

```bash
git clone --recurse-submodules https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin.git
```

Open `OpenRGB3DSpatialPlugin.pro` in **Qt Creator** and Build (or `qmake` then `nmake` / `make`).

- Assimp (mesh import) builds into the build tree's `_deps/` on the first link. **Clean** keeps `_deps`; delete the build folder or run `scripts/build-assimp.* --clean` to force a rebuild.
- Output: `release/OpenRGB3DSpatialPlugin.dll` (Windows), `libOpenRGB3DSpatialPlugin.so` (Linux), `libOpenRGB3DSpatialPlugin.dylib` (macOS).
- Testing against stock OpenRGB 1.0 also needs the two Qt modules it doesn't ship (Network and OpenGLWidgets): the DLLs next to `OpenRGB.exe` on Windows, the `.so.6` files next to the plugin for the Linux AppImage, the frameworks next to the plugin on macOS.
- Distro-Qt Linux build + install into your user plugin folder: `scripts/install-linux-user.sh`.

Switching branches that add/remove source files? Re-run **qmake** (Build → Run qmake) — the generated Makefile lists files explicitly.

## CI / releases

| Workflow | When | Produces |
| --- | --- | --- |
| `.github/workflows/build.yml` | PRs and pushes to `main` | Windows `.dll`, Linux `.so`, macOS `.dylib` (artifacts) + presets smoke test |
| `.github/workflows/release.yml` | `v*` tags (or manual run) | GitHub release with the plugin for each OS plus the Qt modules OpenRGB lacks (2 DLLs, 2 `.so.6`, a frameworks zip) |
| `.gitlab-ci.yml` | GitLab mirror (OpenRGB org runners) | Same three binaries |

Upstream OpenRGB build basics: `OpenRGB/Documentation/Compiling.md` (submodule).
