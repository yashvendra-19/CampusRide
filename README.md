# CampusRide

## Smart Campus Shuttle Tracking and Bus Pass Management System

CampusRide is a planned responsive web application for campus shuttle tracking and student bus-pass management. Students will be able to view routes, stops, active shuttle locations, approximate arrival times, and a digital QR bus pass. Drivers will manage assigned trips and share location during active trips. Transport administrators will maintain buses, drivers, routes, stops, trip assignments, and passes.

## Project details

- **Course:** BCSE301P — Software Engineering Lab
- **Student:** Yashvendra Singh (24BCE2567)
- **Project type:** Individual web application project; per the supplied solo-project clarification.
- **Primary process model:** Incremental Model, supported by an initial technical prototype to validate the GPS-to-backend-to-map flow.
- **Planning approach:** Personal backlog, approximately two-week increments, progress checks, and end-of-increment reviews. These are solo-project planning aids, not a multi-person Scrum team.
- **Status:** Experiments 1 and 2 are packaged as documentation and planning deliverables. The application itself has not yet been implemented.

## Scope

The initial scope covers role-based sign-in; route, stop, bus, driver and trip management; driver GPS sharing during an authorised active trip; live bus markers and location freshness; approximate ETA; digital QR bus passes and validation; and basic trip/status notifications. Dedicated GPS hardware, guaranteed background tracking after a phone is locked or the browser is closed, machine-learning ETA prediction, and institutional-system integrations are outside the first version unless later approved.

## Proposed technology stack

The report proposes React + Vite, Java + Spring Boot, MySQL, REST APIs, Spring WebSocket/STOMP, Leaflet with a suitable OpenStreetMap-compatible tile provider, browser Geolocation API, Postman/JUnit, and GitHub Projects. These are planned technologies; versions and actual implementation status will be recorded when verified. No application features are claimed as implemented.

## Combined Experiment 1 + 2 package

Start at [the combined final report](docs/combined-exp1-exp2-final-report.md), which links the separate ten-part Experiment 1 and Experiment 2 records and all deliverables.

### Experiment 1

- [Process-model report](docs/exp1-process-model.md)
- [Decision-matrix workbook](docs/exp1-decision-matrix.xlsx) — genuine export of the connected Google Sheet
- [Experiment 1 record](docs/exp1-record.md)
- [CampusRide Project Board](https://github.com/users/yashvendra-19/projects/1) — 12 user stories are assigned to the student.
- Selected model: Incremental (**4.25/5**); Scrum: 4.00, Prototyping: 3.75, Spiral: 3.35, V-Model: 2.15, Waterfall: 2.05. Weights total 100. Characteristic ratings and model-fit scores are distinct measures.

### Experiment 2

- [WBS, estimation and schedule deliverables](docs/exp2-wbs/README.md)
- Four editable WBS views, 28-entry dictionary, formula-based COCOMO/PERT workbook, schedule CSV, import instructions, editable Excalidraw Gantt, PNG preview and network diagram.
- ProjectLibre Desktop 1.9.8 outputs are included: [native plan](docs/exp2-wbs/CampusRide.pod), saved baseline in the plan and [ProjectLibre Gantt PDF](docs/exp2-wbs/CampusRide-Gantt.pdf). The app task list contains 28 work packages and 11 milestones in a sequential FS chain, assigned to Yashvendra Singh. It is flat rather than grouped under WBS summary rows; review the professor’s schedule hierarchy requirement before tagging Experiment 2 final. The latest board check placed eight stories in custom columns and left US06 and US10–US12 in GitHub’s default Todo column.

## Repository structure

- `docs/combined-exp1-exp2-final-report.md` — combined Experiment 1 and 2 report
- `docs/combined-exp1-exp2-submission.md` — combined artifact index
- `docs/exp1-process-model.md`, `docs/exp1-record.md`, `docs/exp1-decision-matrix.xlsx`
- `docs/exp2-wbs/` — four WBS views, dictionary, estimation workbook, import schedule, Gantt/network diagrams and Experiment 2 record
- `docs/exp3-erd/` through `docs/exp10-ui/` — placeholders for future experiment artefacts
- `src/` — reserved for application source; no app has been generated
- `tests/` — reserved for future test artefacts

Google Sheets and GitHub Projects are web services that do not display product versions in the used views. Refer to the combined guide for Experiment 1 verification and pending ProjectLibre tasks.

