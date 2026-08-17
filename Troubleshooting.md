# Troubleshooting

Start with the status bar and the project log associated with the failed
operation. Include the first meaningful error and the operation that produced
it; the final cascade message is often less useful.

## Eagle does not start

### Windows missing DLL

Re-extract the complete release and keep `EagleEditor.exe` beside the bundled
DLL files. Do not run a copied executable by itself.

### Windows SmartScreen

The release is not currently code-signed. Download from the official release
page and verify the archive against `SHA256SUMS.txt` before choosing to run it.

### Linux window/OpenGL failure

Use an x86-64 X11 desktop with working OpenGL drivers and installed system
OpenGL/X11 libraries. Start Eagle from a terminal to capture driver/library
errors.

## GTA directory is rejected

Choose the GTA: San Andreas root containing `models/gta3.img`. Do not choose the
`models` folder or an incomplete/mod-manager overlay. The GTA path is used
read-only and can be changed in Preferences.

## Project opens without expected content

- Confirm you selected the resource root.
- Check `eagleZones.txt`, zone directory names, `.map`, and `.definition`
  paths/capitalization.
- Confirm IMG and loose assets are registered in `meta.xml`.
- Inspect the load/status log for the first missing or parse error.
- Run Validation and confirm definitions resolve to the intended archive entry.

## Missing or white textures

- Pair the DFF with the correct TXD.
- Check texture names after game-safe truncation/sanitization.
- Confirm the TXD or IMG is registered and not shadowed by a stale duplicate.
- If a staged TXD looks correct but a reload does not, save its owning archive.
- Validate alpha/compression/mipmap data after importing an unusual image.

## Blender import fails

- Require Blender 4.2 or newer and a saved `.blend` file.
- Set `BLENDER_PATH` to the exact executable when auto-detection chooses the
  wrong installation.
- Read `logs/blender-import.log` inside the project.
- Reduce chunk complexity or allow oversized/material-heavy splitting.
- Repair missing UVs, invalid geometry, unsafe names, or unsupported source
  material assumptions reported in the log.

See [[Native Blender Map Builder|Native-Blender-Map-Builder]].

## Save is blocked

Eagle blocks conflicting writers. Finish the active Blender import, bake,
generation, optimization, vehicle build, IMG operation, or earlier save. Do
not edit the same resource with another program during an Eagle save.

If **Save WIP** warns about pending COL/IMG bytes, use a normal resource Save or
discard that binary edit. See
[[Projects, Saving, and Recovery|Projects-Saving-and-Recovery]].

## IMG save fails

- Restore the original archive from backup if it is truncated/corrupt.
- Resolve duplicate case-insensitive entry names.
- Ensure the destination is writable and has adequate free space.
- Close external IMG tools.
- Inspect temporary-write validation errors; Eagle will not replace the source
  with an archive that fails its entry/byte checks.

## DFF cannot be staged

- Finish or clear an active transform/boolean cutter.
- Regenerate or clear stale fracture data after topology/material changes.
- Resolve material-count, stream-length, hierarchy, or unsupported-plugin
  warnings.
- Use a multi-geometry-safe operation; do not flatten a component vehicle or
  hierarchy into one ambiguous mesh.

## COL cannot be optimized or saved

- Finish/remove editable capsules or rotated cuboids before topology-changing
  optimization.
- Fix invalid faces, degenerate triangles, count limits, and bounds errors.
- Confirm the selected internal model is still the model originally opened from
  a packed COL.

## Lighting result is wrong

Check active day/night channel, light profile, radius/intensity, normals,
emitter face direction, shadow overrides, and whether the target DFF bytes were
actually staged/saved. Re-evaluate a small area at Preview quality before a
Final bake.

## Reporting an issue

Open an issue at
[BlueEagle12/MTA-Eagle-Editor](https://github.com/BlueEagle12/MTA-Eagle-Editor/issues)
and include:

- Eagle version and operating system;
- exact steps and expected/actual behavior;
- the first relevant log error;
- whether the asset is loose or inside an IMG;
- a minimal non-copyrighted test resource when possible;
- screenshots for UI/rendering problems.

Do not publish original GTA assets or other copyrighted project content.
