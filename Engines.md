# Engines

An **engine** is a player: it loads content files and turns them into effects. The plugin ships a small fixed set; looks come from the [presets repo](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets). Full authoring contract: [`Documentation/effects-engines.md`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effects-engines.md).

## At a glance — how each engine maps the room

This table is the consistency reference. "Space" refers to [Coordinate Spaces](Coordinate-Spaces).

| Engine | Content | Code | Space | Anchor | Motion / time |
| --- | --- | --- | --- | --- | --- |
| **Volume** | `effects/volume/*.fs` (`volumeMain`) | `engines/folder-volume` + `engines/volume-field` | Origin-local (`SampleVolumeLocalUv01`); Room UV with `sample: room` | `GetEffectOriginGrid` | `u_time` = Speed-scaled seconds; progress / `motion_clock` params |
| **Audio** | `effects/audio/*.fs` | FolderVolume + `engines/audio` FFT | Same as Volume | `GetEffectOriginGrid` | Same as Volume + audio pulses |
| **Media** | `effects/media/*.fs` | FolderVolume + `u_media` texture | Same as Volume | `GetEffectOriginGrid` | Same as Volume + GIF playback |
| **Shader Field** | `effects/shader-field/*.fs` (`spatialMain`) | `engines/shader-field` | Origin-local (`SampleVolumeLocalUv01`) → 2D projection | `GetEffectOriginGrid` | `u_time` = Speed-scaled seconds; `u_params[4..7]` from header slider defaults |
| **Patterns** | `effects/patterns/*.kernel` | strip colormap (`shared/SpatialKernelColormap.h`) | Origin-local (same box as `SampleVolumeLocalUv01`), zoomed by Size | `GetEffectOriginGrid` | strip phase |
| **Reactive** | — (codec) | `engines/reactive` | Distance from key position, grid units | key positions | own wave timing from `GetNormalizedSpeed()` |
| **Ambilight / Screen Mirror** | — (codec) | `engines/screen-mirror` | Plane UV (`SpatialMapToScreen`), **world** coords + bounds | display plane centre | wave speed in mm/ms |
| **Game (Minecraft)** | — (codec) | `engines/game/Minecraft` | Telemetry around anchor | `GetEffectOriginGrid` | game-driven |
| **Actions / Triggers / Movie Sync** | `.fx`, `*.action.json` | `engines/actions`, `volume-field` / `particle-field` / `ribbon-field` | RoomBox field clips: origin-local (`RoomGridFieldUv`, clip size = Scale). Device / track / sequence bounds: their own box by design | `ResolveClipOriginGrid` — anchor or reference point + offset % of half room | `u_time` = clip seconds × clip speed (= real seconds at speed 1) |

Rows that differ from the rest without a design reason are tracked in [Consistency Audit](Consistency-Audit).

## Registration

At plugin load:

1. `RegisterFolderVolumeEffects()` — Volume / Audio / Media from `effects/volume|audio|media`.
2. `RegisterPlayerEngines()` — Reactive, Screen Mirror, Movie Sync, Shader Field files.
3. Minecraft via `REGISTER_EFFECT_3D` under **Game**.

Adding files to the presets folders + restarting OpenRGB is all it takes to add a look. Adding a new **engine** should be rare — first check whether an existing engine can play it.

## Hooks an effect can override

| Override | Effect |
| --- | --- |
| `CalculateColorGrid` | The colour at a point (required) |
| `PrepareGpuFields` | Once-per-frame GPU setup |
| `RequiresWorldSpaceCoordinates` / `UseWorldGridBounds` | Sample `world_position` / use world bounds (Screen Mirror) |
| `UsesSpatialSamplingQuantization` | Opt out of the resolution snap |
| `IsPointOnActiveSurface` | Blank LEDs off the effect's surface |
| `PostProcessColorGrid` | Final colour tweak before blending |
