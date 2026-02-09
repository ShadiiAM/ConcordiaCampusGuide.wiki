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
360 Unit tests Total, with 92.8% Coverage for the overall project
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
Overall Coverage: 92.8 %

### Coverage Goals

- **Minimum Target**: 70% overall coverage
- **Goal Target**: 80%+ overall coverage
- **Critical Components**: 90%+ coverage (navigation, safety features)

---

 ## 6.3 Acceptance Testing                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  ### Acceptance Test Process                                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  For each user story implemented, an acceptance test was created as a GitHub issue labeled "acceptance-test". Each acceptance test:                                                                                                    
                                                                                                                                                                                                                                        
  - Clearly describes the acceptance criteria from the user story                                                                                                                                                                       
  - Provides step-by-step testing instructions                                                                                                                                                                                          
  - Includes expected results for each step                                                                                                                                                                                             
  - Is demonstrated to the product owner via automated Espresso UI tests                                                                                                                                                                
  - Receives sign-off or feedback from the product owner                                                                                                                                                                                
                                                                                                                                                                                                                                        
  All acceptance tests are automated Espresso UI tests located in: `app/src/androidTest/java/com/example/campusguide/`                                                                                                                  
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ### Product Owner Sign-Off                                                                                                                                                                                                            
                                                                                                                                                                                                                                        
  #### Release 1 - Sprint 2                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  | User Story | Status | Notes |                                                                                                                                                                                                       
  |------------|--------|-------|                                                                                                                                                                                                       
  | US-1.1: View SGW and Loyola Campus Maps | ⚠️ Partial Approval | Partial approval only |                                                                                                                                             
  | US-1.2: Render Campus Building Shapes | ✅ Accepted | Accepted by PO |                                                                                                                                                              
  | US-1.3: Switch Between SGW and Loyola | ✅ Accepted | Accepted by PO |                                                                                                                                                              
  | US-1.4: Show the Building the User is Currently Located In | ✅ Accepted | Accepted by PO |                                                                                                                                         
  | US-1.5: Show Building Information (Pop-up Details) | ⚠️ Partial Approval | Partial approval only |                                                                                                                                  
  | US-1.6: Main App Navigation | ⚠️ Partial Approval | Partial approval only |                                                                                                                                                         
  | US-1.7: Access Profile Menu from Search Bar | ⏸️ Not Reviewed | PO didn't look, no time |                                                                                                                                           
  | US-1.8: Accessible Bottom Search Button | ❌ Not Implemented | Not implemented in Sprint 2 |                                                                                                                                        
  | US-1.9: Map Navigation Controls | 📝 In Progress | Not merged, took notes of progress |                                                                                                                                             
  | US-1.10: Text Accessibility Features | ⚠️ Partial Approval | Partial approval only |                                                                                                                                                
                                                                                                                                                                                                                                        
  **Legend:**                                                                                                                                                                                                                           
  - ✅ **Accepted** - Fully accepted by Product Owner                                                                                                                                                                                   
  - ⚠️ **Partial Approval** - Accepted with minor reservations or pending improvements                                                                                                                                                  
  - ⏸️ **Not Reviewed** - Not reviewed by PO yet                                                                                                                                                                                        
  - ❌ **Not Implemented** - Feature not implemented in current sprint                                                                                                                                                                  
  - 📝 **In Progress** - Implementation in progress, not merged yet                                                                                                                                                                     
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ### Acceptance Test Links                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  #### Release 1 - Sprint 2                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  ##### US-1.1: View SGW and Loyola Campus Maps                                                                                                                                                                                         
                                                                                                                                                                                                                                        
  Links to [US-1.1 #11](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/11)                                                                                                                                                     
                                                                                                                                                                                                                                        
  ![View Campus Maps Test - Drag and drop us-1.1-view-campus-maps.gif here]                                                                                                                                                             
                                                                                                                                                                                                                                        
  **Test File:** `ViewCampusMapsUITest.kt`                                                                                                                                                                                              
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - App launches and displays map screen by default                                                                                                                                                                                     
  - SGW campus map loads and is visible                                                                                                                                                                                                 
  - Map is interactive (pan, zoom, rotate)                                                                                                                                                                                              
  - Google Maps renders correctly                                                                                                                                                                                                       
  - Campus buildings are visible on the map                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.2: Render Campus Building Shapes (Polygons)                                                                                                                                                                                
                                                                                                                                                                                                                                        
  Links to [US-1.2 #12](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/12)                                                                                                                                                     
                                                                                                                                                                                                                                        
  ![Building Polygons Test - Drag and drop us-1.2-building-polygons.gif here]                                                                                                                                                           
                                                                                                                                                                                                                                        
  **Test File:** `BuildingPolygonsUITest.kt`                                                                                                                                                                                            
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Campus buildings are rendered as colored polygons                                                                                                                                                                                   
  - Building polygons are distinct from city buildings                                                                                                                                                                                  
  - Polygons match actual building footprints                                                                                                                                                                                           
  - Building shapes are visible at appropriate zoom levels                                                                                                                                                                              
  - Polygons render for both SGW and Loyola campuses                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.3: Switch Between SGW and Loyola                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  Links to [US-1.3 #13](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/13)                                                                                                                                                     
                                                                                                                                                                                                                                        
  ![Campus Switching Test - Drag and drop us-1.3-campus-switching.gif here]                                                                                                                                                             
                                                                                                                                                                                                                                        
  **Test File:** `CampusSwitchingUITest.kt`                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Campus toggle switch is visible on map screen                                                                                                                                                                                       
  - User can switch from SGW to Loyola campus                                                                                                                                                                                           
  - User can switch from Loyola to SGW campus                                                                                                                                                                                           
  - Map overlays update correctly when switching campuses                                                                                                                                                                               
  - SGW buildings are hidden when viewing Loyola campus                                                                                                                                                                                 
  - Loyola buildings are hidden when viewing SGW campus                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.4: Show the Building the User is Currently Located In                                                                                                                                                                      
                                                                                                                                                                                                                                        
  Links to [US-1.4 #14](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/14)                                                                                                                                                     
                                                                                                                                                                                                                                        
  ![Current Building Location Test - Drag and drop us-1.4-current-building-location.gif here]                                                                                                                                           
                                                                                                                                                                                                                                        
  **Test File:** `CurrentBuildingLocationUITest.kt`                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - App displays map with location feature                                                                                                                                                                                              
  - User location marker appears on map                                                                                                                                                                                                 
  - Building is highlighted when user is inside building polygon                                                                                                                                                                        
  - No building highlighting when user is outside buildings                                                                                                                                                                             
  - Camera zooms to user location                                                                                                                                                                                                       
  - Building highlight updates when user moves between buildings                                                                                                                                                                        
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.5: Show Building Information (Pop-up Details)                                                                                                                                                                              
                                                                                                                                                                                                                                        
  Links to [US-1.5 #15](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/15) | [AT-7 #163](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/163)                                                                          
                                                                                                                                                                                                                                        
  ![Building Info Popup Test - Drag and drop us-1.5-building-info-popup.gif here]                                                                                                                                                       
                                                                                                                                                                                                                                        
  **Test File:** `BuildingInfoPopupUITest.kt`                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Building polygons are visible and tappable                                                                                                                                                                                          
  - Tapping a building shows popup with building name and code                                                                                                                                                                          
  - Popup can be dismissed (tap X or tap outside)                                                                                                                                                                                       
  - Tapping different buildings updates popup information                                                                                                                                                                               
  - Popup displays correctly over the map                                                                                                                                                                                               
                                                                                                                                                                                                                                        
  **Note:** This test requires manual tapping on building polygons during recording, as they are rendered on the map canvas and cannot be clicked programmatically by Espresso.                                                         
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.6: Implement Main App Navigation                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  Links to [US-1.6 #97](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/97)                                                                                                                                                     
                                                                                                                                                                                                                                        
  ![Main Navigation Test - Drag and drop us-1.6-main-navigation.gif here]                                                                                                                                                               
                                                                                                                                                                                                                                        
  **Test File:** `MainNavigationUITest.kt`                                                                                                                                                                                              
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Bottom navigation bar is visible on main screens                                                                                                                                                                                    
  - Map tab opens map screen                                                                                                                                                                                                            
  - Calendar tab opens calendar screen                                                                                                                                                                                                  
  - Profile tab opens profile screen                                                                                                                                                                                                    
  - Active tab is highlighted                                                                                                                                                                                                           
  - Navigation transitions are smooth                                                                                                                                                                                                   
  - Back button works correctly from each screen                                                                                                                                                                                        
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.7: Access Profile Menu from Search Bar                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  Links to [US-1.7 #102](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/102)                                                                                                                                                   
                                                                                                                                                                                                                                        
  ![Profile Menu Access Test - Drag and drop us-1.7-profile-menu-access.gif here]                                                                                                                                                       
                                                                                                                                                                                                                                        
  **Test File:** `ProfileMenuAccessUITest.kt`                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Account icon (A) is visible in top bar on map screen                                                                                                                                                                                
  - Tapping account icon opens user settings page                                                                                                                                                                                       
  - Settings page displays correctly                                                                                                                                                                                                    
  - User can access profile information                                                                                                                                                                                                 
  - User can access accessibility settings                                                                                                                                                                                              
  - Back button returns to map screen                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ##### US-1.10: Implement Text Accessibility Features                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  Links to [US-1.10 #145](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/145)                                                                                                                                                  
                                                                                                                                                                                                                                        
  ![Text Accessibility Test - Drag and drop us-1.10-text-accessibility.gif here]                                                                                                                                                        
                                                                                                                                                                                                                                        
  **Test File:** `TextAccessibilityUITest.kt`                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  **Verifies:**                                                                                                                                                                                                                         
  - Accessibility settings page is accessible from profile menu                                                                                                                                                                         
  - Font size can be adjusted with +/- buttons                                                                                                                                                                                          
  - Font size changes apply across all screens (Map, Directions, Calendar, POI)                                                                                                                                                         
  - Bold text can be toggled on/off                                                                                                                                                                                                     
  - Color filter options are available for colorblind modes (Protanopia, Deuteranopia, Tritanopia)                                                                                                                                      
  - Text colour modes can be cycled through                                                                                                                                                                                             
  - Settings persist across navigation and app sessions                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  **Note:** Bold toggle and color box require manual clicking during test recording as they don't have accessible identifiers for automated clicking.                                                                                   
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ### Running These Tests                                                                                                                                                                                                               
                                                                                                                                                                                                                                        
  All tests are automated Espresso UI tests that run on Android devices/emulators.                                                                                                                                                      
                                                                                                                                                                                                                                        
  #### Prerequisites                                                                                                                                                                                                                    
  - Android device or emulator running                                                                                                                                                                                                  
  - API level 24 or higher                                                                                                                                                                                                              
                                                                                                                                                                                                                                        
  #### Run All Acceptance Tests                                                                                                                                                                                                         
  ```bash                                                                                                                                                                                                                               
  ./gradlew connectedAndroidTest                                                                                                                                                                                                        
                                                                                                                                                                                                                                        
  Run Specific Test                                                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.campusguide.CampusSwitchingUITest                                                                                                       
                                                                                                                                                                                                                                        
  Test Location                                                                                                                                                                                                                         
                                                                                                                                                                                                                                        
  All acceptance tests are located in: app/src/androidTest/java/com/example/campusguide/                                                                                                                                                
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  Recording Instructions                                                                                                                                                                                                                
                                                                                                                                                                                                                                        
  To recreate these GIF recordings:                                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  1. Start Android Emulator (Pixel 9A or similar)                                                                                                                                                                                       
  2. Start screen recording: adb shell screenrecord /sdcard/test.mp4                                                                                                                                                                    
  3. Run the specific test: ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.campusguide.TestName                                                                                          
  4. Stop recording: Ctrl+C in the screenrecord terminal                                                                                                                                                                                
  5. Pull recording: adb pull /sdcard/test.mp4                                                                                                                                                                                          
  6. Convert to GIF using ffmpeg or online tool (ezgif.com)                                                                                                                                                                             
  7. Save as us-[story-number]-[feature-name].gif                                                                                                                                                                                       
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  Release 2 - Sprint 3                                                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  To be added                                                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  Release 2 - Sprint 4                                                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  To be added                                                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  **Instructions for uploading GIFs:**                                                                                                                                                                                                  
  1. Copy this entire markdown above                                                                                                                                                                                                    
  2. Go to your GitHub wiki and edit the page for Section 6.3                                                                                                                                                                           
  3. Paste this content                                                                                                                                                                                                                 
  4. Where it says "Drag and drop [filename].gif here", click at that location and either:                                                                                                                                              
     - Drag the GIF file from your `docs/acceptance-tests/gifs/` folder                                                                                                                                                                 
     - Or paste the GIF directly (Cmd+V on Mac, Ctrl+V on Windows)                                                                                                                                                                      
  5. GitHub will automatically upload and insert the proper markdown image syntax      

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