# 6. Testing Plan and Report

## 6.1 Unit Testing

### Testing Framework and Tools

The Campus Guide application will use the following tools for unit testing:

- **JUnit 5**: Primary unit testing framework
- **Mockito**: Mocking framework for isolating units under test
- **MockK**: Kotlin-specific mocking library
- **Truth**: Fluent assertion library by Google

### Units to Test

The following components will have comprehensive unit test coverage:

#### Testable Units

1. **Business Logic Components**
   - Navigation algorithms
   - Route calculation utilities
   - Schedule parsing logic
   - Location processing functions

2. **Data Models**
   - Model classes validation
   - Data transformations
   - Serialization/deserialization

3. **ViewModels**
   - State management
   - User interaction handling
   - Data flow logic

4. **Repository Layer**
   - Data access logic
   - Caching mechanisms
   - API response handling

5. **Utility Classes**
   - Helper functions
   - Extension functions
   - Custom algorithms

#### Components Not Suitable for Unit Tests

Some components cannot be effectively tested with unit tests:

1. **UI Components**: Require instrumented tests (Espresso)
2. **Android Framework Dependencies**: Require instrumented tests
3. **External API Calls**: Require integration tests
4. **Hardware Features**: Require device testing (GPS, sensors)

### Testing Strategy

- Target minimum 80% code coverage for testable units
- Write tests following AAA pattern (Arrange, Act, Assert)
- Use test-driven development (TDD) where applicable
- Mock external dependencies
- Keep tests fast and isolated

### Sprint Reports

#### Sprint 1
*No unit tests - planning sprint*

#### Sprint 2
360 Unit tests Total, with 90.3% Coverage for the overall project
---

## 6.2 Test Code Coverage

### Coverage Tools

- **JaCoCo**: Java/Kotlin code coverage library
- **CodeCov**: Online coverage reporting and tracking

### Coverage Metrics

The following coverage metrics will be tracked:

1. **Statement/Line Coverage**: Percentage of code lines executed
2. **Branch Coverage**: Percentage of decision branches tested
3. **Function/Method Coverage**: Percentage of functions called

### Coverage Reports

Coverage reports will be generated after each sprint and linked here.

#### Sprint 1
*No coverage report - planning sprint*

#### Sprint 2
Overall Coverage: 90.3 %

### Coverage Goals

- **Minimum Target**: 70% overall coverage
- **Goal Target**: 80%+ overall coverage
- **Critical Components**: 90%+ coverage (navigation, safety features)

---

## 6.3 Acceptance Testing

### Acceptance Test Process

For each user story implemented, an acceptance test will be created as a GitHub issue labeled "acceptance-test".

Each acceptance test will:
1. Clearly describe the acceptance criteria from the user story
2. Provide step-by-step testing instructions
3. Include expected results for each step
4. Be demonstrated to the product owner
5. Receive sign-off or feedback from the product owner

### Product Owner Sign-Off

The product owner will review acceptance tests and either:
- **Approve**: Add a comment with sign-off
- **Request Changes**: Add comments explaining concerns and suggesting improvements

### Acceptance Test Links

[All Acceptance Tests](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aacceptance-test)

#### Release 1 - Sprint 2
[Sprint 2 Acceptance Tests](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aacceptance-test+milestone%3A%22Sprint+2%22)

#### Release 2 - Sprint 3
[Sprint 3 Acceptance Tests](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aacceptance-test+milestone%3A%22Sprint+3%22)

#### Release 2 - Sprint 4
[Sprint 4 Acceptance Tests](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=label%3Aacceptance-test+milestone%3A%22Sprint+4%22)

---

## 6.4 System/End-to-End Tests

### E2E Testing Tools

The following tools will be used for end-to-end testing:

- **Espresso**: Android UI testing framework
- **UI Automator**: Cross-app UI testing
- **Appium** (if needed): Cross-platform mobile testing

### Test Scenarios

End-to-end tests will validate complete user workflows:

1. **Navigation Flow Tests**
   - Select start and destination
   - View route on map
   - Follow turn-by-turn directions

2. **Schedule Integration Tests**
   - Connect to calendar/API
   - Retrieve next class
   - Generate automatic directions

3. **Search and Discovery Tests**
   - Search for buildings
   - Filter points of interest
   - View location details

### Test Recordings

Each end-to-end test execution will be recorded as video or GIF and linked here.

#### Sprint 2 E2E Tests
*To be added*

#### Sprint 3 E2E Tests
*To be added*

---

## 6.5 Usability Testing

### 6.5.1 Metrics

The following usability metrics will be tracked:

1. **Task Completion Rate**: Percentage of users who complete tasks successfully
2. **Time on Task**: Average time to complete each task
3. **Error Rate**: Number of errors per task
4. **Satisfaction Score**: User satisfaction rating (1-5 scale)
5. **Navigation Efficiency**: Number of steps to reach goal

### 6.5.2 Tools

Usability testing tools under consideration:

- **Firebase Analytics**: User behavior tracking
- **Hotjar** or **FullStory**: Session recording and heatmaps
- **UserTesting.com**: Remote usability testing
- **Google Analytics**: User flow analysis

Tool selection will be based on:
- Cost and availability
- Privacy compliance
- Feature set
- Integration ease

### 6.5.3 User Group Characteristics

#### Test User Demographics

- **Age Range**: 18-30 (primary student demographic)
- **Gender**: Balanced representation
- **Technical Expertise**: Mix of tech-savvy and average users
- **Campus Familiarity**: Mix of new and experienced students
- **Accessibility Needs**: Include users with various accessibility requirements

#### Sample Size

- Minimum 10 users per round of testing
- Include representatives from each persona group

### 6.5.4 Test Results

*To be filled after usability testing sessions*

Results will include:
- Heatmaps showing interaction patterns
- Misclick analysis
- Task completion times
- User error reports
- Engagement metrics

### 6.5.5 Analysis and Actions

*To be filled with analysis of test results*

Analysis will identify:
- UI pain points
- Navigation issues
- Confusing elements
- Areas for improvement

#### UI Improvement Pull Requests

Links to pull requests implementing UI improvements based on usability testing:

*To be added in Release 3*

---

## Testing Best Practices

### General Principles

1. **Test Early and Often**: Integrate testing throughout development
2. **Automate Where Possible**: Use CI/CD for automated test execution
3. **Maintain Test Quality**: Keep tests readable and maintainable
4. **Track Coverage Trends**: Monitor coverage over time
5. **Test Real Scenarios**: Base tests on actual user workflows

### Continuous Integration

All tests will run automatically on:
- Every pull request
- Every commit to main branch
- Nightly builds

### Test Documentation

All test cases should be:
- Well-documented
- Self-explanatory
- Easy to maintain
- Linked to user stories