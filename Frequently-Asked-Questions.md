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

## Effects look wrong / too big / clipped

- Confirm **manual room size** (mm) matches your physical desk/room, or use auto AABB.
- Don’t change `grid_scale_mm` without redoing layout — it is mm per grid unit, not zoom.
- Read [Spatial Math](Spatial-Math).

## Screen Mirror is blank or wrong

Plane size/pose, capture source, and HDR/compositor quirks all matter. Capture is CPU; mapping uses the display plane. Still experimental on some setups.

## Reactive doesn’t light the key I pressed

Reactive matches OpenRGB **LED names** on the layout (keyboard / mouse / gamepad). Privacy: no key logging. Unnamed or oddly named LEDs may miss. Gamepad uses XInput.

## Minecraft Room Ambilight is shifted up/down

Reference point and mod sample at **eye height**, not feet. See [Minecraft Bridge](Minecraft-Bridge).

## Where do I report bugs?

[GitHub Issues](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues) — include OpenRGB version, plugin version, OS, and steps.
