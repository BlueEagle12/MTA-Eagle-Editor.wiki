# EagleScene shadow casters

The `shadowCasters` section of the resource-root `EagleScene.eaglescne` file
stores DFF shadow-casting overrides without changing the DFF binary. The DFF
editor updates this section when a material or selected face is marked
**Non Shadow Casting**. A typical section looks like this:

```json
{
  "version": 1,
  "overrides": [
    {
      "scope": "texture",
      "texture": "glass_wall",
      "castsShadow": false
    },
    {
      "scope": "face",
      "dff": "tower.dff",
      "face": 17,
      "castsShadow": true
    }
  ]
}
```

- Texture scope applies globally to every DFF material using that texture.
- Material scope applies only to one material slot in one DFF.
- Face scope applies to one DFF triangle and takes precedence over material
  and texture scope. This allows an individual face to restore shadow casting
  inside a non-shadow-casting material.
- Missing entries default to `castsShadow: true`.

CPU ray-traced shadows/AO, GPU shadow-depth passes, and DFF-overlay collision
shadow generation exclude faces whose resolved setting is `false`. In Face
selection mode, the DFF editor labels this control as collision-shadow
inclusion/exclusion.
