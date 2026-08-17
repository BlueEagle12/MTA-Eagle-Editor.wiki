# Water cull volumes

The CULL workspace authors axis-aligned volumes that hide map water while the
local player is inside them. This is useful for interiors, tunnels, and spaces
below a custom water surface.

## Authoring

1. Open the **CULL** workspace.
2. Add a water cull zone and move or resize it around the area that should hide
   water.
3. Duplicate zones when several adjacent volumes are easier than one large
   box.
4. Choose **Write .map**, then save the project.

Use the Move tool to position the zone and the Scale tool to edit its bounds.
Cull volumes are axis-aligned; use multiple overlapping boxes for an angled or
irregular interior instead of making one oversized volume that hides water in
unrelated outdoor areas.

Eagle writes the volumes to `cull.map` as `<cull type="water" ... />` entries.
It also installs `eagle_cull.lua` and the required client entries in
`meta.xml` when the resource is saved.

At runtime, entering any cull volume moves all map water elements to dimension
`65535`. Leaving the last active volume restores every water element to its
original dimension. Overlapping volumes are safe: water stays hidden until the
player has left all of them.

Cull editing participates in undo and redo. Keep the generated `cull.map`,
`eagle_cull.lua`, and `meta.xml` entries together when moving the resource.

## Testing

1. Save and restart the resource.
2. Approach the boundary from each accessible direction.
3. Verify water hides only after entering the intended volume.
4. Test every overlap and confirm water stays hidden until the last volume is
   exited.
5. Confirm each original water dimension is restored after exit.

The editor preview explains the authored bounds, but final runtime behavior
must be tested with the target MTA client and map scripts.
