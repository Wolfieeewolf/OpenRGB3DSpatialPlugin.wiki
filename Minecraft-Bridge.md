# Minecraft Bridge

Maps **RoomGrid** into Minecraft sample space. Full contract: [SpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/SpatialMeasurement.md). Plugin-internal mm/grid rules stay in [Spatial Math](Spatial-Math) — do not invent a second unit story here.

## Spaces (do not mix)

1. **RoomGrid** — plugin (front-left floor, +X right, +Y up, +Z back)
2. **PlayerLocal** — per frame from telemetry (right / up / forward)
3. **GameWorld** — Minecraft (east / up / south)

Pipeline: LED (RoomGrid) → offset from effect origin → PlayerLocal blocks → GameWorld sample.

## Scale (one path)

Plugin publishes `room_to_world_scale` as **blocks per grid unit**, derived from `blocks_per_m`, `grid_scale_mm`, and an optional tune. The mod multiplies RoomGrid deltas by that scale.

Typical sanity: `grid_scale_mm = 10`, `blocks_per_m = 4` → about `0.04` blocks per grid unit.

## Practical tips

- Put the **reference point at eye height** where you stand; mod samples **eyes** (`getEyeY()`), not feet.
- Manual room size + same `grid_scale_mm` as LED spacing.
- Fabric mod under `integrations/minecraft/` in the repo.

Next: [Spatial Math](Spatial-Math) · [Effects Overview](Effects-Overview)
