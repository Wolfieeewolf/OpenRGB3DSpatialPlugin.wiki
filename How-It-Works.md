# How It Works (developer overview)

The big picture for anyone reading or changing the code. Deeper pages: [Coordinate Spaces](Coordinate-Spaces) · [Spatial Math](Spatial-Math) · [Effect Controls](Effect-Controls) · [Engines](Engines) · [Writing Effects](Writing-Effects) · [Consistency Audit](Consistency-Audit).

## The one idea

Every LED has a **position in a shared 3D room** (RoomGrid). Every frame, each effect is asked *"what colour is this point at this time?"* for every LED. Effects never see "LED #37 on strip 2" — only positions. That's why one wave flows across many devices.

## Pieces

| Piece | What it is | Code |
| --- | --- | --- |
| **Layout** | Controllers placed in the room; each LED gets `local_position` → `world_position` / `room_position` (grid units) | `shared/controllers/ControllerLayout3D`, `VirtualController3D` |
| **Room / grid** | Room box (manual mm or auto LED AABB) → `GridContext3D` bounds in grid units | `GridSpaceUtils`, `ComputeGridBounds` |
| **Effect stack** | Ordered layers, each an effect instance + blend mode | `shared/effects/EffectInstance3D` |
| **Effects** | Subclasses of `SpatialEffect3D` implementing `CalculateColorGrid(x, y, z, time, grid)` | `shared/effects/SpatialEffect3D*` |
| **Engines** | Players that turn content files (`.fs`, `.kernel`, `.fx`, `.action.json`) into effects | `engines/*` — see [Engines](Engines) |
| **Actions / Triggers / Movie Sync** | Timeline packs applied on their own path, straight onto controllers | `engines/actions/ActionApplier*`, `Action::ApplyPackFrame` |
| **Viewport** | OpenGL 4.1 room view + gizmo. Camera only — never changes effect math | `ui/viewport/LEDViewport3D*`, `Gizmo3D` |

## One frame, step by step

`ui/shell/OpenRGB3DSpatialTab_EffectsRender.cpp`:

1. **Bounds.** Build `room_grid` (room-aligned bounds) and `world_grid` (world bounds). Both are grid units and carry `grid_scale_mm`. Today `room_position == world_position`, so they match.
2. **GPU prep.** Each effect gets `PrepareGpuFields(seq, time, grid)` once per frame — GPU engines upload uniforms and bake samples here (shared `SpatialOffscreenGlPool`, OpenGL 4.1 Core).
3. **Per LED, per layer** (bottom → top):
   - Pick the grid: zone grid override → world grid (`UseWorldGridBounds()`) → room grid.
   - Pick the sample point: `world_position` if `RequiresWorldSpaceCoordinates()` (Screen Mirror), otherwise `room_position`.
   - `EvaluateColorGrid(x, y, z, time, grid)` — shared wrapper: room-output relay, optional sampling quantization (`ApplySpatialSamplingQuantization`), then the effect's `CalculateColorGrid`.
   - `IsPointOnActiveSurface` can blank the LED; `PostProcessColorGrid` runs.
   - `BlendColors(below, this, blend_mode)` — `REPLACE`, `ADD`, `MULTIPLY`, `SCREEN`, `MAX`, `MIN`, `NO_BLEND`.
4. **Write.** Colours go to OpenRGB controllers (`UpdateLEDs`).

Actions / Triggers / Movie Sync timelines run through `Action::ApplyPackFrame`, which resolves clip origins and samples their fields per LED itself. Room-wide (RoomBox) field clips use the same origin-local mapping as stack effects (`Action::RoomGridFieldUv`).

## Units in one line

**UI = millimetres, runtime = grid units, effects = normalized 0–1 spaces built from grid units.** One conversion pair (`MMToGridUnits` / `GridUnitsToMM`) — see [Spatial Math](Spatial-Math). Which 0–1 space to use is in [Coordinate Spaces](Coordinate-Spaces).

## Source of truth

The contract comments in `shared/effects/SpatialEffect3D.h` ("Spatial coordinate contract" and "Slider feel") and [`Documentation/PluginSpatialMeasurement.md`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md) are authoritative. These wiki pages explain them; if they disagree, the code comments win and the wiki needs fixing.
