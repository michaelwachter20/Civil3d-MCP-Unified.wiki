# Civil 3D MCP Unified

**Let an AI assistant such as Claude work in the drawing you have open in Autodesk Civil 3D 2027.**

You ask in plain words; the AI reads the drawing, runs checks and calculations, and, when you allow it, makes the
change while you watch. Everything runs on your own PC: nothing leaves it except what your AI app itself sends to
its model.

> **Tested only with Autodesk Civil 3D 2027 (English) on Windows 11.** Civil 3D 2026 and earlier can't load it, and
> it doesn't work in plain AutoCAD. On any other setup, try it on a copy of a drawing first.

## Things you can ask

- "What alignments are in this drawing, and how long is each one?"
- "Check the profile on Main Street against a 40 mph design speed and tell me what fails."
- "Earthwork between EG and FG along this alignment every 25 ft, with mass ordinates."
- "Trace the flow path from this point and estimate the peak runoff with the Rational Method."
- "Size the storm network for a 10-year storm and check the velocities."
- "PI table for Main Street, and export it with its profiles to LandXML."
- "Pavement and base quantities from the corridor."
- "Compare the as-built surface with design on a 10 ft grid: how far off is it, at 95 %?"
- "Publish the plan/profile sheets to PDF." (each page's paper and scale are checked in the finished file)
- "Move the point labels so they don't overlap, and save that as a script I can rerun."

More, by job area, on [What You Can Ask](What-You-Can-Ask).

## How it fits together

```text
AI app (Claude Desktop, Claude Code, ...)
   |  MCP over stdio
civil3d-mcp server (Node.js, on your PC)
   |  JSON-RPC over TCP, 127.0.0.1 ports 8080-8089
Civil3DMcpPlugin.dll (inside Civil 3D)  -->  your open drawing
```

The AI gets work done three ways, from the most guarded to the most flexible:

1. **Dedicated tools** for everyday Civil 3D work: alignments, profiles, surfaces, corridors, sections, pipes,
   grading, points, survey, parcels, QC, quantities, hydrology, plan production.
2. **C# code** the AI writes and runs inside Civil 3D, for anything the AutoCAD and Civil 3D .NET APIs can do.
3. **AutoCAD commands** with their prompt answers.

Work that proves useful can be saved as a **named script** that the AI, or you with `MCPRUN`, reruns later.

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Download, install the plugin, connect your AI app, update, uninstall |
| [Getting Started](Getting-Started) | The ribbon tab, turning the connection on, your first requests, several Civil 3D windows |
| [Staying in Control](Staying-in-Control) | Permissions, approvals, previews, undo, and what the AI may never do on its own |
| [What You Can Ask](What-You-Can-Ask) | The tools by job area, with example requests |
| [Code and Saved Scripts](Code-and-Saved-Scripts) | C# in Civil 3D, AutoCAD commands, saving a script and running it with `MCPRUN` |
| [Learning and Job Knowledge](Learning-and-Job-Knowledge) | Preferences, lessons, skills, project notes and good practices |
| [Troubleshooting](Troubleshooting) | Error codes and what to do about them |
| [Configuration](Configuration) | The settings most people change |
| [FAQ](FAQ) | Short answers to common questions |

The full reference stays in the repository, checked on every build:
[README](https://github.com/michaelwachter20/civil3d-mcp-unified#readme),
[every tool and action](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/docs/tools.generated.md),
[parameters and workflows](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/docs/tools.md) and the
[changelog](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/CHANGELOG.md).
