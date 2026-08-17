# EagleScene project metadata

`EagleScene.eaglescne` keeps the extra project information that Eagle needs but
that does not belong inside the game's DFF, COL, or map files. It lives in the
resource root and contains plain JSON, so it can still be opened in a text
editor when needed.

```json
{
  "format": "EagleScene",
  "version": 1,
  "revision": 1,
  "sections": {
    "lights": {},
    "materialEmitters": {},
    "shadowCasters": {},
    "collisionCapsules": {},
    "collisionCuboids": {},
    "materialClasses": {},
    "safeCollisions": {}
  }
}
```

Each section has one simple job:

- `lights` stores the lights used by the preview and vertex-light bake.
- `materialEmitters` marks surfaces that give off light, such as neon signs or
  lamp lenses.
- `shadowCasters` records which materials or faces should cast shadows.
- `collisionCapsules` keeps capsules editable even though GTA collision files
  represent them with spheres and triangles.
- `collisionCuboids` keeps rotated collision boxes editable after they are
  converted to triangles for the game.
- `materialClasses` remembers how textures should be treated by material tools.
- `safeCollisions` marks collision assets that are safe to use without extra
  repair work.

Unknown sections and fields are kept when Eagle saves the file, which lets
newer editor versions add information without older versions throwing it away.
The file is for the editor, so it does not need to be added to `meta.xml` and
is not read by `eagleLoader`.

Do not delete EagleScene merely because the map still loads without it. The
runtime assets remain usable, but editable capsules/cuboids, lights, emitters,
shadow scopes, and other authoring decisions may no longer be recoverable in
their original form.

## Saving

Save, Save As, Save WIP, and autosave write project metadata in the background.
All changed sections are written together, so a project cannot end up with only
half of a save. The revision number increases each time a new batch is stored.

For the difference between Save, Save As, Save WIP, autosave, and binary asset
staging, see [[Projects, Saving, and Recovery|Projects-Saving-and-Recovery]].
