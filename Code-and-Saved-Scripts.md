# Code and Saved Scripts

When no dedicated tool fits, the AI can write C# that runs inside Civil 3D with the AutoCAD and Civil 3D .NET APIs,
or run an AutoCAD command with its prompt answers.

| Tool | What it does | Needs your approval |
|---|---|---|
| `civil3d_query` | Read-only C#: always rolled back; commits, commands, saves and file writes are refused | No |
| `civil3d_execute` | C# that may change the drawing: kept on success, rolled back on any error, one undo step | Yes |
| `acad_command` | An AutoCAD command with its prompt answers | Yes |
| `civil3d_script` | Save, list, read, run and delete saved scripts; check code without running it; look up real Autodesk API names | Save, run, delete |

C# that writes and AutoCAD commands need the **Edit + C#** permission level on the ribbon
([Staying in Control](Staying-in-Control)).

## Before writing new code

The AI first looks for a saved script and for a proven **skill** (a documented, tested way of doing a task). It
adapts one of those rather than starting from scratch. When code doesn't compile, the error comes with hints such as
the closest member name or the missing namespace; when it fails while running, the error names the call that threw
("thrown by setting Viewport.On"), not only the line. Code that changes an object it opened only for reading is
refused before it runs, with the fix: open it for write, or call `UpgradeOpen()` first.

## AutoCAD commands

`acad_command` runs a command with its answers, for example `["_.-LAYER", "_M", "C-ROAD", ""]`.

- **No clicks needed for objects.** Where the command asks you to pick an object, the AI gives its handle
  (`{"handle": "5687F"}`); for "Select objects" it gives a list of handles then `""`.
- **Dialogs.** For a command that opens a settings dialog, the AI can name the dialog and the button to press
  (`dialog: { title, press }`), so the command finishes without you clicking OK.
- **Files.** A command that writes a file (SAVEAS, WBLOCK, EXPORT, DXFOUT, PLOT to a file, ...) first asks you in a
  window in Civil 3D that shows the path; see [Staying in Control](Staying-in-Control#commands-that-write-files).
- **System variables** the command changed are listed in the answer, since undo doesn't put them back.

## Saved scripts

When code works and the task will come up again, the AI (with your OK) saves it as a named script: a name, a
description, whether it reads or writes, and typed parameters.

- Scripts are compile-checked before saving and stored as plain `.csx` files in
  `<shared folder>\civil3d\scripts` (the shared folder is `Documents\Project Knowledge` by default).
- **The AI reruns one** with `civil3d_script action=run`.
- **You run one yourself** with `MCPRUN` in Civil 3D: type the name, and you're prompted for its parameters (point
  parameters are picked in the drawing). `MCPRUN` works even with the AI connection off.
- `MCPSCRIPTS` lists them.
- Saving a script again keeps the previous version in an archive folder.
- To share scripts with a team, point `CIVIL3D_SCRIPTS_DIR` (where Civil 3D starts) at a folder only trusted people
  can write to.

## For people writing scripts

Scripts get these globals: `Document`, `CivilDoc`, `Database`, `Transaction`, `Editor`, `ModelSpace`, `Args` (typed
access to the call's arguments), `Print(obj)`, `Get<T>(id)`, `AddToModelSpace(entity)`, `FromHandle(hex)`,
`IsWriteMode`, `CancellationToken`. End with `return new { ... };` to send results back.

```csharp
// civil3d_query with args: { "layer": "C-TOPO*" }
var filter = new SelectionFilter(new[] { new TypedValue((int)DxfCode.LayerName, Args.GetString("layer")) });
var result = Editor.SelectAll(filter);
return new { count = result.Status == PromptStatus.OK ? result.Value.Count : 0 };
```

Helpers:

| Helper | What it does |
|---|---|
| `OpenDrawings` | The drawings open in this Civil 3D window |
| `Reference(nameOrPath)` | Opens another drawing **read only** (an open one, or a `.dwg` read in the background); changes still go to the active drawing |
| `FocusOn(...)` | Names the area a change worked on; the view zooms there afterwards |
| `RemovePointGroup(name)` | Deletes a point group safely |
| `SectionSources(groupId)` / `SetSectionSources(...)` | Reads and sets a sample line group's sources without the call that crashes Civil 3D |

Limits: scripts run on Civil 3D's main thread (`await` is refused) and stop after 110 seconds unless the call sets
its own limit (up to 30 minutes). A script that recurses, or makes one long call into Civil 3D, can't be stopped by
the timeout and can freeze Civil 3D until it returns.
