# 3. Release Planning

This section will be updated after each Sprint with summaries, retrospectives, and burndown charts.

# Release 1

## Sprint 1 Summary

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

### Overview

Sprint 1 focused on establishing the project foundation including repository setup, documentation structure, user story creation, and initial planning. This sprint was primarily planning-focused with no feature implementation.

### Sprint 1 Retrospective

**Date**: January 25th 2026

[Sprint 1 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%201%20-%2025-01-2026.pdf)

---

## Sprint 2 Summary

### Sprint Goal

This sprint focused on delivering the core interactive campus map features that form the foundation of the application. The main objectives of the sprint were:

- Enable users to view either the SGW or Loyola campus map
- Allow users to switch between campuses seamlessly
- Visually distinguish campus buildings from surrounding city structures
- Provide access to contextual building information through map interactions
- Ensure consistent and intuitive navigation using a unified navigation structure

---

### Sprint Execution

- The team worked on multiple tightly related user stories under **Epic 1 (Explore the Campus Map)**.
- Several user stories, such as campus switching, polygon rendering, and building interaction, were implemented in parallel due to strong functional dependencies.
- Additional coordination was required to ensure that map rendering, campus state management, and navigation logic remained consistent and did not conflict.
- All planned high-priority user stories for Epic 1 were completed and validated against their acceptance criteria.

---

### Scope Adjustments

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

### Story Tracking Notes

- Only **user-facing features** are included in the sprint table.
- Course deliverables and documentation tasks were intentionally excluded from the user story list, in accordance with agile best practices.
- Technical and development tasks (e.g., Google Maps SDK integration, polygon rendering logic, geofencing calculations, routing feasibility exploration, and navigation state management) were tracked as sub-tasks of relevant user stories.

---

### Planned User Stories (Epic 1 – Explore the Campus Map)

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

### Release Outcome

By the end of Sprint 2, the application supports:
- Viewing and switching between SGW and Loyola campuses
- Rendering all campus buildings as interactive map polygons
- Displaying contextual building information via pop-up interactions
- Identifying the user’s current building when location services are available
- Navigating the application through a consistent and unified navigation structure

---

### Project Velocity After Sprint 2

- **Planned User Story Points:** 29  
- **Completed User Story Points:** 22  
- **User Stories Pushed to Next Sprint:** 2 
- **User Stories Removed:** 0  

The sprint achieved completion of all remaining committed scope except for US 1.8 and US 1.9, which were deferred to the next sprint.

---

### Burndown Chart

The Sprint 2 burndown chart shows steady progress throughout the sprint and closely follows the ideal burndown trend, indicating effective planning and execution.

<img width="1200" height="500" alt="Burndown_chart" src="https://github.com/user-attachments/assets/e0fca8f2-65d1-4d44-9b34-2075388c2cb1" />
---

## Sprint 2 Retrospective

The Sprint 2 retrospective was based on two team meetings held during the sprint. The discussions focused on how the team worked together, how tasks were coordinated, and what challenges arose around testing, bug tracking, and release readiness. All team members were present at both meetings, and feedback was openly shared.

---

## What Went Well (Keep Doing)

- Team members remained committed and collaborative throughout the sprint, with consistent attendance and participation in meetings.
- The core campus map functionality was delivered successfully, despite strong dependencies between multiple user stories.
- Accessibility features were addressed during development rather than postponed, which reduced rework later in the sprint.
- Many issues and bugs were identified and resolved early, preventing major blockers close to the release deadline.
- The Product Owner expressed satisfaction with the overall execution and appreciated the team’s engagement and transparency.

---

### What We Should Improve (Start Doing)

- Assign tasks more clearly at the start of each sprint to avoid ambiguity and last-minute coordination.
- Encourage more team-wide communication instead of limiting discussions to small groups until submission time.
- Organize the team into smaller focus groups (e.g., UI/UX and backend/API), as suggested by the Product Owner, to reduce communication bottlenecks as the project grows.
- Report bugs consistently as GitHub issues, even when they are fixed quickly, to improve visibility and traceability.
- Decide on testing strategies earlier in the sprint, particularly for UI components, to avoid pressure around coverage near the end.

---

### What We Should Stop Doing

- Avoid relying on informal coordination when working on interconnected pull requests, as this previously caused confusion during merges.
- Stop assuming that bugs do not need to be reported simply because they are fixed before being pushed.
- Avoid underestimating the effort required to meet test coverage expectations.

---

### What We Should Do More Of

- Test and validate features incrementally throughout the sprint rather than leaving most testing until the end.
- Keep the GitHub project board and wiki more consistently updated as work progresses.

---

### What We Should Do Less Of

- Packing sprints with tightly coupled user stories without explicitly planning integration and merge order.

---

### Action Items for the Next Sprint

- Complete all remaining user stories ahead of the Product Owner meeting deadline.
- Apply consistent bug labels and categories in GitHub.
- Define clearer pull request sequencing rules for interdependent features.

---



### Sprint 2 Retrospective

**Date**: February 6th 2026

[Sprint 2 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%202%20-%2006-02-2026.pdf)

---

# Release 2

## Sprint 3 Summary

### Sprint Goal

Sprint 3 focused on introducing the **first version of the outdoor navigation system**. The sprint aimed to allow users to select start and destination locations from the campus map and then generate navigation routes between buildings.

The main objectives of this sprint were:

- Allow users to select start and destination buildings directly from the map
- Allow users to use their **current location or detected building** as the starting point
- Improve map usability with navigation controls
- Begin integrating the **Google Directions API** for route generation
- Prepare the UI for transportation mode selection and step-by-step directions

---

### Sprint Execution

- The team began by completing several navigation features, like building selection and current location routing.
- Map navigation controls were finished to improve usability when navigating the campus map.
- Initial work was started on integrating the **Google Directions API** to generate routes between buildings.
- Due to heavy academic workload, several features were pushed to Sprint 4.

---

### Scope Adjustments

- The core routing functionality using the Google Directions API was successfully implemented during this sprint.
- However, additional work was required to integrate **route metadata such as estimated travel time and distance**, which required further parsing and UI integration.
- As a result, several related user stories were **pushed to Sprint 4** so that route summaries, transportation modes, and step-by-step instruction displays could be fully implemented and validated.
- Accessibility improvements and additional search functionality were also postponed.

---

### Story Tracking Notes

- Only **user-facing functionality** is listed as user stories.
- Supporting tasks such as API configuration, route parsing, and map state management were tracked as development tasks.
- Documentation and course deliverables are not included as user stories.

---

### Planned User Stories

| Story ID | User Story | Planned USP | Status |
|--------|-----------|-------------|--------|
| US-2.3 | Use my current location/current building as the start location | 2 | DONE |
| US-2.1 | Select start and destination by tapping buildings on the map | 3 | DONE |
| US-1.9 | Map Navigation Controls | 5 | DONE |
| US-2.4 | Display route directions on the map using Google Directions API | 5 | PUSHED to Sprint 4 |
| US-2.6 | Choose transportation mode (Walk, Car, Public transport) | 3 | PUSHED to Sprint 4 |
| US-2.7 | Show step-by-step direction instructions | 3 | PUSHED to Sprint 4 |
| US-2.5 | Support SGW <-> Loyola routing | 3 | PUSHED to Sprint 4 |
| US-2.2 | Select start and destination by searching building name | 3 | PUSHED to Sprint 4 |
| US-1.8 | Accessible Bottom Search Button | 2 | PUSHED to Sprint 4 |
| US-1.10 | Accessible Building Status Labels | 2 | PUSHED to Sprint 4 |
| **Total** |  | **31** | **10 Completed** |

---

### Release Outcome

By the end of Sprint 3, the application supports:

- Selecting start and destination buildings directly from the map
- Using the user's current building or location as a route starting point
- Improved map usability through navigation controls

Although several routing features were postponed, the sprint successfully delivered the **core interaction mechanics required for navigation**, allowing the team to complete the routing system during Sprint 4.

---

### Project Velocity After Sprint 3

- **Planned User Story Points:** 31  
- **Completed User Story Points:** 10  
- **User Stories Pushed to Next Sprint:** 7  
- **User Stories Removed:** 0  

Sprint 3 experienced reduced velocity due to academic workload. Several routing features required additional integration time and were scheduled for completion in Sprint 4.

---

### Burndown Chart

The Sprint 3 burndown chart reflects slower progress during the early stages of the sprint, followed by steady completion of the core navigation features.

![Sprint 3 Burndown Chart](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Burndown_Charts/S3_Burndown_chart.png)

---

## Sprint 3 Retrospective

This sprint has been an overall rough time for the entire team. There has been a lack of communication, a lack of contribution, and time available for all members all around. The team acknowledges that we are behind schedule and aims to improve in future sprints to fix that.

---

### What Went Well (Keep Doing)

- Documentation has gone well (for what work was done) and better than previous sprints. The wiki was updated regularly to match the current changes in the repo.
- PR reviews are generally more professional and comprehensive now.
- More than one person has access to the burndown chart generation now. This helps if someone is unavailable at the time needed to generate the burndown chart

---

### What We Should Improve (Start Doing)

- Our Team is behind in progress. Exams and other projects have occupied most of the team members resulting in the team being behind the original schedule.
- Lack of team coordination was an issue this sprint. Lack of communication in team channels.
- PR review times need to be improved and made faster

---

### What We Should Stop Doing

- Making multiple PRs without waiting for the previous PR to be approved and merged.
- Taking long to approve or review PRs

---

### What We Should Do More Of

- More work and testing are needed.
- Update the wiki and documentation regularly after each update to the repo.

---

### What We Should Do Less Of

- Less delay in responding to messages or updates in team communication channels
- Less postponing of tasks until close to sprint deadlines.

---

### Action Items for the Next Sprint

- More work overall for the team.
- Increase communication by holding more meetings.
- Discuss Plans to overcome the gap between our ideal burndown and current burndown.

---


[Sprint 3 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%203%20-%2021-02-2026.pdf)

---

## Sprint 4 Summary

### Sprint Goal

Sprint 4 focused on **completing the outdoor navigation system** and introducing the first features of the **Concordia shuttle integration**. This sprint finalized the routing features that were postponed from Sprint 3 while expanding the application to support cross-campus travel scenarios.

The main objectives of this sprint were:

- Complete the Google Directions API routing integration
- Provide step-by-step navigation instructions
- Allow users to choose different transportation modes
- Enable cross-campus routing between SGW and Loyola
- Introduce shuttle stop visibility on the map
- Improve search functionality and accessibility features

---

### Sprint Execution

- The team prioritized completing the routing functionality that had been pushed from Sprint 3.
- The Google Directions API integration was finalized, enabling route visualization and step-by-step instructions.
- Transportation mode selection was implemented to allow users to switch between walking, driving, and public transit routes.
- The first shuttle-related feature was added, allowing users to **view shuttle stops directly on the map**.
- Several additional shuttle planning features were started but postponed to Sprint 5.

---

### Scope Adjustments

- Shuttle-related features required additional design and integration work.
- As a result, several shuttle planning stories were **pushed to Sprint 5**.
- Core routing functionality and accessibility improvements were prioritized to ensure a stable navigation experience before expanding shuttle planning features.

---

### Story Tracking Notes

- Only features visible to users are included in the sprint table.
- Internal development tasks such as API request optimization, route parsing improvements, and UI refactoring were tracked separately.
- Documentation tasks were not included as user stories.

---

### Planned User Stories

| Story ID | User Story | Planned USP | Status |
|--------|-----------|-------------|--------|
| US-3.1 | View shuttle stops on the map | 2 | DONE |
| US-1.10 | Accessible Building Status Labels | 2 | DONE |
| US-2.4 | Display route directions on the map using Google Directions API | 5 | DONE |
| US-2.6 | Choose transportation mode (Walk, Car, Public transport) | 3 | DONE |
| US-2.7 | Show step-by-step direction instructions | 3 | DONE |
| US-1.8 | Accessible Bottom Search Button | 2 | DONE |
| US-2.2 | Select start and destination by searching building name | 3 | DONE |
| US-2.5 | Support SGW <-> Loyola routing | 3 | DONE |
| US-3.2 | Show time-aware shuttle schedule information | 5 | PUSHED to Sprint 5 |
| US-3.3 | Provide location-aware nearest shuttle stop | 3 | PUSHED to Sprint 5 |
| US-3.4 | Get directions to a shuttle stop | 2 | PUSHED to Sprint 5 |
| US-3.5 | Plan a trip between SGW and Loyola using the shuttle | 8 | PUSHED to Sprint 5 |
| **Total** |  | **41** | **23 Complete** |

---

### Release Outcome

By the end of Sprint 4, the application supports:

- Displaying navigation routes between buildings
- Showing step-by-step route instructions
- Allowing users to choose between walking, driving, and public transit
- Supporting cross-campus navigation between SGW and Loyola
- Searching for buildings by name
- Viewing shuttle stops directly on the campus map
- Improved accessibility for building status and search interactions

These improvements significantly expand the application's navigation capabilities and prepare the system for **full shuttle route planning features in Sprint 5**.

---

### Project Velocity After Sprint 4

- **Planned User Story Points:** 41  
- **Completed User Story Points:** 23  
- **User Stories Pushed to Next Sprint:** 4  
- **User Stories Removed:** 0  

Sprint 4 delivered most of the routing features required for campus navigation while laying the groundwork for the shuttle-based trip planning system.

---

### Burndown Chart

The Sprint 4 burndown chart shows consistent progress throughout the sprint, with a steady reduction of remaining work as routing and accessibility features were completed.

![Sprint 4 Burndown Chart](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Burndown_Charts/S4_Burndown_chart.png)

---

## Sprint 4 Retrospective

This sprint retrospective focused on the team’s feeling of being overwhelmed, behind on schedule and what we can do to amend it. Several reasons were discussed to consider what caused the team to lag behind heavily and some solutions were offered.

---

## What Went Well (Keep Doing)

- Team members performed helpful strong PRs and PR reviews
- The user story mockups were done phenomenally with little to no notes from the PO 
- Accessibility features were addressed during development rather than postponed, which reduced rework later in the sprint.
- lack of new bugs resulting from new code. Code is being checked more thoroughly on reviews
- Managed to achieve screen readers for the app and most of the app is readable by them. The Product Owner expressed satisfaction with the screen reader proof.

---

### What We Should Improve (Start Doing)

- Assign tasks more clearly at the start of each sprint to avoid ambiguity and last-minute coordination.
- Encourage more team-wide communication instead of limiting discussions to small groups until submission time.
- Team memebers should flag their issues in the team channels when they the face time hurdles or commitment issues to the project so others can pick up the slack.

---

### What We Should Stop Doing

- Leaving unassigned userstories
- Avoid underestimating the effort required to create E2E and usability tests.

---

### What We Should Do More Of

- Test and validate features incrementally throughout the sprint rather than leaving most testing until the end.
- Communicate via team voice channels

---

### What We Should Do Less Of

- Packing sprints with tightly coupled user stories without explicitly planning integration and merge order.

---

### Action Items for the Next Sprint

- Complete Epic 3 features
- Finish all acceptance tests and documentation and maintain them consistently to stay up to date
- Increase pace for upcoming sprints and hopefully complete epic 4

---
### Sprint 4 Retrospective

**Date**: March 8th 2026

[Sprint 4 retrospective](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/The%20Null%20Pointers%20Retrospective%204%20-%2008-03-2026.pdf)

---

# Release 3

## Sprint 5 Summary

### Sprint Goal

Sprint 5 was focused on completing epic 3 (shuttle service) and the implementation of indoor path finding logic. Epic 3 still had missing user stories for time aware shuttle schedule information, location awareness to nearest shuttle stop and directions to a shuttle stop. The indoor path finding logic supports same floor, cross-floor, and building-to-building path logic as well as accessible routing based-off of accessibility settings.

---

### Sprint Execution

- Completed three user stories for epic 3
- Completed the indoor path finding logic (epic 5)
- Discussed and started mapping indoor floor plans

---

### Scope Adjustments

The team picked up the pace since the last release and was able to deliver a big majority of the user stories planned. 1 user story in epic 5 was not fully completed because floor mapping was a long manual process. That US was split up among a few team members with an agreed upon notation to get it done more quickly.

---

### Story Tracking Notes

- Only features visible to users are included in the sprint table.
- Internal development tasks such as API request optimization, route parsing improvements, and UI refactoring were tracked separately.
- Documentation tasks were not included as user stories.

---

### Planned User Stories

| Story ID | User Story | Planned USP | Status |
|--------|-----------|-------------|--------|
| US-3.2 | Show time-aware shuttle schedule information | 5 | DONE |
| US-3.3 | Provide location-aware nearest shuttle stop | 3 | DONE |
| US-3.4 | Get directions to a shuttle stop | 2 | DONE |
| US-5.1 | View an indoor floor map for a building | 8 | DONE |
| US-5.2 | Locate and select rooms on an indoor map (start and destination) | 5 | DONE |
| US-5.3 | Show the shortest indoor path on the same floor | 13 | PUSHED to Sprint 6 |
| US-5.4 | Provide accessible indoor routing (disability-friendly) | 8 | DONE |
| US-5.5 | Highlight indoor points of interest (POIs) | 3 | PUSHED to Sprint 6 |
| US-5.6 | Show indoor directions between floors | 13 | DONE |
| US-5.7 | Support indoor-to-indoor navigation across campuses (SGW <-> Loyola) | 13 | DONE |
| **Total** |  | **73** | **57 Complete** |

---

### Release Outcome

By the end of Sprint 5, the app supports:
- Find time aware shuttle schedule
- Find nearest shuttle stop
- Directions to a shuttle stop
- View the indoor map of a building for floors with maps
- Can locate and select rooms of an indoor map (at this stage, only Hall building floor 8 was fully mapped)
- Show the shortest indoor path (only for floor 8 as other floors are not mapped yet)
- Provide accessible indoor routing (tested with added nodes on other floors for this feature)
- Show indoor directions between floors (tested with added nodes on other floors for this feature)
- Supports indoor direction to different buildings (tested with added nodes on other floors for this feature)

---

### Project Velocity after Sprint 5

- Planned User Story Points: 73
- Completed User Story Points: 57
- User Stories Pushed to Next Sprint: 16
- User Stories Removed: 0

--- 
### Burndown Chart

![Sprint 5 burndown chart](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Burndown_Charts/S5_Burndown_chart.png)

---

### Sprint 5 Retrospective

[Retrospective 5](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/Retrospective%205.pdf)

---

### What went well
- Good progress on multiple user stories (Indoor navigation, outdoor navigation, calendar)
- Improved collaboration across multiple branches without major conflicts or blocking

---

### What we should improve
- Merge into main more frequently
- Create checklist for indoor maps to avoid having to fix post-merge

---

### What we should do more of
- Plan the scope while thinking ahead
- Communicate more frequently to stay up to date with each other's work

---

### Action plan for the next sprint

- Complete the 2 US that were pushed
- Complete Epic 4 and Epic 6

---

## Sprint 6 Summary

Sprint 6 went well, we completed all the user stories we set out to do and finished the scope of this project. The team worked well and collaborated on a few branches to get it done: front-end, back-end, and testing.

---

### Sprint Goal

The goal was to finish all remaining user stories and meet all our acceptance tests by the end of this sprint. We set out to have less merge conflicts and collaborate to finish it all.

---

### Sprint Execution

The indoor floor mapping was completed by multiple people to speed up the process with an agreed upon structure and naming convention. Implementation of indoor POI was tested on the first sets of indoor maps done and did not run into too many issues due to following naming conventions. Calendar integration went well and was also worked on by multiple people. Outdoor POI was well scoped and completed very well. All user stories are completed and accepted pending a few minor UI changes.

---

### Scope Adjustments

No scope adjustments.

---

### Story Tracking Notes

- Only features visible to users are included in the sprint table.
- Internal development tasks such as API request optimization, route parsing improvements, and UI refactoring were tracked separately.
- Documentation tasks were not included as user stories.

---

### Planned User Stories

| Story ID | User Story | Planned USP | Status |
|--------|-----------|-------------|--------|
| US-3.5 | Plan a trip between SGW and Loyola using the shuttle | 8 | DONE |
| US-4B.1 | Connect to Concordia Open Data API | 5 | DONE |
| US-4B.2 | Allow the user to configure which courses to track | 3 | DONE |
| US-4B.3 | Retrieve schedules and classroom locations for tracked courses | 5 | DONE |
| US-4B.4 | Determine the next class based on current time | 3 | DONE |
| US-4B.5 | Resolve classroom/building location to a campus destination | 3 | DONE |
| US-4B.6 | Generate directions to the next class | 2 | DONE |
| US-5.3 | Show the shortest indoor path on the same floor | 13 | DONE |
| US-5.5 | Highlight indoor points of interest (POIs) | 3 | DONE |
| US-6.1 | View outdoor POIs on the map | 3 | DONE |
| US-6.2 | Filter POIs by category | 2 | DONE |
| US-6.3 | Show nearest POIs based on current location | 3 | DONE |
| US-6.4 | View details for a selected POI | 2 | DONE |
| US-6.5 | Get directions to a selected POI | 2 | DONE |
| US-6.6 | Support range-based POI search (optional enhancement) | 3 | DONE |
| **Total** |  | **60** | **60 Complete** |

---

### Release Outcome

The app is fully implemented and has all the functionalities required!

---

### Burndown Chart

![Sprint 6 burndown chart](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Burndown_Charts/S6_Burndown_chart.png)

---

### Sprint 6 Retrospective

[Retrospective 6](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Retrospectives/Retrospective%206.pdf)

---

### What went well

- Calendar feature (Epic 4B) came together well — schedule retrieval, caching, offline support, and the Concordia API integration all shipped together
- Strong test coverage: unit tests for CalendarRepository and acceptance tests AT23–AT28 all written and fixed                                        
- "Directions to next class" was a nice end-to-end feature that tied the calendar and navigation systems together
- Bug fixes were handled proactively (safety checks for duplicate course tracking, blank API response body handling)  
- Epic 6 full implementation was easy to execute as a result of our reusable code from previous sprints

---


### What did not go well

- Several acceptance tests (AT23–AT28) required multiple rounds of fixes before passing, suggesting they weren't run against the actual feature early enough                                           
- Some Android unit tests needed mock return values enabled late in the sprint, indicating the testing setup wasn't validated up front                                                                 
- CI environment issues (JVM settings, runner config) caused friction and took time to resolve

---


## Notes

- User stories in sprint summaries should only include features visible to end users
- Developer tasks should not appear as user stories in summary tables
- Course deliverables should not be listed as user stories
- User story removals require product owner approval