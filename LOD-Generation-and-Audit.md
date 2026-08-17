# LOD generation and audit

Level-of-detail (LOD) models reduce geometry and texture cost at long distance.
In an Eagle resource, a detail placement points to a low-detail placement/model
and both definitions need compatible type, distance, assets, and unique-ID
relationships.

## LOD Audit workspace

The LOD Audit scans loaded placements and definitions for coverage and
association problems. It can:

- list detail objects without a usable LOD;
- show the effective draw distance and coverage radius;
- visualize detail-to-LOD links in the viewport;
- identify repeated placements whose nearest or unique-ID pairing is unclear;
- warn about density/capacity pressure and unsuitable assignments;
- navigate to an affected object;
- start generation or regeneration for selected findings.

Use the distance controls to preview how a model behaves under the loader's
draw-distance settings. The audit can read `eagleLoader/config.xml`; developers
can point `EAGLE_LOADER_CONFIG` at another loader configuration.

## Effective distances

Eagle calculates distances using the asset bounds and placement type, then
keeps detail and low-detail distances inside safe project limits. Building and
object LODs do not use identical distance rules. Existing authored distances
can be retained when generation is configured not to replace them.

The loader's draw-distance multiplier still affects runtime results, so audit
with the same configuration used by the target server.

## Generate a LOD

You can generate from the open DFF or from a batch/audit selection.

1. Select the detail model or uncovered audit entries.
2. Choose generation settings and minimum source size.
3. Review the background job summary.
4. Inspect the new LOD DFF, TXD atlas, collision, definition, and placement.
5. Save and reload before trusting the association.

The generator can produce:

- simplified DFF geometry;
- one or more compact TXD atlases;
- bounds-oriented low-detail collision when appropriate;
- safe game-length asset names;
- definitions and low-detail placements;
- detail-to-LOD assignments;
- undo history for the project-side changes.

## Texture atlas behavior

Only the UV footprint actually referenced by a material needs atlas space.
Eagle keeps crop aspect ratio, validates remapped triangles, separates opaque
and alpha-sensitive content, and can reuse byte-identical generated textures.

Some materials intentionally remain outside an atlas:

- heavily tiled textures whose repeated UV range would waste or blur space;
- materials whose alpha behavior needs separate ordering/format treatment;
- polygons that would collapse after representable UV quantization;
- source data that is incomplete or unsafe to remap.

Large generated dictionaries roll over to additional safe names rather than
exceeding archive or texture limits.

## Geometry behavior

Simplification preserves material boundaries, disconnected pieces, important
silhouettes, and component identity where possible. Validation rejects a result
that fills a concave outline, shreds a mesh, introduces extreme spikes, or
collapses meaningful pieces.

Repeated identical detail models may share a generated LOD asset while keeping
separate placements. A shared LOD is retained until no live detail placement
references it.

## Regeneration and removal

Regeneration resolves the selected live LOD rather than assuming a name prefix
identifies the correct repeated placement. Old assets remain until replacement
succeeds and no other model uses them.

Removing instance LODs clears detail links, low-detail elements, and unshared
generated DFF/COL/TXD assets. Shared assets are not deleted while another live
assignment still needs them.

## Common warnings

- **No LOD coverage:** generate a LOD or deliberately adjust the detail
  distance when the object should never be seen far away.
- **Conflicting base types:** object/building relationships disagree. Fix the
  definitions or placements before generation.
- **Orphan LOD:** a low-detail element has no live detail child; verify repeated
  IDs before removal.
- **Atlas validation failed:** keep the material separate, repair its UVs, or
  use a less aggressive generation setting.
- **Existing LOD skipped:** batch generation leaves already assigned live LODs
  alone unless regeneration was explicitly selected.

Always inspect generated LODs in Preview at transition distance and test them
with the target Eagle Loader configuration.
