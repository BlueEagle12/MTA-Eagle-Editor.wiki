# Validation and optimization

Validation separates diagnosis from mutation. Run a scan first, inspect the
finding and affected asset, then choose the narrowest repair that addresses the
problem.

## Validation workspace

Findings are grouped into categories so large projects remain navigable. A
finding can identify a definition, placement, DFF, COL, TXD, IMG entry, LOD
relationship, or project file and may offer a focused action.

Typical checks include:

- missing or conflicting definition assets;
- duplicate/sanitized-name collisions;
- invalid placements and LOD links;
- unsafe DFF material counts or incomplete vertex streams;
- DFF hierarchy, plugin, BinMesh, alpha-order, or texture-reference concerns;
- invalid COL bounds, faces, offsets, face groups, or limits;
- missing textures and unsupported/inefficient TXD formats;
- IMG duplicate entries, stale indexes, or archive capacity pressure;
- object/building classification and model-ID density concerns.

Use navigation actions to open or focus the exact affected content before
starting a repair.

## Optimize Loaded Assets

The optimization menu has independent scopes:

- **Textures** — repair headers/mip chains, select suitable BC1/BC3 encoding,
  resize unsupported dimensions, and enforce project maximums while preserving
  aspect ratio.
- **DFF Geometry** — run selected safe cleanup/normalization passes on loaded
  models.
- **COL Geometry** — repair and simplify compatible collision meshes while
  preserving collision materials and necessary shape boundaries.

Select only required scopes. This job can touch many archives and should be run
on a backed-up project.

## DFF repair

DFF repair targets structural issues that can be normalized without changing
the intended model:

- incomplete or inconsistent normals/prelight/UV streams;
- unused or sparse material tables;
- transparent faces drawn before opaque geometry;
- incorrect BinMesh/material grouping;
- UV animation dictionary placement;
- safe cache-order improvements;
- hierarchy-aware serialization of supported multi-component models.

Repair does not make every unknown plugin editable. Unsupported structures are
preserved when possible or rejected when a safe rewrite cannot be guaranteed.

## Texture repair and import

The TXD path validates texture-native headers, dimensions, compression, alpha,
mipmaps, and names. Profiled optimization chooses BC1 for opaque and BC3 for
alpha textures and writes a complete deterministic mip chain.

Non-power-of-two or over-limit images can be resized. Extremely small
compressed textures are expanded to the minimum DXT block dimensions. Always
review signage, UI art, alpha fences, and detailed normal-like textures after
automatic resizing/compression.

## Collision bounds and geometry repair

Bounds repair uses the visible DFF or valid collision content to replace
missing/invalid volumes. Geometry optimization can weld near duplicates,
remove degenerate faces, correct suitable winding, and merge coplanar regions
without crossing material boundaries.

Do not optimize collision while editable capsules or rotated cuboids require
stable generated ranges.

## Element classification

The classification review examines placement size and current element type.
It proposes conversions between MTA objects and buildings, lets you select the
rows to apply, and records one named history operation.

Small or dynamic content normally remains an object. Large static map geometry
may be a better building candidate. Physics, dimensions, object-only flags, and
loader configuration can override the simple size rule, so review rather than
blindly applying every proposal.

## Background job discipline

Optimization and repair use background workers. While they run:

- do not close Eagle;
- do not edit the same resource with another program;
- do not start a conflicting save or archive operation;
- watch the status bar and inspect the completion log.

## Recommended workflow

1. Commit or copy the project.
2. Run validation and save/export the finding list if needed.
3. Fix missing paths and definition mistakes manually first.
4. Apply one repair category at a time.
5. Preview staged assets and run validation again.
6. Save, reload, and compare source-control changes.
7. Test the resource in the target MTA/Eagle Loader build.

Optimization is not a score to maximize. A clean result that preserves the
authored asset is better than running every pass.
