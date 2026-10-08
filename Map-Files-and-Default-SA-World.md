# Map files and the default SA world

## Standard MTA maps

Open an MTA resource containing `meta.xml`. Eagle loads `.map` files declared with `<map src="..." />`; maps listed only as `<file>` are not automatically loaded. GTA:SA assets require a configured game installation.

Open **Scene → Placement files…** or click an element's Zone/Map line. Register an existing or new project-relative path such as `maps/main.map`. Registration is stored in `eagleMaps.json` without changing `meta.xml`, so script-loaded maps retain their loading method. Files must stay inside the project folder.

Click a destination to choose where new objects go. Select objects and click **Assign** to move them. Standard maps use numeric GTA:SA model IDs; custom Eagle model names belong in Eagle zone maps. Save, Save As, Save WIP, and autosave preserve destinations. Normal saving preserves comments, map metadata, unsupported elements such as vehicles, and nested element data.

## Eagle zones

Enter a plain zone name and click **Add / Register** to create a zone. Click its row to place new objects there, or use **Assign** for selected objects. Both zone creation and assignment support undo/redo.

An editable model definition belongs to the zone with the most undeleted instances of that model, including hidden instances. Ties retain the current owner; otherwise the first zone alphabetically wins. Unused definitions retain their owner. Saving removes a moved definition from its former zone file. Standard MTA maps do not own Eagle definitions.

## Default SA world

Choose **Default SA Map** in the Project Manager to load the installed game's exterior world, streamed objects, LODs, and water. This standalone mode is temporary: Save, Save As, Save WIP, and autosave are disabled.

In a resource project, original world objects are locked until converted. **Turn into placement** records a removal of the original and creates an editable numeric-model object. World edits are stored in `maps/world_edits.map`; saving registers the removal runtime while preserving existing resource metadata. Removal tracks the original position/interior and linked LOD instance rather than removing every instance of a model. Undo/redo restores the edit state.

Local transforms and history rebuild affected render cells to keep large-world editing responsive.

See [[Projects, Saving, and Recovery|Projects-Saving-and-Recovery]].
