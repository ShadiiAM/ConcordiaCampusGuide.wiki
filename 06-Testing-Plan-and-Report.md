# 6. Testing Plan and Report

## 6.1 Unit Testing

### Testing Framework and Tools

The Campus Guide application will use the following tools for unit testing:

  - **JUnit 4** (4.13.2): Primary unit testing framework                                                                                                                                                                                
  - **Mockito** (5.21.0): Mocking framework for isolating units under test, including mockito-kotlin for Kotlin support                                                                                                                                                                                                                     
  - **AndroidX Test Core**: Android testing utilities and test runners    

### Units to Test

The following components will have comprehensive unit test coverage:

 ### What Is Covered

  **Unit test files (JVM):**

  | Test File | What It Covers |
  |-----------|---------------|
  | `ShuttleTrackerTest` | Shuttle business logic, graceful failure |
  | `StaticShuttleDataSourceTest` | Strategy implementation, stop data |
  | `ShuttleStopTest` | ShuttleStop data class properties |
  | `ShuttleScheduleTest` | Timetable logic, next departure |
  | `CrossCampusUtilsTest` | Cross-campus detection, error messages, route formatting |
  | `DirectionsUiStateTest` | Sealed class state transitions |
  | `RouteModelsTest` / `RouteRequestTest` | Data model correctness |
  | `RoutesRepositoryTest` | Repository contract |
  | `TravelModeTest` | Travel mode enum |
  | `GeoJsonParserTest` | GeoJSON parsing |
  | `GeoJsonColorUtilsTest` | Color parsing and opacity |
  | `GeoJsonStyleMapperTest` / `GeoJsonStyleTest` | Style strategy |
  | `GeoJsonOverlayTest` | Overlay logic |
  | `MarkerIconFactoryTest` | Factory marker creation |
  | `BuildingLocatorTest` | Point-in-polygon logic |
  | `BuildingInfoTest` | Building data model |
  | `BuildingSearchServiceTest` | Search logic |
  | `AccessibilityStateTest` | Accessibility state callbacks |
  | `AccessibilityPreferencesTest` | DataStore preferences |
  | `CampusPreferencesTest` | SharedPreferences persistence |
  | `CampusToggleTest` | Campus toggle logic |
  | `PoiUtilsTest` | `poiDisplayName` and `poiInferredDescription` branch coverage (all POI label types) |
  | `CalendarViewModelTest` | Next-class scheduling logic, 7-day scan, `jumpToNextClass()` |
  | `CourseScheduleTest` | API response parsing, building code + room mapping |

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

  These packages are excluded from coverage metrics in SonarCloud:

  | Excluded Area | Reason |
  |--------------|--------|
  | `ui/screens/` (MapScreen, CalendarScreen, etc.) | Compose screens require Android runtime — not testable on JVM |
  | `ui/components/` (DirectionsTopBar, CampusToggle UI, etc.) | Same — Compose UI layer |
  | `ui/map/` (GeoJsonOverlay, ShuttleMarkerFactory) | Canvas/Paint/Android Context required — no JVM equivalent |
  | `ui/accessibility/` | Compose accessibility overlays |
  | `ui/theme/` | Theme definitions, no logic |
  | `MainActivity.kt` | UI entry point with Compose setContent |

  These areas are covered instead by E2E instrumented tests running on a real device.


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

#### Sprint 3
  86 Unit tests Total

#### Sprint 4
  183 Unit tests Total

#### Sprint 5
9 unit tests added (`PoiUtilsTest`) — total: 591

#### Sprint 6
175 unit tests added (`CalendarViewModelTest`, `CourseScheduleTest`, and others) — total: 766
---

## 6.2 Test Code Coverage

### Coverage Tools

 - **JaCoCo**: Java/Kotlin code coverage library for generating coverage reports (XML and HTML formats)                                                                                                                                
 - **SonarQube** (7.2.2.6593): Code quality and coverage tracking platform    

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

<img width="1561" height="859" alt="Screenshot 2026-02-08 at 9 35 44 PM" src="https://github.com/user-attachments/assets/122d756a-a25b-4ace-9738-3de946209e6a" />

#### Sprint 3
Overall Coverage: 89.6 %

<img width="856" height="609" alt="Screenshot 2026-03-08 at 8 29 06 PM" src="https://github.com/user-attachments/assets/0c2b46d3-a16a-4c90-9fe7-52fab60ce2a3" />

#### Sprint 4
Overall Coverage: 87.8 %

<img width="856" height="609" alt="Screenshot 2026-03-08 at 8 30 09 PM" src="https://github.com/user-attachments/assets/564fb2d0-4bdb-4caf-a490-a97dd0e9b7ef" />

#### Sprint 5
Overall coverage: 82.6%

<img width="1985" height="1022" alt="image" src="https://github.com/user-attachments/assets/641e1c1a-3de3-4b56-9ca8-103c7259ca6d" />

#### Sprint 6
Overall coverage: 89.0%

<img width="1992" height="1042" alt="image" src="https://github.com/user-attachments/assets/c71de2c1-c281-4315-85ad-3350f15865f5" />


### Coverage Goals

SonarQube enforces 80% minimum on new code. UI layers (screens, components, map rendering) are excluded from coverage. They require Android runtime and are covered by E2E instrumented tests instead.

---

 ## 6.3 Acceptance Testing                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  ### Acceptance Test Process                                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  For each user story implemented, an acceptance test was created as a GitHub issue labeled "acceptance-test". Each acceptance test:                                                                                                    
                                                                                                                                                                                                                                        
  - Clearly describes the acceptance criteria from the user story                                                                                                                                                                       
  - Provides step-by-step testing instructions                                                                                                                                                                                          
  - Is demonstrated to the product owner                                                                                                                                                                                                
  - Receives sign-off or feedback from the product owner via GitHub comments                                                                                                                                                            
                                                                                                                                                                                                                                        
  When demoing a feature to the product owner, we go through the acceptance criteria step by step. If the product owner is satisfied, they sign-off by adding a comment to the issue. If not satisfied, they add comments explaining    
  concerns and suggesting changes.                                                                                                                                                                                                      
                                                                                                                                                                                                                                        
  ### Product Owner Sign-Off                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
   #### Release 1 - Sprint 2 (Updated)                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  | User Story | Status | Notes |                                                                                                                                                                                                       
  |------------|--------|-------|                                                                                                                                                                                                       
  | US-1.1: View SGW and Loyola Campus Maps | ✅ Accepted | Initially partial — accepted March 8 after accessibility demo |                                                                                                              
  | US-1.2: Render Campus Building Shapes | ✅ Accepted | Accepted by PO |                                                                                                                                                               
  | US-1.3: Switch Between SGW and Loyola | ✅ Accepted | Accepted by PO |                                                                                                                                                               
  | US-1.4: Show the Building the User is Currently Located In | ✅ Accepted | Accepted by PO |                                                                                                                                          
  | US-1.5: Show Building Information (Pop-up Details) | ✅ Accepted | Initially partial — accepted March 8 after screen reader demo |                                                                                                   
  | US-1.6: Main App Navigation | ✅ Accepted | Initially partial — accepted March 8 after accessibility confirmed |
  | US-1.7: Access Profile Menu from Search Bar | ✅ Accepted | Initially partial — accepted March 8 after screen reader feature added |
  | US-1.8: Accessible Bottom Search Button | ✅ Accepted | Accepted Feb 22 |
  | US-1.9: Map Navigation Controls | ✅ Accepted | Accepted Feb 22 |
  | US-1.10: Text Accessibility Features | ✅ Accepted | Initially partial acceptance due to undemonstrated colorblind cycle and persistence - Fully accepted by March 23 |                                                                                                                                              
 
#### Release 2 - Sprint 3 & 4

  | User Story | Status | Notes |
  |------------|--------|-------|
  | US-2.2: Building Autocomplete for Search and Routing | ✅ Accepted | Accepted by PO March 8 |
  | US-2.5: Cross-Campus Routing SGW ↔ Loyola | ✅ Accepted | Accepted by PO March 8 |
  | US-2.6: Transportation Mode Selection for Directions | ✅ Accepted | Accepted by PO March 8 |
  | US-2.7: Step-by-Step Direction Instructions | ✅ Accepted | Accepted by PO March 8 |
  | US-3.1: View Shuttle Stops on the Map | ✅ Accepted | Accepted by PO March 8 |
  | US-3.2: View Shuttle Schedule Information | ✅ Accepted | Accepted by PO March 9 |             

#### Release 3 - Sprint 5 & 6

  | User Story | Status | Notes |
  |------------|--------|-------|
  | US-2.1: Select start and destination by tapping buildings on the map | ✅ Accepted | Accepted by PO April 5th |
  | US-2.3: Use my current location/current building as the start location  | ✅ Accepted | Accepted by PO April 5th |
  | US-2.4: Display route directions on the map using Google Directions | ✅ Accepted | Accepted by PO April 5th |
  | | |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  | US-3.3: Nearest Shuttle Stop | ✅ Accepted | Accepted by PO April 5th |
  | US-3.4: Get directions to a shuttle stop | ✅ Accepted | Accepted by PO April 5th |
  | US-3.5: Plan a trip between SGW and Loyola using the shuttle | ✅ Accepted | Initial Partial Rejection march 22 - Accepted PO April 5th |  
  | | |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  | US-4B.1: Connect to Concordia Open Data API | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-4B.2: Allow user to configure which courses to track | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-4B.3: Retrieve schedules and classroom locations for tracked courses | ✅ Accepted | Accepted by PO April 5th  |                                                                                                                                                                                                                                  
  | US-4B.4: Determine the next class based on current time | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-4B.5: Resolve classroom/building location to a campus destination | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-4B.6: Generate directions to the next class | ✅ Accepted | Accepted by PO April 5th |  
  | | |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  | US-5.1: View Indoor Floor Map for a Building | ✅ Accepted | Accepted by PO March 22nd |                                                                                                                                                                                                                                  
  | US-5.2: Locate and Select Rooms on Indoor Map | ✅ Accepted | Accepted by PO March 22nd |                                                                                                                                                                                                                                  
  | US-5.3: Show the shortest indoor path on the same floor | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-5.4: Accessible Indoor Routing | ✅ Accepted | Accepted by PO March 22nd |                                                                                                                                                                                                                                  
  | US-5.5: Highlight indoor points of interest | ✅ Accepted | Accepted by PO  |                                                                                                                                                                                                                                  
  | US-5.6: Indoor Directions Between Floors | ✅ Accepted | Accepted by PO March 22nd |                                                                                                                                                                                                                                  
  | US-5.7: Indoor-to-Indoor Navigation Across Campuses | ✅ Accepted | Accepted by PO March 22nd |     
  | | |   |                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  | US-6.1: View outdoor POIs on the map | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-6.2: Filter POIs by category | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-6.3: Show nearest POIs based on current location | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-6.4: View details for a selected POI | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-6.5: Get directions to a selected POI | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  
  | US-6.6: Support range-based POI search | ✅ Accepted | Accepted by PO April 5th |                                                                                                                                                                                                                                  

**Legend:**                                                                                                                                                                                                                           
  - ✅ **Accepted** - Fully accepted by Product Owner                                                                                                                                                                                   
  - ⚠️ **Partial Approval** - Accepted with minor reservations or pending improvements                                                                                                                                                  
  - ⏸️ **Not Reviewed** - Not reviewed by PO yet                                                                                                                                                                                        
  - ❌ **Not Implemented** - Feature not implemented in current sprint                                                                                                                                                                  
  - 📝 **In Progress** - Implementation in progress, not merged yet                                                                                                                                                                     
                                                                                                                                                                                                                                        
  ### Acceptance Test Links                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  #### Release 1 - Sprint 2                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  [View all Acceptance Tests](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues?q=label%3Aacceptance-test)                                                                                        
                                                                                                                                                                                                                                        
  Individual acceptance test issues:                                                                                                                                                                                                    
  - [US-1.1 #11] #150 - View SGW and Loyola Campus Maps                                                                                                                          
  - [US-1.2 #12] #153 - Render Campus Building Shapes                                                                                                                            
  - [US-1.3 #13] #154 - Switch Between SGW and Loyola                                                                                                                            
  - [US-1.4 #14] #155 - Show Current Building Location                                                                                                                           
  - [US-1.5 #15] #163 - Show Building Information                                                     
  - [US-1.6 #97] #157 - Main App Navigation                                                                                                                                      
  - [US-1.7 #102] #158 - Access Profile Menu                                                                                                                                    
  - [US-1.10 #145] #164 - Text Accessibility Features                                                                                                                           
                                                                                                                                                                                                                                        
  #### Release 2 - Sprint 3                                                                                                                                                                                                             
  - [US-1.8 #117] #165 - Accessible Bottom Search Button
  - [US-1.9 #118] #166 - Map Navigation Controls 
                                                                                                                                                                                                                          
                                                                                                                                                                                                                                        
  #### Release 2 - Sprint 4                                                                                                                                                                                                             
  - [US-2.2] #204 - Building Autocomplete for Search and Routing
  - [US-2.5] #205 - Cross-Campus Routing SGW <-> Loyola
  - [US-2.6] #195 - Transportation Mode Selection for Directions
  - [US-2.7] #206 - Step-by-Step Direction Instructions
  - [US-3.1] #207 - View Shuttle Stops on the Map
  - [US-3.2] #208 - View Shuttle Schedule Information   

  #### Release 3 - Sprint 5                                                                                                                                                                                                             
  - [US-5.1] #251 - View Indoor Floor Map for a Building
  - [US-5.2] #252 - Locate and Select Rooms on Indoor Map
  - [US-5.4] #253 - Accessible Indoor Routing
  - [US-5.6] #254 - Indoor Directions Between Floors 
  - [US-5.7] #255 - Indoor-to-Indoor Navigation Across Campuses

  #### Release 3 - Sprint 6                                                                                                                                                                                                             
  - [US-2.1] #264 - Select start and destination by tapping buildings on the map
  - [US-2.3] #265 - Use my current location/current building as the start location
  - [US-2.4] #266 - Display route directions on the map using Google Directions
  - [US-3.3] #217 - Nearest Shuttle Stop
  - [US-3.4] #249 - Get directions to a shuttle stop
  - [US-3.5] #250 - Plan a trip between SGW and Loyola using the shuttle
  - [US-4B.1] #267 - Connect to Concordia Open Data API
  - [US-4B.2] #268 - Allow user to configure which courses to track
  - [US-4B.3] #269 - Retrieve schedules and classroom locations for tracked courses
  - [US-4B.4] #270 - Determine the next class based on current time
  - [US-4B.5] #271 - Resolve classroom/building location to a campus destination
  - [US-4B.6] #272 - Generate directions to the next class
  - [US-5.3] #273 - Show the shortest indoor path on the same floor
  - [US-5.5] #274 - Highlight indoor points of interest
  - [US-6.1] #275 - View outdoor POIs on the map
  - [US-6.2] #276 - Filter POIs by category
  - [US-6.3] #277 - Show nearest POIs based on current location
  - [US-6.4] #278 - View details for a selected POI
  - [US-6.5] #279 - Get directions to a selected POI
  - [US-6.6] #280 - Support range-based POI search
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  ## 6.4 System/End-to-End Tests                                                                                                                                                                                                        
                                                                                                                                                                                                                                        
  ### E2E Testing Tools                                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  The following tools are used for end-to-end testing:                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  - **Espresso** (androidx.test.espresso): Android UI testing framework for testing traditional Android Views and verifying UI state                                                                                                    
  - **Compose Test** (androidx.compose.ui.test): Testing framework for testing Jetpack Compose UI components (navigation bar, buttons, profile menu)                                                                                    
  - **JUnit 4**: Test runner framework for organizing and executing tests                                                                                                                                                               
  - **ActivityScenarioRule**: For launching activities in test environments                                                                                                                                                             
                                                                                                                                                                                                                                        
  All end-to-end tests are automated UI tests located in: `app/src/androidTest/java/com/example/campusguide/`                                                                                                                           
                                                                                                                                                                                                                                        
 ### Test Execution                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  #### Prerequisites                                                                                                                                                                                                                    
  - Android device or emulator running                                                                                                                                                                                                  
  - API level 24 or higher                                                                                                                                                                                                              
                                                                                                                                                                                                                                        
     #### Run All E2E Tests                                                                                                                                                                                                                
                                                                                                                                                                                                                                
  ./gradlew connectedAndroidTest                                                                                                                                                                                                        
                                                                                                                                                                                                                                        
  Run Specific Test                                                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.campusguide.TestName
                                                                                                                   
                                                                                                                                                                                                                                        
  Test Recordings                                                                                                                                                                                                                       
                                                                                                                                                                                                                                        
  Each end-to-end test execution is recorded as a GIF showing the full functionality of the feature being tested.                                                                                                                       
                                                                                                                                                                                                                                        
  Recording Process                                                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  1. Start Android Emulator (Pixel 9A or similar)                                                                                                                                                                                       
  2. Start screen recording: adb shell screenrecord /sdcard/test.mp4                                                                                                                                                                    
  3. Run the specific test: ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.campusguide.TestName                                                                                          
  4. Stop recording: Ctrl+C in the screenrecord terminal                                                                                                                                                                                
  5. Pull recording: adb pull /sdcard/test.mp4                                                                                                                                                                                          
  6. Convert to GIF using ffmpeg or online tool (ezgif.com)                                                                                                                                                                             
  7. Save as us-[story-number]-[feature-name].gif                                                                                                                                                                                       
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  Sprint 2 E2E Tests                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  US-1.1: View SGW and Loyola Campus Maps                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  ![us-1 1-view-campus-maps](https://github.com/user-attachments/assets/83745966-6546-48d8-b9e2-a9dff12c5334)                                                                                                                                                    
                                                                                                                                
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.2: Render Campus Building Shapes (Polygons)                                                                                                                                                                                      
                                                                                                                                                                                                                                        
  ![us-1 2-building-polygons](https://github.com/user-attachments/assets/a072a5e8-6907-4dbd-b5ac-ef9f9b8cce69)                                                                                                                                                      
                                                                                                                 
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.3: Switch Between SGW and Loyola                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  
![us-1 3-campus-switching](https://github.com/user-attachments/assets/145d5661-18b5-4d3a-8f40-694d1e7a414f)
                                                                                                   
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.4: Show the Building the User is Currently Located In                                                                                                                                                                            
                                                                                                                                                                                                                                        
  ![us-1 4-current-building-location](https://github.com/user-attachments/assets/bbb21705-b791-4b7f-b536-980563cacfc0)                                                                                                                                                      
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.5: Show Building Information (Pop-up Details)                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  ![ us-1 5-building-info-popup](https://github.com/user-attachments/assets/655897f9-3459-49a3-931a-35e36a0775dc)                                                                                                                                                      
                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                        
  Note: This test requires manual tapping on building polygons during recording, as they are rendered on the map canvas and cannot be clicked programmatically by Espresso.                                                             
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.6: Implement Main App Navigation                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
![AT5-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/1613fd58-ba6c-4a3b-a1ad-f0be4b9f1c4b)   
                                                                                                                                                                                                                                                                                                                                                                                                                                                                             
  ---                                                                                                                                                                                                                                   
  US-1.7: Access Profile Menu from Search Bar                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  ![AT 6 GIF, US 1 7](https://github.com/user-attachments/assets/664fe060-d21c-45f0-b150-fde0c2ebe1a9)                                                                                                                                               
                                                                                                                                                                                                                                        
  ---
  US-1.8: Accessible Bottom Search Button
                                                                                                                                                                                                                                        
  ![AT 9 GIF, US 1 8](https://github.com/user-attachments/assets/c65fd1b9-350f-4c1d-b92e-6a190e54c6bb)           
                                                                                                                                                                                                                             
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                              
  US-1.10: Implement Text Accessibility Features                                                                                                                                                                                        
                                                                                                                                                                                                                                        
   
![ us-1 10-text-accessibility](https://github.com/user-attachments/assets/550f76f5-50be-4f0e-9799-8a4ff7abce71)
           
                                                                                                                                          
  [US-1.10 AT](https://drive.google.com/file/d/1sKXod-DnYwtkshYUbBgL0vODFxui_KwX/view?usp=sharing)     

                                                                                                                                                                                                                                                                                                                                                                                                                                                                      
  ---                                                                                                                                                                                                                                   
  Sprint 3 E2E Tests                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
 ---
  US-2.5: Cross-Campus Routing SGW ↔ Loyola

  ![ScreenRecording2026-03-08at9 53 49PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/035b48f6-476a-4698-9792-dd10a9a9bd08)

---
US-2.7: Step-by-Step Direction Instructions

  ![ScreenRecording2026-03-08at10 08 33PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/62f9f74b-a1b6-4bdb-831d-d20b4db4e485)
  
  Sprint 4 E2E Tests                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
   ---
  US-3.1: View Shuttle Stops on the Map

 
![ScreenRecording2026-03-08at10 56 25PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/5dde054b-e76b-486f-b37a-f6b10e8cc543)

   ---
   US-3.2 — Show time-aware shuttle schedule information
   US-3.3 — Provide location-aware nearest shuttle stop
   US-3.4 — Get directions to a shuttle stop

   A single E2E test shows all the needed criteria
   [AT 19 GIF](https://drive.google.com/file/d/1Tl3cCPgMTtc8dKpqlsID03dR-nbbdH3E/view?usp=sharing)

   ---
  US-3.5: Plan a trip between SGW and Loyola using the shuttle

![AT 20 GIF](https://github.com/user-attachments/assets/47d2e138-33b1-4983-8d7d-9cc931112941)

Sprint 5 E2E Tests

---
US-5.5: Highlight Indoor Points of Interest

`AT33IndoorPOIHighlightTest` — navigates to LB floor 3, verifies POI labels visible,
floor switching stability, and popup appears on POI tap.

Sprint 6 E2E Tests

---

 US-6.1: View outdoor POIs on the map

![AT36 GIF](https://github.com/user-attachments/assets/3082eee7-f100-4f53-833c-5f168d44fdc3)

---
US-4B.4 / US-4B.6: Next Class + Directions to Next Class

`AT26NextClassTest` — verifies "Find Next Class" identifies correct upcoming session.
`AT28DirectionsToNextClassTest` — verifies directions flow triggers end-to-end.

   ---

  Screen Readers Accessibility test

[![Screen Readers test](https://www.adshot.io/wp-content/uploads/2020/04/3.jpg)](https://www.youtube.com/watch?v=2a1mOusoqE4)

## 6.5 Usability Testing

### 6.5.1 Metrics

The following usability metrics will be tracked:

1. **Task Completion Rate**: 100%   (some, 0 to 2 per task no more, users didnt perfectly complete task (stopped at building suggestion etc)) 
2. **Time on Task**: Average time to complete each task

| Task | Average Time |
| --- | --- |
| Task 1 (Change accessibility settings ) | 107.46 seconds |    (contained large outlier without which it is 53 second mean)
| Task 2 (Change calendar date) | 15.6 seconds |
| Task 3 (Get shuttle full schedule) | 34.3 seconds |
| Task 4 (Find directions to building) | 36.7 seconds |

3. **Error Rate**: Number of errors per task
4. **Satisfaction Score**: 4.2 / 5
5. **Navigation Efficiency**: 

| Task | Average steps taken (floor function applied)|
| --- | --- |
| Task 1 (Change accessibility settings ) | 9 steps |
| Task 2 (Change calendar date) | 5 steps |
| Task 3 (Get shuttle full schedule) | 4 steps |
| Task 4 (Find directions to building) | 4 steps |

### 6.5.2 Tools

Usability testing tools under consideration:

- **Android Studio Profiler**: Capture slow loads from user tests
- **Custom Log tracking and real system time (manual)**: We ourselves code a usability tracker that tracks\logs user interactions across app and times taken from previous interactions 
- **Mixpanel**: event-based analytics where you define custom events
- **Firebase Analytics**: logs custom events with timestamps

Tool selection:

For this pilot testing, Option 2 was chosen due to its ease of integration, variability and wide variety for custom implemetnations, and lack of cost. 

Issues found this pilot testing:
- Can not reliably infer if wait times were due to user hesitation or the app taking long to load.
- if any questionable data is recorded, or some steps are missing/lost, no validation/backup is there

Steps for future full usability testing plan:

- Android studio Profiler can be introduced for larger usability testing in the future to ensure that there are no inflated times due to slow rendering from the app itself.
- Firebase analytics can serve as a backup/validator for the recorded data. 
- Mixpanel will not be chosen moving forward since a paid plan required for any meaningful scale and its complexity in integration and setup compared to the other coices.

### 6.5.3 User Group Characteristics

#### Test User Demographics

- **Age Range**: 2 users in 20s, 2 users in 30s, and 3 users in 50s
- **Gender**: 4 Females, 3 males
- **Technical Expertise**: balanced split with 1 to 2 users across each category(not used to apps, familiar but not saavy, average, tech saavy, very tech saavy)
- **Campus Familiarity**: 3 never visted, 3 familiar, and 1 visited once or twice
- **Accessibility Needs**: Include users with various accessibility requirements (not currently met)

#### Sample Size

- Minimum 7 users per round of testing
- Include representatives from each persona group

### 6.5.4 Test Results


Results:

Example: Full heatmap chart:

<img width="1788" height="627" alt="image" src="https://github.com/user-attachments/assets/92bc6dbd-d066-4219-96c4-e91c22d50ea8" />

Full reports are in [Analysis folder](https://github.com/ShadiiAM/ConcordiaCampusGuide/tree/main/Documentation/Usability/analysis)



### 6.5.5 Analysis and Actions

Analysis:
- UI pain points
   - Shuttle dismiss is maybe unclear? users took an average 16s to close the shuttle stop schedule. (maybe they were checking their remaining tasks)
- Confusing elements: 
   - Two different route completion methods (Top Bar vs Bottom Card)
- Areas for improvement
   - Profile button not prominent enough, some users took too long to get it (ignoring the very large outlier)
   - Change of design colors or default theme. Two users complained about theme and one stated they would prefer a dark mode.
#### UI Improvement Pull Requests

Links to pull requests implementing UI improvements based on usability testing:

- Improve Accessibility screen navigability: [PR #304](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/304)
- Improve Outdoor POI rating filter intuitiveness: [PR #309](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/309) (small commit in PR)
- Improve Indoor POI color: [PR #311](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/311)


Heatmap examples:

<img width="620" height="691" alt="image" src="https://github.com/user-attachments/assets/bd18f9d0-16a7-419c-9078-71580eeb7f1b" />

### 6.5.6 Release 3 Usability Testing

**Tools used:**
- Microsoft Clarity: automatically generated our heatmaps and stored the session recordings. Limitation: it failed to capture the Google Map's composable
- Firebase Analytics: used as crossreference to validate the custom tracker data
- Custom usability tracker: continued from Release 2
- Google Forms: replaced proctor note-taking for capturing user evaluations

**UI pain points identified:**
- Indoor POI nodes hard to discover. The same color as other nodes
- Finding building indoor layout was a bit confusing
- Ratings filter for outdoor POI was considered unintuitive

**UI improvements implemented:**
- Improved Accessibility screen navigability: [PR #304](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/304)
- Improved Outdoor POI rating filter intuitiveness: [PR #309](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/309)
- Improved Indoor POI color: [PR #311](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/311)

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