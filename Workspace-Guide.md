# Workspace guide

The workspace tabs change both the side panels and the meaning of viewport
input. Cameras are stored separately for Preview, Editing, and Vehicles, so
changing a detailed asset view does not destroy the map camera.

## Workspace reference

| Workspace | Main purpose |
| --- | --- |
| **Preview** | Inspect the complete loaded map, select placements, edit element properties, organize groups, and review LOD links. |
| **LOD Audit** | Find uncovered or suspicious detail objects, preview draw-distance coverage, inspect HD/LOD associations, and start LOD generation. |
| **Texture Review** | Review project texture usage and visual/material concerns across loaded assets. |
| **Scene** | Work with scene-level project content and metadata rather than one binary asset. |
| **Vehicles** | Browse stock/custom vehicles, preview components and lights, manage categories/dictionaries, edit collision, and export vehicle DFFs. |
| **Validation** | Scan definitions and assets, group findings by category, navigate to problems, and start targeted repair or optimization jobs. |
| **Editing** | Open DFF and COL assets in the multi-model mesh workspace; edit geometry, materials, UVs, effects, collision, and staged archive replacements. |
| **Collisions** | Review collision assignments and collision-focused project operations. |
| **Lights** | Add, select, transform, import, export, and configure project lights. |
| **Bake** | Preview and write vertex-light channels using project lights, emitters, shadows, quality settings, and day/night controls. |
| **Water** | Add, duplicate, edit, snap, delete, and export water surfaces to `water.dat`. |
| **CULL** | Author volumes that hide map water while the local player is inside them. |
| **Race** | Create race tracks/subtracks, edit checkpoints, and generate or select radar artwork. |
| **Simulate** | Walk or drive through the loaded scene for an editor-side behavior and scale check. |

## Common viewport functions

### Camera modes

- **Freeroam** moves the camera independently with `W A S D`, `Q`, and `E`.
- **Focus** orbits the current selection. Press `.` to frame the selected item.
- Right mouse drag looks around; middle mouse drag pans.
- Hold `Shift` for faster camera movement and `Alt` for slower precision
  movement where supported.

### Transform tools

- **Select** changes selection without showing a transform gizmo.
- **Move** translates selected placements or editable items.
- **Rotate** rotates supported selections.
- **Scale** resizes supported mesh selections and CULL volumes; placement scale
  support depends on the target format.
- **World** axes stay aligned to the map; **Local** axes follow the selection.

### Selection and organization

Use `Shift` to add/remove items, `Ctrl`-drag for box selection, and
`Ctrl` + right-click for the placement context menu. Groups organize editor
selection without changing the binary asset. Hiding an item affects the editor
view; deleting marks the placement for removal and can be undone before save.

### Element properties

The properties area is split into:

- **Element** — placement ID, transform, interior/dimension, LOD and behavior
  values applicable to the selected element.
- **Settings** — project or tool settings associated with the current context.
- **History** — named undo/redo entries for the active editing scope.

## Render modes and overlays

- **Shaded + Textures** is the normal authored-material preview.
- **Unshaded + Textures** removes scene lighting when checking base textures.
- **Collision Classification** colors surfaces by collision/material
  classification to help find incorrect or missing collision assignments.
- LOD display modes switch between normal detail, LOD-focused, and association
  views. Press `L` outside Editing to cycle the available modes.

## Background operations

Blender import, saving, asset optimization, DFF repair, collision generation,
LOD generation, lighting bakes, texture conversion, vehicle building, and IMG
writes run as controlled background jobs. While one owns affected project
files, conflicting save or edit actions are intentionally blocked. Watch the
status bar and open its log when a job reports warnings or errors.

See [[Controls]] for the complete shortcut reference.
