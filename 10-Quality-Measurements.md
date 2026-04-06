# 10. Quality Measurements

## Overview

This page tracks code quality metrics throughout the project lifecycle. Metrics are recorded at the end of each sprint to monitor trends and improvements.

## Quality Metrics Tracked

The following metrics are measured using SonarQube/SonarCloud:

1. **Size**: Lines of code, number of files, number of classes
2. **Duplication**: Percentage of duplicated code
3. **Documentation**: Comment density, public API documentation
4. **Complexity**: Cyclomatic complexity, cognitive complexity
5. **Technical Debt**: Estimated time to fix all code smells
6. **Security Vulnerabilities**: Number and severity of security issues
7. **Code Convention Violations**: Style and convention issues

---

## Sprint Metrics

### Sprint 1

*No code - planning sprint*

---

### Sprint 2

#### Quality Metrics - Sprint 2

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Lines of Code | 2.9k | N/A | - |
| Code Duplication | 0% | <3% | PASS |
| Comment Density | 6.4% | >10% | FAIL |
| Cyclomatic Complexity | 3.5 avg | <10 avg | PASS |
| Technical Debt | 0.25% | <5% | PASS |
| Security Vulnerabilities | 0 | 0 | PASS |
| Code Smells | 53 (3h 38min effort) | <100 | PASS |
| Convention Violations | 43 | <50 | PASS |

#### Key Findings

1. **Comment Density is below target (6.4% vs >10%).** Most files lack KDoc on public APIs. UI composables (`AccessibleText.kt`, `ColorFilterOverlay.kt`, `NavigationBar.kt`, `MapScreen.kt`, `CalendarScreen.kt`) have almost zero documentation. The bulk of existing comments are concentrated in `MapsActivity.kt`, `GeoJsonOverlay.kt`, and `BuildingDetailsBottomSheet.kt`.
2. **8 functions exceed CC > 10 (very high complexity).** The worst offenders are `HoursLine()` (CC=18), `attachToMapAsync()` (CC=16), `BuildingDetailsBottomSheet()` (CC=12), `checkIfOpen()` (CC=12), and `executeSwitchCampus()` (CC=11). These are driven by deeply nested `when` branches, time-parsing logic, and multi-geometry JSON handling. However, the overall average of 3.5 is well within target.
3. **Convention violations are close to the threshold (43/50).** The most prevalent categories are magic numbers (12), `var` instead of `val` (6), `lateinit` misuse (5), and inconsistent formatting (5). Three wildcard imports and duplicate imports in `MapsActivity.kt` also contribute.
4. **Zero code duplication and zero security vulnerabilities** indicate solid structural hygiene and safe coding practices for the current sprint.
5. **Technical debt is very low (0.25%)**, with all 53 code smells estimated at only 3h 38min of remediation — well within manageable bounds.

#### Actions Taken or Planned

- **[Planned] Increase comment density to meet >10% target.** Add KDoc comments to all public classes, functions, and composables — prioritizing undocumented files: `AccessibleText.kt`, `ColorFilterOverlay.kt`, `NavigationBar.kt`, `MapScreen.kt`, `CalendarScreen.kt`, and `CampusToggle.kt`.
- **[Planned] Refactor high-complexity functions.** Extract time-parsing logic from `HoursLine()` and `checkIfOpen()` into utility functions. Break `attachToMapAsync()` into per-geometry-type handlers. Reduce duplicated `when(campus)` branches in `executeSwitchCampus()` with a campus-dispatch helper.
- **[Planned] Address convention violations.** Replace wildcard imports with explicit imports. Remove duplicate imports in `MapsActivity.kt`. Change `var` to `val` in `CalendarScreen.kt`. Extract magic numbers (request code `200`, coordinate literals, DP bounds) into named constants. Resolve `TODO` comments or convert to tracked issues.
- **[Ongoing] Maintain zero duplication, zero security vulnerabilities, and low technical debt** through continued code review practices.

---

### Sprint 3 and 4

#### Quality Metrics - Sprint 4

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Lines of Code | 5493 | N/A | - |
| Code Duplication | 0% | <3% | PASS |
| Comment Density | 6.2% | >10% | FAIL |
| Cyclomatic Complexity | 3.52 avg | <10 avg | PASS |
| Technical Debt | 0.5% | <5% | PASS |
| Security Vulnerabilities | 0 | 0 | PASS |
| Code Smells | 48 | <100 | PASS |
| Convention Violations | 41 | <50 | PASS |

#### Key Findings

1. **Comment Density is below target (6.4% vs >10%).** Most files have little to no comments. UI composables (`AccessibleText.kt`, `ColorFilterOverlay.kt`, `NavigationBar.kt`, `MapScreen.kt`, `CalendarScreen.kt`) have almost zero documentation.
2. **14 functions exceed Cognitive Complexity > 10 (very high complexity).** The worst offenders are `ConcordiaCampusGuideApp` (CC=33), `BuildingDetailsBottomSheet()` (CC=58), `CompactHoursDisplay(hours: String)` (CC=44), `HoursLine(line: String, currentTime: CurrentTime)` (CC=35), and `BuildingAutocompleteField()` (CC=20). These are mainly driven by a high ammount of nesting. Functions extraction would be needed. However, the overall average of 3.52 is well within target.
3. **Zero code duplication and zero security vulnerabilities** indicate solid structural hygiene and safe coding practices for the current sprint.
4. **Technical debt is very low (0.5%)**, with all code smells estimated at only a day of remediation.

#### Actions Taken or Planned

- **[Planned] Increase comment density to meet >10% target.** Add comments to all public classes, functions, and composables — prioritizing UI composables: `AccessibleText.kt`, `ColorFilterOverlay.kt`, `NavigationBar.kt`, `MapScreen.kt`, `CalendarScreen.kt`.
- **[Planned] Refactor high-complexity functions.** This can be done trough function extraction in most cases.
- **[Ongoing]** Newly implemented feature have higher comment density. The "Directions" folder being a good exemple of it. 
- **[Ongoing] Maintain zero duplication, zero security vulnerabilities, and low technical debt** through continued code review practices.
- **[Ongoing]** Fixing code violations. Specifically replace wildcard imports with explicit imports. Remove duplicate imports in `MapsScreen.kt` during refactor pull request: https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/175. Change `var` to `val`. 

---

---

### Sprint 5

#### Quality Metrics - Sprint 5

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Lines of Code | 8.8k | N/A | - |
| Code Duplication | 0% | <3% | PASS |
| Comment Density | 7.3 | >10% | FAIL |
| Cyclomatic Complexity | 4 | <10 avg | PASS|
| Technical Debt | 0.6 | <5% | PASS |
| Security Vulnerabilities | 0 | 0 | PASS |
| Code Smells | 91 | <100 | PASS |
| Convention Violations | TBD | <50 | TBD |

#### Actions Taken
[Planned] We need to create more comments to increase the comment density.

---

### Sprint 6

#### Quality Metrics - Sprint 6

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Lines of Code | 12k | N/A | - |
| Code Duplication | 0 | <3% | PASS |
| Comment Density | 7.1% | >10% | FAIL |
| Cyclomatic Complexity | 4.4 | <10 avg | Pass|
| Technical Debt | 0.3% | <5% | PASS |
| Security Vulnerabilities | 0 | 0 | PASS|
| Code Smells | 52 | <100 | PASS |
| Convention Violations | 22 | <50 | PASS|

#### Key Findings
1. **Comment density remains low.** Most files still have minimal or no comments at all.
2. **Various issues with SonarQube**. SonarQube seems to have many issues in the metrics, while going through the 122 issues, 70 of them where either duplicates where one issue would repeat each time the file was created, causing an unnatural bloating of data, or some issues were completely deprecated, such as the issues marked under screens/MapScreen.kt which are all irrelevant as the file was modified and then moved to screens/map/MapScreen.kt (which created no issues of its own). The number issues shown in the analytics screen also differs from the number in the measures menu (122 and 22 respectively), so we have decided to stick with the number 52 that was manually counted from the 122 issues after removing the 70 duplicated or deprecated entries.
3. **High Complexity** Despite the small refactors done in PR #302, some functions such as ConcordiaCampusGuideApp() and MapScreen() still have high complexities due to their sizes. However refactoring these functions that are central to the application at this stage would cause a large regression risk, so we have decided to leave them as is and focused on lower risk fixes.

#### Actions Taken
* [TAKEN] [PR #302](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/302) refactored MainActivity.kt by extracting the logic in ConcordiaCampusGuideApp() into more manageable helper functions (nextDirectionsEditMode(), indoorSearchFieldLabel(),indoorSearchFieldPlaceholder(), applyIndoorSuggestionSelection() and handleCalendarDirectionsRequest())

---

## Metric Definitions

### Size Metrics

- **Lines of Code (LOC)**: Total lines of code (excluding blank lines and comments)
- **Number of Files**: Total source files in the project
- **Number of Classes**: Total classes and interfaces

### Duplication

- **Duplication Percentage**: Percentage of code that is duplicated
- **Duplicated Blocks**: Number of code blocks that appear more than once
- **Target**: Less than 3% duplication

### Documentation

- **Comment Density**: Ratio of comment lines to code lines
- **Public API Documentation**: Percentage of public APIs with documentation
- **Target**: Greater than 10% comment density

### Complexity

- **Cyclomatic Complexity**: Number of independent paths through code
  - 1-10: Simple, low risk
  - 11-20: More complex, moderate risk
  - 21-50: Complex, high risk
  - 50+: Very complex, very high risk
- **Cognitive Complexity**: Measure of how difficult code is to understand
- **Target**: Average complexity less than 10

### Technical Debt

- **Technical Debt Ratio**: Cost to fix issues vs development cost
- **Code Smells**: Maintainability issues
- **Target**: Less than 5% debt ratio

### Security Vulnerabilities

- **Blocker**: Must be fixed immediately
- **Critical**: Should be fixed quickly
- **Major**: Should be reviewed
- **Minor**: Low priority
- **Target**: Zero blocker and critical vulnerabilities

### Code Convention Violations

- **Violations**: Deviations from coding standards
- **Categories**: Naming, formatting, best practices
- **Target**: Minimize violations through automated formatting

---

## Quality Improvement Actions

### Technical Debt Resolution

*Links to commits and PRs addressing technical debt*

| Sprint | Issue | Resolution | Commit/PR |
|--------|-------|------------|-----------|
| TBD | TBD | TBD | TBD |

---

### Security Vulnerabilities Fixed

*Links to commits and PRs addressing security issues*

| Sprint | Vulnerability | Severity | Resolution | Commit/PR |
|--------|--------------|----------|------------|-----------|
| TBD | TBD | TBD | TBD | TBD |

---

### Code Convention Fixes

*Links to commits and PRs fixing convention violations*

| Sprint | Violation Type | Count | Resolution | Commit/PR |
|--------|----------------|-------|------------|-----------|
| TBD | TBD | TBD | TBD | TBD |

---

### Refactoring for Quality

See [Refactoring Report](9-Refactoring-Report) for refactoring activities that improved:
- Complexity reduction
- Duplication elimination
- Code organization
- Maintainability

---

## Quality Trends

### Complexity Trend Chart

*Chart showing average complexity over sprints - to be added*

### Duplication Trend Chart

*Chart showing duplication percentage over sprints - to be added*

### Technical Debt Trend Chart

*Chart showing technical debt ratio over sprints - to be added*

### Security Vulnerabilities Trend Chart

*Chart showing number of vulnerabilities over sprints - to be added*

---

## Tools and Integration

### SonarQube/SonarCloud

- **Dashboard**: [Link to SonarCloud dashboard - TBD]
- **Integration**: Runs automatically on pull requests
- **Quality Gate**: Must pass before merge

### Additional Tools

- **Detekt**: Kotlin static analysis
- **ktlint**: Kotlin code style checker
- **Android Lint**: Android-specific code analysis
- **JaCoCo**: Code coverage tool

### CI/CD Integration

Quality checks run automatically:
- On every pull request
- On commits to main branch
- Nightly quality reports

---

## Quality Goals

### Short-term Goals (Sprint-by-Sprint)

- Maintain zero blocker/critical security vulnerabilities
- Keep technical debt ratio below 5%
- Reduce code duplication to under 3%
- Maintain average complexity below 10

### Long-term Goals (Project-wide)

- Achieve 80%+ test coverage
- Maintain A rating on SonarCloud
- Zero high-severity security issues
- Consistent code style across codebase
- Well-documented public APIs

---

## Quality Standards

### Definition of Done

Code is considered "done" when:
- All tests pass
- Code coverage meets targets
- No new critical issues introduced
- Code review approved
- Quality gate passed
- Documentation updated

### Merge Requirements

Pull requests must meet:
- Zero blocker/critical issues
- Test coverage not decreased
- All code review comments addressed
- CI/CD pipeline green

---

## References

- [SonarQube Documentation](https://docs.sonarqube.org/)
- [Clean Code Principles](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)