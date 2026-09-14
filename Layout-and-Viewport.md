# Layout and Viewport

How devices become points in RoomGrid. Math details: [Spatial Math](Spatial-Math) and [PluginSpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md).

## Controllers and LEDs

- Each controller has a transform (position in **grid units**, rotation in degrees, scale).
- LED spacing is **mm** between adjacent LEDs; layout code converts with `MMToGridUnits(spacing_mm, grid_scale_mm)`.
- After transform: `local_position` → scaled/rotated → `world_position` / `room_position`.

Primary code: `ControllerLayout3D`, `VirtualController3D`, `LEDPosition3D`.

## Reference points

Named RoomGrid anchors (e.g. where you stand). Effects resolve origins via `GetReferencePointGrid` / `GetEffectOriginGrid`. Offset sliders are **percent of half room size** in grid units — not mm.

## Display planes

Physical size in **mm**; pose in grid units. Screen Mirror maps LEDs with 3D rays from the plane (`SpatialMapToScreen`). Capture stays on CPU; room fields often use GPU volume atlases.

## Viewport

OpenGL **4.1 Core** room view (`LEDViewport3D`). Room box dimensions are mm in UI, drawn using grid scale. Expect DPI / thin-line quirks — still evolving.

## Zones

`ZoneGrid3D` can build per-zone `GridContext3D` pairs using the same `grid_scale_mm` as the layout. Zone centroids / anchors are grid units.

Next: [Effects Overview](Effects-Overview)
