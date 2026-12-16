# Experiment 2 — WBS and Estimation

This folder contains the Experiment 2 deliverables built from the Experiment 1 baseline and the 12-story product backlog. The 28 leaf work packages are consistent across all views and each maps to one student owner.

## WBS views

- [Product-based WBS](wbs-product.drawio) — three levels and seven product branches.
- [Process-based WBS](wbs-process.drawio) — the same WP IDs regrouped by delivery phase.
- [Geographic allocation view](wbs-geographic.drawio) — illustrative Vellore and Chennai buckets only. Academic allocation view only; this is a solo project and no separate team or second developer is claimed.
- [Role-based view](wbs-role.drawio) — functional responsibility hats, all held by Yashvendra Singh.
- [Dictionary](wbs-dictionary.md) — descriptions, deliverables, owners and acceptance criteria for every leaf.

At each parent, its listed children cover all and only that parent's project scope. The leaf work packages are estimated at 8–80 person-hours using PERT Te values.

## Estimates and schedule

- [Estimation workbook](exp2-estimation.xlsx) contains formula cells for Basic COCOMO, PERT Te, sigma and person-hours, plus assumptions and schedule snapshot.
- [ProjectLibre import schedule](project-schedule-import.csv) contains task IDs, outline levels, durations, predecessors, planned dates, milestones and the one resource.
- [Import instructions/status](project-schedule-instructions.md) explains the ProjectLibre fallback and pending items.
- [Editable Excalidraw Gantt source](gantt-excalidraw.excalidraw) and [PNG preview](gantt-excalidraw.png) show the same task sequence and review milestones.
- [Editable network diagram](network-diagram.drawio) shows the same finish-to-start chain.
- [Ten-part Experiment 2 record](exp2-record.md).

ProjectLibre was not detected as installed. The CSV and diagrams are planning artefacts, not a native `.pod`, saved baseline or ProjectLibre PDF export. ProjectLibre-generated outputs remain pending; do not create `exp2-final` until they are completed and verified.
