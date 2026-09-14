# Contributing

Day-to-day work is on **GitHub**. GitLab is a mirror/backup.

- Fork → branch from `main` → PR on GitHub  
- Full rules: [CONTRIBUTING.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/CONTRIBUTING.md)

## Before you touch spatial code

Read [Spatial Math](Spatial-Math) and the full [PluginSpatialMeasurement.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/PluginSpatialMeasurement.md).

Do **not**:

- Add legacy / migration loaders for old JSON
- Bypass `GridSpaceUtils` for distance conversion
- Call `CalculateColorGrid` from stack/render code (use `EvaluateColorGrid`)
- Edit the `OpenRGB/` submodule unless that is the intentional change

## Issues

Use GitHub issue templates (bug / feature). Include OpenRGB version, plugin version, OS, and steps.
