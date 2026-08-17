# Lighting and baking

Eagle combines project lights, DFF vertex colors, material emitters, shadow
rules, and day/night channels. Editor-only authoring data lives in
`EagleScene.eaglescne`; baked vertex colors are written into DFF assets when a
save/stage operation commits them.

## Lights workspace

Use **Lights** to add, select, delete, transform, and configure scene lights.
Supported kinds include ambient, directional, point, and spot lights.

Important fields include:

- name and day/night/both profile;
- position for point/spot lights;
- direction for directional/spot lights;
- RGB color and optional Kelvin temperature;
- intensity and falloff radius;
- shadow-casting behavior.

Sun and Moon are ordinary named directional lights with useful defaults. A
light can also be attached to a selected model instance so each live instance
receives the correct transformed light position.

See [[Lights]] for the XML import/export format.

## Material emitters

An emitter makes selected surfaces contribute light during the bake. Scope can
be texture-wide, one DFF material, or one face; narrower scopes override broader
ones.

Emitters support:

- face or grouped-point casting mode;
- authored or material-derived color;
- strength and falloff distance;
- independent day and night enablement;
- reversed-face emission;
- point-mode up/down/side multipliers and maximum grouping size.

Point mode groups nearby source faces but never grows beyond its configured
world-space bounds. See [[Material Emitters|Material-Emitters]] for the stored
format and detailed rules.

## Shadow casters

By default, visible DFF faces cast bake/shadow collision shadows. Texture,
material, and face overrides can disable or restore casting, with the face scope
taking precedence. See [[Shadow Casters|Shadow-Casters]].

## Bake workspace

The Bake workspace evaluates lights over loaded scene vertices. Quality presets
trade speed for sampling density:

- **Preview** is for fast iteration.
- **Balanced** is for routine review.
- **Final** increases sampling for the release result.

Day and night channels can be previewed and written independently. GPU batches
keep large emitter sets responsive; progress includes asset and batch counts.
CPU evaluation remains useful for compatible paths and diagnostics.

## Vertex-light tools

Depending on the active selection, the panel can:

- inspect or clear authored vertex lighting;
- blend selected values;
- copy and paste compatible lighting;
- import prelight from another DFF;
- transfer matching day/night lighting from detail models to assigned LODs;
- preview affected vertices before staging.

Matching tolerates the configured day/night positional difference so common
export offsets do not prevent a valid transfer.

## Bake workflow

1. Validate DFF geometry/normals and project light placement.
2. Configure light profiles, colors, intensity, radius, and shadows.
3. Mark emitters and non-shadow-casting surfaces.
4. Run a Preview bake and inspect representative interiors/exteriors.
5. Adjust exposure-like strength, falloff, grouping, or shadow rules.
6. Run Balanced/Final and inspect day and night separately.
7. Stage changed DFFs, save their archives, reload, and compare.

## Common lighting problems

- **Everything is dark:** check light profile, radius, intensity, normals, and
  whether the active day/night channel matches.
- **Emitter lights itself but nothing else:** raise falloff/strength or inspect
  face direction and `emitInversed`.
- **Point emitter is trapped:** generated material point lights intentionally
  avoid occlusion shadows because their centers are often inside the fixture.
- **Light leaks through a wall:** verify the wall casts shadows and its collision
  or DFF geometry is present in the selected shadow path.
- **LOD pops between lighting states:** transfer/rebake the matching LOD and
  confirm separate day/night streams.

Save lighting metadata with the project even when the final bake is not ready;
use **Save WIP** for iterative authoring and normal **Save** for staged DFF bytes.
