# Controls and shortcuts

This page lists the keyboard and mouse bindings implemented by Eagle Editor.
Unless a row says otherwise, the binding is available while the editor canvas
has focus. A text field, picker, dialog, or active drag can consume its own
keys first.

## Camera and viewport

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` | Move the editor camera forward, left, backward, and right. |
| `Q` / `E` | Move the editor camera down / up. |
| `Shift` (hold) | Move the editor camera 3.5× faster. |
| Right mouse drag in the viewport | Look around. In Focus mode, orbit the current focus target. |
| Middle mouse drag in the viewport | Pan the camera. |
| `C` | Toggle between Freeroam and Focus camera modes. |
| `.` | Focus the camera on the current selection, or the current model when nothing is selected. |
| Right-click an Outliner object row | Move the camera to that object. |

## Project and selection

| Input | Action |
| --- | --- |
| `Ctrl` + `S` | Save the project. |
| `Ctrl` + `Shift` + `S` | Save As. |
| `Ctrl` + `Alt` + `S` | Save WIP snapshot. |
| `Ctrl` + `Z` | Undo. |
| `Ctrl` + `Shift` + `Z` or `Ctrl` + `Y` | Redo. |
| `Ctrl` + `F` | Focus the Outliner search box. |
| Left-click an object | Select it. |
| `Shift` + left-click an object | Add or remove that object from the selection. |
| `Ctrl` + left-drag in the viewport | Box-select objects. The selected box-select mode determines whether this adds, subtracts, or toggles items. |
| `Ctrl` + right-click an object | Select it (respecting `Shift` for multi-selection) and open its context menu. |
| `Delete` / `Backspace` | Delete the selected object, light, water plane, or editing-mode geometry, as applicable. |
| `R` | Set the transform tool to Rotate. If the selected placement is deleted, restore it instead. |
| `Ctrl` + `D` | Duplicate the selection. |
| `Alt` + drag a Move or Rotate gizmo | Duplicate the selected placement(s) and transform the copy. For lights and editable COL primitives, duplicates the item being transformed. |
| `Ctrl` + `J` | Join selected placements (not available in Lights, Water, or Editing). |
| Arrow keys | Move the selection in X/Y by 16 units. |
| `Page Up` / `Page Down` | Move the selection up / down by 16 units. |
| `Shift` + Arrow / `Shift` + Page Up/Down | Move the selection by 64 units. |
| `Ctrl` + Arrow / `Ctrl` + Page Up/Down | Move the selection by 4 units. |
| `1` | Select tool. |
| `2` | Move tool. |
| `3` | Rotate tool. |
| `L` | Cycle LOD display mode outside Editing. |
| `H` | Hide selected placements. |
| `Shift` + `H` | Unhide selected placements. |
| `Alt` + `H` | Hide everything except the selection. |
| `Ctrl` + `H` | Unhide all placements. |
| `Ctrl` + `G` | Add the selected placements to a group. |
| `Ctrl` + `Shift` + `G` | Remove the selected placements from their group. |
| `F2` | Rename the selected group. |
| `Ctrl` + `[` / `Ctrl` + `]` | Halve / double the box-select distance. |

## Editing tab (DFF and COL mesh editing)

These bindings apply when an editable DFF or COL asset is open and no text
field or picker is active.

| Input | Action |
| --- | --- |
| `1` | Vertex selection mode. |
| `2` | Edge selection mode. |
| `3` | Face selection mode. |
| `Ctrl` + `A` | Select all vertices, edges, or faces in the current selection mode. |
| `Ctrl` + `Shift` + `A` | Deselect all. |
| `Ctrl` + `I` | Invert the current selection. |
| `L` (pointer over the mesh) | Select the connected face island; hold `Shift` to remove that island from the selection. |
| `F` | Create a face from selected DFF vertices. |
| `Ctrl` + `E` | Extrude the current DFF selection. |
| `M` | Open the DFF merge action picker. |
| `Delete` / `Backspace` | Delete the selected DFF/COL vertex, edge, face, or selected COL primitive. |
| `Alt` + drag a selected COL primitive gizmo | Duplicate the primitive and transform the copy. |

## Simulation

These bindings apply while the Simulate tab is playing.

| Input | Action |
| --- | --- |
| `Escape` | Pause simulation and return to the editor camera. |
| `W` `A` `S` `D` | Move the simulated player; drive/steer when inside a vehicle. |
| `Ctrl` (hold) | Walk slowly. |
| `Space` | Jump while on the ground. |
| `Shift` (hold) | Fly upward. |
| `F` | Enter the nearest vehicle, or exit the vehicle being driven. |

## Vehicles tab

| Input | Action |
| --- | --- |
| `P` | Enter/exit vehicle photo mode. |
| `Escape` | Exit vehicle photo mode. |
| Up / Down | Change the selected vehicle in photo mode, when search is not active. |
| Left-click a preview component | Select that component. |
| Drag a selected component's gizmo | Rotate the component. |

## Text fields, lists, and dialogs

| Input | Action |
| --- | --- |
| `Ctrl` + `A` / `Ctrl` + `C` / `Ctrl` + `V` | Select all / copy / paste in the focused text field. |
| Left / Right | Move the text cursor. |
| Home / End | Move the cursor to the start / end of the text. |
| Backspace / Delete | Remove the preceding / following character, or the selected text. |
| `Enter` | Confirm a focused text edit or dialog where an action is available. |
| `Escape` | Cancel a focused edit or dismiss a dialog/menu. |
| Up / Down | Navigate supported picker and dialog lists. |
| Mouse wheel over a list or panel | Scroll it. |

## Notes

- Right-click normally starts camera look in a viewport. `Ctrl` + right-click
  instead opens the selected placement's context menu; right-clicking a light
  in the Lights tab opens that light's menu.
- Gizmos only respond while the corresponding Move or Rotate tool is active.
- Some tabs reserve inputs for their active tools, so a shortcut may be
  unavailable while a modal dialog, search field, simulation, or drag is in
  progress.

See the [[Workspace Guide|Workspace-Guide]] for the purpose of each tab and how
selection, render modes, transform space, and background operations interact.
