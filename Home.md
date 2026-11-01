# OpenRGB 3D Spatial Plugin Wiki

Plugin for [OpenRGB](https://openrgb.org/) that drives lighting from a **3D layout** — devices and surfaces in a room, not only strip order.

**Contracts that ship with the code** stay in the repo under [`Documentation/`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/tree/main/Documentation). If wiki and repo disagree, **trust the repo**.

Still **alpha**, but the daily path is solid: place devices in the room, load looks from the [presets pack](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets), run the effect stack, and (optionally) Screen Mirror / game bridge.

## User documentation

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install, Qt match, Flatpak vs AppImage / distro, presets pack |
| [Frequently Asked Questions](Frequently-Asked-Questions) | Common “why doesn’t it…” answers |
| [Effects Overview](Effects-Overview) | Engines as players, stack model, Screen Mirror, packs |
| [Screen Mirror](Screen-Mirror) | Planes, Reach, convex UV mapping, trade-offs |
| [Minecraft Bridge](Minecraft-Bridge) | Room Ambilight / telemetry at a glance |

## Developer documentation

| Page | What it covers |
| --- | --- |
| [Spatial Math](Spatial-Math) | **mm vs grid units**, RoomGrid axes, conversion rules (the standard) |
| [Layout and Viewport](Layout-and-Viewport) | Controllers, LEDs, reference points, display planes, zones |
| [Contributing](Contributing) | Fork/PR flow and what not to break |
