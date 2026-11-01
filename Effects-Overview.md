# Effects Overview

## Stack model

Effects are stack layers. Playback calls **`SpatialEffect3D::EvaluateColorGrid`** (not `CalculateColorGrid` directly) so shared sampling / quantization can apply.

Per-effect colour lives in **`CalculateColorGrid(x, y, z, time, grid)`** with **RoomGrid** sample coords (usually `room_position`).

## Engines vs content

The DLL is a **player**. Looks live on disk in the [presets pack](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets):

| Engine | Content |
| --- | --- |
| Volume / Audio / Media / Shader Field / Patterns | `effects/<engine>/` |
| Actions | `action-editor/toolbox/` + trigger / movie-sync timelines |
| Reactive / Ambilight / Game | codecs in the DLL (no library folder) |

Missing files ⇒ missing rows in that engine’s list.

## Common ideas

| Concept | Meaning |
| --- | --- |
| Spatial Anchor / origin | Reference point + % offsets → effect origin in grid units (Volume / Movie Sync / similar — **not** Screen Mirror Reach) |
| Scale | Occupancy / how much of the active grid the effect fills |
| Size | Feature size inside the effect (often `u_params`), not atlas coverage |
| Strip colormap | Surface look along a 1D unfold; GPU assist when available |
| Volume atlas | Soft 3D fields via `SpatialVolumeFieldAssist` |

UI: ranged numbers use spin-over-slider rows (`EffectSliderRow` / `EffectDoubleSliderRow`). See [CONTRIBUTING](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/CONTRIBUTING.md).

## Notable families

- **Classic spatial / Volume** — soft 3D fields from `.fs` files
- **Audio** — level, spectrum, strip viz, pulse (`AudioInputManager`)
- **Shader Field** — 2D `spatialMain` atlas sampled onto surfaces
- **Screen Mirror** — plane-mapped capture; see [Screen Mirror](Screen-Mirror)
- **Reactive** — HID pulses from layout positions (no key logging)
- **Actions / Triggers / Movie Sync** — timelines and OS / media hooks

Full engine contract: [effects-engines.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effects-engines.md).
