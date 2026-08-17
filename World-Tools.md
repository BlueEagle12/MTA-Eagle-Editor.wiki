# World tools

Eagle's world workspaces edit project-level content rather than one DFF/COL.
They share the map viewport and project history but write different runtime or
editor metadata.

## Scene

The Scene workspace is the project-level view for content stored outside a
single binary asset. Use it when the task concerns the assembled world,
placements, or EagleScene metadata rather than a DFF's internal triangles.

The Preview workspace remains the best place to select ordinary placements and
edit their definition/element properties. Scene-level changes should be saved
with the rest of the project so map data and EagleScene revisions stay aligned.

## Water

The Water workspace edits GTA water surfaces.

- **Add** creates a surface near the current working position.
- **Duplicate** copies the selected surface before repositioning it.
- **Delete** marks the selected surface for removal.
- **Write .dat** exports current water geometry to `water.dat`.
- Edge snapping aligns a moved edge with a nearby compatible parallel edge;
  disable it for free placement.
- Position, height, type, and corner values must be finite; invalid text values
  are rejected.

Register `water.dat` in the resource's `meta.xml` and keep any map water offset
consistent with the Eagle Loader resource. Preview seams and height transitions
after export.

## CULL

The CULL workspace creates axis-aligned water-hide volumes.

- **Add**, **Duplicate**, and **Delete** manage zones.
- Move changes a zone's center.
- Scale changes its bounds.
- **Write .map** writes `cull.map`.
- A normal project save installs/updates `eagle_cull.lua` and required
  `meta.xml` client entries.

At runtime, entering any volume moves map water elements to dimension `65535`;
leaving the final overlapping volume restores their original dimensions. See
[[Water Cull Volumes|Water-Cull-Volumes]].

## Race

The Race workspace authors tracks and radar support.

- **New Track** and **Delete Track** manage the track list.
- Laps and checkpoint radius controls adjust race rules.
- **Previous** and **Next** navigate checkpoints/subtracks.
- **Add Subtrack** creates another route within the selected track.
- Point tools delete/clear checkpoints, raise/lower Z, and reorder points.
- **Browse Radar** selects existing artwork.
- **Auto Radar** generates radar coverage from the project/world extent.

Use the viewport placement mode to lay out checkpoints in travel order. Review
vertical placement, radius, route direction, repeated intersections, and every
subtrack before saving.

## Simulate

Simulate provides an editor-side scale and navigation check inside the loaded
scene.

- `W A S D` moves the simulated player or steers/drives a vehicle.
- Hold `Ctrl` for slow walking.
- `Space` jumps while grounded.
- Hold `Shift` to fly upward when supported by the simulation state.
- `F` enters the nearest vehicle or exits the current vehicle.
- `Escape` pauses and returns control to the editor camera.

Simulation is not an MTA server and cannot reproduce every GTA native special
case, multiplayer synchronization rule, Eagle Loader allocation decision, or
scripted resource behavior. Use it to catch scale, placement, collision, and
route problems early, then test the saved resource in the target MTA build.

## Saving world tools

Water, CULL, Race, map placement, and EagleScene changes participate in project
history. Use **Save WIP** while experimenting with editor/map metadata. Use a
normal **Save** to install runtime files and promote the completed resource.
