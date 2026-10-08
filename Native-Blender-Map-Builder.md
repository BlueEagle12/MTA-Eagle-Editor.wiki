# Native Blender map builder

Eagle Editor v0.1.8 can turn a saved Blender scene into an Eagle/MTA map
without DragonFF or the standalone MTA Tool Kit. Blender evaluates the scene;
Eagle owns the spatial slicing and RenderWare output.

## Requirements

- Blender 4.2 or newer.
- A saved `.blend` file.
- An open Eagle project.

Eagle checks the Blender installation directory selected in **Preferences** first, then `BLENDER_PATH`, `blender` on `PATH`, and common installation locations. Preferences can scan for installed versions and lets you select one. Set the directory or `BLENDER_PATH` when several versions are installed.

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

## Import settings

- **Visual chunk size** controls the world-space cell used to divide large
  source geometry. Smaller cells produce more streamable models but increase
  asset and placement count.
- **Split oversized meshes** lets Eagle clip geometry that cannot safely fit
  one chunk or RenderWare material limit.
- **Center generated model origins** moves each generated DFF origin nearer its
  geometry and compensates placements so the assembled scene stays aligned.

Start with the default chunk size. Reduce it for dense city/interior geometry;
increase it only when the resulting models remain within GTA limits and make
sense as streaming units.

## What Eagle builds

The native pipeline can create DFF geometry, TXD dictionaries, IMG archives,
zone definitions, and map placements. Identical evaluated Blender objects are
reused as instances when their geometry and scale match. Collision generation
is a separate Eagle step so you can choose an appropriate collision preset and
inspect the result before save.

Names are sanitized to fit IMG/RenderWare fields. Material-heavy chunks can be
split and compacted so no generated geometry exceeds GTA:SA's 152-material
limit.

## After import

1. Inspect the background-job summary and `logs/blender-import.log`.
2. Run Validation.
3. Check map scale, rotations, seams, materials, alpha, and instance reuse.
4. Generate and review collision and LODs.
5. Save, reload, and test the resource in MTA.

## Troubleshooting

The complete import log is saved as `logs/blender-import.log` inside the
project. Check that file first when Blender exits early or a generated asset is
rejected. Material-heavy output may be split so each RenderWare geometry stays
within GTA:SA's material limits.

Related guides: [[Asset Browser and IMG Archives|Asset-Browser-and-IMG-Archives]],
[[COL Editing|COL-Editing]], and
[[LOD Generation and Audit|LOD-Generation-and-Audit]].
