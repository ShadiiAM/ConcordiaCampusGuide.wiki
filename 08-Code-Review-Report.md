# 8. Code Review Report

## Overview

This page documents the most significant code reviews from each release, highlighting discussions about code quality, potential issues, and improvements made.

## Code Review Process

### Guidelines

All code changes must go through peer review before merging. Reviews should focus on:

1. **Code Quality**
   - Readability and maintainability
   - Naming conventions
   - Code organization
   - Adherence to style guidelines

2. **Potential Issues**
   - Logic errors
   - Edge cases
   - Null pointer exceptions
   - Resource leaks
   - Concurrency issues

3. **API Usage**
   - Correct use of libraries
   - Proper error handling
   - Efficient API calls
   - Security considerations

4. **Design and Architecture**
   - Design pattern usage
   - SOLID principles
   - Coupling and cohesion
   - Testability

5. **Performance**
   - Algorithm efficiency
   - Memory usage
   - Network calls
   - Database queries

6. **Testing**
   - Test coverage
   - Test quality
   - Edge case coverage

### Review Standards

- At least one approving review required
- All comments must be addressed or discussed
- Critical issues must be resolved before merge
- Reviewer should understand the full context

---

## Release 1

### Top 5 Pull Requests - Release 1

#### PR #159: Building Information
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/159](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/159)

**Overview:**  
This PR implements comprehensive building information functionality, including a pop-up details system and extensive metadata support. The implementation updates the `BuildingInfo` data model to include 10 fields (building code, name, address, campus, departments, services, venues, accessibility, notes, and hours), adds a Material 3 bottom sheet UI for displaying building details, and includes unit tests for the new functionality.

**Key Issues Discussed**:
1. **Issue: Data Model Design - Nullable Fields**
   - **Problem:** All fields except `buildingCode` are nullable
   ```kotlin
   data class BuildingInfo(
        val buildingCode: String,
        val buildingName: String? = null,
        val address: String? = null,
        val campus: String? = null,
        val departments: String? = null,
        val services: String? = null,
        val venues: String? = null,
        val accessibility: String? = null,
        val notes: String? = null,
        val hours: String? = null
    )
   ```
   - **Discussion:** 
     - Flexibility vs robustness trade-off
     - Allows partial data without crashes
     - May lead to excessive null checks in UI code
   - **Resolution:** Approved - Nullable design appropriate for incomplete building data
   - **Priority:** N/A - Design decision accepted

2. **Issue: UI Component Complexity**
   - **Problem:** `BuildingDetailsBottomSheet.kt` excluded from test coverage due to being "composable heavy"
   - **Discussion:**
     - Complex composables difficult to unit test
     - Risk of untested UI logic
     - Need for UI/integration testing strategy
   - **Resolution:** Added exclusion to `build.gradle.kts`; recommends future UI testing
   - **Priority:** Medium - Technical debt acknowledged

3. **Issue: Test Coverage Completeness**
   - **Problem:** Only unit tests for data model, no UI tests
   - **Discussion:**
     - `BuildingInfoTest.kt` tests data structure
     - No verification of bottom sheet behavior
     - User interactions not tested
   - **Resolution:** Unit tests added for model; UI testing deferred
   - **Priority:** Medium - Future enhancement

4. **Issue: Multiple Issues Closed**
   - **Problem:** PR closes #106 and #15 simultaneously
   - **Discussion:**
     - Good practice: combines related functionality
     - Risk: harder to revert if issues arise
     - Comprehensive implementation across full feature
   - **Resolution:** Approved - Related features appropriately combined
   - **Priority:** N/A - Best practice followed

**Reviewers**:
- anhvimac
- hossamaldin
- PenguKev

**Outcome**:
**Approved and Merged** - Well-designed implementation with appropriate data modeling. Technical debt acknowledged regarding UI testing, to be addressed in future iterations.

---

#### PR #152: Feature/1.4.3 - Building Highlighting Based on User Location
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/152](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/152)

**Overview:**  
Implements dynamic building highlighting based on real-time user location using the `BuildingLocator` utility. When a user is detected within a building's perimeter, the corresponding GeoJSON polygon is visually highlighted with enhanced styling. This PR also removes the static Concordia SGW campus marker (bug fix for #146).

**Key Issues Discussed:**

1. **Issue: Real-Time Performance**
   - **Problem:** Highlighting triggered on every location update (potentially every 5-10 seconds)
   - **Discussion:** Performance impact of polygon hit testing; ray casting algorithm efficiency; multiple overlay checks (SGW + Loyola)
   - **Resolution:** `BuildingLocator` uses optimized point-in-polygon algorithm
   - **Priority:** Low

2. **Issue: Highlight Persistence**
   - **Problem:** Highlighted building resets when user moves outside perimeter; `setAllStyles()` resets all buildings
   - **Discussion:** No history of previously highlighted buildings; design choice to show only current building
   - **Resolution:** Intentional behavior - highlights active building only
   - **Priority:** N/A

3. **Issue: Force Unwrap Null Safety**
   - **Problem:** Use of `!!` operator in highlighting logic (`building!!.id`)
   - **Discussion:** Could throw NPE if `findBuilding()` returns null; already checked by `pointInBuilding()` but indirect guarantee
   - **Resolution:** Recommend safe call or explicit null check
   - **Priority:** Medium

**Reviewers:** 
- ShadiiAM
- Tropometrie

**Outcome:** **Approved and Merged** - Strong feature implementation with good use of existing utilities. Null safety concern noted for future refactoring.

---

#### PR #142: Text Accessibility Features Implemented
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/142](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/142)

**Overview:**  
Comprehensive accessibility implementation adding text customization features including dynamic text size adjustment, bold text toggle, and colorblind mode. Introduces `AccessibilityState` management and `AccessibleText()` composable to replace standard `Text()` components across the app.

**Key Issues Discussed:**

1. **Issue: Global State Management**
   - **Problem:** Accessibility settings need to be available app-wide
   - **Discussion:** Using CompositionLocal for state propagation; risk of prop drilling without proper architecture; need for consistent `AccessibleText()` usage
   - **Resolution:** `LocalAccessibilityState` CompositionLocal implemented
   - **Priority:** N/A

2. **Issue: Text Size Bounds**
   - **Problem:** Need to prevent excessively large/small text
   - **Discussion:** Set maximum and minimum size limits; balance accessibility vs UI layout integrity; what bounds are appropriate?
   - **Resolution:** Implemented clamping with sensible defaults
   - **Priority:** Low

3. **Issue: Adoption Strategy**
   - **Problem:** Existing code uses `Text()`, not `AccessibleText()`
   - **Discussion:** Need to refactor all existing screens; risk of inconsistent accessibility support; documentation notes this requirement
   - **Resolution:** Note added: "To keep the app consistent, we should keep using AccessibleText instead of Text"
   - **Priority:** High

4. **Issue: Colorblind Mode Implementation**
   - **Problem:** Colorblind mode toggle button added but details unclear
   - **Discussion:** What color palette changes are applied? Which type of colorblindness is supported? Are all UI elements affected?
   - **Resolution:** Implementation present but specifics not documented
   - **Priority:** Medium

5. **Issue: Testing Accessibility Features**
   - **Problem:** No mention of tests for accessibility components
   - **Discussion:** How to verify text size changes work? Testing colorblind mode effectiveness? User acceptance testing needed
   - **Resolution:** No tests mentioned in PR
   - **Priority:** High

**Reviewers:** 
- SamuelVachon
- abdeljalilsennaoui

**Outcome:** **Approved and Merged** - Excellent accessibility foundation. Team coordination required to ensure consistent `AccessibleText()` adoption. Testing coverage should be added in follow-up work.

---

#### PR #139: Feature/us 1.3 Campus Switching
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/139](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/139)

**Overview:**  
Implements full campus switching functionality between SGW and Loyola campuses with critical ANR (Application Not Responding) bug fixes. This PR demonstrates excellent attention to performance by moving GeoJSON parsing off the main thread and implementing lazy loading for campus overlays. Includes comprehensive testing and closes 5 related issues.

**Key Issues Discussed:**

1. **Issue: ANR (Application Not Responding) Crashes**
   - **Problem:** Main thread blocked during GeoJSON parsing causing app freezes
   - **Discussion:** Large GeoJSON files (SGW + Loyola buildings); coordinate parsing synchronous on main thread; users reported "App Not Responding" dialogs
   - **Resolution:** **Critical Fix** - Moved parsing to `Dispatchers.IO`
   - **Priority:** Critical

2. **Issue: Performance on Startup**
   - **Problem:** Loading both campus overlays on startup doubles initialization time
   - **Discussion:** User only sees one campus at a time; preloading unused campus wastes resources; cold start performance critical for UX
   - **Resolution:** **Lazy Loading** - Only load active campus on startup
   - **Priority:** High

3. **Issue: Camera Animation Smoothness**
   - **Problem:** Campus switch needs smooth transition
   - **Discussion:** Jarring instant camera movement bad UX; animation duration selection (1.5s chosen); overlay visibility timing during transition
   - **Resolution:** Implemented 1.5s animated camera movement
   - **Priority:** Medium

4. **Issue: Test Suite Impact**
   - **Problem:** Removing Google Maps UI controls broke 5 existing tests
   - **Discussion:** Tests assumed UI controls present; need to stub `UiSettings` on mock `GoogleMap`; demonstrates importance of comprehensive test suite
   - **Resolution:** Fixed all 5 tests with proper mocking
   - **Priority:** High

5. **Issue: Multiple Issue Closure**
   - **Problem:** PR closes 5 issues (#13, #113, #114, #115, #116)
   - **Discussion:** Comprehensive feature implementation; related tasks appropriately bundled; well-documented in PR description
   - **Resolution:** Excellent issue tracking and closure
   - **Priority:** N/A

**Reviewers:** 
- Ren-cc
- PenguKev

**Outcome:** **Approved and Merged** - **Exemplary PR** demonstrating professional software engineering practices. Performance optimization prevented production crashes, lazy loading improved UX, and comprehensive testing ensured reliability.

---

#### PR #136: Add Comprehensive Unit Tests and Summary
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/136](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/136)

**Overview:**  
Major test suite expansion adding `TEST_SUMMARY.md` documentation and comprehensive unit tests across the entire codebase. This PR demonstrates commitment to quality by significantly increasing coverage and testing edge cases. Tests span `MapsActivityTest`, `SearchBarTest`, `ThemeTest`, `GeoJsonColorUtilsTest`, `GeoJsonOverlayTest`, and new theme tests (`ColorTest`, `TypeTest`).

**Key Issues Discussed:**

1. **Issue: Test Coverage Metrics**
   - **Problem:** No baseline test coverage documented before this PR
   - **Discussion:** How much did coverage increase? What is target coverage percentage? Which areas still lack coverage?
   - **Resolution:** Tests added comprehensively, but metrics not quantified
   - **Priority:** Medium

2. **Issue: Test Documentation in TEST_SUMMARY.md**
   - **Problem:** Large test suite needs central documentation
   - **Discussion:** New team members need test overview; understanding what's tested vs untested; documenting expected behaviors
   - **Resolution:** **Excellent** - Created `TEST_SUMMARY.md` as single source of truth
   - **Priority:** N/A

3. **Issue: Edge Case Testing**
   - **Problem:** Production code often fails on edge cases
   - **Discussion:** Null inputs; invalid color strings; value clamping (min/max bounds); error handling paths
   - **Resolution:** Comprehensive edge case coverage added
   - **Priority:** High

4. **Issue: Mocking Strategy**
   - **Problem:** Complex components like `GoogleMap` difficult to test
   - **Discussion:** Need proper mocking framework usage; stub vs mock decisions; test isolation
   - **Resolution:** Proper mocking implemented in `MapsActivityTest`
   - **Priority:** N/A

5. **Issue: Theme Testing Complexity**
   - **Problem:** Material 3 theming has many branches (static/dynamic/dark/light)
   - **Discussion:** Need to test all theme combinations; nested themes (app theme within activity theme); color scheme validation
   - **Resolution:** Comprehensive theme test coverage
   - **Priority:** Medium

**Reviewers:** 
- hossamgasser
- abdeljalilsennaoui

**Outcome:** **Approved and Merged** - **Exemplary testing practices.** This PR establishes a strong quality foundation for the project. The creation of TEST_SUMMARY.md provides excellent documentation for current and future team members.

---

## Release 2

### Top 5 Pull Requests - Release 2

#### PR #197: feat: Add cross-campus routing between SGW and Loyola (US-2.5)
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/197](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/197)

**Overview:**  
This PR implements cross-campus routing between SGW and Loyola with automatic detection, clear UI indicators, and improved error handling. It introduces a dedicated utility layer for cross-campus detection/validation, improves route parsing (including TRANSIT support), and adds both unit tests and E2E tests to validate behavior end-to-end.

**Key Issues Discussed**:
1. **Issue: Cross-campus detection accuracy**
   - **Problem:** Automatic detection must be correct to avoid false “cross-campus route” labeling.
   - **Discussion:**
     - Must correctly classify origin/destination campuses
     - Needs validation logic to prevent inconsistent UI state
   - **Resolution:** Added `CrossCampusUtils` with dedicated validation + unit tests
   - **Priority:** High - Core routing correctness

2. **Issue: UX for routing failures**
   - **Problem:** Drive/Walk may fail for cross-campus scenarios; users need actionable guidance.
   - **Discussion:**
     - Better errors reduce confusion and improve usability
     - Suggesting TRANSIT is a strong fallback in many cases
   - **Resolution:** Added smart error messages + UI messaging updates
   - **Priority:** High - User experience

3. **Issue: Regression risk in map/routing flows**
   - **Problem:** Routing flows are prone to silent breakage with UI refactors.
   - **Discussion:**
     - Unit tests validate business rules
     - E2E tests validate real user journeys
   - **Resolution:** Added E2E coverage (`CrossCampusRoutingE2ETest`) + unit tests
   - **Priority:** High - Stability

4. **Issue: Manual toggle removal**
   - **Problem:** Manual cross-campus toggles can add confusion and extra steps.
   - **Discussion:**
     - Automatic behavior reduces cognitive load
     - Must still keep behavior transparent via UI indicators
   - **Resolution:** Removed manual toggle, added visual badge/indicators
   - **Priority:** Medium - UX simplification

**Reviewers**:
- hossamgasser
- hossamaldin
- SamuelVachon

**Outcome**:
**Approved and Merged**: Strong feature addition with clean separation of concerns and robust automated testing.

---

#### PR #198: feat: Add shuttle stop markers on the map (US-3.1)
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/198](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/198)

**Overview:**  
This PR adds shuttle stop markers on the map for both campuses, including a custom marker factory and a stop info dialog. It also introduces a dedicated shuttle domain layer (`ShuttleTracker`) and a Strategy-based data source design to support future API-backed shuttle data. Includes both unit tests and instrumented UI/E2E tests.

**Key Issues Discussed**:
1. **Issue: Keeping MapScreen maintainable**
   - **Problem:** Adding shuttle logic directly into MapScreen risks making it too complex.
   - **Discussion:**
     - Domain logic should be extracted to keep UI lean
     - Improves testability and readability
   - **Resolution:** Introduced `ShuttleTracker` via Extract Class refactoring
   - **Priority:** High - Maintainability

2. **Issue: Future-proofing shuttle data**
   - **Problem:** Static data is OK now, but a live API may be needed later.
   - **Discussion:**
     - Strategy pattern enables swapping implementations without changing domain logic
   - **Resolution:** Added `ShuttleDataSource` interface + `StaticShuttleDataSource`
   - **Priority:** Medium - Architecture flexibility

3. **Issue: Visual clarity of shuttle markers**
   - **Problem:** Shuttle markers must be visually distinct from building POIs.
   - **Discussion:**
     - Consistency with existing marker patterns helps UI coherence
   - **Resolution:** Added `ShuttleMarkerFactory` with distinct styling
   - **Priority:** Medium - UX clarity

4. **Issue: Testing map-based interactions**
   - **Problem:** Map interactions are difficult to validate without instrumentation.
   - **Discussion:**
     - Unit tests cover business logic
     - E2E tests validate UI behavior without GPS dependency
   - **Resolution:** Added unit + E2E tests for shuttle marker behaviors
   - **Priority:** High - Regression prevention

**Reviewers**:
- adamoug
- PenguKev

**Outcome**:
**Approved and Merged**: Well-architected feature with strong test strategy and clear UI differentiation.

---

#### PR #199: 2.7 directions display
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/199](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/199)

**Overview:**  
This PR implements step-by-step directions instructions with a collapsible panel and structured state management. It applies multiple design patterns (Composite, Strategy, Singleton via object) and includes extensive testing: 32 JVM unit tests and 14 instrumented E2E tests.

**Key Issues Discussed**:
1. **Issue: UI state separation**
   - **Problem:** Directions flow has multiple modes (search vs instructions) that can conflict.
   - **Discussion:**
     - Separate state variables reduce coupling and bugs
   - **Resolution:** Refactored state into dedicated vars for instructions flow
   - **Priority:** High - UX correctness

2. **Issue: Extensible rendering of instruction steps**
   - **Problem:** Different instruction types require different icons/behaviors.
   - **Discussion:**
     - Strategy approach reduces branching complexity
   - **Resolution:** Implemented `directionIconFor` strategy logic
   - **Priority:** Medium - Extensibility

3. **Issue: Testing realistic user journeys**
   - **Problem:** Directions features regress easily when UI changes.
   - **Discussion:**
     - Unit tests validate state transitions and edge cases
     - E2E tests validate full flows
   - **Resolution:** Added both unit + E2E tests with broad coverage
   - **Priority:** High - Stability

4. **Issue: Graceful handling of missing route values**
   - **Problem:** Not all route data is always present.
   - **Discussion:**
     - Must avoid crashes and show appropriate messaging
   - **Resolution:** Logic + tests cover missing value scenarios
   - **Priority:** High - Reliability

**Reviewers**:
- adamoug
- ShadiiAM

**Outcome**:
**Approved and Merged**: High-quality implementation with unusually strong automated test coverage for a UI-heavy feature.

---

#### PR #192: US-2.2 Building Autocomplete for Search and Routing
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/192](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/192)

**Overview:**  
This PR adds autocomplete suggestions to the top search bar and route panel (From/To), enabling fast building lookup and routing setup. It introduces a reusable autocomplete field component and a building data model supporting both SGW and Loyola.

**Key Issues Discussed**:
1. **Issue: Relevance of suggestions**
   - **Problem:** Suggestions must be filtered appropriately (campus-aware) to avoid noise.
   - **Discussion:**
     - Default campus filtering improves usability
     - Cross-campus options should still be supported
   - **Resolution:** Implemented campus filtering logic with cross-campus support
   - **Priority:** High - UX correctness

2. **Issue: Component reuse and consistency**
   - **Problem:** Duplicate autocomplete implementations lead to inconsistent behavior.
   - **Discussion:**
     - Reusable composable reduces drift and improves maintainability
   - **Resolution:** Added `BuildingAutocompleteField` for shared use
   - **Priority:** Medium - Maintainability

3. **Issue: Data model centralization**
   - **Problem:** Building data should be centralized and easy to update.
   - **Discussion:**
     - Having one authoritative model reduces bugs
   - **Resolution:** Added `CampusBuilding` model for SGW + Loyola buildings
   - **Priority:** Medium - Long-term correctness

4. **Issue: Selection-to-routing flow**
   - **Problem:** Selecting a building should naturally connect to routing.
   - **Discussion:**
     - Pre-filling destination reduces friction
   - **Resolution:** Selection drops a pin, zooms, and pre-fills To: destination
   - **Priority:** Medium - UX improvement

**Reviewers**:
- Ren-cc
- Tropometrie

**Outcome**:
**Approved and Merged**: Significant usability improvement that reduces friction across search and routing.

---

#### PR #203: [US-3.2]-Add shuttle schedule and next departure info
**Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/203](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/203)

**Overview:**  
This PR implements shuttle schedule functionality and next-departure logic. It adds a full Winter 2026 shuttle timetable, updates shuttle UI components to show the next shuttle departure time, adds a dialog for viewing the full schedule, and includes unit tests validating schedule logic and edge cases.

**Key Issues Discussed**:
1. **Issue: Time-based edge cases**
   - **Problem:** “No more shuttles today” must be handled cleanly.
   - **Discussion:**
     - End-of-day logic is a common source of bugs
     - Next-day fallback is required for correct UX
   - **Resolution:** Added `nextDepartureNextDay()` fallback logic
   - **Priority:** High - Correctness

2. **Issue: Consistency of campus-specific next departure**
   - **Problem:** Next departure differs depending on campus (SGW vs Loyola).
   - **Discussion:**
     - Needs consistent selection logic across UI and tracker
   - **Resolution:** Implemented `getNextShuttleForCampus()` behavior in tracker
   - **Priority:** High - Feature correctness

3. **Issue: UI discoverability**
   - **Problem:** Users need quick “next departure” plus full schedule access.
   - **Discussion:**
     - Quick info supports immediate decisions
     - Full schedule supports planning
   - **Resolution:** Added next departure display + “View full schedule” button and dialog
   - **Priority:** Medium - UX

4. **Issue: Tests for schedule correctness**
   - **Problem:** Schedule logic is easy to break when data/time logic changes.
   - **Discussion:**
     - Unit tests should lock in expected behavior
   - **Resolution:** Added `ShuttleScheduleTest`
   - **Priority:** High - Regression prevention

**Reviewers**:
- adamoug
- abdeljalilsennaoui

**Outcome**:
**Approved and Merged**: Completes shuttle functionality with reliable time-based logic and user-friendly schedule UI.

---

## Release 3

 ### Top 5 Pull Requests - Release 3

  #### PR #247: Indoor Navigation (EPIC 5)
  **Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/247](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/247)

  **Overview:**
  The largest PR of Release 3, implementing the full indoor navigation epic (US-5.1, US-5.2, US-5.3, US-5.4, US-5.6, US-5.7). It introduces the indoor data layer (`IndoorGraphLoader`, `IndoorGraphRegistry`), room search
  (`IndoorRoomSearchService`), same-floor routing (`IndoorPathfinder`), accessible routing with `avoidStairs`/`avoidEscalators` preferences, cross-floor routing (`CrossFloorRouter`), and a full indoor → outdoor → indoor multi-leg
  flow (`IndoorOutdoorRouteRequest`). The `TopSearchSuggestion` sealed class unifies search results. Test coverage spans `IndoorPathfinderTest`, `IndoorGraphRegistryTest`, `IndoorNavigationViewModelTest`,
  `IndoorOutdoorRouteRequestTest`, `AccessibilityStateTest`, and `AccessibilityPreferencesTest`. Closes #40, #41, #43, #45, #46.

  **Key Issues Discussed**:
  1. **Issue: Startup Performance — Eager Graph Loading**
     - **Problem:** All indoor floor graphs are loaded at startup regardless of which floor the user visits, causing a noticeable increase in cold start time.
     - **Discussion:**
       - anhvimac, adamoug, and abdeljalilsennaoui all flagged a slower-than-usual app launch
       - anhvimac asked whether lazy loading per floor was feasible
     - **Resolution:** Approved with a recommendation to adopt lazy loading in a follow-up PR
     - **Priority:** Medium — UX impact on startup

  2. **Issue: Callback Typo Causing Double Invocation + Leftover Placeholder Text**
     - **Problem:** `onIndoorTopCardactiveChanged` (lowercase `a`) in `MapScreen.kt` duplicates `onIndoorTopCardActiveChanged`, causing both callbacks to fire on every state change. Additionally, leftover placeholder strings
  (`"Building name or code???"`, `??` separators in suggestion rows, `// ??? add` comments) were left in the code.
     - **Discussion:**
       - ShadiiAM flagged both as "fix before next PR" items
       - The typo is a silent functional regression; the placeholder strings are developer noise that should not ship
     - **Resolution:** Both flagged for cleanup in a follow-up PR
     - **Priority:** High — functional regression (typo) / code quality (placeholders)

  3. **Issue: Dead Code in IndoorMapScreen**
     - **Problem:** `IndoorTopBar()` and `IndoorRouteCard()` composables are defined in `IndoorMapScreen.kt` but never called anywhere.
     - **Discussion:**
       - Creates confusion about the canonical rendering approach for future contributors
     - **Resolution:** Noted by ShadiiAM and abdeljalilsennaoui; removal deferred to follow-up
     - **Priority:** Low — code clarity

  4. **Issue: Test Isolation via Reflection**
     - **Problem:** `TestIndoorRegistry` uses reflection to access a private field on `IndoorGraphRegistry` for test teardown.
     - **Discussion:**
       - Brittle: breaks if the private field name changes
       - A `@VisibleForTesting fun resetForTests()` on the registry would be more maintainable
     - **Resolution:** Accepted for this PR; ShadiiAM recommended the cleaner approach in a follow-up
     - **Priority:** Low — test maintainability

  5. **Issue: Growing ViewModel State in ConcordiaCampusGuideApp**
     - **Problem:** `ConcordiaCampusGuideApp()` is managing approximately 25 state variables after this PR.
     - **Discussion:**
       - Extracting indoor coordination state into a dedicated ViewModel would reduce the app composable's complexity
     - **Resolution:** Noted by ShadiiAM as a "nice to have" for a follow-up
     - **Priority:** Medium — architecture maintainability

  **Reviewers**:
  - ShadiiAM
  - anhvimac
  - adamoug
  - abdeljalilsennaoui

  **Outcome**:
  **Approved and Merged** — Foundational indoor navigation epic with clean separation across data, domain, and UI layers. Several cleanup items acknowledged and tracked for subsequent PRs.

  ---

  #### PR #300: Concordia Open Data API Integration + Calendar UI
  **Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/300](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/300)

  **Overview:**
  This PR integrates the Concordia Open Data API to retrieve real course schedules, determine the user's next class based on real-time date/time, and surface navigation shortcuts from the calendar view. It introduces
  `ConcordiaApiService` and `ConcordiaApiClient` via Retrofit, a `ConcordiaScheduleRepository` with an in-memory caching layer, `nextUpcomingCourse` 7-day lookahead logic in `CalendarViewModel`, and new UI composables
  (`OpenDataScheduleSection`, `CourseItemCard`) with "Find Next Class" and "Directions to Next Class" actions. Automated acceptance tests `AT26NextClassTest` and `AT28DirectionsToNextClassTest` verify the end-to-end scheduling flow.
   Closes #8, #34–#39.

  **Key Issues Discussed**:
  1. **Issue: API Credentials Management**
     - **Problem:** `CONCORDIA_API_USER` and `CONCORDIA_API_KEY` are empty placeholders in `BuildConfig`. New developers have no documentation telling them they need to supply real values via `local.properties` to hit the live API.
     - **Discussion:**
       - Empty values are fine for CI but will silently fail for any developer trying to use the live API
     - **Resolution:** Flagged by abdeljalilsennaoui; `local.properties` documentation recommended
     - **Priority:** Medium — developer experience

  2. **Issue: Thread.sleep in Acceptance Tests**
     - **Problem:** Several acceptance tests use `Thread.sleep` for navigation delays, making them fragile when the emulator is under load.
     - **Discussion:**
       - `waitUntil` is already used elsewhere in the same test files and is the correct pattern
       - `Thread.sleep` causes flaky CI failures under slow emulators
     - **Resolution:** Approved; replacing sleeps with idle/condition waits recommended
     - **Priority:** Medium — test reliability

  3. **Issue: Over-Permissive Assertion in AT23**
     - **Problem:** The valid-request assertion in `AT23` passes even when the response is `"Network Error: Check connection."`, defeating the intent of the test.
     - **Discussion:**
       - The test should verify a real API response, not just any non-empty string
     - **Resolution:** Flagged by abdeljalilsennaoui; tightening recommended if the test environment has network access
     - **Priority:** Medium — test correctness

  4. **Issue: isReturnDefaultValues = true in Unit Tests**
     - **Problem:** Using `isReturnDefaultValues = true` in Mockito can silently swallow missing mock setups, masking future gaps in test coverage.
     - **Discussion:**
       - Acceptable given the current test structure, but requires awareness when new tests are added
     - **Resolution:** Acknowledged; existing tests are solid so the risk is low
     - **Priority:** Low — testing robustness

  **Reviewers**:
  - abdeljalilsennaoui
  - hossamaldin

  **Outcome**:
  **Approved and Merged** — Well-structured API integration with clean caching, robust scheduling logic, and a clear user journey from schedule to navigation. Minor test quality improvements noted for follow-up.

  ---

  #### PR #285: feat(US-5.5): Highlight Indoor POIs with Icons and Popups
  **Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/285](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/285)

  **Overview:**
  Implements US-5.5 — Points of Interest (washrooms, water fountains, emergency staircases) are rendered as distinct pictograms on the indoor floor canvas via `drawPoiIcon()`. Tapping a POI opens `PoiInfoPopup`, an `AlertDialog`
  with the POI name and a human-readable description. Display logic is extracted into `PoiUtils.kt` (`poiDisplayName()`, `poiInferredDescription()`) for testability. Invisible tappable `Box` overlays and a canvas-level
  `contentDescription` provide TalkBack accessibility. Includes 19 JVM unit tests (`PoiUtilsTest`) and 3 E2E instrumented tests (`AT33IndoorPOIHighlightTest`). Closes #44.

  **Key Issues Discussed**:
  1. **Issue: Tappable Overlay Missing for Elevator and Escalator Nodes**
     - **Problem:** `poisOnFloor` only filters `IndoorNodeType.POI`, so elevator and escalator nodes get icons drawn on the canvas but have no tappable `Box` overlay and are invisible to TalkBack.
     - **Discussion:**
       - Accessibility gap: screen reader users cannot discover elevator/escalator POIs
       - Flagged independently by both abdeljalilsennaoui and Tropometrie
       - Fix: extend the filter to include `IndoorNodeType.ELEVATOR` and `IndoorNodeType.ESCALATOR`
     - **Resolution:** Approved; fix deferred to follow-up
     - **Priority:** Medium — accessibility regression

  2. **Issue: Hardcoded Purple Color in PoiInfoPopup**
     - **Problem:** The popup accent color is hardcoded rather than referencing a Material 3 theme token.
     - **Discussion:**
       - Inconsistent with the theming approach used elsewhere in the app
     - **Resolution:** Minor nit; deferred to a future styling pass
     - **Priority:** Low — design consistency

  3. **Issue: Thread.sleep in E2E Tests**
     - **Problem:** `Thread.sleep(4000)` at the end of each E2E test case slows down CI unnecessarily.
     - **Discussion:**
       - Likely added for demo GIF recording; should be replaced with condition waits or removed
       - Flagged by both abdeljalilsennaoui and Tropometrie
     - **Resolution:** Cleanup deferred to follow-up
     - **Priority:** Low — CI performance

  4. **Issue: Unused Import**
     - **Problem:** `androidx.compose.ui.unit.IntOffset` is imported in `IndoorMapScreen.kt` but not referenced.
     - **Discussion:**
       - Will trigger a lint warning in CI
     - **Resolution:** Flagged for cleanup
     - **Priority:** Low — code hygiene

  **Reviewers**:
  - Ren-cc
  - abdeljalilsennaoui
  - hossamgasser
  - Tropometrie

  **Outcome**:
  **Approved and Merged** — Clean separation of display logic into `PoiUtils.kt` makes the feature well-tested and maintainable. TalkBack support is a notable strength. Elevator/escalator tappability gap noted for follow-up.

  ---

  #### PR #263: US-3.5 Shuttle Routes + Refactoring + Search Bar Focus + Location Accuracy Prompt
  **Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263)

  **Overview:**
  A broad improvement PR combining: full shuttle route validation (rejects routes when user/destination is too far from stops or shuttle is not operational), a `DepartureResult` sealed class replacing the nullable `DepartureTime?`,
  a generic `SearchBarWithProfile<T>` refactor for search bar reuse, `FocusClearWrapper` to collapse suggestions on outside taps, per-mode polyline styling in `drawRoute.kt`, a package reorganization under `ui/screens/map/`, and a
  system prompt guiding users to enable "Improved Location Accuracy" when it is off. Closes #27.

  **Key Issues Discussed**:
  1. **Issue: Race Condition in ShuttleRoute.kt (Crash Risk)**
     - **Problem:** `getShuttleRoute` re-calls `ShuttleSchedule.nextDeparture()` and force-casts to `DepartureResult.Soon`. If the result changed since `canUseShuttle` checked it, a `ClassCastException` is thrown.
     - **Discussion:**
       - Classic TOCTOU (time-of-check/time-of-use) race: the `DepartureResult.Soon` from `canUseShuttle` should be passed directly into `getShuttleRoute` instead of re-fetching
     - **Resolution:** Flagged by abdeljalilsennaoui; deferred to follow-up
     - **Priority:** High — potential crash in production

  2. **Issue: `context as ComponentActivity` Unsafe Cast (Crash Risk)**
     - **Problem:** A direct cast of `context` to `ComponentActivity` will throw a `ClassCastException` if `context` is ever a `ContextThemeWrapper`.
     - **Discussion:**
       - Using `context.findActivity()` or `LocalActivity` would be safer and is the recommended pattern in Compose
     - **Resolution:** Flagged by abdeljalilsennaoui; deferred to follow-up
     - **Priority:** High — potential crash

  3. **Issue: `lateinit var drawRouteResult` in MapScreen (Crash Risk)**
     - **Problem:** If an exception occurs before `drawRouteResult` is assigned in a conditional branch, accessing it later throws `UninitializedPropertyAccessException`.
     - **Discussion:**
       - Initializing with a safe default would cover the uninitialized path
     - **Resolution:** Flagged by abdeljalilsennaoui; deferred to follow-up
     - **Priority:** Medium — crash risk on error paths

  4. **Issue: DepartureResult.toString() Side Effect**
     - **Problem:** After the `DepartureResult` API change, calling `.toString()` on a `Soon` result now produces `"Soon(departure=09:30)"` instead of a plain formatted time string. Any UI call site relying on `.toString()` for
  display will show the wrong format.
     - **Discussion:**
       - All UI call sites of `ShuttleTracker.getNextShuttleForCampus` need to be audited
     - **Resolution:** Flagged by abdeljalilsennaoui; worth verifying before next release
     - **Priority:** Medium — potential display bug

  5. **Issue: Duplicated Guard + Minor Code Quality**
     - **Problem:** Inside the `onFailure` lambda in `drawRoute.kt`, the same stale-request guard (`if (requestGeneration != routeRequestGeneration) return@onFailure`) appears twice consecutively — a copy-paste leftover.
  Additionally: `val allLegs = legs + shuttleLegs` is assigned but never read; `ALL_SUGGESTIONS` is imported but unused in `UserLocationViewModel.kt`; `drawRoute` has grown to 8+ parameters; and a large commented-out block remains
  in `MapScreen.kt`.
     - **Discussion:**
       - ShadiiAM flagged all of these; none are blockers but together they add noise
     - **Resolution:** All noted for cleanup after merge
     - **Priority:** Low — code quality

  **Reviewers**:
  - abdeljalilsennaoui
  - ShadiiAM

  **Outcome**:
  **Approved and Merged** — Significant multi-front improvement. The `DepartureResult` sealed class, `SearchBarWithProfile<T>` refactor, and `FocusClearWrapper` are all clean, reusable additions. Three crash-risk items flagged for
  follow-up.

  ---

  #### PR #301: feat: Building Location Banner + AT-11/AT-13 Acceptance Tests
  **Link:** [https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/301](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/301)

  **Overview:**
  Adds a persistent banner at the bottom of the map displaying the full name of the building the user is currently inside (US-1.4). The GeoJSON overlay hit-testing is updated to return `buildingName` (e.g. `"Henry F. Hall
  Building"`) instead of just the building code (`"H"`). Also adds 7 AT-11 acceptance tests (select start and destination by tapping buildings), 6 AT-13 acceptance tests (use current location as start), and fixes the `AT26`/`AT28`
  course section value from `"UU"` to `"Q QC"`.

  **Key Issues Discussed**:
  1. **Issue: Location Permission Guard Too Strict**
     - **Problem:** `startLocationTracking` only starts updates when *both* FINE and COARSE permissions are granted. On Android, users can grant approximate-only (COARSE); in that case the condition is never satisfied and the
  building banner never updates.
     - **Discussion:**
       - Surfaced by the GitHub Copilot automated code review
       - Using `hasLocationPermission(context)` or accepting either permission, and adjusting accuracy based on which is granted, would be more robust
     - **Resolution:** Noted; fix recommended
     - **Priority:** Medium — functional gap for users who grant approximate location only

  2. **Issue: isDisplayed Compile-Time Risk**
     - **Problem:** The `isDisplayed` matcher used in acceptance tests may cause compile-time issues depending on the import path.
     - **Discussion:**
       - Arzulun flagged Copilot's suggestion and recommended reviewing the import before merge
     - **Resolution:** Approved with the note to review; not a blocker
     - **Priority:** Low — test stability

  3. **Issue: Banner as Future Navigation Entry Point**
     - **Problem:** The banner currently only displays the building name with no interaction.
     - **Discussion:**
       - hossamgasser noted it could be made tappable to navigate directly to the indoor map for that building in a future PR
     - **Resolution:** Not a blocker; enhancement noted for future work
     - **Priority:** N/A — future improvement

  **Reviewers**:
  - Arzulun
  - hossamgasser

  **Outcome**:
  **Approved and Merged** — Clean feature addition with solid acceptance test coverage across 4 ATs. Permission handling noted for follow-up.

  ---

  ## Code Review Metrics

  ### Release 3 Overview

  | Metric | Value |
  |--------|-------|
  | Total PRs merged | 39 |
  | PRs with code review | 39 |
  | Minimum approvals required | 2 |

  ### Participation — Release 3

  | Reviewer | Reviews Given |
  |----------|--------------|
  | hossamgasser | 32 |
  | abdeljalilsennaoui | 22 |
  | adamoug | 12 |
  | hossamaldin | 6 |
  | PenguKev | 6 |
  | ShadiiAM | 5 |
  | anhvimac | 5 |
  | SamuelVachon | 4 |
  | Tropometrie | 4 |
  | Ren-cc | 4 |
  | Arzulun | 2 |

  ### Quality Indicators — Release 3

  - Issues caught in review vs production: Several crash-risk issues (race conditions, unsafe casts, `lateinit` access, missing permission guards) identified during review before reaching production
  - Most common review themes: crash-path safety, test reliability (Thread.sleep vs idle waits), and dead code cleanup
  - Notable patterns: reviewers consistently structured feedback into "fix before next PR" and "nice to have" tiers, enabling authors to prioritize follow-up work

  ### Team Involvement

  All team members actively participated in code reviews across Release 3, with broad distribution across feature, infrastructure, and testing PRs. Reviews were substantive, consistently identifying crash-risk issues and actionable
  improvement suggestions.
---

## Code Review Metrics

### Participation

*To be tracked*

- Number of reviews per team member
- Average review response time
- Comments per review

### Quality Indicators

*To be tracked*

- Issues caught in review vs production
- Rework required after review
- Time spent in review process

### Team Involvement

All team members should actively participate in code reviews to:
- Share knowledge
- Maintain code quality
- Learn best practices
- Understand the codebase

---

## Code Review Best Practices

### For Authors

1. **Keep PRs Small**: Easier to review thoroughly
2. **Provide Context**: Clear description and linked issues
3. **Self-Review First**: Catch obvious issues before requesting review
4. **Respond Promptly**: Address feedback quickly
5. **Don't Take It Personally**: Reviews improve the code, not criticize you

### For Reviewers

1. **Be Constructive**: Focus on improvement, not criticism
2. **Explain Why**: Don't just point out issues, explain the reasoning
3. **Ask Questions**: Seek to understand before suggesting changes
4. **Praise Good Work**: Acknowledge well-written code
5. **Be Timely**: Review within 24 hours when possible

### Team Standards

1. **Use Consistent Style**: Follow Kotlin style guide
2. **Document Complex Logic**: Add comments for non-obvious code
3. **Write Tests**: Include tests with new features
4. **Update Documentation**: Keep docs in sync with code changes

---

## References

- [Google's Code Review Developer Guide](https://google.github.io/eng-practices/review/)
- [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [Android Code Review Guidelines](https://github.com/android/architecture-samples)

---

## All Pull Requests

[View All Pull Requests](https://github.com/ShadiiAM/SOEN390-Project-W26/pulls)

[View Merged Pull Requests](https://github.com/ShadiiAM/SOEN390-Project-W26/pulls?q=is%3Apr+is%3Amerged)