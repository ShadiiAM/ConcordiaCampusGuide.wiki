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
| TBD | TBD | TBD |

---

## Sprint 3

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| TBD | TBD | TBD |

---

## Sprint 4

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| TBD | TBD | TBD |

---

## Sprint 5

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| TBD | TBD | TBD |

---

## Sprint 6

### Refactoring Activities

*To be filled as refactoring occurs*

| Refactoring Type | Reason | Commit Link |
|-----------------|--------|-------------|
| TBD | TBD | TBD |

---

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

**Commit**: [To be added]

**Before**:
```kotlin
fun calculateRoute(start: Location, end: Location): Route {
    // Complex calculation spanning 100+ lines
    val distance = sqrt(pow(end.x - start.x, 2) + pow(end.y - start.y, 2))
    val bearing = atan2(end.y - start.y, end.x - start.x)
    // ... many more lines
}
```

**After**:
```kotlin
fun calculateRoute(start: Location, end: Location): Route {
    val distance = calculateDistance(start, end)
    val bearing = calculateBearing(start, end)
    val waypoints = generateWaypoints(start, end)
    return Route(distance, bearing, waypoints)
}

private fun calculateDistance(start: Location, end: Location): Double {
    return sqrt(pow(end.x - start.x, 2) + pow(end.y - start.y, 2))
}

private fun calculateBearing(start: Location, end: Location): Double {
    return atan2(end.y - start.y, end.x - start.x)
}
```

**Reason**: Original method was too long and complex. Extracted helper methods improve readability and testability.

---

### Example 2: Replace Conditional with Polymorphism

**Commit**: [To be added]

**Before**:
```kotlin
fun getTransportationSpeed(mode: String): Double {
    return when (mode) {
        "WALK" -> 5.0
        "DRIVE" -> 50.0
        "TRANSIT" -> 30.0
        else -> 0.0
    }
}
```

**After**:
```kotlin
interface TransportMode {
    val speed: Double
}

object Walking : TransportMode {
    override val speed = 5.0
}

object Driving : TransportMode {
    override val speed = 50.0
}

object Transit : TransportMode {
    override val speed = 30.0
}
```

**Reason**: Replaced type-checking with polymorphism for better extensibility and type safety.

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