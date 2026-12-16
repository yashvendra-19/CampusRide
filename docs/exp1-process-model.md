# Experiment 1: Analysis and Identification of a Suitable Process Model

**Project:** CampusRide – Campus Shuttle Tracking and Bus Pass Management System  
**Course:** BCSE301P – Software Engineering Lab  
**Experiment:** 1 of 10  
**Faculty:** Prof. Anil Kumar K, VIT Vellore  
**Project type:** Individual web application project  
**Student:** Yashvendra Singh  
**Registration number:** 24BCE2567  
**Date performed:** 16 December 2026  
**Document prepared:** 16 December 2026  

> **Before submission:** Confirm that the faculty accepts the individual-project arrangement. Fill the bracketed fields, enter actual tool versions and the real repository URL, validate the ratings and scores, and add screenshots of your own project board and diagrams. The initial ratings and matrix scores below are reasoned judgements, not measured facts.

## 1. Experiment number, title, date and project roles

**Experiment:** 1 of 10 – Analysis and Identification of a Suitable Process Model.  
**Project:** CampusRide – Campus Shuttle Tracking and Bus Pass Management System.  
**Date performed:** 16 December 2026.  
**Student:** Yashvendra Singh (24BCE2567).  
**Project arrangement:** Individual project; faculty approval to be confirmed.

| Responsibility from lab manual | Assigned to | How it is handled |
|---|---|---|
| Product Owner | Student | Defines and maintains requirements and scope. |
| Architect | Student | Designs the architecture and prepares models. |
| Quality Lead | Student | Checks diagram correctness, consistency and tests. |
| Scrum Master / Repository Owner | Student | Maintains the task board, Git repository and submissions. |

The lab manual describes rotating team responsibilities. Since this is an individual project, the student will perform each responsibility. Confirm this arrangement with the faculty.

## 2. Aim

To analyse the characteristics of CampusRide and select, with written justification, the most suitable software process model using a weighted decision matrix.

## 3. Tools used (record actual versions)

| Tool | Purpose | Version / status |
|---|---|---|
| Google Docs / Microsoft Word / LibreOffice Writer | Prepare and edit the report. | [Enter actual version or web-app access date] |
| Google Sheets | Prepare the weighted decision matrix, formulas and comparison chart. | Web application; record access date if required. |
| Git and GitHub | Version control and repository submission. | [Enter installed Git version]; https://github.com/yashvendra-19/CampusRide |
| GitHub Projects | Maintain the initial product backlog. | To be recorded after board creation. |
| Excalidraw | Sketch the initial system and user flow. | To be recorded if used. |

Additional tools planned for later experiments: draw.io, Modelio, ProjectLibre, MySQL Workbench, Postman, JUnit, Selenium and JMeter. Record versions when they are actually installed and used. In the final submission, keep this table accurate: distinguish tools already used from tools that are only planned.

## 4. Brief theory

A software process model defines the activities, their order and outputs used to develop software. The suitable model depends on requirement stability, technical risk, need for early delivery, user feedback and documentation needs.

| Model | Brief explanation |
|---|---|
| Waterfall | Sequential requirements, design, coding, testing and deployment; fits stable requirements. |
| V-Model | Links each development phase to a corresponding test level; supports traceability. |
| Incremental | Delivers the system in planned feature increments. |
| Prototyping | Builds a quick prototype to clarify uncertain requirements; it may be discarded or evolved. |
| Spiral | Repeats planning, risk analysis, engineering and evaluation; suited to large/high-risk projects. |
| Unified Process (RUP) | Use-case-driven iterative phases: inception, elaboration, construction and transition. |
| Scrum | Agile framework using fixed-length sprints, product backlog, daily scrum, review and retrospective. |
| Extreme Programming (XP) | Agile engineering practices such as pair programming, test-first development, continuous integration and small releases. |
| Kanban | Continuous workflow on a visual board with work-in-progress limits. |

## 5. Procedure followed

1. Describe CampusRide, its users, problem and main features.
2. Rate the six project factors from 1 (low) to 5 (high).
3. Shortlist six process models from the lab manual.
4. Assign selection-criterion weights totalling 100.
5. Score each shortlisted model from 1 to 5 against every criterion.
6. Calculate weighted scores in a spreadsheet.
7. Select the highest-scoring model and justify it.
8. Tailor the model to the individual project by defining increment length, review routine, tools and artefacts.
9. Prepare the report and spreadsheet for the repository; confirm the individual-project arrangement with faculty.

## 6. Outputs

### 6.1 Project description

CampusRide is a responsive web application for tracking campus shuttle buses and managing student bus passes. Students can view shuttle routes and stops, see the live location of an active bus on a map, check an estimated arrival time and access a digital bus pass with a QR code. Drivers can sign in, start and end assigned trips, and share the bus location from a smartphone browser after granting location permission. The transport administrator can manage buses, drivers, routes, stops, trip assignments and bus-pass records. The system uses the device location service for GPS coordinates and an external map-tile service to display the map.

**Actors and external systems**

| Actor / external system | Responsibility |
|---|---|
| Student | Views routes, stops, active bus locations, estimated arrival times and own digital bus pass. |
| Driver | Signs in, starts/ends assigned trips and shares the bus location during an active trip. |
| Transport administrator | Manages buses, drivers, routes, stops, trip assignments and bus passes. |
| Device GPS / browser Geolocation API | Supplies driver-device coordinates after permission is granted. |
| Map tile service | Supplies the map tiles displayed by the application. |

**In scope:** role-based sign-in; bus, driver, route and stop management; trip start/end; GPS sharing during active trips; live bus markers on a map; approximate ETA; digital bus passes with QR codes and validation; and basic trip/status notifications.

**Out of scope for the first version:** dedicated GPS hardware installation; guaranteed background tracking after the phone is locked or the browser is closed; machine-learning ETA prediction; and integration with institutional systems unless access is officially provided.

### 6.2 Project characteristics – six ratings

These ratings describe the project itself and are different from model-fit scores in the weighted matrix.

| Project factor | Rating (1–5) | Reason |
|---|---:|---|
| Requirement clarity | 3 | Main functions are known, but route/stop data, ETA rules and alert behaviour need validation. |
| Expected requirement change | 4 | Feedback may change tracking, route, bus-pass and notification requirements. |
| Technical risk | 4 | GPS accuracy, intermittent connectivity, real-time updates and location privacy create technical risks. |
| Need for early delivery | 4 | A working map and basic live-tracking flow should be demonstrated early. |
| Availability of users for feedback | 3 | Students should be reachable, but driver and transport-office access must be confirmed. |
| Need for formal documentation or compliance | 3 | Lab documentation is required and location data needs careful access control; no additional regulatory regime is assumed. |

### 6.3 Process models considered

| Model | Summary | Fit for CampusRide |
|---|---|---|
| Waterfall | Fixed sequence of requirements, design, coding, testing and deployment. | Less suitable because GPS, ETA and UI requirements may change after testing. |
| V-Model | Each development phase is paired with a corresponding testing phase. | Good test planning, but comparatively rigid for evolving requirements and a solo project. |
| Incremental | Delivers the system in planned feature increments. | Highly suitable: tracking can be delivered first, followed by further features. |
| Spiral | Repeated cycles of planning, risk analysis, engineering and evaluation. | Risk-focused, but formal cycle overhead is high for this project size. |
| Prototyping | Builds a quick prototype to clarify uncertain requirements. | Useful for validating GPS, map display and live updates, but not sufficient alone as the full delivery strategy. |
| Scrum | Fixed-length sprints deliver working increments using a backlog and reviews. | Supports change and feedback, but full Scrum roles/ceremonies do not naturally fit a one-person project. |

### 6.4 Weighted decision matrix

**Selection criteria and weights**

| Selection criterion | Weight |
|---|---:|
| Handles changing requirements | 20 |
| Early working release | 20 |
| Availability of user feedback | 15 |
| Risk control (GPS, connectivity and privacy) | 20 |
| Suitability for one developer | 15 |
| Documentation and traceability | 10 |
| **Total** | **100** |

**Model-fit scores (1 = poor fit, 5 = excellent fit)**

| Selection criterion | Weight | Waterfall | V-Model | Incremental | Spiral | Prototyping | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Handles changing requirements | 20 | 1 | 1 | 4 | 4 | 5 | 5 |
| Early working release | 20 | 1 | 1 | 5 | 2 | 3 | 5 |
| Availability of user feedback | 15 | 1 | 1 | 4 | 3 | 5 | 5 |
| Risk control (GPS, connectivity and privacy) | 20 | 2 | 4 | 4 | 5 | 3 | 3 |
| Suitability for one developer | 15 | 4 | 2 | 5 | 2 | 4 | 3 |
| Documentation and traceability | 10 | 5 | 5 | 3 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **2.05** | **2.15** | **4.25** | **3.35** | **3.75** | **4.00** |

**Formula:** Weighted score = Σ (weight × model score) ÷ 100.

**Example for Incremental:** (20×4 + 20×5 + 15×4 + 20×4 + 15×5 + 10×3) ÷ 100 = **4.25**.

| Rank | Model | Weighted score |
|---:|---|---:|
| 1 | Incremental | 4.25 |
| 2 | Scrum | 4.00 |
| 3 | Prototyping | 3.75 |
| 4 | Spiral | 3.35 |
| 5 | V-Model | 2.15 |
| 6 | Waterfall | 2.05 |

The scores are reasoned assessments for this project, not measured facts. Review them if actual access to users, technical constraints or scope changes.

### 6.5 Selected model and justification

**Selected primary process model: Incremental Model, supported by an initial technical prototype and selected Scrum-inspired planning practices.**

The weighted decision matrix gives Incremental the highest score (**4.25/5**). Scrum is second with **4.00/5**, a difference of 0.25. Therefore, Incremental is selected as the primary development model. Because the Scrum score is relatively close, useful planning and review practices from Scrum will be adapted to the individual project; this does not mean that a full Scrum team or all Scrum roles and ceremonies will be used.

The reasons for selecting Incremental are:

1. **Early working functionality:** a basic route map and live bus-location feature can be delivered before the complete application is finished.
2. **Manageable solo workload:** the application can be divided into smaller increments, each with a clear feature set and testable output.
3. **Changing requirements:** feedback on the map, stop information, ETA and bus-pass experience can be incorporated into later increments.
4. **Risk reduction:** a short technical prototype can test the GPS-to-backend-to-map flow before the rest of the application is built.
5. **Continuous verification:** each increment can be tested before adding the next set of features.

The initial prototype is a risk-reduction activity used before the planned feature increments; it is not a replacement for the Incremental Model. The Scrum-inspired practices will be limited to maintaining a prioritised backlog, planning each increment, reviewing completed work and recording retrospective improvements. Since this is a solo project, there will be no claim of a multi-person Scrum team or mandatory daily team stand-ups.

### 6.6 Tailoring the model to the individual project

**Increment length:** approximately two weeks per increment. Each increment will follow a small cycle of selecting requirements, planning the work, designing and implementing the selected features, testing the result, integrating it with the existing application and reviewing the completed output. The next increment will be selected after reviewing the previous one.

**Planning and review activities adapted for one person:**

| When | Activity | Purpose |
|---|---|---|
| Start of each increment | Personal planning / backlog selection | Choose realistic user stories, set priorities and define the increment goal. |
| During development | Short progress check | Review completed, blocked and untested tasks and update the task board. |
| During development | Feature testing | Check each completed feature against its expected behaviour before integration. |
| End of each increment | Increment review / demonstration | Check the working output against acceptance criteria and seek student, driver or transport-office feedback where access is available. |
| End of each increment | Retrospective notes | Record what worked, what caused difficulty and one improvement for the next increment. |

**Artefacts to be maintained across Experiments 2–10:**

| Experiment | Planned artefact(s) for CampusRide |
|---|---|
| 2 – Planning | Work Breakdown Structure (WBS), ProjectLibre project file and Gantt chart. |
| 3 – Database modelling | Entity Relationship Diagram (ERD), MySQL Workbench model and SQL schema. |
| 4 – Data-flow modelling | Data Flow Diagrams (DFDs) and data dictionary. |
| 5 – Behaviour modelling | State and activity diagrams. |
| 6 – Structural modelling | Use-case and class diagrams. |
| 7 – Interaction modelling | Sequence / interaction diagrams for key flows such as starting a trip and updating a bus location. |
| 8 – Architecture | System architecture and deployment diagrams. |
| 9 – Testing | Test plan, test cases, test results and relevant JUnit/Selenium/JMeter evidence. |
| 10 – User interface | Wireframes, screen designs and UI implementation evidence. |

These artefacts will be kept consistent with the CampusRide project description, actors, scope and selected process model. The actual deliverables should follow the faculty's instructions for each later experiment.

**Tools and technologies:** React + Vite (frontend); Java + Spring Boot (backend); MySQL (database); Spring WebSocket/STOMP (live updates); Leaflet with a suitable OpenStreetMap-compatible tile provider (map); browser Geolocation API (driver location); Postman/JUnit (API and unit testing); Excalidraw for early sketches and draw.io / Modelio for formal diagrams; Git/GitHub/GitHub Projects (version control and backlog); MySQL Workbench (database modelling); and ProjectLibre (project scheduling). Record actual versions when each tool is installed or used.

**Architecture baseline:** CampusRide will use a modular monolith: one React frontend, one Spring Boot backend and one MySQL database. REST APIs handle normal operations such as sign-in, route information, trip start/end and pass validation. The driver page sends location updates during an active trip. The backend validates the assigned active trip, stores the latest position and broadcasts updates through WebSocket/STOMP. Student pages subscribe to the relevant bus-location channel and update the map marker without refreshing the page.

**Main proposed data entities:** User, Bus, Route, Stop, RouteStop, Trip, CurrentBusLocation, LocationHistory and BusPass. RouteStop stores the order of stops on each route.

**ETA:** Begin with an approximate estimate based on remaining route distance and a recent or configured average speed. Label it as an estimate, not a guaranteed arrival time.

**Location privacy and browser limitation:** Ask the driver for browser location permission; collect location only for an authorised active trip; stop collection when the trip ends; and restrict location updates to the assigned driver. Browser geolocation requires permission and a secure context. Reliable tracking while the phone is locked or browser is in the background is not guaranteed.

**Proposed increments**

| Increment | Main deliverable |
|---|---|
| Initial prototype | Verify browser GPS, backend receipt, WebSocket broadcast and map-marker movement. |
| 1 | Database foundation, sign-in and role-based dashboards. |
| 2 | Bus, driver, route and stop management. |
| 3 | Trip start/end and driver location reporting. |
| 4 | Student live map and basic ETA display. |
| 5 | Digital bus pass with QR code and validation. |
| 6 | Basic notifications, route/status exceptions and administrator reports. |
| Final hardening | Functional, security and usability tests; documentation and demonstration. |

### 6.7 Risks of the selected model and mitigation

| Risk | Possible impact | Mitigation |
|---|---|---|
| Requirements misunderstood | Rework in later increments. | Confirm route, stop, driver and pass workflows with representative users. |
| GPS inaccurate or unavailable | Bus marker may jump or stop updating. | Handle permission denial/stale coordinates; show last-updated time; test under different conditions. |
| Intermittent network | Students may see old locations. | Show connection/staleness status, reconnect and retain latest valid location. |
| Browser background restrictions | Location updates may stop when the page is backgrounded. | Keep the driver page active for the prototype; disclose limitation; consider native app or hardware only if required. |
| Inaccurate ETA | Students may rely on a misleading arrival time. | Label ETA approximate and suppress it when data is stale. |
| Location data exposed improperly | Privacy and security concern. | Require authentication, role checks and active-trip validation; minimise retention. |
| Solo workload too large | Incomplete features or rushed testing. | Prioritise core tracking and passes; make advanced analytics optional. |
| External map tiles unavailable/restricted | Map may not load reliably. | Show attribution, follow provider policies and select a suitable provider for public deployment. |

### 6.8 Initial product backlog (12 user stories)

The experiment requires at least 10 user stories. Add these as separate board cards and assign the owner to the student (self).

| ID | User story | Priority | Owner |
|---|---|---|---|
| US01 | As a student, I want to sign in so that I can access student features. | High | Student (self) |
| US02 | As a student, I want to view shuttle routes and stops so that I can plan my journey. | High | Student (self) |
| US03 | As a student, I want to see active buses on a map so that I can find a shuttle. | High | Student (self) |
| US04 | As a student, I want to view the latest bus location and update time so that I know whether the information is current. | High | Student (self) |
| US05 | As a student, I want to see an estimated arrival time for a stop so that I can decide when to leave. | Medium | Student (self) |
| US06 | As a student, I want to view my digital bus pass and QR code so that I can show proof of eligibility. | High | Student (self) |
| US07 | As a driver, I want to sign in so that only an authorised driver can manage an assigned trip. | High | Student (self) |
| US08 | As a driver, I want to start and end an assigned trip so that location sharing occurs only during a trip. | High | Student (self) |
| US09 | As a driver, I want to share my device location during an active trip so that students can track the bus. | High | Student (self) |
| US10 | As a transport administrator, I want to manage buses, drivers, routes and stops so that shuttle information stays current. | High | Student (self) |
| US11 | As a transport administrator, I want to assign a bus and driver to a route/trip so that the correct bus appears for students. | High | Student (self) |
| US12 | As a driver or transport administrator, I want to validate a student QR bus pass so that pass validity can be checked. | Medium | Student (self) |

## 7. Consistency check against earlier experiments

This is Experiment 1, so there are no earlier experiment outputs to compare against. This experiment establishes the baseline for later work: project name CampusRide; primary actors student, driver and transport administrator; external location and map services; scope covering route/stop management, active-trip GPS tracking, live map, approximate ETA and digital bus pass; and Incremental Model as the selected process model. Future diagrams, database structures, tests and UI screens should remain consistent with this baseline. Record any approved scope changes.

## 8. Result

CampusRide was analysed using the six project-characteristic factors and a weighted decision matrix comparing six shortlisted process models. The Incremental Model obtained the highest weighted score of **4.25 out of 5**, followed by Scrum at **4.00 out of 5**. Therefore, Incremental development is selected as the primary process model, supported by an initial technical prototype and selected Scrum-inspired planning and review practices adapted for a solo developer. The project will be delivered in manageable approximately two-week increments, with each increment tested and its documentation updated before the next increment begins.

## 9. Repository link and experiment tag

- **GitHub repository:** https://github.com/yashvendra-19/CampusRide
- **Report path:** `docs/exp1-process-model.md`
- **Decision matrix path:** `docs/exp1-decision-matrix.xlsx`
- **Required tag:** `exp1-final` (create only after committing and reviewing the final files)
- **Commit reference:** [Enter commit hash after committing]

## 10. AI-use declaration

ChatGPT was used to explain process-model concepts, help structure the initial architecture, and prepare a first draft of the project-factor ratings, weighted decision matrix and report text. Gemini in Google Sheets was used to help create and format the decision-matrix worksheet. The student must review all AI-assisted content, verify the formulas and scores against the project constraints, make corrections and be able to explain the submitted work independently. Diagrams and models submitted must be reviewed and understood by the student. No personal data or credentials should be included in AI prompts.

## Pre-submission checklist

- [x] Enter student name, registration number and experiment completion date (16 December 2026).
- [ ] Confirm with the faculty that the project may be completed individually.
- [ ] Confirm whether the one-person role allocation is acceptable.
- [ ] Review project ratings and matrix scores; keep report and spreadsheet consistent.
- [ ] Record actual versions of tools used.
- [ ] Create the GitHub Projects board with at least 10 user stories and capture a screenshot.
- [ ] Add your own diagram and board screenshots where required.
- [ ] Add the real repository URL and commit reference.
- [ ] Commit the report and spreadsheet to the required paths.
- [ ] Create the `exp1-final` tag after the final reviewed commit.
