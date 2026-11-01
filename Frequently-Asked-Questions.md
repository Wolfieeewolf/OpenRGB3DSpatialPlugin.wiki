# Frequently Asked Questions

## Why is the plugin missing or incompatible?

OpenRGB must be **1.0** (Plugin API **5**) and the plugin must be built against the **same Qt major.minor** as the host. Check **Information → Software Info**. Qt5 hosts are not supported.

## I installed the Linux `.so` and nothing works on Arch / CachyOS / Fedora

Pipeline `.so` files are meant for **AppImage / Debian pipeline** OpenRGB. Distro packages often use a newer system Qt. Rebuild:

```bash
scripts/install-linux-user.sh
```

## Flatpak OpenRGB won’t load my `.so`

Host plugins do not load inside Flatpak. Use the Flatpak extension (`scripts/build-flatpak-plugin.sh` / `flatpak/`).

## The Effect Library looks empty

The DLL ships **no looks**. Install [OpenRGB3DSpatialPresets](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets) into  
`<OpenRGB config>/plugins/settings/OpenRGB3DSpatialPlugin/` and restart.

## Effects look wrong / too big / clipped

- Confirm **manual room size** (mm) matches your physical desk/room, or use auto AABB.
- Don’t change `grid_scale_mm` without redoing layout — it is mm per grid unit, not zoom.
- Read [Spatial Math](Spatial-Math).

## Screen Mirror is blank or wrong

- Plane size/pose, capture source, and Reach first — see [Screen Mirror](Screen-Mirror).
- “Sucking into the screen” on tunnel clips is the known convex-UV trade-off, not a missing depth hack.
- Calibration overlay upside-down does not always mean LED UVs are flipped.

## Where do I report bugs?

GitHub issues with OpenRGB version, plugin build, OS, and steps. “It doesn’t work” without that may get closed.
