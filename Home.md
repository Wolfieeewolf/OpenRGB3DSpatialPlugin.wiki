# OpenRGB 3D Spatial Plugin Wiki

A plugin for [OpenRGB](https://openrgb.org/) that lights your setup **as a 3D room**. You place each RGB device where it really sits, and effects play across the whole room — a wave rolls through your keyboard, PC case and wall strip as one, your screen spills onto the walls, Minecraft lights the ceiling when you're under a pink tree.

> **Status:** personal-project alpha. Good on **Windows**, **Linux has known problems**, **macOS untested**. Some effects and UI are rough.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install, the Windows Qt DLLs, presets, building your room, first effect |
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
