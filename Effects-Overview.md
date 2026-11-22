# Effects Overview

## How effects work (plain version)

Every LED has a real position in your room, worked out from real-world sizes (strips without a set spacing assume **10 mm** between LEDs).

An effect is a rule that answers **"what colour should the light be at this spot, right now?"** The plugin asks that for every LED, every frame. Effects are mapped onto the **room**, not onto individual devices — so a wave moving left to right passes through your keyboard, case and wall strip in turn, as one continuous wave.

The idea is adapted from [Pixelblaze LED mapping](https://electromage.com/docs/intro-to-mapping), scaled up to a whole room.

- **Shader effects** (`.fs` files) get the position as a 0–1 fraction of the effect's area (0.5 = the effect's anchor) plus time, and return a colour.
- **C++ effects** get the real position and the room bounds.

All the looks come from the [presets pack](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets) — the plugin itself is the player. The rest of this page is the technical detail.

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
