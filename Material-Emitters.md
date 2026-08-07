# EagleScene material emitters

The `materialEmitters` section of the resource-root `EagleScene.eaglescne`
file stores vertex-light emitter settings without adding editor-only data to
DFF files. A typical section looks like this:

```json
{
  "version": 2,
  "emitters": [
    {
      "scope": "texture",
      "texture": "shop_neon",
      "enabled": true,
      "emitInversed": false,
      "castMode": "face",
      "maxGroupingSize": 2.0,
      "pointUpStrength": 1.0,
      "pointDownStrength": 1.0,
      "pointSidesStrength": 1.0,
      "colorSource": "custom",
      "color": [0.2, 0.4, 1.0],
      "strength": 2.5,
      "falloffDistance": 512.0,
      "day": false,
      "night": true
    }
  ]
}
```

- Texture scope is the default. `texture` marks every material using that
  texture, across every element and DFF.
- Material scope uses `"scope": "material"`, `dff`, and `material` to limit an
  emitter to one DFF material slot.
- Face scope uses `"scope": "face"`, `dff`, and `face` to limit an emitter to
  one DFF triangle. Face indices are zero-based. A face entry overrides any
  material- or texture-scoped emitter that would otherwise affect that face.
- `colorSource` is `material` or `custom`. Material mode uses the DFF base
  material color; custom mode uses `color`.
- `strength` controls emitted intensity. The editor clamps it to `0..100`.
- `emitInversed` reverses the emitting face direction. It is exposed as **Emit
  inversed** in the DFF editor.
- `castMode` is `face` or `point`.
- Face mode evaluates the emitting triangles directly with the existing area
  light quadrature.
- Point mode groups nearby emitting faces and creates one point light at each
  group's area-weighted center. `maxGroupingSize` is the maximum world-space
  width, depth, or height of a group. A group is never allowed to grow beyond
  this hard limit, preventing separate fixtures from merging through a chain of
  nearby faces. The default is `2.0`.
- Point mode has independent `pointUpStrength`, `pointDownStrength`, and
  `pointSidesStrength` multipliers. They multiply the emitter's base `strength`;
  all three default to `1.0`. Up and Down fade by their vertical
  angle, while Sides is strongest horizontally and fades toward either pole.
  A direction set to `0` is not generated as bake work, so it consumes no CPU
  light evaluation or GPU batch slot.
- Generated material point lights do not cast occlusion shadows because their
  centered position is commonly enclosed by the source faces (for example, a
  six-face lamp), which would otherwise trap all emitted light.
- `falloffDistance` is the world-space distance over which emitted light fades
  smoothly to zero. The default is `512`.
- `day` and `night` independently control which bake channel uses the emitter.

During a bake, every emitting face acts like a small one-sided area light.
Larger faces give off more light than smaller ones, and each face shines in the
direction it is pointing. The editor also accounts for distance, angle, and
anything blocking the light.

GPU bakes process emitters in small batches so maps with thousands of glowing
faces stay responsive. The Bake panel shows the batch count and overall
progress. Preview, Balanced, and Final quality settings use increasingly dense
sampling for smoother results. The emitting surface stays visibly bright even
when its casting strength is very low or zero; strength controls how much it
lights the area around it.
