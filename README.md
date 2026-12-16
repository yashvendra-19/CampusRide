# CampusRide

## Smart Campus Shuttle Tracking and Bus Pass Management System

CampusRide is a planned responsive web application for campus shuttle tracking and student bus-pass management. Students will be able to view routes, stops, active shuttle locations, approximate arrival times, and a digital QR bus pass. Drivers will manage assigned trips and share location during active trips. Transport administrators will maintain buses, drivers, routes, stops, trip assignments, and passes.

## Project details

- **Course:** BCSE301P – Software Engineering Lab
- **Student:** Yashvendra Singh (24BCE2567)
- **Project type:** Individual web application project; faculty approval for the individual arrangement is pending.
- **Primary process model:** Incremental Model, supported by an initial technical prototype to validate the GPS-to-backend-to-map flow.
- **Planning approach:** Personal backlog, approximately two-week increments, progress checks, and end-of-increment reviews. These are solo-project planning aids, not a multi-person Scrum team.
- **Status:** Experiment 1 baseline and initial backlog preparation. The application itself has not yet been implemented.

## Scope

The initial scope covers role-based sign-in; route, stop, bus, driver and trip management; driver GPS sharing during an authorised active trip; live bus markers and location freshness; approximate ETA; digital QR bus passes and validation; and basic trip/status notifications. Dedicated GPS hardware, guaranteed background tracking after a phone is locked or the browser is closed, machine-learning ETA prediction, and institutional-system integrations are outside the first version unless later approved.

## Proposed technology stack

The report proposes React + Vite, Java + Spring Boot, MySQL, REST APIs, Spring WebSocket/STOMP, Leaflet with a suitable OpenStreetMap-compatible tile provider, browser Geolocation API, Postman/JUnit, and GitHub Projects. These are planned technologies; versions and actual implementation status will be recorded when verified. No application features are claimed as implemented.

## Experiment 1

- [Process model report](docs/exp1-process-model.md)
- [Decision-matrix workbook](docs/exp1-decision-matrix.xlsx)
- Selected model: Incremental (**4.25/5**); Scrum: 4.00, Prototyping: 3.75, Spiral: 3.35, V-Model: 2.15, Waterfall: 2.05.
- The matrix weights total 100. The project characteristic ratings and model-fit scores are separate measures.
- Faculty approval for completing the project individually remains pending. Actual software versions and required screenshots remain to be recorded by the student.

## Repository structure

- `README.md`
- `docs/exp1-process-model.md` and `docs/exp1-decision-matrix.xlsx`
- `docs/exp2-wbs/` through `docs/exp10-ui/` for future experiment artefacts
- `src/` for application source
- `tests/` for test artefacts

Experiment folders are placeholders for their future lab artefacts. Refer to the [Experiment 1 report](docs/exp1-process-model.md) for scope, ratings, weighted model comparisons, risks, and planned increments.
