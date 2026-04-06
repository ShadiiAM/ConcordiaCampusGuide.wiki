# 9. Refactoring Report

## Overview

This page tracks all refactoring activities throughout the project. Each refactoring is documented with the type, reason, and link to the specific code changes.

## Refactoring Best Practices

### When to Refactor

- Code is difficult to understand
- Duplicated code exists
- Functions are too long or complex
- Classes have too many responsibilities
- Code violates SOLID principles
- Tests are hard to write

### Refactoring Guidelines

1. **Keep Changes Small**: One refactoring type at a time
2. **Run Tests**: Ensure tests pass before and after
3. **Commit Separately**: Tag commits with `[Refactoring]` prefix
4. **Document Reasoning**: Explain why the refactoring was needed
5. **Link to Specific Lines**: Commit links should point to exact changes

### Commit Message Format

```
[Refactoring] Extract Method - simplify navigation logic

Extracted complex route calculation logic into separate method
for improved readability and testability.
```

---

## Sprint 1

*No refactoring - planning sprint*

---

## Sprint 2

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| Extract Method| increase maintainability and reduce duplicate code| [NavBar is now a component](https://github.com/ShadiiAM/ConcordiaCampusGuide/commit/df013e3b5cb3f0e8eb185cc7626a255557378bc0)|

---

## Sprint 3

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| Activity to Compose Migration | Move all `MapsActivity` functionality into `MapScreen` to standardize compose | [Moved over functionality from MapsActivity to MapScreen](https://github.com/ShadiiAM/ConcordiaCampusGuide/commit/0ab0dec116d2b19a944e335845b90bee72843ee9) |

---

## Sprint 4

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| Extract Method | Removes a cross-campus toggle and allows the app to handle the scenario automatically | [feat: Add cross-campus routing between SGW and Loyola (US-2.5)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/197) |
| Add Parameter | Added `travelMode` to `RouteRequest` to get the transit details | [Transportation mode selection for directions (US-2.6)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/196) |
| Extract Method | Extracted the `directionIconFor()` private function to map navigation instruction strings to direction arrow icons, removing inlie conditional logic from the composable | [feat: directions display (US-2.7)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/199) |
| Move Method | Moved the `showStepDetails` state into `DirectionsTopBar` so the step panel visibility is scoped locally not by `MapScreen` | [feat: directions display (US-2.7)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/199) |
| Extract Class | Extracted shuttle domain logic (`campusStops`, `isOperational()`, `getShuttleStops()`) out of `MapScreen` into `ShuttleTracker` | [feat: Add shuttle stop markers on the map (US-3.1)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/198) |
| Introduce Parameter Object | Grouped `(id, name, campus, latLng, description)` into a single `ShuttleStop` data class to reduce method signatures across `ShuttleTracker`, `ShuttleMarkerFactory`, and `MapScreen` | [feat: Add shuttle stop markers on the map (US-3.1)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/198) |
| Extract Class | Extracted `ShuttleSchedule` as a single entry point for all schedule queries so callers never need to know which list to pick (Mon–Thu vs Friday, SGW vs Loyola) | [feat: Add shuttle schedule and next departure info (US-3.2)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/203) |
| Introduce Parameter Object | Wrapped raw `(hour, minute)` pair into an immutable `DepartureTime` data class with `localTime` and `toString()`, eliminating type-unsafe int pairs | [feat: Add shuttle schedule and next departure info (US-3.2)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/203) |
| Seam for Testing | Made `now` parameter injectable in `nextDeparture(campus, now)` so unit tests are time-independent and isn't mocking a system clock | [feat: Add shuttle schedule and next departure info (US-3.2)](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/203) |

---

 ## Sprint 5                                                                                                                                                                                                                           
   
  ### Refactoring Activities                                                                                                                                                                                                            
                                                  
  | Refactoring Type | Reason | Commit Link |                                                                                                                                                                                           
  |-----------------|--------|-------------|
  | Substitute Algorithm | Replaced `ActivityScenarioRule` with `createAndroidComposeRule` to align test setup with Compose | [PR #216](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/216) |                                    
  | Extract Class | Isolated `NearestShuttleStopFinder` (Haversine distance, `find()`, `formatDistance()`) out of `MapScreen` into its own utility object | [PR #218](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/218) |      
  | Substitute Algorithm | Replaced the existing building suggestion filter with a relevance-based scoring algorithm that ranks results by match quality | [PR #222](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/222) |       
  | Substitute Algorithm | Reworked `buildingSuggestions` filtering logic to improve result accuracy alongside directions modal changes | [PR #224](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/224) |                        
  | Extract Class | Extracted shuttle state and logic from `MainActivity` into a new `ShuttleViewModel`, following the same pattern as `ControlsViewModel` | [PR #231](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/231) |     
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ## Sprint 6                                     
                                         
  ### Refactoring Activities                                                                                                                                                                                                            
   
  | Refactoring Type | Reason | Commit Link |                                                                                                                                                                                           
  |-----------------|--------|-------------|      
  | Extract Superclass | Created `TopSearchSuggestion` sealed class to unify building and indoor room search results under a common type hierarchy | [PR #247](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/247) |
  | Add Parameter | Expanded `DirectionsTopBar` with parameters for editable start/destination, configurable button labels, and enablement flags for indoor flows | [PR #247](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/247)|                                                                                                                                                                                                                                    
  | Replace Type Code with State/Strategy | Replaced nullable `DepartureTime?` with a `DepartureResult` sealed class (`Soon`, `TooFarAway`, `NoMoreToday`) for explicit exhaustive handling | [PR #263](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263) |                                                                                                                                                                    
  | Parameterize Method | Made `SearchBar` generic (`SearchBarWithProfile<T>`) to handle different suggestion types without duplicate implementations | [PR #263](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263) |
  | Extract Class | Created `FocusClearWrapper` composable to centralize the focus-clearing-on-outside-tap pattern previously handled inline across screens | [PR #263](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263) |    
  | Move Class | Reorganized map-related files from `ui/screens/` into `ui/screens/map/` package to improve package cohesion | [PR #263](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/263) |                                   
  | Extract Method | Extracted `poiDisplayName()` and `poiInferredDescription()` from inline composable logic into `PoiUtils.kt` for independent testability | [PR #285](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/285) |   
  | Extract Class | Extracted POI browsing from `MainActivity` into a dedicated `POIScreen` composable with its own filter state management | [PR #288](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/288) |                    
  | Move Method | Moved `isLoadingRoute` flag management and directions cancel logic to correct lifecycle points in `MapScreen` and `POIScreen` | [PR #294](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/294) |                
  | Add Parameter | Added `onBuildingDetected: (String?) -> Unit` callback to `startLocationTracking` to propagate detected building name to the UI | [PR #301](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/301) |       
| Extract Method | Extracted `nextDirectionsEditMode(), `indoorSearchFieldLabel()`,`indoorSearchFieldPlaceholder()`, `applyIndoorSuggestionSelection()` and `handleCalendarDirectionsRequest()` from inline ConcordiaCampusGuideApp() function in MainActivity.kts as methods to be called| [PR #302](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/302) |

## Common Refactoring Types

### Method-Level Refactorings

#### Extract Method
Breaking down long methods into smaller, focused methods.

**Example**:
```kotlin
// Before
fun processOrder(order: Order) {
    // 50 lines of validation
    // 30 lines of price calculation
    // 20 lines of inventory update
}

// After
fun processOrder(order: Order) {
    validateOrder(order)
    calculatePrice(order)
    updateInventory(order)
}
```

#### Inline Method
Removing unnecessary method indirection.

#### Rename Method
Improving method names for clarity.

#### Extract Variable
Simplifying complex expressions by introducing named variables.

#### Inline Variable
Removing unnecessary variables.

---

### Class-Level Refactorings

#### Extract Class
Splitting classes with too many responsibilities.

**Example**:
```kotlin
// Before: God class with too many responsibilities
class UserManager {
    fun validateUser() { }
    fun saveUser() { }
    fun sendEmail() { }
    fun generateReport() { }
}

// After: Separate concerns
class UserValidator { fun validate() { } }
class UserRepository { fun save() { } }
class EmailService { fun send() { } }
class ReportGenerator { fun generate() { } }
```

#### Move Method
Moving methods to more appropriate classes.

#### Extract Interface
Creating interfaces from concrete implementations.

#### Extract Superclass
Creating parent classes for shared functionality.

---

### Data-Level Refactorings

#### Encapsulate Field
Replacing public fields with getters/setters.

#### Replace Magic Number with Constant
Replacing hardcoded values with named constants.

**Example**:
```kotlin
// Before
if (user.age >= 18) { }

// After
const val MINIMUM_AGE = 18
if (user.age >= MINIMUM_AGE) { }
```

---

### Organizational Refactorings

#### Move Class
Relocating classes to more appropriate packages.

#### Rename Package
Improving package naming structure.

#### Extract Module
Separating functionality into distinct modules.

---

## Refactoring Tools

### IDE Support

Android Studio provides built-in refactoring tools:
- Rename (Shift + F6)
- Extract Method (Ctrl/Cmd + Alt + M)
- Extract Variable (Ctrl/Cmd + Alt + V)
- Inline (Ctrl/Cmd + Alt + N)
- Change Signature (Ctrl/Cmd + F6)

### Automated Refactoring

- **Detekt**: Kotlin static analysis with auto-fix
- **ktlint**: Kotlin linter with formatting
- **Android Lint**: Android-specific code analysis

---

## Refactoring Examples

### Example 1: Extract Method

**Commit**:  [NavBar is now a component](https://github.com/ShadiiAM/ConcordiaCampusGuide/commit/df013e3b5cb3f0e8eb185cc7626a255557378bc0)

**Before**:

<img width="560" height="777" alt="image" src="https://github.com/user-attachments/assets/86e65166-9bb9-4aa4-bc5c-5fa1ed22bce1" />

**After**:

<img width="535" height="331" alt="image" src="https://github.com/user-attachments/assets/88c0330b-82b5-4f2d-804a-a462868c5721" />


**Reason**: NavBar is a reusable component across screens. This refactoring makes it easy to maintain and provide updates to all screens without rewriting multiple pages. Additionally, the code is not duplicated across different pages for each instance now.

---

### Example 1: Code that doesn't need refactoring even if it matches some types

<img width="701" height="825" alt="image" src="https://github.com/user-attachments/assets/4a230d5b-ca3a-4d30-9ce9-4db0fde13de6" />


**Reason**: Although this code contains conditional logic, it is short, stable, and easily readable. Applying _Replace Conditional with Polymorphism_ would increase abstraction without improving maintainability or extensibility. This is why the original structure was kept.

---

## Refactoring Metrics

### Tracking Improvement

*To be filled with metrics over time*

Metrics to track:
- Number of refactorings per sprint
- Complexity reduction (cyclomatic complexity)
- Code duplication reduction
- Method length improvements
- Class cohesion improvements

---

## References

### Refactoring Catalogs

- [Refactoring.com Catalog](https://refactoring.com/catalog/)
- [Refactoring Guru](https://refactoring.guru/refactoring/catalog)
- [Martin Fowler's Refactoring Book](https://martinfowler.com/books/refactoring.html)

### Kotlin-Specific

- [Kotlin Idioms](https://kotlinlang.org/docs/idioms.html)
- [Effective Kotlin](https://kt.academy/book/effectivekotlin)

---

## All Refactoring Commits

[View Commits Tagged with [Refactoring]](https://github.com/ShadiiAM/SOEN390-Project-W26/commits/main?search=%5BRefactoring%5D)