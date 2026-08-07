# EagleScene collision capsules

The `collisionCapsules` section of `EagleScene.eaglescne` keeps collision
capsules editable after they have been added to a GTA collision file.

GTA COL has no native capsule primitive. When a capsule is staged, the editor
writes a compatible representation into the COL:

- two native collision spheres at the capsule endpoints;
- one closed, 16-sided triangle cylinder connecting them.

The section records the logical endpoints, radius, edge mode, surface values,
and generated COL ranges. The game and `eagleLoader` use the generated COL
geometry directly and do not need to read the EagleScene file.

```json
{
  "version": 1,
  "assets": {
    "example.col": [
      {
        "start": [0.0, 0.0, -1.0],
        "end": [0.0, 0.0, 1.0],
        "radius": 0.5,
        "roundEdges": true,
        "material": 0,
        "flags": 0,
        "brightness": 0,
        "light": 255,
        "sphereIndices": [0, 1],
        "vertexStart": 0,
        "vertexCount": 34,
        "faceStart": 0,
        "faceCount": 64
      }
    ]
  }
}
```

`roundEdges: true` ends the cylinder at the sphere centers. With
`roundEdges: false`, the cylinder extends by one radius at each endpoint so
its flat caps reach the outer ends of the spheres.

Face-group serialization can reorder COL triangles. On reopen, the editor
recovers each cylinder from its dedicated vertex range and rebuilds a
contiguous editable face range.
