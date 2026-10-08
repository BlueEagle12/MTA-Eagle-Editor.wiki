# Eagle Editor Wiki

Eagle Editor is a native 3D world and RenderWare asset editor for Multi Theft
Auto: San Andreas. It opens a complete Eagle/MTA resource, previews the world,
edits DFF, COL, TXD, IMG, map, definition, lighting, physics, water, race, and
project metadata, then validates and saves the result.

- Current release: **v0.1.8**
- Platforms: **Windows x86-64** and **Linux x86-64**
- [Download the latest release](https://github.com/BlueEagle12/MTA-Eagle-Editor/releases/latest)
- [Source repository](https://github.com/BlueEagle12/MTA-Eagle-Editor)

> [!IMPORTANT]
> Eagle Editor is still an early public release. Keep production resources in
> version control or make a backup before bulk optimization, repair, generation,
> or save operations.

## Latest update

See [[Release Notes|Release-Notes]] for v0.1.8 changes, [[Map Files and Default SA World|Map-Files-and-Default-SA-World]] for map editing, and [[Material Plugins and Lightmaps|Material-Plugins-and-Lightmaps]] for rendering setup.

## New users

1. Follow [[Getting Started|Getting-Started]] to install Eagle and open or
   create a resource.
2. Read [[Projects, Saving, and Recovery|Projects-Saving-and-Recovery]] before
   modifying a production map.
3. Use the [[Workspace Guide|Workspace-Guide]] to understand every major tab.
4. Keep the [[Controls and Shortcuts|Controls]] page nearby while learning the
   viewport and mesh editor.

## Core editing guides

- [[Asset Browser and IMG Archives|Asset-Browser-and-IMG-Archives]] — inspect,
  import, pair, replace, merge, and save project assets.
- [[DFF Editing|DFF-Editing]] — geometry, materials, UVs, 2DFX, fractures,
  pivots, boolean cutters, optimization, and staging.
- [[COL Editing|COL-Editing]] — collision meshes, primitives, materials,
  shadow collision, validation, and generation.
- [[LOD Generation and Audit|LOD-Generation-and-Audit]] — generate LOD assets,
  review assignments, inspect coverage, and fix unsafe results.
- [[Validation and Optimization|Validation-and-Optimization]] — scan a project,
  understand findings, and run targeted background repairs.

## Lighting, behavior, and world tools

- [[Lighting and Baking|Lighting-and-Baking]] — lights, vertex colors, material
  emitters, shadow controls, day/night channels, and bake workflow.
- [[World Tools|World-Tools]] — Water, CULL, Race, Scene, and Simulate tabs.
- [[Vehicles]] — preview, organize, export, and edit custom vehicles.
- [[Breakable Props|Breakable-Props]] and
  [[Custom Traffic Lights|Custom-Traffic-Lights]] — native GTA behavior.
- [[Collision Capsules|Collision-Capsules]] and
  [[Collision Cuboids|Collision-Cuboids]] — editable collision metadata.

## Importing and project metadata

- [[Native Blender Map Builder|Native-Blender-Map-Builder]] — turn a saved
  Blender scene into DFF/TXD/IMG definitions and placements.
- [[EagleScene]] — editor-only project metadata and forward-compatible saving.
- [[Troubleshooting]] — startup, Blender, save, archive, rendering, and issue
  reporting guidance.

## Support

Report reproducible problems on the
[issue tracker](https://github.com/BlueEagle12/MTA-Eagle-Editor/issues). Include
the operating system, Eagle version, exact steps, the affected asset or project
layout, and relevant logs. Do not attach copyrighted GTA assets publicly.
