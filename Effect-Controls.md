# Effect Controls (shared slider contract)

Every effect shows the same core sliders. They must **mean the same thing everywhere**. Source: the "Slider feel" block in `shared/effects/SpatialEffect3D.h`.

| Slider | Range | Default | Meaning | Read it with |
| --- | --- | --- | --- | --- |
| **Speed** | 0–200 | 0 | Motion rate. **0 stops all time-based motion.** 100 ≈ 0.42 Hz, 200 ≈ 1.06 Hz | `GetMotionHz()`; `CalculateProgress(t)` = elapsed cycles; `GetMotionSeconds(t)` = Speed-scaled seconds (shader `u_time`) |
| **Frequency** | 0–200 | 0 | Hue / palette scroll rate (~0.11 Hz at 100). 0 stops hue cycling | `GetColorCycleHz()`; `GetColorCycleSeconds(t)` for palette scroll; `GetNormalizedFrequency()` for spatial density |
| **Detail** | — | 0 | With Frequency → hue band density, from one soft wrap to LED-tight rainbow | `GetHueBandDensity()`, `GetScaledDetail()` |
| **Size** | 0–200 | 100 | **Feature size** inside the effect (ring width, blob size). 1.0 at 100 | `GetNormalizedSize()` |
| **Scale** | 0–300 | 100 | **Occupancy** — how much of the room the effect fills from the anchor. 100 = reach the far face | `GetNormalizedScale()` |
| **Effect scale X/Y/Z %** | — | 100 | Per-axis occupancy | via `SampleVolumeLocalUv01` |
| **Effect rotation (°)** | — | 0 | Rotates the effect volume (gizmo) | via `VolumeWorldDeltaToLocal` |
| **Effect center offset (%)** | ±100 | 0 | Moves the anchor; percent of half room per axis | `GetEffectOriginGrid()` |

## Rules

1. **Speed 0 = still.** No hidden minimum rates (`0.02`, `0.05`, `0.35` floors) that keep things moving.
2. **Never mix Scale into Size.** Scale changes *where* the effect is; Size changes *what it looks like inside*.
3. **Read sliders through the getters**, not `effect_speed / 100` by hand — the getters hold the curves.
4. If two or more effects need the same knob, make it a shared global, not two private sliders.

Engines that don't follow these today are listed in [Consistency Audit](Consistency-Audit).
