# Getting Started

## 1. Check you have the right OpenRGB

- **OpenRGB 1.0** (Plugin API 5, Qt 6). Check **Information → Software Info**. Older or Qt5 builds won't load the plugin.
- A GPU that supports **OpenGL 4.1** (for the 3D view).

## 2. Install the plugin

Download from the **[latest release](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/releases/latest)**.

### Windows

1. Download `OpenRGB3DSpatialPlugin.dll`, `Qt6Network.dll`, and `Qt6OpenGLWidgets.dll`.
2. Copy **`Qt6Network.dll` and `Qt6OpenGLWidgets.dll`** into the folder that contains `OpenRGB.exe`.
   Stock OpenRGB 1.0 doesn't include these — without them the plugin **silently fails to load**.
3. OpenRGB → **Settings → Plugins → Install Plugin** → pick `OpenRGB3DSpatialPlugin.dll`.
4. Restart OpenRGB.

### Linux

1. Download `libOpenRGB3DSpatialPlugin.so`, `libQt6Network.so.6` and `libQt6OpenGLWidgets.so.6`.
2. Put the two `libQt6*.so.6` files in `~/.config/OpenRGB/plugins/` (the AppImage doesn't include them).
3. OpenRGB → **Settings → Plugins → Install Plugin** → pick the `.so`. Restart OpenRGB.

The release `.so` targets the **OpenRGB AppImage**. If you installed OpenRGB from your distro (Arch, CachyOS, Fedora…), skip the two Qt files — its Qt may differ, so build against it instead:

```bash
git clone --recurse-submodules https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin.git
cd OpenRGB3DSpatialPlugin
scripts/install-linux-user.sh
```

**Flatpak OpenRGB can't load outside plugins** — use the AppImage or distro package.

What's different on Linux for now:

- **Audio effects** need `pactl` and `parec` — package `pulseaudio-utils` (Debian, Ubuntu, Fedora) or `libpulse` (Arch). They work with PulseAudio and PipeWire.
- **Screen Mirror** needs an X11 session; Wayland doesn't allow screen grabbing yet.
- **Reactive keyboard/mouse** reads `/dev/input`, so your user must be in the `input` group: `sudo usermod -aG input $USER`, then log out and back in. Works on X11 and Wayland.
- **Minecraft Room Ambilight** is Windows-only for now.

> If something misbehaves, please [open an issue](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/issues) with your distro, OpenRGB version, and what you saw.

### macOS

macOS support is **experimental** — it builds, but hasn't been tested on a real Mac yet. Reports welcome.

1. Download `libOpenRGB3DSpatialPlugin.dylib` (works on Apple Silicon and Intel) and `macOS-Qt-frameworks.zip`.
2. Unzip the frameworks into `~/.config/OpenRGB/plugins/`.
3. OpenRGB → **Settings → Plugins → Install Plugin** → pick the `.dylib`. Restart OpenRGB.

What doesn't work on macOS:

- **Audio effects** — OpenRGB doesn't ask macOS for audio permission, so no plugin can capture sound.
- **Reactive keyboard/mouse** and **Minecraft Room Ambilight** are Windows-only for now.
- **Screen Mirror** works once you allow OpenRGB under System Settings → Privacy & Security → Screen Recording.
- Trackpad: **Shift + right-drag** pans the 3D view and **pinch** zooms.

## 3. Install the effects (presets)

The plugin is just the engine — it ships with **no effects**. Without this step the **Effect Library is empty** and **Start all does nothing**.

1. Download [OpenRGB3DSpatialPresets](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets) (green **Code → Download ZIP**, or `git clone`).
2. Copy its folders (`effects/`, `controllers/`, `action-editor/`, `triggers/`, `movie-sync/`) into:

   | OS | Folder |
   | --- | --- |
   | Windows | `%AppData%\OpenRGB\plugins\settings\OpenRGB3DSpatialPlugin\` |
   | Linux / macOS | `~/.config/OpenRGB/plugins/settings/OpenRGB3DSpatialPlugin/` |

3. Restart OpenRGB.

Only need some of it? `effects/` is the important one. `controllers/` gives ready-made layouts for common devices.

## 4. Build your room (one-time setup)

Picture the 3D view as **your real room**. The closer the layout matches reality, the better effects look — and once it's done you don't touch it again.

1. **Grid Settings** tab → set the room (or desk area) size in **millimetres**.
2. **Setup** tab → **Available Controllers** → select a device → **Add to 3D scene**.
3. Click the device in the 3D view and move it to where it really sits. See [Using the 3D View](Using-the-3D-View) for controls.
4. Repeat for every device.

**Tip:** for a PC case, make a **Custom Controller** in **Object Creator** with the fans / RAM / GPU inside it. Then you move the case and everything inside comes with it.

## 5. Play an effect

1. **Run** tab → **Effect Library** → pick a look.
2. **Add to stack**.
3. **Start all**.

You can stack several layers; double-click a layer to switch it on/off. Save combinations with **Stack Presets**.

## Next

- [How effects work](Effects-Overview) — why a wave flows across all your devices at once.
- [Screen Mirror](Screen-Mirror) — ambilight from your monitor onto the room.
- [Minecraft Bridge](Minecraft-Bridge) — the room reacts to the game.
- [FAQ](Frequently-Asked-Questions) — when something doesn't work.
