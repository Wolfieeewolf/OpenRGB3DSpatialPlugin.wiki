# Consistency Audit

Where engines currently map or time things differently from the shared contract ([Coordinate Spaces](Coordinate-Spaces), [Effect Controls](Effect-Controls)). Audited 2026-11-21 against `main`. Each item says what differs, why it matters, and the proposed fix.

**What is already consistent:** every effect class gets its anchor from `GetEffectOriginGrid`; all mm conversions go through `GridSpaceUtils` / `grid.grid_scale_mm` (no stray `/ 10` spatial hacks); RoomGrid axes have no flips in any engine; Volume, Audio, Media and Shader Field all share `SampleVolumeLocalUv01`.

---

## 1. Actions map the room differently from effects — **fixed**

> **Fixed (2026-11-22):** RoomBox field clips (volume / particle / ribbon / built-in GPU) now resolve their origin in grid units with `ResolveClipOriginGrid` (anchor or named reference point + offset % of half room, as `GetEffectOriginGrid`) and sample `room_position` through `RoomGridFieldUv` → `SampleGpuVolumeOriginLocal01`, with clip size as Scale. LEDs outside the clip box stay unlit. `BindClipOrigin` replaces the three copy-pasted origin blocks and gives the field samplers an identity remap for these clips. LED paint and timeline thumbnails share the same mapping. Device-local, track-union and sequence play bounds are unchanged on purpose. At default anchor/offset/size the result is identical to before. The original finding is kept below for reference.

The Action fields (`volume-field`, `particle-field`, `ribbon-field`) play the **same `.fs` shaders** as the Volume engine, but through their own coordinate path in `engines/actions/ActionApplierSpatial.cpp` + `ActionSpatial.cpp::ResolveClipOrigin01` + `RemapSample01`:

| | Effects (`SampleVolumeLocalUv01`) | Actions |
| --- | --- | --- |
| LED position | `room_position` | `world_position` |
| Bounds | active `GridContext3D` (manual room) | room bounds **expanded to include every LED** |
| Normalize | shared helper | private `flat_norm` (clamped, 2 %-of-diagonal degenerate threshold) |
| Anchor | grid units, unclamped | room UV, **clamped 0–1** |
| Reach from anchor | distance to **farther** face × Scale | **half the room span** ÷ size, same on every axis |
| Rotation / per-axis scale | yes | no |

**Effect:** the same look at the same anchor fills a different part of the room as a stack effect vs an Action clip; anchors near a wall behave differently; anchors outside the room snap to the wall.

**Fix:** give `ActionApplierSpatial` a `GridContext3D` built the same way as the render loop, resolve clip origins in grid units, and sample with `EffectGpuAtlasUvFromGrid` + `MakeEffectGpuAtlasHalfExtents` (clip size as Scale). Then delete `flat_norm` and `RemapSample01`.

## 2. Two origin-local helpers with different features — **fixed**

> **Fixed (2026-11-22):** the strip colormap now builds its coordinates from the effect's own volume box (`GetVolumeHalfExtents` — Scale, per-axis Effect scale, rotation) and zooms by **Size** as a feature size, so palette bands track the `volumeMain` field. Reactive now passes the rotated position like every other caller. The contract comment in `SpatialEffect3D.h` now names the right helpers. At Scale 100 / per-axis 100 the look is unchanged; with other values the strip now stretches with the effect box. The original finding is kept below for reference.

`SampleVolumeLocalUv01` (Volume / Audio / Media / Shader Field) applies gizmo rotation, per-axis **Effect scale X/Y/Z %**, and volume shape. `SampleGpuVolumeOriginLocal01` / `StripColormapLocalAxes` (Patterns strip colormap, grid overlay) apply uniform scale only, and clamp minimum scale at 0.05 instead of 0.01.

**Effect:** on Patterns, the per-axis scale and rotation sliders do nothing (or only partly); the overlay can disagree with the LEDs when those sliders are used.

**Fix:** make `SampleVolumeLocalUv01` the single origin-local entry point (it reduces to the atlas helper at rotation 0 / 100 %), route the strip colormap and overlay through it, and make the atlas helper a private building block. Update the contract comment in `SpatialEffect3D.h`, which currently says Shader Field uses the atlas helper (it uses `SampleVolumeLocalUv01`).

## 3. `u_time` means three different things — **fixed**

> **Fixed (2026-11-22):** every engine now sends `u_time` = **Speed-scaled seconds** (`GetMotionSeconds`: real seconds at Speed 100, 0 at Speed 0) — Shadertoy `iTime` semantics. Shader Field switched from radians; its 39 presets had their `u_time` constants rescaled so they look exactly as before. Volume / Media send `GetMotionSeconds`; `harmonic-pulse` and `surface-ambient` now multiply by the Speed-100 reference (`harmonic_motion` / new `motion_hz_ref` param) and are unchanged at any Speed; Media scroll / spin rates no longer apply Speed a second time (unchanged at Speed 100, follow the shared curve elsewhere — they used to stop speeding up above 100). Actions already sent clip seconds × clip speed, which matches. Original finding below.

| Engine | `u_time` | Speed applied via |
| --- | --- | --- |
| Volume / Audio / Media | wall-clock seconds | `u_params[0]` = progress |
| Shader Field | `time × GetMotionHz() × 2π` | already in `u_time` |
| Action fields | clip ms × 0.001 × tool speed | already in `u_time` |

**Effect:** a shader author can't move a look between engines without rewriting its timing, and a Volume `.fs` that animates on `u_time` alone keeps moving at Speed 0.

**Fix:** pick one meaning for every engine — recommended: `u_time` = **Speed-scaled seconds** (`progress / base_hz`, 0 at Speed 0), keep `u_params[0]` = progress for existing files, and document it. Then audit the ~3 Volume presets that use `u_time` (`harmonic-pulse`, `shell-pattern`, `surface-ambient`) — they currently multiply by `u_params[0]` themselves.

## 4. Hard-coded rate that ignores Speed — **fixed**

> **Fixed:** `beat_slot` steps on `GetMotionSeconds` (same at Speed 100, frozen at 0). The sweep also fixed `phase37` (same issue). Original finding below.

`FolderVolumeEffect.cpp` (`beat_slot = floor(time * 2.5f)`) steps colour slots at a fixed 2.5 Hz regardless of Speed. It's overridden for `beat` / `low_punch` audio presets, but other looks on that path still step at Speed 0.

**Fix:** derive from `CalculateProgress(time)` (or `GetColorCycleHz()` if it's a hue step).

## 5. Reactive speed — **documented exception**

> **Decision:** Reactive already uses the shared Speed curve (`GetNormalizedSpeed`, the same one behind `GetMotionHz`). Its only difference is that Speed 0 gives the slowest ripple rather than freezing: ripples are a response to input, not ambient animation, so freezing them would make the effect do nothing. Original finding below.

Reactive waves use `GetNormalizedSpeed()` into their own kinematics (`ComputeWaveKinematics`), not `GetMotionHz()`. Distances are grid units sized against the zone diagonal rather than an occupancy box. This is reasonable for key-press ripples, but Speed 100 won't feel like Speed 100 elsewhere.

**Decision needed:** keep as a documented exception, or map Speed through `GetMotionHz()` so the same number means the same pace.

## 6. Documented exceptions (fine as they are)

- **Screen Mirror** samples `world_position` with world bounds and radiates from the display plane centre, not the Spatial Anchor — it's anchored to a physical screen.
- **Room UV** (`sample: room`) — intentionally ignores the anchor for wall/floor/ceiling looks.

---

## Plugin-wide sweep (2026-11-22)

Checked every engine and shared effect file for: hand-rolled normalization, private origins, raw time that ignores Speed/Frequency, hard-coded mm, `world_position` sampling, axis flips, direct slider reads. Fixed:

| Where | Problem | Fix |
| --- | --- | --- |
| `ApplySpatialSamplingQuantization` (Resolution slider) | Clamped positions into the room before snapping, so LEDs **outside** the box got lit | Snaps unclamped — outside stays outside (unlit) |
| Strip colormap / Patterns | Kernel motion ran on wall time (ignored Speed); animated palettes cycled hue at a fixed rate (ignored Frequency) | Motion uses `GetMotionSeconds`; palette hue uses new `GetColorCycleSeconds` via `ResolveEffectStripKernelColor` |
| Patterns (all engines) | Seven different recipes mixed the pattern with the effect's hue / value (pattern bands and animation were bent; one used Scale instead of Size); the grid overlay ignored patterns and showed the effect's plain colours (default red / blue); overlay kept only 4 colour stops | One rule: `ResolvePatternColor` × effect value. Overlay uploads the pattern strip + palette and applies the same rule; 8 colour stops |
| FolderVolume `phase37` param | Advanced at Speed 0 | `GetMotionSeconds` |
| FolderVolume depth finish | Radius used the uniform-scale box while the sample used the volume box | Uses `GetVolumeHalfExtents` |
| Shader Field side walls (Left / Right, triplanar & cube X faces) | Mapped height to u → image rotated 90° vs front / back walls | `v` = up on every wall, `u` = viewer's right (left `1−z`, right `z`); labels now "Z–Y" |

Clean: no direct `effect_speed / 100` reads, no stray mm conversions, every effect anchors through `GetEffectOriginGrid`, `world_position` only used for bounds. The earlier claim that the overlay used the uniform-scale helper was wrong — it already uses the volume box. Also: Action tools load their own toolbox `.fs` files (same engine and format as Volume, not the same files).

## Presets repo sweep (2026-11-22)

Checked all `.fs` / `.kernel` / `.fx` / JSON against the plugin parsers: header keys, `global:` tokens, every `param:` name vs `ParamValue`, `slider:` ↔ `param:` pairing, GLSL rules (`#version`, legacy built-ins, reserved names), kernel index uniqueness, JSON validity (38 files). Fixed:

- **`patterns/candle.kernel`** used `smooth` (reserved GLSL qualifier) as a variable → renamed `smooth_n`.
- **5 Shader Field looks** (`_example_plasma`, `aurora_wash`, `energy_ring`, `scan_sweep`, `star_sparkle`) declared extra `slider:`/`param:` lines the engine ignored, so `u_params[4]` was always 0. Shader Field now feeds header slider **defaults** into `u_params[4..7]` (`LoadExtraParamDefaults`), so they render as authored.
- **`volume/noise_fire_column.fs`** retune had floors so Fuel 0 still burned at ~50 %; now a curve only (0 = off), mid-slider boost kept.
- 39 Shader Field + 1 Volume (`surface-ambient`) presets updated for the `u_time` contract (item 3).

## Open — next

1. **Grid overlay coverage (GPU only — no CPU fallback, by design).** Each engine gets its own GPU overlay layer; the shared box comes from `SpatialEffect3D::FillOverlayVolumeFrame` so every layer lines up with its LEDs.
   - **Done (2026-11-22):**
     - **Shader Field** now draws on the overlay: its GPU frame is uploaded as a `KindProjected2D` layer and projected in the overlay shader (`projectUv`, a mirror of `ShaderField::SampleUv`).
     - **FolderVolume finishes:** `audio` (7 looks), `spiral` and `depth` now have GPU finishes (`FinishAudio`, `FinishSpiral`, `depth_shade`) instead of a plain palette.
     - Fixed a mismatch in **`hex` with Rainbow off** (13 looks): the overlay coloured by value, the LEDs by the hue channel — new `FinishHexPalette`.
     - **`hex`+`atlas`** now honours Rainbow off like the LEDs.
   - **Level of match:** overlay finishes reproduce the core colour rule (value / hue / palette / hue scroll / brightness curve). Spatial hue modifiers the LEDs layer on top (`ApplySpatialRainbowHue`, strata motion, edge fade, strip colormap) are not on the overlay yet, for any finish.
   - **Screen Mirror — done (2026-11-22):** `KindScreenMirror` layer. Up to 4 display planes' capture frames are stacked in one texture (downsampled to ≤320×180 for the overlay). GLSL mirrors `ScreenMirror::CalculateColorGrid` per plane: `SpatialMapToScreen` (convex), capture zones, black-bar crop, Reach `FalloffWeight`, `GradeRgb`, nearest-pixel `texelFetch`, weighted average across planes. The calibration pattern shows too. Not on the overlay: wave delay (needs frame history) and smoothing (per-LED over time); only one Screen Mirror layer is drawn at a time.
   - **Reactive — done (2026-11-22):** `KindReactive` layer. The per-wave numbers (radius, sigma, envelope, distance fade, core, press glow) were pulled out of `WaveSampleEnergy` into one `ComputeWaveFrame` used by both the LEDs and the overlay. Up to 32 waves go to the GPU as a 4 × N RGBA32F texture; GLSL does spread mode / footprint shape / look / glow / soft-OR and the energy-weighted colour driver (rainbow or cyclic palette). Not on the overlay: the strip-colormap colour option and the spatial rainbow/palette modifiers; only one Reactive layer is drawn at a time; palette limited to 4 colours.
   - **Movie Sync / Actions / Triggers field clips — done (2026-11-22):** after a RoomBox field clip (volume / particle / ribbon / built-in GPU) paints its LEDs, `ApplyPackFrame` exports that same prepared GPU field (`*_field::ExportAtlasRgba8`) as a volume-atlas layer framed exactly like `RoomGridFieldUv` (clip origin + `MakeEffectGpuAtlasHalfExtents`, clip size = Scale), brightness = modulated clip intensity, MAX blend (later tracks only overwrite lit LEDs). Action preview no longer clears the overlay. Not on the overlay: device / track-union / sequence clips, media and axis-wipe clips, and the clip UV transform.
   - **ABI guard:** `GpuRoomGridOverlayLayer::abi_size` (first member) + `OverlayLayerAbiOk()` in every filler. A plugin build mixing `.obj` files compiled against different versions of the struct now skips the layer instead of corrupting memory — the cause of the 2026-11-22 Screen Mirror crash (stack-object layout mismatch in `RefreshGpuRoomGridOverlay`).
   - **Minecraft — done (2026-11-22):** `KindMinecraft` layer. `MinecraftGame::FillOverlayLayer` computes the per-frame numbers from the same telemetry snapshot as `RenderColor` (health / hunger / air / durability colours, fills and mixes; damage flash amount and player-local direction); the Room Ambilight sparse cubemap is repacked into a 2D texture and sampled in GLSL with the same nearest-texel + 3-ring neighbour search. The cubemap only holds LED directions (the mod raycasts those), so Room Ambilight on the overlay is lit around LED directions and dark elsewhere — same data the LEDs see. Index strip mode needs LED order, so overlay points use the LED path's "strip not mappable" fallback colour.
   - **Every engine now has a GPU overlay layer.**
2. **No per-effect defaults.** Every look starts at Speed / Frequency / Detail = 0 (still, single colour), which is why many look flat until tweaked. Plan: a `defaults:` header key (e.g. `defaults: speed=60 detail=50 frequency=20`) applied when a look is first added (never over a saved profile), plus a **"Save as default"** action so settings tuned by eye can be written back into the preset file.
3. **Shader Field extra sliders — done (2026-11-22):** header `slider:` lines for params beyond the first four now show as rows under Contrast / Hue (`LoadExtraParamSliders`), drive `u_params[4..7]`, and save per effect under `shader_extra` (profile round-trip like every other setting). Unsaved values fall back to the file's default.
4. **Per-effect defaults — dropped** (decision 2026-11-22): OpenRGB profiles plus the plugin's own stack presets already store tuned settings. Follow-up: check those saves round-trip every engine's settings consistently.

## Saves and OpenRGB profiles (2026-11-22)

The plugin stores its layout and effect stack inside the OpenRGB profile, through OpenRGB's own hooks (`OnProfileAboutToLoad`, `OnProfileLoad`, `OnProfileSave`). Every engine's saved keys were compared with its loaded keys, including nested Audio, Minecraft, Screen Mirror, pattern and relay settings. Found by reading the code and fixed:

| Problem | Now |
| --- | --- |
| A loaded profile never resumed playback | The profile stores `playing`; after a load it starts silently, waits for devices that attach late, and Stop cancels it |
| A layer whose effect is not installed was dropped, then deleted by the next save (profile or any stack preset) | Kept as saved and written back at its position; removing the last layer clears it |
| A failed save returned an empty object, which OpenRGB stores | Returns the last payload that saved or loaded without error |
| Audio `smoothing` shared a key with the Output Smoothing slider | Audio uses `audio_smoothing` |
| `breathing-sphere` combo shared `edge_profile` with the built-in Edge profile | `breathing_edge`; the presets smoke test rejects clashes |
| Volume sliders and combos kept showing defaults after a load | Refreshed from the loaded values, without sending change signals |
