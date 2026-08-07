# Breakable props

San Andreas break-apart props need both:

1. A DFF Geometry extension with RenderWare chunk `0x0253F2FD`. This stores a
   separate debris mesh and assigns each debris triangle to a fracture zone.
2. A stock `object.dat` physical-properties group whose collision damage effect
   is `200` or `202`. Eagle definitions store the stock model ID in
   `physicsRoot`; `eagleLoader` resolves and assigns its MTA group at runtime.

## Authoring workflow

1. Open a single-geometry static DFF in the Editing tab.
2. Expand **Breakable Fracture Zones**.
3. Click **Auto Generate** to split the mesh into connected regions. Connectivity
   is evaluated by position so UV seams remain together, and regions are split
   by material because a native fracture zone can reference only one texture.
4. To define a zone manually, switch to Face selection, select one or more faces
   from a single material, and click **Zone from Faces**. Repeating this creates
   additional zones. Selecting a zone row selects its mapped intact faces.
5. Choose Object or Collision origin. Collision origin matches the common stock
   SA props. This controls SA's ground-probe reference; it is not an outward
   impulse center.
6. Click **Simulate Break** to replace the intact preview with the authored
   debris mesh. The editor finds the placed model's `physicsRoot`, starts every
   zone at that root's `object.dat` break velocity plus its configured random
   variance, applies SA's gravity, and lets the pieces fall, bounce, and turn
   their thinnest side toward the ground. If no matching definition is found,
   it uses the common lamp/gate fallback of `(0, 0, 0.1)` with `0.07`
   randomness. While it is moving, click **Reset Preview**; after the animation
   finishes, click **Replay Break** or reset it before editing. The random
   values are deterministic in the editor so replays are comparable; terrain
   slope, impact velocity, and SA's collision randomness can make runtime
   motion differ.
7. Stage the DFF.
8. On a placed instance, switch Physics Scope to **Global**, choose a breakable
   root such as Wood Fence, Gate, Streetlight, or Roadwork Barrier, then Save.

Opening the fracture section draws every mapped zone with a distinct edge
color. The active zone is brighter.

## Safety rules

- Breakable data is stored per DFF Geometry and is preserved by normalized
  import/export.
- Texture rename updates intact materials and the fixed 32-byte fragment
  texture/mask fields.
- Topology or material changes mark fracture data stale. Stale data cannot be
  staged; regenerate or clear the zones first.
- Fracture generation runs on a background worker. Save and other asset writers
  are blocked until it completes.
- Fracture simulation is editor-only and never changes the DFF, fracture zones,
  physics settings, undo history, or staged output.
- Per-object physical roots are rejected because MTA physical groups are
  model-wide. Per-object mass, turn mass, damping, elasticity, buoyancy, center
  of mass, simulated, frozen, and unbreakable overrides remain supported.
- Breakable props must be MTA `object` elements. Selecting a breakable global
  root converts matching editor placements from building/scenery to object.
- The normalized writer cannot safely author a breakable extension into a
  multi-frame/component hierarchy yet. Existing extensions are decoded and
  preserved, but authoring is limited to a single static Geometry.

## Runtime verification

The loader uses native physical-group breaking rather than relying on
`setObjectBreakable` or `breakObject`, whose model whitelist may reject dynamic
custom model IDs. Before release, test the target MTA build with:

- Wood fence: vehicle collision and gunfire.
- Gate and roadwork barrier.
- Streetlight lamppost response and sparks.
- An unbreakable placement override.
- Streaming out/in and object respawn behavior.
- Two clients observing the same broken state expected by the map/game mode.
