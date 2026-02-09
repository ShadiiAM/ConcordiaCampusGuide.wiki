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

*To be filled with the most extensive and in-depth code reviews*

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
   - **Resolution:** ✅ Approved - Nullable design appropriate for incomplete building data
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
   - **Resolution:** ✅ Approved - Related features appropriately combined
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
   - **Resolution:** ✅ Intentional behavior - highlights active building only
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
   - **Resolution:** ✅ **Critical Fix** - Moved parsing to `Dispatchers.IO`
   - **Priority:** Critical

2. **Issue: Performance on Startup**
   - **Problem:** Loading both campus overlays on startup doubles initialization time
   - **Discussion:** User only sees one campus at a time; preloading unused campus wastes resources; cold start performance critical for UX
   - **Resolution:** ✅ **Lazy Loading** - Only load active campus on startup
   - **Priority:** High

3. **Issue: Camera Animation Smoothness**
   - **Problem:** Campus switch needs smooth transition
   - **Discussion:** Jarring instant camera movement bad UX; animation duration selection (1.5s chosen); overlay visibility timing during transition
   - **Resolution:** ✅ Implemented 1.5s animated camera movement
   - **Priority:** Medium

4. **Issue: Test Suite Impact**
   - **Problem:** Removing Google Maps UI controls broke 5 existing tests
   - **Discussion:** Tests assumed UI controls present; need to stub `UiSettings` on mock `GoogleMap`; demonstrates importance of comprehensive test suite
   - **Resolution:** ✅ Fixed all 5 tests with proper mocking
   - **Priority:** High

5. **Issue: Multiple Issue Closure**
   - **Problem:** PR closes 5 issues (#13, #113, #114, #115, #116)
   - **Discussion:** Comprehensive feature implementation; related tasks appropriately bundled; well-documented in PR description
   - **Resolution:** ✅ Excellent issue tracking and closure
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
   - **Resolution:** ✅ **Excellent** - Created `TEST_SUMMARY.md` as single source of truth
   - **Priority:** N/A

3. **Issue: Edge Case Testing**
   - **Problem:** Production code often fails on edge cases
   - **Discussion:** Null inputs; invalid color strings; value clamping (min/max bounds); error handling paths
   - **Resolution:** ✅ Comprehensive edge case coverage added
   - **Priority:** High

4. **Issue: Mocking Strategy**
   - **Problem:** Complex components like `GoogleMap` difficult to test
   - **Discussion:** Need proper mocking framework usage; stub vs mock decisions; test isolation
   - **Resolution:** Proper mocking implemented in `MapsActivityTest`
   - **Priority:** N/A

5. **Issue: Theme Testing Complexity**
   - **Problem:** Material 3 theming has many branches (static/dynamic/dark/light)
   - **Discussion:** Need to test all theme combinations; nested themes (app theme within activity theme); color scheme validation
   - **Resolution:** ✅ Comprehensive theme test coverage
   - **Priority:** Medium

**Reviewers:** 
- hossamgasser
- abdeljalilsennaoui

**Outcome:** **Approved and Merged** - **Exemplary testing practices.** This PR establishes a strong quality foundation for the project. The creation of TEST_SUMMARY.md provides excellent documentation for current and future team members.

---

## Release 2

### Top 5 Pull Requests - Release 2

*To be filled with the most extensive and in-depth code reviews*

---

## Release 3

### Top 5 Pull Requests - Release 3

*To be filled with the most extensive and in-depth code reviews*

---

## Code Review Examples

### Example: Potential Concurrency Bug

```kotlin
// BEFORE: Incorrect usage
val map = ConcurrentHashMap<String, Int>()
if (!map.containsKey(key)) {
    map[key] = computeValue()  // Race condition!
}

// AFTER: Correct usage
val map = ConcurrentHashMap<String, Int>()
map.computeIfAbsent(key) { computeValue() }
```

**Issue**: The check-then-act pattern with `containsKey()` is not atomic, creating a race condition.

**Resolution**: Use `computeIfAbsent()` which is atomic.

---

### Example: Resource Leak

```kotlin
// BEFORE: Potential resource leak
val input = FileInputStream(file)
val data = input.readBytes()
input.close()  // Won't execute if readBytes() throws

// AFTER: Proper resource handling
FileInputStream(file).use { input ->
    val data = input.readBytes()
}
```

**Issue**: If an exception occurs, the file stream won't be closed.

**Resolution**: Use Kotlin's `use` function for automatic resource management.

---

### Example: Complex Function

```kotlin
// BEFORE: Too complex
fun processUserData(user: User): Result {
    // 100+ lines of nested logic
    // Multiple responsibilities
    // Hard to test
}

// AFTER: Refactored
fun processUserData(user: User): Result {
    val validated = validateUser(user)
    val normalized = normalizeData(validated)
    val enriched = enrichWithMetadata(normalized)
    return saveUser(enriched)
}
```

**Issue**: Function was too long and had multiple responsibilities.

**Resolution**: Split into smaller, focused functions following Single Responsibility Principle.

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