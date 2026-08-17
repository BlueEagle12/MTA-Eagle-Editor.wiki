# Eagle Editor Wiki

Eagle Editor is a native 3D world and asset editor for Multi Theft Auto: San
Andreas. It previews Eagle resources, edits RenderWare assets and collisions,
generates LODs, configures lighting and physics, and validates project output.

- Current release: **v0.1.6**
- Platforms: **Windows x86-64** and **Linux x86-64**
- Repository: [BlueEagle12/MTA-Eagle-Editor](https://github.com/BlueEagle12/MTA-Eagle-Editor)

## Start here

1. Download and extract the package for your platform from the
   [releases page](https://github.com/BlueEagle12/MTA-Eagle-Editor/releases).
2. Run `EagleEditor.exe` on Windows or `./EagleEditor` on Linux.
3. Open the root folder of an existing Eagle/MTA resource in the Project
   Manager, or choose **New Project**.
4. Back up production resources or keep them under version control before
   running bulk repair or optimization.

## Project and lighting

- [[Controls]] — complete keyboard and mouse reference
- [[EagleScene]] — versioned editor metadata and saving
- [[Lights]] — importing, exporting, and editing lights
- [[Material Emitters|Material-Emitters]] — emissive material lighting
- [[Shadow Casters|Shadow-Casters]] — material and face shadow overrides

## Collision and runtime behavior

- [[Collision Capsules|Collision-Capsules]] — editable capsule collision
- [[Collision Cuboids|Collision-Cuboids]] — rotated collision boxes
- [[Breakable Props|Breakable-Props]] — destructible GTA props
- [[Custom Traffic Lights|Custom-Traffic-Lights]] — native traffic-light setup
- [[Water Cull Volumes|Water-Cull-Volumes]] — hide map water inside volumes

## Blender integration

Eagle's [[Native Blender Map Builder|Native-Blender-Map-Builder]] evaluates a
saved Blender scene and builds the RenderWare assets, archives, definitions,
and placements directly. DragonFF and a separate Tool Kit installation are no
longer required.

## Support

Report reproducible problems on the
[issue tracker](https://github.com/BlueEagle12/MTA-Eagle-Editor/issues) with the
operating system, steps to reproduce, and relevant project or log details.
