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
- "PI table for Main Street: stations, deflections, radii, tangents, PC and PT."
- "What's the station and offset of this point from the centerline?"
- "Check the FG profile's K-values for 45 mph."
- "Compare the as-built profile with the design profile every 25 ft."
- "Add a station equation at 12+50."
- "Put a 25 ft curb return between Main Street at 3+60 and Oak Avenue at 1+40, 12 ft off each centerline, with 5 ft
  overlaps."
- "Make that a three-centred return instead: 60 / 25 / 60 ft, with 10 ft end arcs."
- "Export Main Street and its profiles to LandXML."
- "Check superelevation runoff lengths with 12 ft lanes."
- "Rebuild the corridor and give me its volumes."
- "What does the corridor's design section look like at 4+00?"
- "Pavement and base quantities from the corridor."
- "Create section views for the sample line group, laid out by the Basic group plot style."

Curb returns are Civil 3D connected alignments, tied to both roads; the API can't create intersection objects. A
return is one arc or three-centred, and needs a straight overlap onto each road (Civil 3D refuses none). Spiral
returns are set up in Civil 3D's own dialog. The PI table works out every PI from the alignment's pieces, spiral groups
and angle points included.

Section views are arranged by the group plot style you name (its arrangement and spacing between views); to change the
layout, change or pick another plot style. The views move into place once the change is made.

The design checks follow AASHTO's *Green Book* (2018) and say which criterion they used; your project's own criteria
govern.

## Surfaces and grading

`civil3d_surface`, `civil3d_grading`, `civil3d_slope_analysis`

- "Elevation range, area and triangle count of EG."
- "What's the slope at this point, and which way does the ground fall?"
- "Sample EG every 10 ft along this line."
- "Cut and fill between EG and FG, and inside this polygon."
- "How much of the pond surface is above and below elevation 100?"
- "What is EG built from?"
- "Make a surface from this DEM; it's in latitude/longitude (LL83)." (Civil 3D moves it into the drawing's coordinate
  system, so the drawing needs one set)
- "Slope analysis of the pond surface by range."
- "Drape this feature line on FG."
- "Compare the as-built surface with design on a 10 ft grid and show me where it's off by more than 0.1 ft."

The as-built checks give the mean, RMSE and worst spots, plus the 95 % accuracy figures (1.96 x RMSE, the NSSDA /
ASPRS vertical figure, and the distance 95 % of the samples are within).

## Points, survey and COGO

`civil3d_point`, `civil3d_survey`, `civil3d_geometry`, `civil3d_coordinate_system`

- "Import this point file with the PNEZD (comma delimited) format."
- "How many points are in each point group?"
- "Inverse between points 101 and 205."
- "Add a setup on point 1, instrument height 5.25, backsighting point 2 at 0°."
- "Solve this curve: radius 500, delta 23°."
- "Georeference report: convergence and combined factor at the site."

## Pipes and drainage

`civil3d_pipe`, `civil3d_hydrology`, `civil3d_detention`

- "Check cover, slope and velocity on the storm network."
- "Size the storm pipes for a 10-year storm with catalog parts."
- "Hydraulic grade line for the network."
- "Build this water main as a pressure network from this table of pipes."
- "Cover on the water main: least and most."
- "Trace the flow path from here and estimate peak runoff."
- "Set the curve number of catchment A-3 to 77."
- "Stage-storage table for the basin surface."

A pressure network built from a table joins pipe ends that meet and tells you the angle at each joint; where three or
more ends meet it lists the spot, since that needs a tee or cross fitting. A catchment's curve number is the one its
runoff method uses (SCS, SBUH or SWMM); a catchment on the rational or time-of-concentration method has none, and the
AI says so rather than changing the method.

## Land

`civil3d_parcel`

- "List the parcels with areas and perimeters."
- "Move this lot line so lot 7 is 0.25 acres."

## Checks, quantities and cost

`civil3d_qc`, `civil3d_quantity_takeoff`, `civil3d_cost_estimation`, `civil3d_standards`

- "Run a QC check of the drawing and write a report."
- "Check the corridor: is anything built but empty?"
- "Earthwork by sections between EG and FG along Main Street every 25 ft, with mass ordinates."
- "Compute materials for EG against FG on the sample lines."
- "How close do the swept paths come to the curbs and poles?" (Vehicle Tracking paths on `ATR*` layers, or any
  layers you name)
- "Pipe lengths by size for the sanitary network."
- "Check layer names and lineweights against our standards and fix what's wrong."
- "Which objects are missing labels?"

## Sheets and project

`civil3d_plan_production`, `civil3d_project`, `civil3d_workflow`

- "Publish these layouts to PDF."
- "Change the viewport scale on sheet C-104 to 1\" = 20'."
- "List the view frames and tell me if any part of the alignment isn't on a sheet."
- "Sync the out-of-date data shortcuts."

Every published PDF is checked after it's written: each page's paper and plot scale, its size read back from the
file, and pages that came out empty. A sheet not at 1:1, on another paper or cut off gets a warning. The layouts'
own page setups are never changed. Sheets on different paper sizes or rotations go in separate PDFs: one PDF from
Civil 3D holds one paper. View frames can be read and checked, but only Civil 3D's Create View Frames wizard makes
them.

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
