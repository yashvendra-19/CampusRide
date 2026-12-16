# CampusRide — Combined Experiment 1 and Experiment 2 Report

**BCSE301P Software Engineering Lab**  
**Student:** Yashvendra Singh · **Registration:** 24BCE2567  
**Project:** CampusRide — Smart Campus Shuttle Tracking and Bus Pass Management System  
**Project type:** Individual project · **Date:** 16 December 2026  
**Repository:** https://github.com/yashvendra-19/CampusRide

## Project context

CampusRide is planned as a responsive web application for students, drivers and the transport office. It covers shuttle routes and stops, trip assignment and start/end, driver GPS updates during active trips, live bus locations, approximate arrival times, and digital bus-pass QR verification. These experiments document a selected development process and a work/estimation plan. They do not claim that the application has been implemented.

## Experiment 1 — Analysis and identification of a suitable process model

### 1. Experiment identification and roles

Experiment 1 of 10, performed 16 December 2026. CampusRide is an individual project. The student performs product, architecture, quality and repository responsibilities as needed; no additional team members are claimed.

### 2. Aim

Analyse the project characteristics and select a suitable process model with a weighted decision matrix.

### 3. Tools

Google Sheets (web application; version not displayed), GitHub and GitHub Projects (web applications; version not displayed), Python 3.12.16 with openpyxl 3.1.5 for workbook inspection. The project board is at https://github.com/users/yashvendra-19/projects/1. ProjectLibre was used for Experiment 2, not this experiment.

### 4. Brief theory

A software process model organises development activities, their order and outputs. The choice depends on requirement stability, technical risk, early-delivery needs, user feedback and traceability. The weighted score is the sum of criterion weight multiplied by model-fit rating, divided by 100.

### 5. Procedure

The project was described, six project factors were rated, six candidate models compared on six weighted criteria, and the weighted scores used to select a primary process model. A short technical prototype and selected planning/review practices were considered as adaptations for solo development.

### 6. Outputs

CampusRide serves students, drivers and a transport administrator. Students view routes, stops, active buses, estimated arrivals and their passes. Drivers manage assigned trips and share location during a trip. The administrator maintains buses, drivers, routes, stops, assignments and passes. Browser geolocation and an external map tile provider are dependencies. The first version excludes dedicated GPS hardware, guaranteed background tracking, machine-learning ETA prediction and unconfirmed institutional integrations.

**Project-factor ratings (1–5) and reasons:** Requirement clarity is 3 because the main functions are known, but route/stop data, ETA rules and alert behaviour still need validation. Expected requirement change is 4 because feedback may alter tracking, route, pass and notification requirements. Technical risk is 4 because GPS accuracy, intermittent connectivity, real-time updates and location privacy are uncertain. Need for early delivery is 4 because the basic map and live-tracking flow should be demonstrated early. User availability for feedback is 3: students should be reachable, while driver and transport-office access needs confirmation. Documentation/compliance need is 3 because lab documentation is required and location access needs care; no additional regulatory regime is assumed. These are reasoned ratings, not measured facts.

**Shortlisted process models:** Waterfall completes requirements, design, implementation, testing and deployment sequentially; it is less adaptable if GPS, ETA or UI requirements change. V-Model pairs each development phase with a corresponding test level; it supports traceability but is comparatively rigid for a solo, evolving project. Incremental delivers planned feature sets in successive releases, allowing early tracking functionality and manageable scope. Spiral repeats planning, risk analysis, engineering and evaluation; its risk focus is useful, though formal cycle overhead is high for this project size. Prototyping builds a quick model to clarify uncertainty; it can test GPS, maps and updates but is not a complete delivery strategy by itself. Scrum plans fixed-length sprints from a backlog and uses reviews and retrospectives; it supports change and feedback, while full team roles and ceremonies do not fit a one-person project.

**Candidate models and scores:** Waterfall 2.05; V-Model 2.15; Incremental 4.25; Spiral 3.35; Prototyping 3.75; Scrum 4.00.

| Criterion | Weight | Waterfall | V-Model | Incremental | Spiral | Prototyping | Scrum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Handles changing requirements | 20 | 1 | 1 | 4 | 4 | 5 | 5 |
| Early working release | 20 | 1 | 1 | 5 | 2 | 3 | 5 |
| Availability of user feedback | 15 | 1 | 1 | 4 | 3 | 5 | 5 |
| Risk control | 20 | 2 | 4 | 4 | 5 | 3 | 3 |
| Suitability for one developer | 15 | 4 | 2 | 5 | 2 | 4 | 3 |
| Documentation and traceability | 10 | 5 | 5 | 3 | 4 | 2 | 2 |
| **Weighted score / 5** | **100** | **2.05** | **2.15** | **4.25** | **3.35** | **3.75** | **4.00** |

The actual decision-matrix workbook is `docs/exp1-decision-matrix.xlsx`. The criteria weights sum to 100. Incremental calculation: (20×4 + 20×5 + 15×4 + 20×4 + 15×5 + 10×3) / 100 = 4.25.

**Initial backlog:** 12 user-story issues (US01–US12) are linked to the board and assigned to `yashvendra-19`. They cover sign-in, routes/stops, live map and freshness, ETA, digital pass, driver access, trip lifecycle, GPS sharing, transport data management, trip assignment and QR validation. Refer to the board for the issue text and acceptance criteria.

### 7. Consistency check

The workbook retains the six stated project ratings, criterion weights and model scores; weights total 100 and Incremental ranks first. This is the first experiment, so there are no earlier experiment artefacts to reconcile.

### 8. Result and tailoring

The Incremental Model is selected as the primary process (4.25/5). A short prototype will test the uncertain GPS-to-backend-to-map flow. Work is planned in approximately two-week increments, with a prioritised backlog, personal planning, feature testing, an end-of-increment review and retrospective notes. These are solo adaptations; no full Scrum team is claimed. Main risks include GPS staleness, intermittent connectivity, browser background restrictions, misleading ETA, location privacy and workload. Mitigations include showing freshness, handling permission denial, restricting updates to an authorised active trip, labelling ETA approximate and prioritising the core tracking flow.

### 9. Repository and tag

The report is `docs/exp1-process-model.md`; workbook is `docs/exp1-decision-matrix.xlsx`; board is https://github.com/users/yashvendra-19/projects/1. The `exp1-final` tag exists from the earlier verified Experiment 1 submission.

### 10. AI-use declaration

ChatGPT assisted with explanations and report structure; Gemini assisted with the Google Sheets workbook; Codex assisted with repository documentation and checks. The student should review and be able to explain the ratings, formulas and process choice.

## Experiment 2 — Work breakdown structure and estimation

### 1. Experiment identification

Experiment 2 of 10, performed 16 December 2026, for CampusRide. Student: Yashvendra Singh (24BCE2567). Individual project.

### 2. Aim

Decompose the planned work into product, process, geographic and role views, and estimate size, effort, duration, staffing and illustrative cost.

### 3. Tools

Python 3.12.16 with openpyxl 3.1.5 was used to generate and inspect workbook and diagram artefacts. ProjectLibre Desktop 1.9.8 was observed in the application used for the native plan, baseline and Gantt PDF; the host identity and whether this was the student’s personal desktop were not verified. Versions of the Excalidraw and diagrams.net viewers were not recorded.

### 4. Brief theory

The WBS follows the 100% rule: children cover all and only their parent scope. Work packages should be estimable and assignable. Basic COCOMO gives macro-level effort, duration and average staffing from KLOC. PERT expected duration is (O+4M+P)/6; standard deviation is (P−O)/6.

### 5. Procedure and adaptation

The product WBS was decomposed into 28 work packages, then reorganised into process, geographic and role views using the same WP IDs. Geographic groupings are illustrative academic buckets, not separate teams or locations of hired staff. One student, Yashvendra Singh, is the owner/resource. In ProjectLibre, task rows, durations and dates were entered in the grid from the prepared schedule after direct CSV opening did not import the plan. The native plan contains the 28 work packages and 11 zero-duration review milestones in a serial finish-to-start chain. It has a baseline. Its task list is flat and lacks hierarchical summary tasks and indented work packages matching the WBS.

### 6. Outputs

Under `docs/exp2-wbs/`: four editable Draw.io WBS views (`wbs-product.drawio`, `wbs-process.drawio`, `wbs-geographic.drawio`, `wbs-role.drawio`); `wbs-dictionary.md`; `exp2-estimation.xlsx`; `project-schedule-import.csv` and schedule instructions; `network-diagram.drawio`; editable Excalidraw Gantt source and PNG preview; native ProjectLibre plan `CampusRide.pod`; and `CampusRide-Gantt.pdf`. The ProjectLibre PDF is a 10-page landscape export and was inspected. The Excalidraw Gantt image is a preview, not a ProjectLibre export.

**Figure — CampusRide Gantt chart (Excalidraw).** The editable Excalidraw source is `docs/exp2-wbs/gantt-excalidraw.excalidraw`; the chart image is embedded below and included in this report.

![CampusRide Gantt chart created from the Excalidraw source](exp2-wbs/gantt-excalidraw.png)

### Layered project WBS tree

This is the three-level product decomposition: CampusRide at the project level, seven summary deliverables, and 28 leaf work packages. The same Mermaid source is saved as `docs/exp2-wbs/wbs-product.mmd`.

```mermaid
flowchart TB
  CR["1 CampusRide"]
  CR --> P1_1["1.1 Project governance and requirements"]
  P1_1 --> WP01["1.1.1 WP01: Plan backlog, increments, risks and repository workflow"]
  P1_1 --> WP02["1.1.2 WP02: Review student, driver and transport-office requirements"]
  CR --> P1_2["1.2 Architecture and technical prototype"]
  P1_2 --> WP03["1.2.1 WP03: Design modular architecture, API, data and privacy baseline"]
  P1_2 --> WP04["1.2.2 WP04: Prototype GPS-to-backend-to-map location flow"]
  CR --> P1_3["1.3 Identity, fleet and trip administration"]
  P1_3 --> WP05["1.3.1 WP05: Implement student sign-in and student-role guard"]
  P1_3 --> WP06["1.3.2 WP06: Implement driver sign-in and driver-role guard"]
  P1_3 --> WP07["1.3.3 WP07: Manage buses, drivers, routes and ordered stops"]
  P1_3 --> WP08["1.3.4 WP08: Assign a valid bus and driver to a route trip"]
  CR --> P1_4["1.4 Driver trip and GPS sharing"]
  P1_4 --> WP09["1.4.1 WP09: Implement assigned-trip start and end controls"]
  P1_4 --> WP10["1.4.2 WP10: Request browser geolocation permission and capture updates"]
  P1_4 --> WP11["1.4.3 WP11: Validate active trip and persist latest driver location"]
  P1_4 --> WP12["1.4.4 WP12: Broadcast active bus locations to subscribed students"]
  CR --> P1_5["1.5 Student live tracking and ETA"]
  P1_5 --> WP13["1.5.1 WP13: Display routes and ordered stops to students"]
  P1_5 --> WP14["1.5.2 WP14: Render identifiable active-bus markers on the student map"]
  P1_5 --> WP15["1.5.3 WP15: Show last update time and stale/unavailable status"]
  P1_5 --> WP16["1.5.4 WP16: Calculate and label approximate stop arrival times"]
  CR --> P1_6["1.6 Bus pass and notifications"]
  P1_6 --> WP17["1.6.1 WP17: Create owner-only digital bus pass and QR representation"]
  P1_6 --> WP18["1.6.2 WP18: Validate QR pass with valid, expired and revoked outcomes"]
  P1_6 --> WP19["1.6.3 WP19: Implement basic trip and status notifications"]
  CR --> P1_7["1.7 Quality, release and records"]
  P1_7 --> WP20["1.7.1 WP20: Integrate role, route, trip, tracking and pass flows"]
  P1_7 --> WP21["1.7.2 WP21: Verify unit, API and acceptance criteria for core stories"]
  P1_7 --> WP22["1.7.3 WP22: Verify GPS permission, stale data and network interruption handling"]
  P1_7 --> WP23["1.7.4 WP23: Review accessibility and usability of student and driver flows"]
  P1_7 --> WP24["1.7.5 WP24: Prepare environment configuration and deployment readiness"]
  P1_7 --> WP25["1.7.6 WP25: Maintain experiment records and linked engineering artefacts"]
  P1_7 --> WP26["1.7.7 WP26: Run integrated regression and resolve accepted defects"]
  P1_7 --> WP27["1.7.8 WP27: Apply accessibility and usability corrections"]
  P1_7 --> WP28["1.7.9 WP28: Stabilize the release and absorb planned corrective rework"]
  classDef project fill:#123456,color:#ffffff,stroke:#0b213d,stroke-width:3px;
  classDef summary fill:#dbeafe,color:#102a43,stroke:#3973ac,stroke-width:2px;
  classDef work fill:#f8fafc,color:#1f2937,stroke:#7b8794;
  class CR project;
  class P1_1,P1_2,P1_3,P1_4,P1_5,P1_6,P1_7 summary;
  class WP01,WP02,WP03,WP04,WP05,WP06,WP07,WP08,WP09,WP10,WP11,WP12,WP13,WP14,WP15,WP16,WP17,WP18,WP19,WP20,WP21,WP22,WP23,WP24,WP25,WP26,WP27,WP28 work;
```

**Figure — CampusRide product WBS hierarchy (Mermaid).**
<!-- DOCX_IMAGE: exp2-wbs/wbs-product-hierarchy.png -->


### 7. Consistency check

The generation manifest records all 28 WP identifiers and four views; a fresh visual 100% parent-child scope audit is not evidenced here. Dictionary/workbook/schedule consistency is not fully reverified in the original application in this pass. Estimates satisfy positive O/M/P values with P≥M≥O. The native plan contains all 28 work packages and 11 milestones, uses a serial FS chain and one student resource. Its assumed start date, 4 January 2027, is a planning assumption, not an actual start. The plan is flat and does not show hierarchical WBS summary rows with indented work packages.

### 8. Result

For the provisional 3.0 KLOC input, Basic COCOMO organic mode gives 7.61 person-months, 5.40 months and 1.41 average staff. At the illustrative rate of ₹60,000 per person-month, estimated cost is approximately ₹456,394. Using 20 working days per month for comparison, COCOMO effort is 7.606565 person-months × 20 = 152.1313 person-days. The PERT package total is 137.1667 working days (person-days at one full-time resource). Therefore PERT is 14.9646 person-days lower than COCOMO (152.1313 − 137.1667), or 0.7482 person-months at this conversion. This gap compares a macro estimate and a bottom-up task estimate; it does not make the two methods interchangeable. These are distinct estimate views and remain provisional; the workbook formulas were inspected, but Excel's recalculation engine was not run as part of this audit.

### 9. Repository and status

The Experiment 2 artefacts are under `docs/exp2-wbs/`. The ProjectLibre plan and PDF are present. The `exp2-final` tag is withheld because the native plan is flat rather than grouped by WBS summary rows; confirm that this presentation meets the professor's schedule example before tagging. The board's requested custom statuses are configured, but stories still in the default Todo column must be moved into the intended workflow columns and the resulting board checked. No `exp2-final` tag is claimed.

### 10. AI-use declaration

ChatGPT assisted with analysis and document structure; Gemini assisted with the Experiment 1 sheet; Codex assisted with WBS/estimate artefacts and repository checks. The student should review the work and be able to explain the hierarchy, estimates, assumptions and schedule. No application implementation or software test result is claimed.

## Submission links

- [Experiment 1 report](exp1-process-model.md)
- [Experiment 1 decision matrix workbook](exp1-decision-matrix.xlsx)
- [Experiment 2 deliverables and index](exp2-wbs/README.md)
- [ProjectLibre native plan](exp2-wbs/CampusRide.pod)
- [ProjectLibre Gantt PDF](exp2-wbs/CampusRide-Gantt.pdf)
- [CampusRide Project Board](https://github.com/users/yashvendra-19/projects/1)



