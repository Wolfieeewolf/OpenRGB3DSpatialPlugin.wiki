# OpenRGB 3D Spatial Plugin Wiki

A plugin for [OpenRGB](https://openrgb.org/) that treats your RGB devices as one 3D room. Each device is placed at its real position, and effects are calculated for the room as a whole, so a wave travels through the keyboard, PC case and wall strips as one.

> **Status:** alpha. Tested on Windows; Linux is supported with less testing; macOS builds are experimental and untested.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, required Qt files, presets, room layout, first effect |
| [Using the 3D View](Using-the-3D-View) | Camera, gizmo, keyboard shortcuts |
| [Frequently Asked Questions](Frequently-Asked-Questions) | "It doesn't load", "Start does nothing", and more |
| [Effects Overview](Effects-Overview) | How effects work and what kinds there are |
| [Screen Mirror](Screen-Mirror) | Ambilight from your monitor onto the room |
| [Minecraft Bridge](Minecraft-Bridge) | The room reacts to the game |

## For developers

| Page | What it covers |
| --- | --- |
| [How It Works](How-It-Works) | The big picture: layout → grid → effect stack → LEDs, one frame step by step |
| [Coordinate Spaces](Coordinate-Spaces) | Spatial Anchor, origin-local UV, room UV, stratum Y — which to use when |
| [Spatial Math](Spatial-Math) | mm vs grid units, room axes, conversion rules |
| [Effect Controls](Effect-Controls) | What Speed / Frequency / Size / Scale must mean in every effect |
| [Engines](Engines) | Every engine side by side: content, code, mapping, timing |
| [Writing Effects](Writing-Effects) | `.fs` / `.kernel` / C++ authoring, uniforms, PR checklist |
| [Layout and Viewport](Layout-and-Viewport) | Controllers, LEDs, reference points, display planes, zones |
| [Consistency Audit](Consistency-Audit) | Where engines currently differ, and the planned fixes |
| [Building from Source](Building-from-Source) | Toolchain, Qt Creator, CI |
| [Contributing](Contributing) | Fork/PR flow and what not to break |

Technical contracts live in the repo under [`Documentation/`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/tree/main/Documentation). If the wiki and the repo disagree, **trust the repo**.
