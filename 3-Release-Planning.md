# Sprint 2 Summary

## Sprint Goal

This sprint focused on delivering the core interactive campus map features that form the foundation of the application. The main objectives of the sprint were:

- Enable users to view either the SGW or Loyola campus map
- Allow users to switch between campuses seamlessly
- Visually distinguish campus buildings from surrounding city structures
- Provide access to contextual building information through map interactions
- Ensure consistent and intuitive navigation using a unified navigation structure

---

## Sprint Execution

- The team worked on multiple tightly related user stories under **Epic 1 (Explore the Campus Map)**.
- Several user stories, such as campus switching, polygon rendering, and building interaction, were implemented in parallel due to strong functional dependencies.
- Additional coordination was required to ensure that map rendering, campus state management, and navigation logic remained consistent and did not conflict.
- All planned high-priority user stories for Epic 1 were completed and validated against their acceptance criteria.

---

## Scope Adjustments

- The primary focus of Sprint 2 was the completion of core campus map functionality under **Epic 1 (Explore the Campus Map)**.
- No user stories were removed from the backlog during Sprint 2.
- No additional user stories were brought forward from future sprints.
- **Epic 2 (Outdoor Directions)** was initially considered during Sprint 2 planning but was intentionally postponed to the next sprint in order to maintain focus on delivering a stable and complete core campus map experience.
- Limited early exploratory work for Epic 2 (such as basic search functionality) was initiated and tracked as development tasks, not as user stories.

---

## Story Tracking Notes

- Only **user-facing features** are included in the sprint table.
- Course deliverables and documentation tasks were intentionally excluded from the user story list, in accordance with agile best practices.
- Technical and development tasks (e.g., Google Maps SDK integration, polygon rendering logic, geofencing calculations, routing feasibility exploration, and navigation state management) were tracked as sub-tasks of relevant user stories.

---

## Planned User Stories (Epic 1 – Explore the Campus Map)

| Story ID | User Story | Planned USP | Status |
|--------|-----------|-------------|--------|
| US-1.1 | View SGW and Loyola campus maps | 3 | DONE |
| US-1.2 | Render campus building shapes (polygons) | 5 | DONE |
| US-1.3 | Switch between SGW and Loyola | 2 | DONE |
| US-1.4 | Show the building the user is currently located in | 3 | DONE |
| US-1.5 | Show building information (pop-up details) | 2 | DONE |
| US-1.6 | Implement main app navigation (bottom nav + top bar) | 5 | DONE |
| US-1.7 | Access profile menu from search bar | 2 | DONE |
| US-1.8 | Accessible Bottom Search Button | 2 | - |
| US-1.9 | Map Navigation Controls | 5 | - |
| **Total** |  | **22** | **22 Completed** |

---

## Release Outcome

By the end of Sprint 2, the application supports:
- Viewing and switching between SGW and Loyola campuses
- Rendering all campus buildings as interactive map polygons
- Displaying contextual building information via pop-up interactions
- Identifying the user’s current building when location services are available
- Navigating the application through a consistent and unified navigation structure

---

## Project Velocity After Sprint 2

- **Planned User Story Points:** 22  
- **Completed User Story Points:** 22  
- **User Stories Pushed to Next Sprint:** 0 
- **User Stories Removed:** 0  

The sprint achieved full completion of its committed scope.

---

## Burndown Chart

The Sprint 2 burndown chart shows steady progress throughout the sprint and closely follows the ideal burndown trend, indicating effective planning and execution.

> *(Insert Sprint 2 burndown chart image here)*

---

---

# Sprint 2 Retrospective

The Sprint 2 retrospective was based on two team meetings held during the sprint. The discussions focused on how the team worked together, how tasks were coordinated, and what challenges arose around testing, bug tracking, and release readiness. All team members were present at both meetings, and feedback was openly shared.

---

## What Went Well (Keep Doing)

- Team members remained committed and collaborative throughout the sprint, with consistent attendance and participation in meetings.
- The core campus map functionality was delivered successfully, despite strong dependencies between multiple user stories.
- Accessibility features were addressed during development rather than postponed, which reduced rework later in the sprint.
- Many issues and bugs were identified and resolved early, preventing major blockers close to the release deadline.
- The Product Owner expressed satisfaction with the overall execution and appreciated the team’s engagement and transparency.

---

## What We Should Improve (Start Doing)

- Assign tasks more clearly at the start of each sprint to avoid ambiguity and last-minute coordination.
- Encourage more team-wide communication instead of limiting discussions to small groups until submission time.
- Organize the team into smaller focus groups (e.g., UI/UX and backend/API), as suggested by the Product Owner, to reduce communication bottlenecks as the project grows.
- Report bugs consistently as GitHub issues, even when they are fixed quickly, to improve visibility and traceability.
- Decide on testing strategies earlier in the sprint, particularly for UI components, to avoid pressure around coverage near the end.

---

## What We Should Stop Doing

- Avoid relying on informal coordination when working on interconnected pull requests, as this previously caused confusion during merges.
- Stop assuming that bugs do not need to be reported simply because they are fixed before being pushed.
- Avoid underestimating the effort required to meet test coverage expectations.

---

## What We Should Do More Of

- Test and validate features incrementally throughout the sprint rather than leaving most testing until the end.
- Keep the GitHub project board and wiki more consistently updated as work progresses.

---

## What We Should Do Less Of

- Packing sprints with tightly coupled user stories without explicitly planning integration and merge order.

---

## Action Items for the Next Sprint

- Complete all remaining user stories ahead of the Product Owner meeting deadline.
- Apply consistent bug labels and categories in GitHub.
- Define clearer pull request sequencing rules for interdependent features.

---
