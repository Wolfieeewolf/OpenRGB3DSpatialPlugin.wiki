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

## This is really complicated

It is — it's a 3D tool. The trick is to think of the view as **your real room** and copy your real setup into it. It's a one-time job; after that you just pick effects. [Getting Started](Getting-Started) walks through it.

## Linux: I installed the `.so` and it doesn't work

- The release `.so` targets the **OpenRGB AppImage**. Distro OpenRGB packages (Arch, CachyOS, Fedora…) often use a different Qt — rebuild with `scripts/install-linux-user.sh`.
- **Flatpak OpenRGB can't load outside plugins.** Use the AppImage or distro package.
- Linux has known issues beyond this. Please [report](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues) your distro, desktop (X11 / Wayland), GPU, and what happens.

## Effects look wrong, too big, or clipped

- Make sure the **room size** (Grid Settings, in mm) matches your real room or desk.
- Don't change `grid_scale_mm` after laying things out — it's millimetres per grid unit, not a zoom level.
- Some effects are genuinely broken or don't show on the grid overlay yet. Try another to rule that out.
- Technical details: [Spatial Math](Spatial-Math).

## Screen Mirror is blank or wrong

- You need a **Display Plane** (Object Creator) sized and placed like your monitor.
- Check the capture source and **Reach** — see [Screen Mirror](Screen-Mirror).
- Light "sucking into the screen" on tunnel-style clips is a known trade-off of how the mapping works, not a bug.

## Is there an API so other plugins / apps can drive it?

Not yet. Games can send data in over UDP (Minecraft mod, game wrappers), but there's no general public API.

## Where do I report bugs?

[GitHub issues](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues). Include OS, OpenRGB version, plugin version, and the steps to reproduce — "it doesn't work" on its own is hard to act on.
