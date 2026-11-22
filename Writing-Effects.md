# Writing Effects

Most new looks are **content files**, not C++. Pick the engine, write a `.fs` / `.kernel`, drop it in the presets folder, restart OpenRGB. Porting tips: [`Documentation/shader-conversion.md`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/shader-conversion.md).

## Which engine?

```text
Soft 3D field (plasma, shells, noise)   → Volume        effects/volume/*.fs
Beat / spectrum driven                  → Audio         effects/audio/*.fs
Image / GIF / texture                   → Media         effects/media/*.fs
2D shadertoy-style look into the room   → Shader Field  effects/shader-field/*.fs
1D strip chase / comet                  → Patterns      effects/patterns/*.kernel
Timed show / event                      → Action Editor → Triggers or Movie Sync
```

## File shape

A `.fs` file is a **header** (`key: value` lines, `#` comments) then a **versionless GLSL body** (the plugin adds `#version 410 core`).

- Core GLSL only: `texture()`, no `texture2D` / `attribute` / `varying` / `gl_FragColor`.
- Don't name things `layout`, `packed`, `flat`, `shared` (reserved).
- Header keys: `name`, `class`, `category`, `description`, `global:` (which shared sliders show), `slider:` (custom knobs), `pattern:` (combo items), `sample: room`, …

## Volume / Audio / Media: `volumeMain`

```glsl
void volumeMain(out vec4 out_color, in vec3 p01)
```

- `p01` is **origin-local UV** ([Coordinate Spaces](Coordinate-Spaces) §2): anchor at `0.5`, X right / Y up / Z back, `[0,1]` = the scaled effect box. Get an offset from the anchor with `vec3 l = p01 * 2.0 - 1.0;`.
- With `sample: room` in the header, `p01` is **room UV** instead (front-left floor = 0).
- `u_params[0]` = **progress** (elapsed cycles, already scaled by Speed — 0 when Speed is 0). **Use this for motion.**
- `u_time` = **Speed-scaled seconds** (real seconds at Speed 100, 0 at Speed 0). Safe to animate on directly.
- `out_color`: interpretation depends on the `finish:` the header selects (RGB direct, or intensity/plasma/hot channels the engine colours).

## Shader Field: `spatialMain`

```glsl
void spatialMain(out vec4 out_color, in vec2 frag_coord)
```

- 2D; the engine projects it onto the room (floor / walls / sphere …) from the origin-local position.
- `u_time` = Speed-scaled seconds, same as every engine. Shadertoy `iTime` → `u_time` works directly; Speed 0 freezes it.
- `u_params[4..7]` = your own `param:` lines beyond the first four. Each matching `slider: name min max default [pct] | Label | tooltip` line becomes an on-screen slider (pct → value / 100), saved with the effect.
- `u_resolution`, `u_params[0..3]` = zoom / contrast / hue / detail.

> `u_time` means the same thing in every engine: **Speed-scaled seconds** (Shadertoy `iTime`). Hue / palette scrolling in C++ follows Frequency the same way (`GetColorCycleSeconds`).

## C++ effects

Subclass `SpatialEffect3D` and implement `CalculateColorGrid(x, y, z, time, grid)`:

- `x, y, z` = grid units (RoomGrid). `grid` = bounds + `grid_scale_mm`.
- Get the anchor with `GetEffectOriginGrid(grid)` — never compute your own.
- Normalize with the shared helpers (`SampleVolumeLocalUv01`, `SampleGpuRoomVolume01`, `SampleStratumYNorm01`) — never `(x - grid.min_x) / span` by hand.
- Time: `CalculateProgress(time)` / `GetMotionHz()` / `GetColorCycleHz()` — see [Effect Controls](Effect-Controls).
- Need mm? `grid.grid_scale_mm` or `GridUnitsToMM`. Never a literal `10`.

## Setting names

A look's `slider:`, `combo:` and `pattern_key:` names are saved next to the built-in settings, so they must not reuse a built-in name (`speed`, `size`, `smoothing`, `edge_profile`, `offset_x`, ...). `scripts/smoke_presets.py` fails on a clash. Modes are saved by name: renaming one makes saved layers open on the first mode.

## Checklist before a PR

- [ ] Speed 0 freezes motion; Frequency 0 freezes hue.
- [ ] Scale moves the boundary; Size changes the feature — not swapped.
- [ ] Anchor at a corner and at the centre both look right (no mirrored quadrants).
- [ ] Rotation and per-axis Effect scale do what the gizmo shows.
- [ ] Looks the same in the LED output and on the room-grid overlay.
