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

#### PR #1: [Title]

**Link**: [PR URL]

**Overview**:
*Brief description of the changes and issues discussed*

**Key Issues Discussed**:
1. *Issue 1 and resolution*
2. *Issue 2 and resolution*
3. *Issue 3 and resolution*

**Reviewers**:
*List of reviewers involved*

**Outcome**:
*How issues were resolved*

---

#### PR #2: [Title]

*To be filled*

---

#### PR #3: [Title]

*To be filled*

---

#### PR #4: [Title]

*To be filled*

---

#### PR #5: [Title]

*To be filled*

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