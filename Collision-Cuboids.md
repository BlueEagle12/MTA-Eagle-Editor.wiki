# EagleScene collision cuboids


GTA COL box primitives are axis-aligned and cannot store rotation. When a box
has a nonzero rotation, the editor writes a compatible closed cuboid into the
COL as eight vertices and twelve triangles forming six planes. The game and
`eagleLoader` use that generated COL geometry directly and do not read the
EagleScene file.

```json
{
  "version": 1,
  "assets": {
    "example.col": [
      {
        "center": [0.0, 0.0, 1.0],
        "halfExtents": [0.5, 1.0, 1.5],
        "rotation": [15.0, 0.0, 30.0],
        "material": 0,
        "flags": 0,
        "brightness": 0,
        "light": 255,
        "vertexStart": 0,
        "vertexCount": 8,
        "faceStart": 0,
        "faceCount": 12
      }
    ]
  }
}
```

Setting rotation back to `[0, 0, 0]` removes the generated triangles and
reinstates a native COL box primitive.

When a COL opens, the editor looks for closed shapes made from eight vertices
and twelve triangles. Box-shaped pieces become editable rotated boxes again,
while axis-aligned pieces become regular COL boxes. This happens in the
background so opening a large asset does not freeze the editor.

COL face-group serialization may reorder triangles. On reopen, the editor
recovers each cuboid from its dedicated vertex range and restores contiguous
editable face ranges.
