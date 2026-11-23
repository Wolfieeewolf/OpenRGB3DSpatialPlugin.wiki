# Using the 3D View

If you've used Blender or 3ds Max, this will feel familiar. The view only moves the **camera** — it never changes how effects are calculated.

## Camera

| Do this | To |
| --- | --- |
| Right-drag | Orbit around the room |
| Middle-drag, or Shift + right-drag (trackpads) | Pan |
| Mouse wheel or trackpad pinch | Zoom |
| Left-drag on empty floor | Slide the camera target along the floor |
| **F** | Frame the selected object |
| **Home** | Reset camera and room spin |

## Selecting and moving things

Left-click a device (or display plane, reference point, …) to select it. A **gizmo** appears on it.

| Key | Gizmo mode |
| --- | --- |
| **W** | Move (arrows) |
| **E** | Rotate (rings) |
| **R** | Scale |
| **Y** | Skew |
| **T** | Freeroam (drag anywhere) |

- **Click the sphere in the middle of the gizmo** to cycle through the modes. If you can't drag something where you want, you're probably in the wrong mode.
- Drag a single arrow / ring to move or rotate along just that axis.
- **Q** toggles **snap to grid**; rotation can snap to 15°.
- **Esc** clears the selection. **Delete** / **Backspace** removes the selected device from the scene.

Prefer typing numbers? The side panel (**Scene object** tab) has position (mm) and rotation (°) fields for the selected object.

## Getting the layout right

- Measure roughly — a few centimetres off is fine.
- Set **LED spacing (mm)** for strips if you know it. Without it, controllers assume **10 mm** between LEDs.
- Face devices the way they face in reality (e.g. a wall strip on the left wall should be on the left wall of the model).
- For a PC case, build a **Custom Controller** in **Object Creator** with the parts inside, so they move together.

The technical side (grid units, room axes) is in [Layout and Viewport](Layout-and-Viewport) and [Spatial Math](Spatial-Math).
