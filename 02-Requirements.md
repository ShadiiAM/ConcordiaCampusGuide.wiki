# 2. Requirements

## Backlog

We use GitHub Projects for organizing the backlog of the project and Sprint planning.

User stories are grouped into EPICs (general features) and labeled with appropriate IDs following the format **US-X.Y.Z**, where:
- X is the EPIC number
- Y is the user story number within that EPIC
- Z is the sub-issue of the user story

### View All User Stories

[All User Stories](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Auser-story)

## EPICs Overview

### EPIC 1: Explore the Campus Map
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+1%22)

Basic campus map exploration features including:
- Support for both SGW and Loyola campuses
- Building shapes and identification
- Campus switching functionality
- Current location display
- Building information pop-ups

### EPIC 2: Outdoor Directions
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+2%22)

Outdoor navigation features including:
- Building selection (tap or search)
- Current location as starting point
- Route display using Google Maps API
- Cross-campus routing (SGW ↔ Loyola)
- Multiple transportation modes (Walk, Drive, Transit)

### EPIC 3: Shuttle Service Support
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+3%22)

Concordia shuttle service integration including:
- Shuttle stop locations on map
- Time-aware schedule information
- Location-aware nearest stop
- Directions to shuttle stops
- Trip planning between campuses

### EPIC 4A: Next Class Directions (Google Calendar Option)
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+4A%22)

Google Calendar integration including:
- Google Calendar connection
- Calendar selection
- Next class identification
- Classroom location extraction
- Automatic directions generation

### EPIC 4B: Next Class Directions (Concordia API Option)
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+4B%22)

Concordia Open Data API integration including:
- API connection
- Course tracking configuration
- Schedule retrieval
- Classroom location resolution
- Automatic directions generation

**Note**: EPICs 4A and 4B are alternative approaches. Both will be researched, but only one will be fully implemented.

### EPIC 5: Indoor Navigation
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+5%22)

Indoor navigation features including:
- Floor-specific indoor maps
- Room location and selection
- Shortest path routing (same floor)
- Multi-floor directions
- Accessibility-aware routing
- Indoor POI highlighting (washrooms, elevators, etc.)
- Cross-campus indoor navigation

### EPIC 6: Outdoor Points of Interest
[View Issues](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aepic+label%3A%22EPIC+6%22)

Points of interest features including:
- Display outdoor POIs on map
- Category filtering
- Nearest POI identification
- POI detail views
- Directions to selected POI
- Range-based search (optional)

## User Story Format

All user stories follow the format:

```
As a [user description], I want to [functionality], so that [goal/benefit].

Acceptance Criteria:
- Clear and non-ambiguous criteria
- Testable conditions
- Specific success metrics
```

## Important Notes

- User stories represent features visible to end users only
- Developer tasks (e.g., "Setup database") are NOT user stories
- Course deliverables (e.g., "Prepare presentation") are NOT user stories
- Developer tasks can be sub-tasks of user stories if relevant
- All user stories must have clear, testable acceptance criteria