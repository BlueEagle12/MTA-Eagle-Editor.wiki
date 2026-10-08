# Material plugins and lightmaps

## Resource-owned UV1 lightmaps

Declare `eagleLightMaps.xml` in the map resource and keep PNG atlases in its `lightmaps/` folder:

```xml
<eagleLightMaps uvSet="1">
  <lightmap texture="terrain_lm00" file="lightmaps/terrain/lm_00.png" />
</eagleLightMaps>
```

Diffuse textures use UV0 and the first secondary UV stream supplies UV1. Shaded world rendering and DFF previews multiply the atlas using UV1; unshaded texture mode shows diffuse only. Each diffuse material/atlas pair needs a unique TXD texture alias. Use neutral prelight to avoid multiplying lighting twice. Secondary UV streams are preserved by the DFF import/export pipeline.

## Shader-only material plugins

Material plugins use the `eagle-material-v1` API. Install a plugin folder in `plugins/` beside the executable, Eagle's configuration directory, or the source checkout. Configuration plugins take precedence. Each plugin provides `plugin.json` and compatibility GLSL vertex/fragment shaders; plugins do not run native libraries or scripts.

No material plugin is bundled with the public release. The Halo plugin is excluded.

Open **Preferences → Plugins** to see installed plugins, their details, and validation errors. Enable or disable a plugin and save preferences to apply the change.

A resource binds texture aliases to material JSON through `eagleMaterials.xml`. JSON specifies the plugin ID, map-local texture samplers, float4 uniforms, and an optional generated fragment snippet. The manifest declares shader files, sampler names, and uniforms, including `Settings`. Paths must remain inside their resource or plugin folder. Cubemap faces use +X/-X/+Y/-Y/+Z/-Z order; authored 2D mipmaps may be supplied as an ordered array.

The host supplies time, camera-to-world, fog state, and UV1 lightmaps while preserving prelight. Plugin framebuffer blending takes priority over fallback bitmap alpha classification.

## Background scenery and camera following

`<scenery background="true" flags="follow_camera" ... />` previews as a sky background before world geometry, without fog, depth writes, or distance culling. Position is a camera-relative offset; rotation and scale remain authored. Omit `follow_camera` for a fixed background.

Objects, buildings, and scenery support Eagle Loader's Follow Camera flag. Enable it in model or placement Flags. Named `follow_camera`, numeric `51`, and direct `followCamera="true"` attributes are supported; explicit placement `followCamera="false"` overrides a model flag.
