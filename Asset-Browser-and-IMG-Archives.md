# Asset Browser and IMG archives

The Asset Browser is the project-wide entry point for DFF models, COL files,
TXD dictionaries, IMG archives, loose assets, and read-only GTA:SA references.
It connects an asset's logical definition to the bytes that Eagle previews and
eventually saves.

## What the browser shows

- Project DFF, COL, and TXD entries from configured IMG archives.
- Loose project assets registered by definitions or `meta.xml`.
- Staged replacements that have not yet been written to their archive.
- External IMG archives opened for inspection or merge operations.
- Stock GTA:SA assets for read-only comparison and preview.

Search and category filters narrow large projects without changing files. A
stock preview is never editable until it is imported or copied into the
project.

## Open and preview

Selecting an asset resolves its effective source: a staged replacement takes
precedence over the original archive entry. This lets the viewport, export,
validation, and save path agree on what the current asset actually is.

- Open a DFF in **Editing** to inspect geometry, materials, effects, hierarchy,
  and its paired collision/texture data.
- Open a COL to edit collision geometry and primitives.
- Open a TXD to review textures, alpha, formats, mipmaps, and names.
- Preview GTA:SA models as read-only references.

## Importing assets

Eagle can import DFF/COL/TXD content and common source images. PNG, GIF, JPEG,
BMP, and TGA files are accepted where image import is offered.

During import, Eagle checks names after RenderWare/IMG-safe sanitization. Two
source names that collapse to the same game-safe name are rejected rather than
silently overwriting one another. Imported DFFs are also checked for hierarchy,
material-count, and serialization constraints before staging.

## DFF and TXD pairing

A DFF material stores texture names, while the project definition identifies
the TXD dictionary that should provide them. Pairing a DFF with a TXD controls
which texture list appears in the material editor and which dictionary is used
for validation.

- Pair explicitly when the DFF and TXD stems do not match.
- Use case-insensitive names consistently; GTA formats have short fixed-size
  name fields even when the host filesystem allows more.
- A missing texture can be searched across loaded dictionaries and sanitized
  aliases.
- Renaming a texture updates writable project references where the operation
  can be proven safe; review DFF material and fracture references afterward.

## Staging versus saving

**Stage** means Eagle has accepted replacement bytes for the current editing
session. The original IMG is not replaced until its save operation completes.

1. Edit or import the asset.
2. Validate the new representation.
3. Stage the DFF, COL, or TXD replacement.
4. Preview the staged version in the project.
5. Save the owning IMG/archive or save the resource.

Closing Eagle before saving a binary staging operation can discard it. A WIP
snapshot does not guarantee preservation of pending archive bytes.

## IMG save behavior

Eagle treats an IMG rewrite as a transaction:

- effective entries are collected, including staged replacements;
- duplicate names are detected case-insensitively;
- offsets and archive directory entries are rebuilt;
- a temporary archive is written and parsed;
- expected entry bytes are compared where required;
- the archive replaces the original only after validation;
- the in-memory archive index is refreshed so later reads use new offsets.

Do not modify the same IMG with another program while Eagle is writing it.

## Merge and external archives

An external IMG can be opened to copy or merge entries into a project archive.
When names collide, choose the intended replace/keep behavior deliberately.
An archive cannot be merged into itself, and the destination must remain within
the game's entry-name and size constraints.

## Archive rebalancing

Large projects may split DFF, COL, and TXD entries across multiple archives.
Rebalancing moves entries by asset type and capacity while preserving project
references. Run validation after rebalancing and review changes to `meta.xml`,
archive files, and definition paths before deployment.

## Common problems

- **Texture is white or missing:** confirm the definition's TXD assignment,
  texture name, archive registration, and staged dictionary.
- **Editor shows an old asset:** finish the IMG save, reload the project, and
  confirm no external tool rewrote the archive.
- **Duplicate entry warning:** resolve names before saving; do not rely on IMG
  order to choose one duplicate.
- **Truncated or invalid entry:** restore the source archive from backup and
  re-import the asset. Eagle intentionally rejects reads beyond logical entry
  size.

Related guides: [[DFF Editing|DFF-Editing]], [[COL Editing|COL-Editing]], and
[[Validation and Optimization|Validation-and-Optimization]].
