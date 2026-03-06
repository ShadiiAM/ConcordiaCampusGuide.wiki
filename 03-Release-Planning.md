# 3. Release Planning

This section will be updated after each Sprint with summaries, retrospectives, and burndown charts.

# Release 1

### Sprint 1 Summary

**Duration**: Jan 12 - Jan 25, 2026

**Focus**:
1. Setup your GitHub repository and yml scripts for GitHub workflows
2. Organize your GitHub Wiki according to the sections listed in SOEN390-documentation-template
3. Create your project Backlog in GitHub Projects (make user stories and acceptance criteria for ALL project requirements)
4. Define the personas representing potential users and describe some of the tasks they will perform on the system. You
should consider how to make your software accessible to more people. People with disabilities (color-blind, blind, deaf,
people with hand injuries), illiteral people, or marginalized people.
5. Create UI mockups for the user stories you will implement in Sprint 2 and get feedback from your product owner.
6. Think about and document the design of your app (basic domain model, component diagram). Explore external
libraries/frameworks that might be useful for your project and discuss their pros and cons.
7. Plan your Sprint 2 in GitHub Projects by adding some user stories from your backlog (add features than can be completed
within 2 weeks)
8. Conduct and document your Sprint 1 Retrospective. Meet with your product owner and get feedback for your mockups and
your backlog.

#### Overview

Sprint 1 focused on establishing the project foundation including repository setup, documentation structure, user story creation, and initial planning. This sprint was primarily planning-focused with no feature implementation.

### Sprint 1 Retrospective

**Date**: January 25th 2026

[Sprint 1 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%201%20-%2025-01-2026.pdf)

---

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
- Two planned user stories under Epic 1 were **not completed within Sprint 2**:
  - **US-1.8 – Accessible Bottom Search Button**
  - **US-1.9 – Map Navigation Controls**
- Due to time constraints and prioritization of higher-dependency map features, these two user stories were **pushed to the next sprint**. Their status is explicitly marked as **“Pushed to Sprint 3”** in the sprint table.
- The decision to postpone these stories was made to avoid overloading the sprint and to ensure that completed stories met their acceptance criteria and quality requirements.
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
| US-1.8 | Accessible Bottom Search Button | 2 | Pushed to Sprint 3 |
| US-1.9 | Map Navigation Controls | 5 | Pushed to Sprint 3 |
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

- **Planned User Story Points:** 29  
- **Completed User Story Points:** 22  
- **User Stories Pushed to Next Sprint:** 2 
- **User Stories Removed:** 0  

The sprint achieved completion of all remaining committed scope except for US 1.8 and US 1.9, which were deferred to the next sprint.

---

## Burndown Chart

The Sprint 2 burndown chart shows steady progress throughout the sprint and closely follows the ideal burndown trend, indicating effective planning and execution.

<img width="1200" height="500" alt="Burndown_chart" src="https://github.com/user-attachments/assets/e0fca8f2-65d1-4d44-9b34-2075388c2cb1" />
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



### Sprint 2 Retrospective

**Date**: February 6th 2026

[Sprint 2 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%202%20-%2006-02-2026.pdf)

---

## Release 2

# Sprint 3 Summary

*To be filled during Sprint 3*

---

### Sprint 3 Retrospective

This sprint has been an overall rough time for the entire team. There has been a lack of communication, a lack of contribution, and time available for all members all around. The team acknowledges that we are behind schedule and aims to improve in future sprints to fix that.

---

## What Went Well (Keep Doing)

- Documentation has gone well (for what work was done) and better than previous sprints. The wiki was updated regularly to match the current changes in the repo.
- PR reviews are generally more professional and comprehensive now.
- More than one person has access to the burndown chart generation now. This helps if someone is unavailable at the time needed to generate the burndown chart

---

## What We Should Improve (Start Doing)

- Our Team is behind in progress. Exams and other projects have occupied most of the team members resulting in the team being behind the original schedule.
- Lack of team coordination was an issue this sprint. Lack of communication in team channels.
- PR review times need to be improved and made faster

---

## What We Should Stop Doing

- Making multiple PRs without waiting for the previous PR to be approved and merged.
- Taking long to approve or review PRs

---

## What We Should Do More Of

- More work and testing are needed.
- Update the wiki and documentation regularly after each update to the repo.

---

## What We Should Do Less Of

- Less delay in responding to messages or updates in team communication channels
- Less postponing of tasks until close to sprint deadlines.

---

## Action Items for the Next Sprint

- More work overall for the team.
- Increase communication by holding more meetings.
- Discuss Plans to overcome the gap between our ideal burndown and current burndown.

---


[Sprint 3 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%203%20-%2021-02-2026.pdf)

---

### Sprint 4 Summary

*To be filled during Sprint 4*

---

### Sprint 4 Retrospective

*To be filled after Sprint 4 completion*

---

## Release 3

### Sprint 5 Summary

*To be filled during Sprint 5*

---

### Sprint 5 Retrospective

*To be filled after Sprint 5 completion*

---

### Sprint 6 Summary

*To be filled during Sprint 6*

---

### Sprint 6 Retrospective

*To be filled after Sprint 6 completion*

---

## Notes

- User stories in sprint summaries should only include features visible to end users
- Developer tasks should not appear as user stories in summary tables
- Course deliverables should not be listed as user stories
- User story removals require product owner approval