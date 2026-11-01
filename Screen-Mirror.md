# Screen Mirror

Ambilight-style lighting from a display plane into the 3D room. Full engine notes: [effects-engines.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effects-engines.md) · math: [PluginSpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md).

## Setup (short)

1. Add a **display plane** sized to the physical screen (mm) and posed in the room.
2. Pick the capture source (monitor / window path on your OS).
3. Use **Reach** / wave from the **plane centre** — Screen Mirror does **not** use the layer Spatial Anchor.
4. Optional **calibration** colours on the plane: TL red, TR green, BR blue, BL yellow (buffer-upright).

## UV mapping (current)

`SpatialMapToScreen` uses an **outside / convex** sphere map from the plane centre (Newell dual with `pz − 1`).

- Intent: light reads as an extension of the screen pushing **out** into the room.
- Trade-off: clips that dive *into* a tunnel / “suck into the glass” will feel wrong. That is accepted — ambilight is meant to send light out, not recreate into-the-screen perspective.
- **Reach** owns 360° brightness falloff; wave / time-to-edge still adds travel delay.

Capture stays on the **CPU**; soft room fields elsewhere often use a GPU volume atlas.

## If it looks wrong

- Blank: capture permission / wrong monitor / plane not in the active effect stack.
- Upside-down preview only: check calibration overlay orientation (LED mapping may still be fine).
- Far walls stay dark: raise Reach; confirm plane size/pose vs room mm.
- Tunnel / suck on “into screen” shots: expected with convex mapping — not a bezel/depth bug to “fix” with hacks.
