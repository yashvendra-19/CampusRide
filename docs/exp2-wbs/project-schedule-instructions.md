# ProjectLibre import instructions and schedule status

## Current environment status

ProjectLibre Desktop is **not installed** in the available desktop/workspace environment: the expected Program Files and per-user program locations and Start Menu entries were checked, and no ProjectLibre executable was found. The vendor-linked SourceForge download page lists ProjectLibre 1.9.8 and publishes SHA-256 `32e46ba3ce7b3a81dc8ec648f6baf8f6f6056c8cf9203f75f8187e9e4637833f`; the downloaded MSI bytes measured `b8f38802d56721c2cf50af0fd6af997b56b6a3e2214b091e80d87e884335d710`, so it was not run. The download page is reached from the [official ProjectLibre Desktop page](https://projectlibre.com/projectlibre-desktop/). No native `.pod`, ProjectLibre baseline, ProjectLibre Gantt PDF, or ProjectLibre-calculated network/critical-path output is claimed. Obtain a checksum-matching installer from the official vendor link before any installation attempt.

The CSV is an import-ready schedule source, not a native ProjectLibre file. The Excalidraw Gantt and draw.io network diagram are separate editable planning visuals generated from the same schedule data. Dates assume a Monday–Friday calendar with no holidays; ProjectLibre's configured calendar may shift dates.

## Import workflow

1. Install/open ProjectLibre Desktop from the official vendor source only. Create a new project named **CampusRide** and set its project start date to **2027-01-04** (an assumed planning date, not the experiment date or a claim that work actually began then).
2. In the Gantt task grid, use the available task import/open workflow for comma-separated UTF-8 data. If the installed version does not provide a CSV import wizard, open the CSV in Excel/LibreOffice Calc and paste the task rows into the ProjectLibre task grid in this order: ID, Task Name, Duration, Predecessors, Resource Names, Start, Outline Level. Use the `Planned Start` and `Planned Finish` columns as reference dates; let finish-to-start links recalculate dates under the ProjectLibre calendar.
3. Treat rows with `Outline Level=1` as summary tasks and rows with `Outline Level=2` as work packages or review milestones. Preserve the `Work Package ID` and `WBS ID` in Text fields or Notes so each leaf traces to the product WBS and PERT workbook.
4. Create exactly one resource named **Yashvendra Singh** in the Resource Sheet. Assign that resource to every WP task. Do not create separate Vellore/Chennai resources: those are illustrative WBS allocation buckets only. Keep review milestones at zero duration.
5. Confirm that every populated predecessor is a finish-to-start link. The schedule is serial because one student is the only resource; do not overlap tasks or infer parallel teams.
6. Inspect the Gantt chart, network diagram and resource view. Confirm there is no resource over-allocation, review milestones remain zero days, and the critical path agrees with the single FS chain. Save a real `.pod` file, baseline and ProjectLibre-exported Gantt PDF only after verifying the open project.

## Schedule interpretation

`Duration` contains the PERT expected duration for a work package in days, displayed to two decimals. `Predecessors` references the task ID; ProjectLibre's default dependency is FS and the companion `Dependency Type` field records that assumption. Summary rows are not work packages. `Resource Names` is the sole actual resource. Every leaf package is intended to take 8–80 estimated person-hours (`Te × 8`).

The planning network's critical path is the full serial sequence from WP01 through WP28, with each zero-duration increment review on the FS chain. This is the longest path in the supplied one-resource network, calculated from the CSV dependencies; it is **not** a critical path output produced or verified by ProjectLibre. Verify it in ProjectLibre after import.

## Deliverable status

- Ready: `project-schedule-import.csv`, with task IDs, outline levels, PERT durations, FS predecessors, planned dates, resource assignments and zero-duration review milestones.
- Ready: `gantt-excalidraw.excalidraw` (editable Excalidraw source) and `gantt-excalidraw.png` (a matching programmatic preview, not an Excalidraw export).
- Ready: `network-diagram.drawio` (editable network view of the same serial dependencies).
- Pending desktop work: native ProjectLibre `.pod`, saved baseline, ProjectLibre-rendered Gantt PDF, and ProjectLibre-verified network/critical path/resource view.
