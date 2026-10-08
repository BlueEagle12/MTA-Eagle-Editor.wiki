# DFF editing

The Editing workspace opens one or more RenderWare DFF models in a dedicated
multi-model viewport. Changes remain editor-side until the model is staged and
its owning file or IMG archive is saved.

> [!CAUTION]
> Keep a source copy of important DFFs. Topology edits can invalidate authored
> fracture zones, component ranges, UV seams, normals, and external assumptions
> about vertex or face order.

## Open and select geometry

Open a project DFF from the Asset Browser. Stock GTA models are preview-only.
Use selection modes `1`, `2`, and `3` for vertices, edges, and faces.

- `Ctrl+A` selects the active geometry type.
- `Ctrl+Shift+A` clears the selection.
- `Ctrl+I` inverts within the active model/selection universe.
- `L` selects a connected face island under the pointer.
- Box selection can add, subtract, or toggle visible geometry.
- Hidden geometry is excluded from many selection and editing operations.

## 2DFX Effects

The **2DFX Effects** section reads and writes supported RenderWare 2DFX entries.
You can add a generic light or a GTA-compatible corona preset, select it in the
viewport, and edit position, color, size, range, show mode, reflection, shadow,
timing, view direction, and related flags.

Preset labels describe intended behavior such as traffic signals, lamps, and
alternating warning lights. Native GTA special cases may still require a
definition `nativeModel`; see [[Custom Traffic Lights|Custom-Traffic-Lights]].

## Face lighting

Face lighting tools work with vertex prelight colors and EagleScene lighting
metadata. They can assign or blend selected colors, import compatible prelight
data, and mark faces/materials for emitter or shadow behavior.

- Day and night vertex streams are kept separate when the DFF provides both.
- Missing prelight values can be generated without forcing unrelated authored
  data to black.
- Use [[Lighting and Baking|Lighting-and-Baking]] for project-wide evaluation.

## Breakable fracture zones

Fracture zones map selected faces into GTA's breakable-object extension. Auto
generation can propose zones, while manual mode uses the active face selection.
Any topology or material change marks existing fracture metadata stale; clear
or regenerate it before staging. See [[Breakable Props|Breakable-Props]].

## Materials and face textures

The material editor manages:

- texture and alpha-mask names;
- RGBA base color;
- ambient, diffuse, and specular surface coefficients;
- material/texture/face-scoped emitter and shadow settings;
- assignment of selected faces to a material slot;
- creation, duplication, cleanup, and compaction of material slots.

**Face Texture** changes only the selected faces. Eagle splits shared vertex
records when necessary so neighboring faces can retain their UV/material data.
The DFF's paired TXD supplies the texture picker.

GTA:SA limits a RenderWare geometry to 152 materials. Eagle validates that
limit and can split/compact suitable imported geometry, but a complex authored
hierarchy may require manual separation.

## Material animation

Materials can reference UV animation dictionaries stored in the DFF. The
editor assigns an existing animation, adjusts loop duration/speed, and supports
common scrolling workflows. A GIF import can create flipbook-oriented texture
animation data where supported.

## UV tools

UV editing supports vertex/edge/face selection, move/rotate/scale transforms,
numeric values, snapping, merging, splitting, and connected selection.

Projection tools include:

- face-aligned planar unwrap;
- dominant-axis box unwrap;
- world-scale projection across selected faces or matching project materials;
- neighbor blending for smoothing compatible UV boundaries;
- repeat/tile preview and world-space variation for large terrain materials.

World-scale UV processing uses transformed world distance so repeated instances
and shared map seams remain consistent. Preview the result before committing a
large project-wide operation.

## Mesh tools

Supported geometry operations include adding vertices, faces, planes, cubes,
and other primitives; extruding selections; deleting; duplicating; separating;
joining; bridging edges/vertices; merging by distance; and recalculating or
area-weighting normals.

Multi-geometry/component DFFs retain their frame hierarchy and atomic bindings.
Operations that would flatten or ambiguously rewrite that structure are
disabled; separate or target the intended geometry first.

## Boolean cutter

Add a movable box cutter, position/scale it with the gizmo, preview the
intersection, then choose **Apply**. Eagle splits intersected triangles at the
box boundary and removes geometry inside the cutter. Clear or apply the cutter
before staging. Boolean apply is restricted when the model's multi-geometry
layout cannot be edited safely.

## Pivots and placement compensation

Pivot tools bake a translation/rotation into the DFF (and paired COL when
applicable), then compensate every writable referencing placement so the model
stays in the same world-space position. Review repeated definitions and
external references before applying a project-wide pivot adjustment.

## LOD generator

The DFF-side LOD generator creates simplified geometry, texture atlases,
bounds collision, and assignments for the selected detail model. Tiled or
alpha-sensitive materials may remain outside a shared atlas to preserve
appearance. See [[LOD Generation and Audit|LOD-Generation-and-Audit]].

## Optimize and repair

The DFF optimization dialog exposes selectable passes such as safe cleanup,
unused-material removal, vertex welding, transparent-face ordering, cache-order
optimization, missing stream repair, and structural normalization. Run only
the passes needed for the finding you are fixing.

Normalized export preserves supported hierarchy, plugins, face order, BinMesh
data, material properties, secondary UVs, day/night prelight, 2DFX, UV
animation, and breakable data. Unsupported or incomplete structures are
rejected rather than silently flattened.

## Stage and verify

1. Clear unfinished transforms/cutters.
2. Review material, UV, hierarchy, and validation warnings.
3. Stage the replacement.
4. Preview the staged DFF in the complete map.
5. Save the owning archive/resource.
6. Reload and compare rendering, collision, LOD, and any native behavior.

## Internal elements in v0.1.8

**Separate Internal** turns selected faces into a named internal element in the same DFF. Internal pivot actions target the selection, element bounds, or origin, and can rotate pivot axes while preserving geometry placement. Use **Separate from Object** when a separate object is desired instead. Names are sanitized for RenderWare.

New 2DFX effects prefer the selected effect position, then selected geometry, as the starting position. The dedicated **Vehicle** tab contains the authoring tools described in [[Vehicles]].
