# Projects, saving, and recovery

Eagle edits a complete MTA resource, not a loose collection of unrelated
files. Understanding the three save modes is the most important protection
against accidental project loss.

## Project data layers

| Layer | Examples | Purpose |
| --- | --- | --- |
| MTA resource files | `meta.xml`, `.map`, `.definition`, `water.dat` | Runtime layout, placements, definitions, and registered client files. |
| RenderWare assets | DFF, COL, TXD, IMG | Geometry, collision, textures, and packed archives used by the game. |
| Eagle metadata | `EagleScene.eaglescne` | Editor lights, emitters, shadow overrides, editable capsules/cuboids, material classes, and other authoring state. |
| Staging/recovery | `.light_mapper_wip/latest/` and in-memory asset staging | Work that has not yet been promoted to the active resource. |

Unknown EagleScene sections and fields are preserved so an older editor does
not intentionally discard metadata written by a newer version.

## Save

**Save** writes the current project to its active resource root. Depending on
what changed, that can include maps, definitions, EagleScene metadata, runtime
scripts, meta entries, loose assets, and transactional IMG replacements.

Before replacing an IMG archive, Eagle writes and validates a temporary copy.
The replacement must retain the expected entries and parse correctly. If final
validation fails, Eagle reports the error and restores a backup when possible.

After a successful normal save, stale WIP recovery state is removed so Eagle
does not offer an older snapshot the next time the project opens.

## Save As

**Save As** writes the current project to another resource directory. Use it
for a branch of a map, a test copy, or a migration that should leave the source
resource unchanged.

- Select the target resource root, not a single file.
- Do not choose the active project directory as if it were a second copy.
- Review paths and `meta.xml` after saving when the source contains external or
  unusual archive references.
- Open the copied project separately before deleting or replacing the source.

## Save WIP

**Save WIP** creates an isolated snapshot under
`.light_mapper_wip/latest/`. It is intended for unfinished map, definition,
light, and EagleScene work that should survive a restart without becoming the
live resource.

Important limitation: WIP storage is not a universal binary-asset commit.
Pending COL byte edits and some staged IMG/DFF/TXD operations require a normal
resource **Save** or must be discarded. Eagle warns when a requested WIP save
cannot safely include the current binary edit state.

## Autosave and recovery

Autosave records recoverable editor state without silently replacing the
resource. When Eagle starts, it offers recovery only when the snapshot is newer
than the last completed save and belongs to the project being opened.

After recovery:

1. Inspect the Preview, definitions, and any open asset edits.
2. Read the recovery/save log for omissions or warnings.
3. Use **Save WIP** to keep evaluating, or **Save** to promote the recovered
   state.

## Undo and save boundaries

Undo/redo history is scoped so project placements, lighting, CULL volumes, and
an open mesh editor do not accidentally consume one another's history. A save
does not make source control unnecessary: archive rewrites and bulk generation
can legitimately change many files at once.

## Safe production workflow

1. Commit or back up the resource.
2. Open it and run [[Validation and Optimization|Validation-and-Optimization]].
3. Use **Save WIP** for experimental map/light changes.
4. Stage and preview asset edits before saving their IMG archive.
5. Wait for every background job to finish.
6. Use **Save**, inspect the log, reload the resource, and validate again.
7. Review the filesystem/source-control diff before deploying.

## Save log and common blockers

Click the status bar after a save to inspect the detailed log. Typical blockers
include an active Blender import, lighting bake, DFF/COL generation, asset
optimization, vehicle build, another save, or a file operation that currently
owns the same archive. Finish or cancel that operation before retrying.

## Map destinations in v0.1.8

Standard MTA map files and Eagle zones can be registered and assigned through **Scene → Placement files…**. Save modes retain their membership. See [[Map Files and Default SA World|Map-Files-and-Default-SA-World]] for metadata preservation and definition ownership. The standalone Default SA Map preview cannot be saved.
