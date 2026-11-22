# Coordinate Spaces

Every effect turns an LED's room position into some **normalized** coordinate before it decides a colour. There are a small number of allowed spaces. Using the right one — through the shared helper, not hand-rolled maths — is what keeps every engine consistent.

Units underneath all of this (mm vs grid units, `grid_scale_mm`): [Spatial Math](Spatial-Math).

## 0. RoomGrid (the raw frame)

| Axis | Direction |
| --- | --- |
| Origin | Front-left floor corner |
| **+X** | Right |
| **+Y** | Up |
| **+Z** | Toward the back wall |

Positions are **grid units**. Effects receive `(x, y, z)` = the LED's `room_position` (or `world_position` for Screen Mirror) and a `GridContext3D` with `min_*`, `max_*`, `width/height/depth`, `center_*`, `grid_scale_mm`.

**No axis flips anywhere.** X right, Y up, Z back in every space below.

## 1. Spatial Anchor (effect origin)

Most effects are centred on an **anchor** — the point the effect grows from.

- Resolved **only** by `SpatialEffect3D::GetEffectOriginGrid(grid)`.
- Base point from the reference mode: room centre, a named reference point, LED centroid ("Mapped lights"), world origin, …
- Plus **offset sliders**: percent of the half room size per axis (`offset% / 100 × half_extent`) — not mm.
- Unclamped: the anchor may sit outside the LED box.
- Screen Mirror is the exception: Reach/wave always start from each **display plane's centre**.

## 2. Origin-local UV — the default for effects

The anchor is at **0.5**. Each axis reaches out to the **farther face of the active grid**, multiplied by **Scale** (occupancy).

```
u = 0.5 + 0.5 * (x - origin.x) / hw      // hw = max(|origin.x - min_x|, |origin.x - max_x|) * scale
v = 0.5 + 0.5 * (y - origin.y) / hh
w = 0.5 + 0.5 * (z - origin.z) / hd
```

- Outside `[0,1]` → the LED is **unlit** (don't clamp onto the faces — that causes the "four quadrant" artifact).
- GLSL inverse: `l = p01 * 2.0 - 1.0; offset = l * vec3(hw, hh, hd)`.

Two helpers implement this — the same mapping, one with the effect's gizmo extras:

| Helper | Adds | Used by |
| --- | --- | --- |
| `SampleVolumeLocalUv01` (effect member) | Gizmo **rotation/shear**, per-axis **Effect scale X/Y/Z %**, volume shape (box / sphere / cylinder / cone) | Volume, Audio, Media (FolderVolume), Shader Field; strip colormap uses the same box via `GetVolumeHalfExtents` |
| `SampleGpuVolumeOriginLocal01` / `EffectGpuAtlasUvFromGrid` + `MakeEffectGpuAtlasHalfExtents` | Uniform Scale only (no effect instance to carry gizmo state) | Action RoomBox field clips (`Action::RoomGridFieldUv`, clip size = Scale) |

At rotation 0 and per-axis 100 % they give identical UVs.

## 3. Room UV — for surfaces only

The active grid box mapped to `[0,1]³`: front-left floor = `(0,0,0)`, right/ceiling/back = `(1,1,1)`.

```
NormalizeGridAxis01(value, min, max)   // clamped
SampleGpuRoomVolume01(x, y, z, grid, ...)
```

Use **only** for things that belong to the room's walls/floor/ceiling (Surface Ambient, room-edge fade, `sample: room` in a `.fs` header). Do **not** use it to place an effect origin.

## 4. Stratum Y — floor / mid / ceiling bands

`SampleStratumYNorm01(y, grid, origin)`: room height mapped to 0–1 with the **anchor's height at 0.5**. Feeds the height-band weights (`EffectStratumBlend`).

## 5. Distance-based effects (no UV)

Some engines measure real distance from a point instead of using a UV box:

- **Reactive** — rings from the key/button position, in grid units, sized against the zone diagonal.
- **Screen Mirror** — Reach/falloff from the plane centre, converted to mm with `grid.grid_scale_mm`.
- **Minecraft** — game telemetry projected around the anchor.

These must still read bounds from `GridContext3D` and mm from `grid_scale_mm` — never a hard-coded scale.

## Which one do I use?

| You're writing… | Use |
| --- | --- |
| A look that grows from the anchor (most effects) | Origin-local UV via `SampleVolumeLocalUv01` |
| A wall / floor / ceiling texture that ignores the anchor | Room UV via `SampleGpuRoomVolume01` |
| Floor vs ceiling colour bands | Stratum Y |
| Something radiating from a physical object | Distance in grid units from that object, normalized by a `GridContext3D` size |

If none fit, talk about it before adding a new space — a new space is how inconsistency starts.
