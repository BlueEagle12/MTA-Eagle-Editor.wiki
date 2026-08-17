# COL editing

Eagle edits GTA collision models as native primitives and triangle meshes. A
COL entry can contain bounds, spheres, boxes, a regular collision mesh, face
groups, and a shadow mesh. Packed COL files may contain several internal
models; the selected model identity is preserved during replacement.

## Open collision

Open a project COL from the Asset Browser, a selected definition, the Vehicles
workspace, or a DFF's paired collision action. When names match, Eagle can use
the definition's implicit COL assignment; explicit overrides take precedence.

Use a DFF overlay to compare visible geometry with collision. The overlay is a
reference and is not written into the COL.

## Selection modes

- **Vertex** selects triangle-mesh points.
- **Edge** selects connections derived from visible faces.
- **Face** selects collision triangles and exposes material/light editing.
- Native spheres, boxes, editable capsules, and rotated cuboids can be selected
  and transformed as primitives.

Deletion, duplication, merge-by-distance, bridging, face creation, and other
mesh operations use the same core shortcuts as DFF editing where applicable.

## Native primitives

### Spheres

A native collision sphere stores center, radius, material, flags, brightness,
and light values. It is compact and appropriate for round, simple collision.

### Axis-aligned boxes

GTA's native box is axis-aligned. Moving and resizing remain native; rotating
it converts the shape to an editable closed cuboid mesh. Returning a recovered
cuboid to zero rotation can reinstate a native box when its geometry qualifies.

### Capsules

GTA has no capsule primitive. Eagle writes two spheres plus a closed 16-sided
triangle cylinder and stores authoring metadata in EagleScene. Round and flat
edge modes change where the cylinder ends. See
[[Collision Capsules|Collision-Capsules]].

## Triangle collision

Triangle faces store a material index plus flags, brightness, and light values.
Use the collision-material picker to search known GTA material names/IDs and
apply values to selected faces or primitives.

Editing functions include:

- create/delete faces and vertices;
- extrude, duplicate, separate, bridge, and merge selections;
- merge compatible coplanar triangles during optimization;
- repair winding and remove invalid/degenerate faces;
- preserve material boundaries while simplifying suitable surfaces.

## Collision generation

Generate collision from the visible DFF when no suitable COL exists or when a
model has changed substantially. Presets control how aggressively geometry is
simplified and whether eligible closed shapes become native boxes/spheres.

The generator welds quantized seams, removes degenerate faces, respects
excluded materials, keeps necessary openings, and preserves distinct collision
materials. Flat decorative cards backed by solid walls may be removed, while
standalone floors/walls and real openings are retained.

Generated collision can be staged in the project's COL archive and assigned to
the definition. Shared detail/LOD assets are handled carefully so a low-detail
relationship does not erase necessary full collision.

## Bounds and validation

COL bounds affect broad-phase collision and loading. Eagle can calculate bounds
from visible DFF geometry, repair invalid offsets/headers, validate face groups,
and serialize the edited mesh to run a game-load-oriented parse check.

Validation reports:

- invalid face indices;
- degenerate triangles;
- orphan vertices;
- inconsistent bounds or section offsets;
- false face-group flags;
- vertex/face count limits;
- editable capsule/cuboid metadata that no longer matches generated geometry.

## Shadow collision

The shadow layer is a separate collision mesh used by GTA's shadow system.
Eagle can edit it directly or generate a closed skin from visible collision and
primitive shapes. DFF/EagleScene shadow-caster settings influence project-side
generation; see [[Shadow Casters|Shadow-Casters]].

## Optimization restrictions

Optimization is disabled while an editable capsule or rotated cuboid depends
on stable generated ranges. Convert, clear, or finish those primitives before
running a topology-changing optimization. Face-group serialization may reorder
triangles; Eagle uses stored vertex/range information to recover supported
editable shapes after reload.

## Stage and save

1. Validate the current edited representation.
2. Confirm DFF overlay alignment and material assignments.
3. Stage the COL replacement.
4. Save the owning loose file or IMG archive with a normal resource **Save**.
5. Reload and validate again.

**Save WIP** cannot safely retain every pending COL byte edit. Follow Eagle's
warning and either save the resource or discard the binary change.
