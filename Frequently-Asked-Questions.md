# Frequently Asked Questions

## Windows: the plugin doesn't show up in OpenRGB

Almost always: **missing Qt DLLs**. Stock OpenRGB 1.0 doesn't ship `Qt6Network.dll` or `Qt6OpenGLWidgets.dll`. Download both from the [release page](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/releases/latest) and put them next to `OpenRGB.exe`, then restart.

Also check OpenRGB is **1.0** with **Qt 6** (**Information → Software Info**). Qt5 / older builds aren't supported.

## I click Start and nothing happens / the Effect Library is empty

The plugin ships with **no effects**. Install the [presets](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets) into the plugin folder — see [Getting Started → step 3](Getting-Started#3-install-the-effects-presets) — and restart OpenRGB.

If the library has effects but nothing lights up, check:

- You added a look to the stack (**Add to stack**) and it shows **[ON]**.
- Your devices are in the 3D scene (**Setup → Add to 3D scene**). Devices that aren't placed don't receive effects.
- The device sits inside the room / effect area. An effect anchored on the far wall may not reach a device at the other end.

## I can't move a device where I want

Check the gizmo mode — **click the sphere in the middle of the gizmo** to cycle move / rotate / scale, or press **W** for move. You can also type exact positions in the **Scene object** tab. See [Using the 3D View](Using-the-3D-View).

## Where do I start with the layout?

Treat the 3D view as your real room and place each device where it actually is. The layout is set up once; after that, effects can be chosen and stacked freely. [Getting Started](Getting-Started) covers the steps.

## Linux: I installed the `.so` and it doesn't work

- The release `.so` targets the **OpenRGB AppImage**, which also needs `libQt6Network.so.6` and `libQt6OpenGLWidgets.so.6` from the release page in `~/.config/OpenRGB/plugins/`.
- Distro OpenRGB packages (Arch, CachyOS, Fedora…) often use a different Qt — rebuild with `scripts/install-linux-user.sh` instead, and don't add the two Qt files.
- **Flatpak OpenRGB can't load outside plugins.** Use the AppImage or distro package.
- No sound in audio effects? Install `pulseaudio-utils` (`libpulse` on Arch). Reactive doing nothing? Your user needs the `input` group — see [Getting Started](Getting-Started#linux).
- Something else? Please [report](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues) your distro, desktop (X11 / Wayland), GPU, and what happens.

## Effects look wrong, too big, or clipped

- Make sure the **room size** (Grid Settings, in mm) matches your real room or desk.
- Don't change `grid_scale_mm` after laying things out — it's millimetres per grid unit, not a zoom level.
- Some effects are still in development or not yet shown on the grid overlay. Trying another effect helps narrow it down.
- Technical details: [Spatial Math](Spatial-Math).

## Screen Mirror is blank or wrong

- You need a **Display Plane** (Object Creator) sized and placed like your monitor.
- Check the capture source and **Reach** — see [Screen Mirror](Screen-Mirror).
- Light "sucking into the screen" on tunnel-style clips is a known trade-off of how the mapping works, not a bug.

## Is there an API so other plugins / apps can drive it?

Not yet. Games can send data in over UDP (Minecraft mod, game wrappers), but there's no general public API.

## Where do I report bugs?

[GitHub issues](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues). Please include your OS, OpenRGB version, plugin version, GPU, the steps to reproduce and the OpenRGB log.
