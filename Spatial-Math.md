# Spatial Math

This is the **standard** for anyone building layouts, effects, or bridges. Full contract: [PluginSpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md).

## Two layers only

| Layer | Role |
| --- | --- |
| **mm** | UI, JSON fields labelled mm, physical sizes (room, LED spacing, plane size, light reach) |
| **Grid units** | Positions, bounds, effect sampling, viewport |

**Exactly one conversion:**

```
grid_units = mm / grid_scale_mm
mm         = grid_units * grid_scale_mm
```

Code: `MMToGridUnits` / `GridUnitsToMM` / `SafeGridScaleMm` in `GridSpaceUtils`.

Defaults: `grid_scale_mm = 10` (10 mm per grid unit), empty-room fallback 1000 mm per axis.

### Rules

- Convert **at boundaries** (UI load/save, mm settings entering spatial code). Do not convert twice.
- Do **not** sprinkle `* 10`, `/ 10`, `* 1000`, `/ 1000` for spatial distance outside `GridSpaceUtils`.
- Changing `grid_scale_mm` rescales the whole layout — treat it like changing the unit size, not zoom.
- Percent sliders (`/ 100`) are normalized parameters, **not** mm.

## RoomGrid frame

One architectural frame for the whole plugin:

| Axis | Direction |
| --- | --- |
| Origin | Front-left floor corner |
| **+X** | Right (width) |
| **+Y** | Up (floor → ceiling) |
| **+Z** | Toward the back wall (depth) |

Game engines (Minecraft, Unity, …) convert **out** of RoomGrid at the bridge boundary. Plugin code must not silently remap to another engine’s axes.

## What lives where

| Thing | Unit |
| --- | --- |
| Controller / LED / reference-point positions | grid units |
| `led_spacing_mm_*`, room W×H×D, plane width/height | mm → convert once |
| Effect sample coords `CalculateColorGrid(x,y,z,…)` | grid units (`room_position`) |
| `GridContext3D` min/max/center | grid units (+ `grid_scale_mm` when you need mm) |

Today `room_position` equals `world_position` after `UpdateWorldPositions` (see §4 of the full doc). Prefer `room_position` for effect sampling.

## Manual room vs auto bounds

- **Manual room:** fixed box from mm → grid. Place LEDs inside it.
- **Auto room:** AABB of LED positions. `grid_x/y/z` template cell counts are **not** room millimetres.

## Builder checklist

1. Distance shown in mm? → store/label mm; convert once.
2. Position in the room? → grid units in RoomGrid.
3. Effect needs a length in mm? → use `grid.grid_scale_mm` or `GridUnitsToMM`.
4. New converter? → **don’t**. Extend `GridSpaceUtils` or use `GridContext3D`.

Next: [Layout and Viewport](Layout-and-Viewport) · [Effects Overview](Effects-Overview)
