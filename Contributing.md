# Contributing

Day-to-day work is on **GitHub**. GitLab is a mirror/backup.

- Fork → branch from `main` → PR on GitHub  
- Full rules: [CONTRIBUTING.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/CONTRIBUTING.md)

## Before you touch spatial code

Read [Coordinate Spaces](Coordinate-Spaces), [Effect Controls](Effect-Controls), [Spatial Math](Spatial-Math) and the full [PluginSpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md).

Do **not**:

- Add legacy / migration loaders for old JSON
- Bypass `GridSpaceUtils` for distance conversion
- Call `CalculateColorGrid` from stack/render code (use `EvaluateColorGrid`)
- Add a CPU fallback beside a GPU path (LEDs and the grid overlay must read the same GPU data)
- Edit the `OpenRGB/` submodule unless that is the intentional change

## New looks

Looks are content files in the presets repo, not C++. See [Writing Effects](Writing-Effects).

## AI tools

AI-assisted work is welcome and may be credited in commits. You own what you submit, so test it in OpenRGB first.

## Issues

Use GitHub issue templates (bug / feature). Include OpenRGB version, plugin version, OS, GPU / driver, and steps.
