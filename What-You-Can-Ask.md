# What You Can Ask

You don't need to know the tool names: ask in plain words and the AI picks the tool. The names are here so you can
recognise them in your AI app and ask for one by name when you want to.

By default your AI app sees **one tool per job area**, each with an `action` parameter. The complete, always
up-to-date list of every tool and action is
[docs/tools.generated.md](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/docs/tools.generated.md);
parameters and workflows are in
[docs/tools.md](https://github.com/michaelwachter20/civil3d-mcp-unified/blob/main/docs/tools.md).

## Connection and drawing

`civil3d_health`, `civil3d_session`, `civil3d_drawing`, `civil3d_report`, `civil3d_job`

- "Is Civil 3D connected? What's the AI permission level?"
- "What drawings are open? Switch to the profile sheet drawing."
- "Show me a picture of the current view."
- "Undo your last change."

## Alignments and roads

`civil3d_alignment`, `civil3d_profile`, `civil3d_superelevation`, `civil3d_intersection`,
`civil3d_sight_distance`, `civil3d_corridor`, `civil3d_assembly`, `civil3d_section`

- "Give me the geometry report for Main Street: tangents, curves, spirals."
- "What's the station and offset of this point from the centerline?"
- "Check the FG profile's K-values for 45 mph."
- "Add a station equation at 12+50."
- "Check superelevation runoff lengths with 12 ft lanes."
- "Rebuild the corridor and give me its volumes."
- "Create section views for the sample line group."

The design checks follow AASHTO's *Green Book* (2018) and say which criterion they used; your project's own criteria
govern.

## Surfaces and grading

`civil3d_surface`, `civil3d_grading`, `civil3d_slope_analysis`

- "Elevation range, area and triangle count of EG."
- "Sample EG every 10 ft along this line."
- "Cut and fill between EG and FG, and inside this polygon."
- "Slope analysis of the pond surface by range."
- "Drape this feature line on FG."
- "Compare the as-built surface with design and show me where it's off by more than 0.1 ft."

## Points, survey and COGO

`civil3d_point`, `civil3d_survey`, `civil3d_geometry`, `civil3d_coordinate_system`

- "Import this point file with the PNEZD (comma delimited) format."
- "How many points are in each point group?"
- "Inverse between points 101 and 205."
- "Solve this curve: radius 500, delta 23°."
- "Georeference report: convergence and combined factor at the site."

## Pipes and drainage

`civil3d_pipe`, `civil3d_hydrology`, `civil3d_detention`

- "Check cover, slope and velocity on the storm network."
- "Size the storm pipes for a 10-year storm with catalog parts."
- "Hydraulic grade line for the network."
- "Trace the flow path from here and estimate peak runoff."
- "Stage-storage table for the basin surface."

## Land

`civil3d_parcel`

- "List the parcels with areas and perimeters."
- "Move this lot line so lot 7 is 0.25 acres."

## Checks, quantities and cost

`civil3d_qc`, `civil3d_quantity_takeoff`, `civil3d_cost_estimation`, `civil3d_standards`

- "Run a QC check of the drawing and write a report."
- "Earthwork by sections between EG and FG along Main Street every 25 ft, with mass ordinates."
- "Pipe lengths by size for the sanitary network."
- "Check layer names and lineweights against our standards and fix what's wrong."
- "Which objects are missing labels?"

## Sheets and project

`civil3d_plan_production`, `civil3d_project`, `civil3d_workflow`

- "Publish these layouts to PDF."
- "Change the viewport scale on sheet C-104 to 1\" = 20'."
- "Sync the out-of-date data shortcuts."

## Help with Civil 3D itself

`civil3d_help` searches the Autodesk Offline Help installed with Civil 3D, with screenshots and the best matching
Autodesk tutorial video. It doesn't need Civil 3D running.

- "How do I create grading criteria?"
- "Show me the help topic on sample line groups."

## When no tool fits

The AI can write C# that runs inside Civil 3D, or run an AutoCAD command with its answers. See
[Code and Saved Scripts](Code-and-Saved-Scripts).

## Tool modes

- **Aliases:** each job-area tool also has narrower aliases (`civil3d_surface_volume_calculate` is
  `civil3d_surface action=volume_calculate`). They unlock nothing extra. Set `CIVIL3D_ENABLE_TOOL_ALIASES=true` to
  list them all.
- **Search mode:** for clients that load every tool into every chat, `CIVIL3D_TOOL_MODE=search` lists only the
  everyday tools plus `civil3d_tools` (search, describe) and `civil3d_tools_call` (run any action). Every tool stays
  usable.

See [Configuration](Configuration).
