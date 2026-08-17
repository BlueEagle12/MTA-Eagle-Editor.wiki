# Importing and exporting lights

Eagle can import and export editor lights as XML for use with Blender or other
tools. Lights that belong to the project are stored in the `lights` section of
`EagleScene.eaglescne`; the XML copy is just for moving them between tools.

The editor also accepts drag/drop import of any XML file with `<light .../>`
entries. Imported and edited lights stay in memory until an explicit Save, Save
As, light-panel Save, or Save WIP.

## Minimal Example

```xml
<Light_List version="1">
    <light name="Sun" kind="directional" profile="day"
        dirX="0.45000" dirY="0.35000" dirZ="-0.82000"
        colorX="1.0000" colorY="0.9600" colorZ="0.8600"
        temperature="5600" intensity="1.0000" castsShadow="true" />

    <light name="Moon" kind="directional" profile="night"
        dirX="-0.35000" dirY="-0.25000" dirZ="-0.90000"
        colorX="0.3200" colorY="0.4800" colorZ="0.8200"
        temperature="9000" intensity="0.3500" castsShadow="true" />

    <light name="Street Lamp 01" kind="point" profile="both"
        posX="123.000" posY="-456.000" posZ="32.000"
        colorX="1.0000" colorY="0.7800" colorZ="0.4200"
        temperature="3000" intensity="2.5000" radius="300.000" castsShadow="false" />
</Light_List>
```

## Light Attributes

Required:

- `name`: display name. Use `Sun` and `Moon` for the global directional lights.
- `kind`: `ambient`, `directional`, `point`, or `spot`.
- `profile`: `day`, `night`, or `both`.

Vector attributes:

- Position: `posX`, `posY`, `posZ`, used by `point` and `spot`.
- Direction/rotation: `dirX`, `dirY`, `dirZ`, used by `directional` and `spot`.
- Color: `colorX`, `colorY`, `colorZ`, linear RGB multiplier values.

Scalar attributes:

- `intensity`: non-negative light energy multiplier.
- `radius`: point/spot falloff distance in world units.
- `temperature`: Kelvin color temperature. The editor can derive RGB from this.
- `castsShadow`: `true` or `false`; enables occlusion in the shadowed bake
  path. The built-in Sun and Moon both default to `true`.

## Blender Export Notes

Recommended mapping:

- Blender SUN light -> `kind="directional"`.
- Blender POINT light -> `kind="point"`.
- Blender SPOT light -> `kind="spot"`.
- World color/ambient node -> optional `kind="ambient"`.
- Blender object name -> `name`.
- Blender light color -> `colorX/Y/Z`.
- Blender light energy -> `intensity`.
- Blender point/spot shadow soft size or custom property -> `radius`.
- Use custom properties for `profile` and `castsShadow` when present.

Direction should be exported as the light's forward vector in MTA/world space.
For directional lights, position is ignored by the editor and bake pass.

## Editor support

- Loads the resource's EagleScene `lights` section at startup.
- Loads the EagleScene snapshot under
  `Resource/.light_mapper_wip/latest/` when reopening a saved WIP snapshot.
- Drag/drop imports XML light lists.
- Adds, removes, edits, and explicitly saves lights to EagleScene.
- Edits Sun/Moon as ordinary named directional lights.
- Runs CPU or GPU-assisted vertex-light bake evaluation and reports affected
  vertices and batches.
- Shows editor lights in the 3D scene. The selected light is highlighted.
- Moves selected lights with the viewport gimbal while the Lights tab is active.
- Provides RGB bar controls plus a Kelvin temperature edit field.
- Queues changed project DFF vertex colors for Save/Save WIP and preserves
  separate day/night prelight streams where present.

The Bake workspace evaluates lighting over loaded scene vertices. A normal
resource Save writes queued DFF prelight changes through the same validated
loose-file/IMG staging path used by other asset edits. See
[[Lighting and Baking|Lighting-and-Baking]].
