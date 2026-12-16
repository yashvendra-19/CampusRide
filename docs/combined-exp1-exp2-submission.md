# CampusRide: Experiments 1 and 2

**BCSE301P Software Engineering Lab**  
**Student:** Yashvendra Singh · **Registration:** 24BCE2567  
**Project:** CampusRide — Smart Campus Shuttle Tracking and Bus Pass Management System  
**Project type:** Individual project · **Submission date:** 16 December 2026

CampusRide is planned as a responsive web application for students, drivers and the transport office. It brings shuttle routes and stops, trip and GPS updates, live location, arrival estimates and digital bus-pass verification into one service. These two experiments establish the development approach and the work plan; they do not claim that the application has been implemented.

## Experiment 1 — Process model selection

The supplied report and original decision matrix are retained in the repository. The report selects the Incremental Model, scored 4.25/5, with Scrum-inspired planning and review practices adapted for one student. Its technical prototype is intended to address the main uncertainty: getting GPS updates from a trip into a useful, timely map view.

| Deliverable | File or link |
| --- | --- |
| Process-model report | [exp1-process-model.md](exp1-process-model.md) |
| Decision matrix workbook | [exp1-decision-matrix.xlsx](exp1-decision-matrix.xlsx) |
| Ten-part experiment record | [exp1-record.md](exp1-record.md) |
| GitHub backlog and board | [CampusRide Project Board](https://github.com/users/yashvendra-19/projects/1) |

The workbook’s six model scores are Waterfall 2.05, V-Model 2.15, Incremental 4.25, Spiral 3.35, Prototyping 3.75 and Scrum 4.00. The weights total 100 and Incremental ranks first. Twelve story issues have been created and assigned to the student account. The project has the requested workflow values: Backlog, Sprint, In Progress, Review and Done. In the board view audit, four stories appeared in the custom columns (US02 in Backlog; US01, US03 and US05 in Sprint) and the remaining eight appeared in the default Todo column. All 12 are assigned to the student account, but board placement is partly met. Move US06–US12 and US04 from Todo into the intended custom columns, then confirm that the board displays only the five requested workflow columns before taking submission evidence.

## Experiment 2 — WBS and estimation

The same 28 leaf work packages are carried across product, process, geographic and role views, the dictionary, estimation workbook and schedule. Geographic buckets are illustrative academic allocations only; this remains a solo project. Functional responsibility hats and the schedule resource all belong to Yashvendra Singh.

| Deliverable | File |
| --- | --- |
| Experiment 2 index and status | [exp2-wbs/README.md](exp2-wbs/README.md) |
| Product WBS | [wbs-product.drawio](exp2-wbs/wbs-product.drawio) |
| Process WBS | [wbs-process.drawio](exp2-wbs/wbs-process.drawio) |
| Geographic WBS | [wbs-geographic.drawio](exp2-wbs/wbs-geographic.drawio) |
| Role WBS | [wbs-role.drawio](exp2-wbs/wbs-role.drawio) |
| Work-package dictionary | [wbs-dictionary.md](exp2-wbs/wbs-dictionary.md) |
| COCOMO and PERT workbook | [exp2-estimation.xlsx](exp2-wbs/exp2-estimation.xlsx) |
| Schedule import and instructions | [CSV](exp2-wbs/project-schedule-import.csv) · [instructions](exp2-wbs/project-schedule-instructions.md) |
| Excalidraw Gantt | [editable source](exp2-wbs/gantt-excalidraw.excalidraw) · [PNG preview](exp2-wbs/gantt-excalidraw.png) |
| Network diagram | [network-diagram.drawio](exp2-wbs/network-diagram.drawio) |
| Ten-part experiment record | [exp2-record.md](exp2-wbs/exp2-record.md) |

The provisional Basic COCOMO input is 3.0 KLOC. Using the workbook’s stated organic-mode assumptions gives 7.61 person-months, 5.40 months and an average staffing estimate of 1.41 people. The separate illustrative cost assumption is ₹60,000 per person-month, or approximately ₹456,394. PERT durations total 137.17 working days across the work packages. That task-level total differs from the macro COCOMO effort by about 14.96 person-days; the estimates describe different levels of the plan and should not be read as a single reconciled forecast. Spreadsheet formulas and independent arithmetic were inspected; Excel’s own recalculation engine was not run during this audit.

The CSV has 28 summary rows, 28 work-package rows and 11 zero-duration review milestones. Its finish-to-start dependencies reference valid tasks and form an acyclic sequence; one student resource is assigned. The editable Excalidraw Gantt and draw.io network diagram were inspected against that schedule. The Gantt PNG is a programmatic preview, not an Excalidraw application export.

### ProjectLibre plan and remaining review

ProjectLibre Desktop 1.9.8 was used to create [CampusRide.pod](exp2-wbs/CampusRide.pod), save a baseline and export [CampusRide-Gantt.pdf](exp2-wbs/CampusRide-Gantt.pdf). The exported PDF was rendered and inspected. The ProjectLibre task list includes 28 work packages and 11 zero-duration review milestones, assigned to one student resource and linked as a sequential finish-to-start chain; the application displays this chain as critical. The ProjectLibre task list is flat and does not include the WBS summary rows; the four editable WBS diagrams contain the three-level decomposition. The PDF is a ten-page landscape printout. The separate Excalidraw Gantt and Draw.io network diagram remain editable companion artefacts.

Before Experiment 2 can be tagged final, compare the flat ProjectLibre task list with the professor’s expected schedule hierarchy. If summary tasks are required in the application plan, add the seven WBS summary rows and indent their work packages, then refresh the baseline and PDF. The four WBS diagrams already preserve the required three-level decomposition. Do not treat the Excalidraw image as a ProjectLibre export.

## Verification and submission status

| Check | Result |
| --- | --- |
| Experiment 1 report matches the supplied report | Pass; unchanged report copy |
| Decision-matrix values and genuine workbook | Pass; scores and formulas inspected |
| Twelve user-story issues and individual ownership | Pass; issues are assigned to `yashvendra-19` |
| Five requested project Status values | Pass; values are configured |
| All 12 stories placed in the requested workflow columns | Fail / repair needed; four are in custom columns and eight remain in Todo |
| Four WBS views and 28 consistent work packages | Pass; XML and identifier coverage checked |
| Dictionary, PERT/COCOMO formulas and arithmetic | Pass with provisional inputs; formulas inspected and calculations independently checked |
| Schedule links, milestones and sole resource | Pass; 28 work packages, 11 milestones, sequential FS chain and one assigned resource are visible in ProjectLibre |
| Excalidraw Gantt and network view | Pass as editable source/preview; checked against schedule |
| ProjectLibre native plan, baseline and Gantt PDF | Pass; generated and inspected in ProjectLibre 1.9.8; task list is flat rather than grouped by WBS summary rows |
| Experiment 1 tag | `exp1-final` exists on the verified Experiment 1 commit |
| Experiment 2 tag | Not created; review the flat ProjectLibre task list against the professor’s required schedule hierarchy before tagging |

The individual ten-part records are linked above. AI tools assisted with analysis, drafting, spreadsheet work and artifact generation; the student should review the work and be prepared to explain the model choice, WBS, assumptions, formulas and estimates. No installation, software implementation, test execution, screenshot, approval or export is claimed unless identified above as actually completed.

