# Experiment 2 — WBS Dictionary

The entries cover every leaf work package in the product WBS. All owners are the same student; role names describe responsibility hats. Geographic assignments are academic grouping buckets only.

## WP01 — Plan backlog, increments, risks and repository workflow

- **Product WBS ID:** `1.1.1`
- **Description:** Plan backlog, increments, risks and repository workflow.
- **Deliverable:** Plan backlog, increments, risks and repository workflow artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Product owner / analyst responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client-planning bucket).
- **Acceptance criterion:** Prioritised backlog and increment plan approved for the solo project.

## WP02 — Review student, driver and transport-office requirements

- **Product WBS ID:** `1.1.2`
- **Description:** Review student, driver and transport-office requirements.
- **Deliverable:** Review student, driver and transport-office requirements artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Product owner / analyst responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client-planning bucket).
- **Acceptance criterion:** Requirements, open questions and acceptance criteria are recorded; driver and office access remain unconfirmed.

## WP03 — Design modular architecture, API, data and privacy baseline

- **Product WBS ID:** `1.2.1`
- **Description:** Design modular architecture, API, data and privacy baseline.
- **Deliverable:** Design modular architecture, API, data and privacy baseline artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Architect / designer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Architecture and data/API model cover roles, trips, location freshness and passes.

## WP04 — Prototype GPS-to-backend-to-map location flow

- **Product WBS ID:** `1.2.2`
- **Description:** Prototype GPS-to-backend-to-map location flow.
- **Deliverable:** Prototype GPS-to-backend-to-map location flow artefact/feature, traceable to US09, US03, US04.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** A disposable technical prototype demonstrates browser GPS, backend receipt and map-marker update, or records a tested constraint.

## WP05 — Implement student sign-in and student-role guard

- **Product WBS ID:** `1.3.1`
- **Description:** Implement student sign-in and student-role guard.
- **Deliverable:** Implement student sign-in and student-role guard artefact/feature, traceable to US01.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Valid student credentials grant student access; invalid credentials return a safe error; other roles are denied.

## WP06 — Implement driver sign-in and driver-role guard

- **Product WBS ID:** `1.3.2`
- **Description:** Implement driver sign-in and driver-role guard.
- **Deliverable:** Implement driver sign-in and driver-role guard artefact/feature, traceable to US07.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Only an authorised driver can enter driver functions; unauthorised roles are denied.

## WP07 — Manage buses, drivers, routes and ordered stops

- **Product WBS ID:** `1.3.3`
- **Description:** Manage buses, drivers, routes and ordered stops.
- **Deliverable:** Manage buses, drivers, routes and ordered stops artefact/feature, traceable to US10, US02.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Authorised administrator can create/view/update/deactivate records; invalid data is rejected and route-stop order is retained.

## WP08 — Assign a valid bus and driver to a route trip

- **Product WBS ID:** `1.3.4`
- **Description:** Assign a valid bus and driver to a route trip.
- **Deliverable:** Assign a valid bus and driver to a route trip artefact/feature, traceable to US11.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Trip has valid bus, driver and route; conflicting assignments are rejected or clearly reported.

## WP09 — Implement assigned-trip start and end controls

- **Product WBS ID:** `1.4.1`
- **Description:** Implement assigned-trip start and end controls.
- **Deliverable:** Implement assigned-trip start and end controls artefact/feature, traceable to US08.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Only the assigned driver starts a trip; ending it stops location sharing.

## WP10 — Request browser geolocation permission and capture updates

- **Product WBS ID:** `1.4.2`
- **Description:** Request browser geolocation permission and capture updates.
- **Deliverable:** Request browser geolocation permission and capture updates artefact/feature, traceable to US09.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Permission is requested in the driver flow; denial and unavailable GPS are handled without starting unauthorised sharing.

## WP11 — Validate active trip and persist latest driver location

- **Product WBS ID:** `1.4.3`
- **Description:** Validate active trip and persist latest driver location.
- **Deliverable:** Validate active trip and persist latest driver location artefact/feature, traceable to US09, US04.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Only the authenticated assigned driver for an active trip can update the latest location and timestamp.

## WP12 — Broadcast active bus locations to subscribed students

- **Product WBS ID:** `1.4.4`
- **Description:** Broadcast active bus locations to subscribed students.
- **Deliverable:** Broadcast active bus locations to subscribed students artefact/feature, traceable to US03, US04.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Location updates reach the matching active-bus subscribers and stop after trip end.

## WP13 — Display routes and ordered stops to students

- **Product WBS ID:** `1.5.1`
- **Description:** Display routes and ordered stops to students.
- **Deliverable:** Display routes and ordered stops to students artefact/feature, traceable to US02.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Routes and ordered stops display; unavailable route data has an explicit empty state.

## WP14 — Render identifiable active-bus markers on the student map

- **Product WBS ID:** `1.5.2`
- **Description:** Render identifiable active-bus markers on the student map.
- **Deliverable:** Render identifiable active-bus markers on the student map artefact/feature, traceable to US03.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Active buses have identifiable markers; inactive buses are not displayed as live.

## WP15 — Show last update time and stale/unavailable status

- **Product WBS ID:** `1.5.3`
- **Description:** Show last update time and stale/unavailable status.
- **Deliverable:** Show last update time and stale/unavailable status artefact/feature, traceable to US04.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Last-update time is visible and stale/unavailable location is clearly distinguished.

## WP16 — Calculate and label approximate stop arrival times

- **Product WBS ID:** `1.5.4`
- **Description:** Calculate and label approximate stop arrival times.
- **Deliverable:** Calculate and label approximate stop arrival times artefact/feature, traceable to US05.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** ETA is labelled approximate and suppressed or marked unavailable when input data is stale.

## WP17 — Create owner-only digital bus pass and QR representation

- **Product WBS ID:** `1.6.1`
- **Description:** Create owner-only digital bus pass and QR representation.
- **Deliverable:** Create owner-only digital bus pass and QR representation artefact/feature, traceable to US06.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Only the pass owner can view the pass; expired or inactive status is visible; QR payload avoids unnecessary personal data.

## WP18 — Validate QR pass with valid, expired and revoked outcomes

- **Product WBS ID:** `1.6.2`
- **Description:** Validate QR pass with valid, expired and revoked outcomes.
- **Deliverable:** Validate QR pass with valid, expired and revoked outcomes artefact/feature, traceable to US12.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Valid, expired and revoked passes produce distinct results without exposing unnecessary personal data.

## WP19 — Implement basic trip and status notifications

- **Product WBS ID:** `1.6.3`
- **Description:** Implement basic trip and status notifications.
- **Deliverable:** Implement basic trip and status notifications artefact/feature, traceable to US08–US11.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Selected trip/status notifications communicate state changes without claiming an external delivery integration.

## WP20 — Integrate role, route, trip, tracking and pass flows

- **Product WBS ID:** `1.7.1`
- **Description:** Integrate role, route, trip, tracking and pass flows.
- **Deliverable:** Integrate role, route, trip, tracking and pass flows artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Quality lead / tester responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** End-to-end flows use agreed interfaces and preserve role and active-trip checks.

## WP21 — Verify unit, API and acceptance criteria for core stories

- **Product WBS ID:** `1.7.2`
- **Description:** Verify unit, API and acceptance criteria for core stories.
- **Deliverable:** Verify unit, API and acceptance criteria for core stories artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Quality lead / tester responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Test cases cover the acceptance criteria and outcomes are recorded when implementation exists.

## WP22 — Verify GPS permission, stale data and network interruption handling

- **Product WBS ID:** `1.7.3`
- **Description:** Verify GPS permission, stale data and network interruption handling.
- **Deliverable:** Verify GPS permission, stale data and network interruption handling artefact/feature, traceable to US03–US05, US09.
- **Owner:** Yashvendra Singh (Quality lead / tester responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Permission denial, stale coordinates, disconnect/reconnect and inaccurate ETA cases have defined checks.

## WP23 — Review accessibility and usability of student and driver flows

- **Product WBS ID:** `1.7.4`
- **Description:** Review accessibility and usability of student and driver flows.
- **Deliverable:** Review accessibility and usability of student and driver flows artefact/feature, traceable to US01–US09.
- **Owner:** Yashvendra Singh (Quality lead / tester responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Core screens are reviewed against a documented usability checklist and findings are tracked.

## WP24 — Prepare environment configuration and deployment readiness

- **Product WBS ID:** `1.7.5`
- **Description:** Prepare environment configuration and deployment readiness.
- **Deliverable:** Prepare environment configuration and deployment readiness artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Configuration and deployment checklist are documented; no secrets are committed.

## WP25 — Maintain experiment records and linked engineering artefacts

- **Product WBS ID:** `1.7.6`
- **Description:** Maintain experiment records and linked engineering artefacts.
- **Deliverable:** Maintain experiment records and linked engineering artefacts artefact/feature, traceable to Experiments 1–10.
- **Owner:** Yashvendra Singh (Documentation / repository owner responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client-planning bucket).
- **Acceptance criterion:** Record sections link consistent artefacts, note actual tool versions, and identify pending evidence.

## WP26 — Run integrated regression and resolve accepted defects

- **Product WBS ID:** `1.7.7`
- **Description:** Run integrated regression and resolve accepted defects.
- **Deliverable:** Run integrated regression and resolve accepted defects artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Quality lead / tester responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Regression results are recorded and in-scope defects are resolved or explicitly deferred.

## WP27 — Apply accessibility and usability corrections

- **Product WBS ID:** `1.7.8`
- **Description:** Apply accessibility and usability corrections.
- **Deliverable:** Apply accessibility and usability corrections artefact/feature, traceable to US01–US09.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Chennai (illustrative client/prototype bucket).
- **Acceptance criterion:** Accepted usability findings are corrected and rechecked against the checklist.

## WP28 — Stabilize the release and absorb planned corrective rework

- **Product WBS ID:** `1.7.9`
- **Description:** Stabilize the release and absorb planned corrective rework.
- **Deliverable:** Stabilize the release and absorb planned corrective rework artefact/feature, traceable to US01–US12.
- **Owner:** Yashvendra Singh (Developer responsibility hat).
- **Geographic allocation view:** Vellore (illustrative backend/data bucket).
- **Acceptance criterion:** Release readiness review closes critical defects or records justified deferrals and residual risks.
