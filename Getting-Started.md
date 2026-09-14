# Getting Started

## What you need

- **OpenRGB 1.0** (Plugin API **5**)
- **Qt 6** matching the OpenRGB host (pipeline builds use **6.8.3**) — check **Information → Software Info**
- Room viewport: **OpenGL 4.1 Core**
- Qt5 hosts are **not** supported

## Install

1. Grab a release (or Actions artifact) that matches your OpenRGB build.
2. Copy the plugin into OpenRGB’s `plugins` folder.
3. Restart OpenRGB.

**Distro OpenRGB** (CachyOS / Arch / Fedora native packages): pre-built pipeline `.so` files are aimed at **AppImage**. Rebuild against system Qt with:

```bash
scripts/install-linux-user.sh
```

**Flatpak OpenRGB:** use the Flatpak extension / `scripts/build-flatpak-plugin.sh`. Do **not** Install Plugin a host `.so` into Flatpak.

More detail: [README](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/README.md) and [CONTRIBUTING](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/CONTRIBUTING.md).
