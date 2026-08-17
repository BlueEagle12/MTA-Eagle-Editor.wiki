# Native Blender map builder

Eagle Editor v0.1.6 can turn a saved Blender scene into an Eagle/MTA map
without DragonFF or the standalone MTA Tool Kit. Blender evaluates the scene;
Eagle owns the spatial slicing and RenderWare output.

## Requirements

- Blender 4.2 or newer.
- A saved `.blend` file.
- An open Eagle project.

Eagle checks `BLENDER_PATH`, then `blender` on `PATH`, followed by common
installation locations. Set `BLENDER_PATH` to the exact executable when more
than one Blender version is installed.

## Import workflow

1. Drag a `.blend` file onto the editor, or choose **Import Blender**.
2. Choose the visual chunk size, whether oversized meshes may be split, and
   whether generated model origins should be centered.
3. Start the import and wait for the background build to finish.
4. Review the generated definitions and placements, generate collision where
   needed, then save the project.

Blender evaluates modifiers, armatures, shape keys, normals, UV sets, vertex
colors, materials, and instances once. Eagle then clips oversized geometry,
serializes DFF files, builds TXD dictionaries and IMG archives, and writes zone
definitions and map placements. Reused evaluated models remain instances when
their geometry and scale allow it.

Each Blender definition keeps its TXD setting; `texture` is the default. The
release package also contains `eagle_mta_toolkit.zip` for Blender-side authoring
metadata.

## Troubleshooting

The complete import log is saved as `logs/blender-import.log` inside the
project. Check that file first when Blender exits early or a generated asset is
rejected. Material-heavy output may be split so each RenderWare geometry stays
within GTA:SA's material limits.
