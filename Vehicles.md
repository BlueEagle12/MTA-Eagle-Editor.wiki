# Vehicles

The Vehicles workspace previews stock and custom GTA:SA vehicles, organizes
project vehicle assets, and exposes component, collision, texture, lighting,
and export workflows.

## Browse and preview

Search the vehicle list or filter by managed category. The preview camera is
independent of Preview and Editing cameras and frames the vehicle from its GTA
front axis.

- Select a component in the viewport or component list.
- **Focus** frames the active vehicle/component.
- Press `P` for photo mode and use Up/Down to change vehicles.
- Transparent parts, glass, lights, and coronas use vehicle-specific preview
  ordering so they can be inspected without washing out nearby geometry.

Preview motion uses available handling/suspension information to animate wheel
travel and steering. It is a visual authoring aid, not a replacement for an
in-game handling test.

## Components

Vehicle DFFs use a frame/component hierarchy. Eagle preserves frame names,
parent links, atomic bindings, and local geometry during supported edits.

The component panel can select and rotate supported components, control
visibility, and inspect damaged/alternate parts. Wheel-related tools distinguish
wheel dummies from unrelated meshes such as the steering wheel.

## Custom vehicle dictionaries and categories

Managed categories organize the list (for example, race or project-specific
groups) without relying only on a raw model ID. Dictionary management controls
which custom vehicle TXDs are available and keeps a first backup before a
project replacement.

Review category/dictionary changes before save because they can affect several
vehicles that share the same resource assets.

## Duplicate or load a vehicle

The vehicle build dialog can use a selected source as the basis for a custom
vehicle/model allocation. Ensure the target ID/name is unique and that the DFF,
TXD, collision, component hierarchy, and definition remain consistent.

Vehicle building is a background operation. Wait for it to complete before
saving or starting another operation that owns the same archive.

## Collision

**COL Editor** opens the vehicle's collision for detailed editing. The replace
collision workflow copies a complete compatible collision payload and retargets
its internal model name rather than splicing only an unsafe fragment.

Embedded vehicle collision is stored inside a RenderWare container and requires
all parent chunk sizes to be updated. Use Eagle's vehicle collision action
rather than a generic byte replacement. See [[COL Editing|COL-Editing]].

## Textures

Custom vehicle TXD replacement keeps the expected project backup and can include
only the missing stock generic textures referenced by the exported vehicle.
Review alpha glass, decals, lights, and damaged textures in preview and in-game.

## Lights and coronas

Generated vehicle light effects use the vehicle's front direction and apply
semantic presets for supported lamps. Photo mode distinguishes real glass from
alpha decals and light surfaces so transparency remains stable.

## Export DFF

**Export DFF** writes the selected vehicle model for external review. Exported
geometry retains supported component hierarchy and bindings. An external edit
must preserve the frame conventions expected by GTA and should be revalidated
before replacing the project model.

## Recommended vehicle workflow

1. Back up the resource and select the intended vehicle ID/category.
2. Review DFF hierarchy, TXD content, and collision.
3. Make one class of change at a time.
4. Preview normal/damaged components, glass, lights, wheels, and collision.
5. Stage/save the owning archives.
6. Reload in Eagle.
7. Test handling, damage states, lights, components, and collision in MTA.

## Vehicle authoring in v0.1.8

The DFF Editing workspace has a dedicated **Vehicle** tab. It provides:

- Vehicle conversion and hierarchy validation, including required car frames and `chassis_vlo`.
- Material presets for vehicle body colors and distinct SA light markers.
- Dummy presets, component parenting, and dummy positioning from the selection.
- Body color and light previews for models with recognized vehicle marker materials or frame hierarchies.
- **Generate chassis_vlo Vehicle LOD** to create an embedded simplified vehicle component; regeneration replaces the existing VLO.
- **Generate Stock-Style Vehicle Collision** to create and embed a stock-style shell/sphere collision payload while updating RenderWare container sizes.

Stage the DFF and save its owning resource/archive after reviewing the hierarchy, materials, VLO, and collision. Verify vehicle behavior in MTA after export.
