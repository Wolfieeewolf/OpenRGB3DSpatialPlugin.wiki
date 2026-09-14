# Effects Overview

## Stack model

Effects are stack layers. Playback calls **`SpatialEffect3D::EvaluateColorGrid`** (not `CalculateColorGrid` directly) so shared sampling / quantization can apply.

Per-effect colour lives in **`CalculateColorGrid(x, y, z, time, grid)`** with **RoomGrid** sample coords (usually `room_position`).

## Common ideas

| Concept | Meaning |
| --- | --- |
| Spatial Anchor / origin | Reference point + % offsets → effect origin in grid units |
| Scale | Occupancy / how much of the active grid the effect fills |
| Size | Feature size inside the effect (often `u_params`), not atlas coverage |
| Strip colormap | Surface look along a 1D unfold; GPU assist when available |
| Volume atlas | Soft 3D fields via `SpatialVolumeFieldAssist` |

UI: prefer shared panels (`EffectUiRows`, Surfaces / Motion / Output / Geometry / Colors). See [CONTRIBUTING](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/CONTRIBUTING.md).

## Notable effect families

- **Classic spatial** — wave, plasma, shell pattern, surface ambient, …
- **Audio** — level, spectrum, strip viz, pulse (analysis in `AudioInputManager`)
- **Screen Mirror** — plane-mapped capture (CPU path)
- **Reactive** — keyboard / mouse / gamepad pulses from layout LED positions (no key logging; Raw Input + XInput)
- **Minecraft** — vitals layers + Room Ambilight (SHM cubemap / room samples)

## Packs and events

User-authored timeline packs + Event Bindings (Manual / OS / game). Design: [effect-event-maker.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effect-event-maker.md).

## Shaders

Porting 1D strip / 2D Shader Field / 3D volume: [shader-conversion.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/shader-conversion.md).

Next: [Minecraft Bridge](Minecraft-Bridge) · [Spatial Math](Spatial-Math)
