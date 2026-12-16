# Experiment 2 — WBS and Estimation

This folder contains the Experiment 2 deliverables built from the Experiment 1 baseline and the 12-story product backlog. The 28 leaf work packages are consistent across all views and each maps to one student owner.

## WBS views

- [Product-based WBS](wbs-product.drawio) — three levels and seven product branches. [Layered Mermaid source](wbs-product.mmd) is also provided; the combined report renders this hierarchy.
- [Process-based WBS](wbs-process.drawio) — the same WP IDs regrouped by delivery phase.
- [Geographic allocation view](wbs-geographic.drawio) — illustrative Vellore and Chennai buckets only. Academic allocation view only; this is a solo project and no separate team or second developer is claimed.
- [Role-based view](wbs-role.drawio) — functional responsibility hats, all held by Yashvendra Singh.
- [Dictionary](wbs-dictionary.md) — descriptions, deliverables, owners and acceptance criteria for every leaf.

At each parent, its listed children cover all and only that parent's project scope. The leaf work packages are estimated at 8–80 person-hours using PERT Te values.

## Estimates and schedule

- [Estimation workbook](exp2-estimation.xlsx) contains formula cells for Basic COCOMO, PERT Te, sigma and person-hours, plus assumptions and schedule snapshot.
- [ProjectLibre source schedule](project-schedule-import.csv) contains task IDs, outline levels, durations, predecessors, planned dates, milestones and the one resource.
- [ProjectLibre native plan](CampusRide.pod) was saved in ProjectLibre Desktop 1.9.8 with a baseline. [Gantt PDF](CampusRide-Gantt.pdf) is the application's export.
- [Project schedule instructions and status](project-schedule-instructions.md) records how the app plan was made and the remaining hierarchy review.
- [Editable Excalidraw Gantt source](gantt-excalidraw.excalidraw) and [PNG preview](gantt-excalidraw.png) show the same task sequence and review milestones.
- [Editable network diagram](network-diagram.drawio) shows the same finish-to-start chain.
- [Ten-part Experiment 2 record](exp2-record.md).

The app plan contains the 28 work packages and 11 review milestones, assigned to one student and linked sequentially. The WBS diagrams show three levels; the app task list itself is flat and omits summary rows. Review whether the professor expects the hierarchy inside the ProjectLibre schedule before creating `exp2-final`.

