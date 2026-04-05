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
  - [US-2.1] #251 - Select start and destination by tapping buildings on the map
  - [US-2.3] #251 - Use my current location/current building as the start location
  - [US-2.4] #251 - Display route directions on the map using Google Directions

  - [US-3.3] #251 - Nearest Shuttle Stop
  - [US-3.4] #251 - Get directions to a shuttle stop
  - [US-3.5] #251 - Plan a trip between SGW and Loyola using the shuttle

  - [US-4B.1] #251 - Connect to Concordia Open Data API
  - [US-4B.2] #251 - Allow user to configure which courses to track
  - [US-4B.3] #251 - Retrieve schedules and classroom locations for tracked courses
  - [US-4B.4] #251 - Determine the next class based on current time
  - [US-4B.5] #251 - Resolve classroom/building location to a campus destination
  - [US-4B.6] #251 - Generate directions to the next class

  - [US-5.3] #251 - Show the shortest indoor path on the same floor
  - [US-5.5] #251 - Highlight indoor points of interest

  - [US-6.1] #251 - View outdoor POIs on the map
  - [US-6.2] #251 - Filter POIs by category
  - [US-6.3] #251 - Show nearest POIs based on current location
  - [US-6.4] #251 - View details for a selected POI
  - [US-6.5] #251 - Get directions to a selected POI
  - [US-6.6] #251 - Support range-based POI search
                                                                                                                                                                                                                                        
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
                                                                                                                                                                                                                                        
  Test File: ViewCampusMapsUITest.kt                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch application                                                                                                                                                                                                                 
  2. Verify map screen displays by default                                                                                                                                                                                              
  3. Verify SGW campus map loads and is visible                                                                                                                                                                                         
  4. Test map interactivity (pan, zoom, rotate)                                                                                                                                                                                         
  5. Verify Google Maps renders correctly                                                                                                                                                                                               
  6. Verify campus buildings are visible on the map                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  Expected Results: All steps pass, map is fully interactive and displays campus buildings                                                                                                                                              
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.2: Render Campus Building Shapes (Polygons)                                                                                                                                                                                      
                                                                                                                                                                                                                                        
  ![us-1 2-building-polygons](https://github.com/user-attachments/assets/a072a5e8-6907-4dbd-b5ac-ef9f9b8cce69)                                                                                                                                                      
                                                                                                                                                                                                                                        
  Test File: BuildingPolygonsUITest.kt                                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch map activity                                                                                                                                                                                                                
  2. Wait for building polygons to load (3 seconds)                                                                                                                                                                                     
  3. Verify campus buildings are rendered as colored polygons                                                                                                                                                                           
  4. Verify building polygons are distinct from city buildings                                                                                                                                                                          
  5. Verify polygons match actual building footprints                                                                                                                                                                                   
  6. Verify building shapes are visible at appropriate zoom levels                                                                                                                                                                      
  7. Verify polygons render for both SGW and Loyola campuses                                                                                                                                                                            
                                                                                                                                                                                                                                        
  Expected Results: Building polygons render correctly with proper styling and are distinguishable from city buildings                                                                                                                  
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.3: Switch Between SGW and Loyola                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  
![us-1 3-campus-switching](https://github.com/user-attachments/assets/145d5661-18b5-4d3a-8f40-694d1e7a414f)
                                                                                                                                                     
                                                                                                                                                                                                                                        
  Test File: CampusSwitchingUITest.kt                                                                                                                                                                                                   
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch map activity (SGW by default)                                                                                                                                                                                               
  2. Verify campus toggle switch is visible                                                                                                                                                                                             
  3. Click toggle to switch to Loyola campus                                                                                                                                                                                            
  4. Wait for map camera to move to Loyola                                                                                                                                                                                              
  5. Verify SGW buildings are hidden                                                                                                                                                                                                    
  6. Verify Loyola buildings are visible                                                                                                                                                                                                
  7. Click toggle to switch back to SGW campus                                                                                                                                                                                          
  8. Wait for map camera to move to SGW                                                                                                                                                                                                 
  9. Verify Loyola buildings are hidden                                                                                                                                                                                                 
  10. Verify SGW buildings are visible                                                                                                                                                                                                  
                                                                                                                                                                                                                                        
  Expected Results: Campus switching works correctly, map overlays update, and only relevant campus buildings are displayed                                                                                                             
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.4: Show the Building the User is Currently Located In                                                                                                                                                                            
                                                                                                                                                                                                                                        
  ![us-1 4-current-building-location](https://github.com/user-attachments/assets/bbb21705-b791-4b7f-b536-980563cacfc0)                                                                                                                                                      
                                                                                                                                                                                                                                        
  Test File: CurrentBuildingLocationUITest.kt                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch map activity with location feature                                                                                                                                                                                          
  2. Grant location permission if prompted (manual action)                                                                                                                                                                              
  3. Simulate user location inside a building (Hall Building coordinates: 45.497, -73.578)                                                                                                                                              
  4. Verify user location marker appears on map (blue marker)                                                                                                                                                                           
  5. Verify building is highlighted (pink/red color)                                                                                                                                                                                    
  6. Verify camera zooms to user location (zoom level 18)                                                                                                                                                                               
  7. Simulate user location outside buildings (street location: 45.500, -73.580)                                                                                                                                                        
  8. Verify no building highlighting occurs                                                                                                                                                                                             
  9. Simulate user moving between buildings (Hall Building to EV Building)                                                                                                                                                              
  10. Verify building highlight updates correctly when moving                                                                                                                                                                           
                                                                                                                                                                                                                                        
  Expected Results: User location is displayed with blue marker, buildings highlight when user is inside, highlight updates when moving between buildings                                                                               
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.5: Show Building Information (Pop-up Details)                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  ![ us-1 5-building-info-popup](https://github.com/user-attachments/assets/655897f9-3459-49a3-931a-35e36a0775dc)                                                                                                                                                      
                                                                                                                                                                                                                                        
  Test File: BuildingInfoPopupUITest.kt                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch map activity                                                                                                                                                                                                                
  2. Wait for building polygons to load (4 seconds)                                                                                                                                                                                     
  3. Manually tap on a building polygon (5 second window for manual interaction)                                                                                                                                                        
  4. Wait to display popup (5 seconds)                                                                                                                                                                                                  
  5. Verify popup appears with building name and code                                                                                                                                                                                   
  6. Verify popup displays correctly over the map                                                                                                                                                                                       
  7. Manually dismiss popup (tap X or tap outside - 5 second window)                                                                                                                                                                    
  8. Manually tap on a different building (5 second window)                                                                                                                                                                             
  9. Wait to display updated popup (4 seconds)                                                                                                                                                                                          
  10. Verify popup updates with new building information                                                                                                                                                                                
                                                                                                                                                                                                                                        
  Expected Results: Tapping buildings shows popup with correct information, popup can be dismissed, different buildings show different information                                                                                      
                                                                                                                                                                                                                                        
  Note: This test requires manual tapping on building polygons during recording, as they are rendered on the map canvas and cannot be clicked programmatically by Espresso.                                                             
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.6: Implement Main App Navigation                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
![AT5-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/1613fd58-ba6c-4a3b-a1ad-f0be4b9f1c4b)   
                                                                                                                                                                                                                                     
  Test File: MainNavigationUITest.kt                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch main activity                                                                                                                                                                                                               
  2. Wait for app to load                                                                                                                                                                                                  
  3. Verify bottom navigation bar is visible                                                                                                                                                                                            
  4. Verify all 4 tabs are present (Map, Directions, Calendar, POI)                                                                                                                                                                     
  5. Click Directions tab                                                                                                                                                                                           
  6. Wait and verify Directions screen opens                                                                                                                                                                                 
  7. Click Calendar tab                                                                                                                                                                                              
  8. Wait and verify Calendar screen opens                                                                                                                                                                                
  9. Click POI tab                                                                                                                                                                                       
  10. Wait and verify POI screen opens                                                                                                                                                                                 
  11. Click Map tab using Compose Test                                                                                                                                                                                                  
  12. Wait and verify Map screen opens                                                                                                                                                                                   
  13. Verify app didn't crash throughout navigation
  14. Click the profile button at the search bar
  15. Wait and verify setting screen opens
  16. Click the back button
  17. Wait and verify user is back to map screen.                                                                                                                                                                                     
                                                                                                                                                                                                                                        
  Expected Results: All navigation tabs work correctly, appropriate screens open, active tabs are highlighted, no crashes or duplicated screens, settings        screen opens when profile button is pressed, back button navigates back.                                                                                         
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  US-1.7: Access Profile Menu from Search Bar                                                                                                                                                                                           
                                                                                                                                                                                                                                        
  ![AT 6 GIF, US 1 7](https://github.com/user-attachments/assets/664fe060-d21c-45f0-b150-fde0c2ebe1a9)                                                                                                                                               
                                                                                                                                                                                                                                        
  Test File: ProfileMenuAccessUITest.kt                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch main activity                                                                                                                                                                                                               
  2. Wait for app to load                                                                                                                                                                                                  
  3. Verify account icon (A) is visible in top bar                                                                                                                                                                 
  4. Click the account icon                                                                                                                                                                                              
  5. Wait for the profile screen to load and display                                                                                                                                                              
  6. Verify the user settings page opens                                                                                                                                                                                                    
  7. Verify the settings page displays correctly                                                                                                                                                                                            
  8. Verify profile options are present (Accessibility, other settings)     
  9. Click go back
  10. Confirm user goes back to originating screen (Maps)
  11. Click on the Directions button
  12. Wait for the directions screen to load
  13. Click on the Profile button from the search bar in the directions screen.
  14. Wait for the profile screen to load and display                                                                                                                                                              
  15. Verify the user settings page opens                                                                                                                                                                                                    
  16. Verify the settings page displays correctly                                                                                                                                                                                            
  17. Verify profile options are present (Accessibility, other settings)     
  18. Click go back
  19. Confirm user goes back to originating screen (Directions)
  20. Click on the Calendar button
  21. Wait for the Calendar screen to load
  22. Click on the Profile button from the search bar in the Calendar screen. 
  23. Confirm the profile setting page loads correctly 
                                                                                                                                                                                                                                       
  Expected Results: Profile menu is accessible from account icon in all pages, settings page displays correctly with all options                                                                                                                     
                                                                                                                                                                                                                                        
  ---
  US-1.8: Accessible Bottom Search Button
                                                                                                                                                                                                                                        
  ![AT 9 GIF, US 1 8](https://github.com/user-attachments/assets/c65fd1b9-350f-4c1d-b92e-6a190e54c6bb)           
                                                                                                                                                                                                                             
  Test File: AccessibilityButtonUITest.kt                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch main activity                                                                                                                                                                                                               
  2. Wait for the app to load                                                                                                                                                                      
  3. Click on the Accessibility bottom search button                                                                                                                                                                                              
  4. Confirm the search bar is now focused
  5. Type in the search bar
  6. Click on toggle controls
  7. Zoom in on the map  
  8. Zoom out of the map
  9. Move right and left using buttons on map
  10. Accessible search button still visible and in place.
                                                                                                                                                                                                                                       
  Expected Results: Bottom Search button connects to top search bar and is maintained despite map movement or zooms                                                                                                                     
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                              
  US-1.10: Implement Text Accessibility Features                                                                                                                                                                                        
                                                                                                                                                                                                                                        
   
![ us-1 10-text-accessibility](https://github.com/user-attachments/assets/550f76f5-50be-4f0e-9799-8a4ff7abce71)
           
                                                                                                                                           
  [US-1.10 AT](https://drive.google.com/file/d/1sKXod-DnYwtkshYUbBgL0vODFxui_KwX/view?usp=sharing)                                                                                                                                                                                                                                   
  Test File: TextAccessibilityUITest.kt                                                                                                                                                                                                 
                                                                                                                                                                                                                                        
  Test Steps:                                                                                                                                                                                                                           
  1. Launch main activity                                                                                                                                                                                                               
  2. Wait for app to load (2 seconds)                                                                                                                                                                                                   
  3. Click account icon (A) using Compose Test                                                                                                                                                                                          
  4. Wait (2 seconds)                                                                                                                                                                                                                   
  5. Click Accessibility option using Compose Test                                                                                                                                                                                      
  6. Wait for accessibility screen to load (3 seconds)                                                                                                                                                                                  
  7. Verify "Display and Text Size" heading is present                                                                                                                                                                                  
  8. Test font size adjustment: Click "+" button twice using Compose Test (2 second waits)                                                                                                                                              
  9. Test font size decrease: Click "-" button once using Compose Test (2 second wait)                                                                                                                                                  
  10. Verify Bold setting row exists using Compose Test                                                                                                                                                                                 
  11. Manually toggle Bold switch on (3 second window)                                                                                                                                                                                  
  12. Manually toggle Bold switch off (3 second window)                                                                                                                                                                                 
  13. Verify "Text colour" setting row exists using Compose Test                                                                                                                                                                        
  14. Manually click color box to cycle through Protanopia mode (3 second window)                                                                                                                                                       
  15. Manually click color box for Deuteranopia mode (3 second window)                                                                                                                                                                  
  16. Manually click color box for Tritanopia mode (3 second window)                                                                                                                                                                    
  17. Navigate back to main screen using back button                                                                                                                                                                                    
  18. Navigate through all tabs (Directions, Calendar, POI, Map) with 2 second waits                                                                                                                                                    
  19. Verify font size changes apply across all screens                                                                                                                                                                                 
  20. Return to accessibility settings and verify settings persisted                                                                                                                                                                    
                                                                                                                                                                                                                                        
  Expected Results: Font size can be adjusted with +/- buttons, bold text toggles, colorblind modes cycle through three options, changes apply across all screens (Map, Directions, Calendar, POI), settings persist across navigation  
                                                                                                                                                                                                                                        
  Note: Bold toggle and color box require manual clicking during test recording as they don't have accessible identifiers for automated clicking.                                                                                       
                                                                                                                                                                                                                                        
  ---                                                                                                                                                                                                                                   
  Sprint 3 E2E Tests                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
 ---
  US-2.5: Cross-Campus Routing SGW ↔ Loyola

  ![ScreenRecording2026-03-08at9 53 49PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/035b48f6-476a-4698-9792-dd10a9a9bd08)

  Test File: CrossCampusRoutingE2ETest.kt

  Test Steps:
  1. Launch main activity
  2. Search for a building on SGW campus and select it as origin
  3. Search for a building on Loyola campus and select it as destination
  4. Confirm cross-campus badge appears
  5. Confirm route is planned successfully
  6. Repeat in reverse (Loyola → SGW)
  7. Select two buildings on the same campus and confirm cross-campus badge does not appear
  8. Attempt a cross-campus route with DRIVE mode and confirm error suggests Transit
  9. Switch travel mode for a cross-campus route and confirm it works

  Expected Results: Cross-campus routes are detected automatically, a badge is shown, errors suggest the correct travel mode, and same-campus routes show no badge.

---
US-2.7: Step-by-Step Direction Instructions

  ![ScreenRecording2026-03-08at10 08 33PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/62f9f74b-a1b6-4bdb-831d-d20b4db4e485)
  
Test File: DirectionsStepByStepE2ETest.kt

  Test Steps:
  1. Launch main activity
  2. Search for a building and select it
  3. Confirm route options panel opens
  4. Confirm travel mode chips (Drive, Walk, Transit) are visible
  5. Confirm Go and Cancel buttons are visible
  6. Tap Cancel and confirm directions bar is dismissed
  7. Plan a route and confirm Go button is no longer visible in route summary
  8. Confirm View Route Details button appears when route has steps
  9. Tap View Route Details and confirm step list opens with a Hide button
  10. Tap Hide and confirm step list collapses
  11. Tap Cancel from step details and confirm directions are dismissed
  12. Tap the X button on route options card and confirm it hides without cancelling the route

  Expected Results: The full directions flow works end-to-end — planning, viewing steps, hiding steps, and cancelling all behave correctly.                                                                                                                                                                                                                       
                                                                                                                                                                                                                                        
  Sprint 4 E2E Tests                                                                                                                                                                                                                    
                                                                                                                                                                                                                                        
   ---
  US-3.1: View Shuttle Stops on the Map

 
![ScreenRecording2026-03-08at10 56 25PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/5dde054b-e76b-486f-b37a-f6b10e8cc543)


  Test File: ShuttleStopsUITest.kt

  Test Steps:
  1. Launch main activity
  2. Wait for the map to fully load with shuttle markers
  3. Confirm map loads without crash
  4. Zoom in toward a shuttle stop area
  5. Zoom back out
  6. Switch campus to Loyola
  7. Confirm two Loyola shuttle stops are present and map is stable
  8. Zoom in to Loyola shuttle stop area
  9. Switch back to SGW and confirm all stops stable
  10. Pan the map over a shuttle stop area

  Expected Results: Shuttle stop markers are visible on both campuses, map remains stable and crash-free during all interactions.

   ---
   US-3.2 — Show time-aware shuttle schedule information
   US-3.3 — Provide location-aware nearest shuttle stop
   US-3.4 — Get directions to a shuttle stop

   A single E2E test shows all the needed criteria
   [AT 19 GIF](https://drive.google.com/file/d/1Tl3cCPgMTtc8dKpqlsID03dR-nbbdH3E/view?usp=sharing)

  Test File: AT19GetDirectionToShuttleStop.kt

  Test Steps:
  1. Launch main activity
  2. Wait for the map to fully load
  3. Click Shuttle Marker
  4. See Time Aware schedule information
  5. Click on directions
  6. Wait for route to load
---- Test 2
  1. Launch main activity
  2. Wait for the map to fully load
  3. Click on search bar
  4. search "Shu"
  5. Find the nearest aware shuttle suggestions with [nearest] tag
  6. Click on SGW shuttle suggestion
  7. Click on go
  8. Wait for route to load
  9. See route to shuttle stop


  Expected Results: Can see a directions button from the shuttle marker and time aware schedule information. Additonally can see nearest tag in shuttle search

   ---
  US-3.5: Plan a trip between SGW and Loyola using the shuttle

![AT 20 GIF](https://github.com/user-attachments/assets/47d2e138-33b1-4983-8d7d-9cc931112941)

  Test File: AT20PlanTripUsingShuttle.kt

  Test Steps:
  1. Launch main activity
  2. Wait for the map to fully load
  3. Search For Location on other campus than user (H building)
  4. Click H building Suggestion
  5. Choose transit travel mode
  6. Click GO
  7. Confirm tag states that the path uses concordia shuttle
  8. Confirm path is red to signify change from normal transit paths

  Expected Results: Red path with tag stating that this path uses Concordia Shuttle and creates route from user to other campus.
---

 US-6.1: View outdoor POIs on the map

![AT36 GIF](https://github.com/user-attachments/assets/3082eee7-f100-4f53-833c-5f168d44fdc3)

  Test File: AT36ViewOutdoorPOI.kt

  Test Steps:
  1. Launch main activity
  2. Navigate to POI screen
  4. Verify that **outdoor POIs** appear on the map as **markers**.
  5. Compare marker visuals and verify POI markers are **visually distinct** from:
   - building markers/polygons
   - shuttle stop markers
  6. Verify the displayed POIs remain **within specified distance**
  7. **Error handling check:** disable network (or simulate API failure if supported) or restrict filters to no possible POIs.
  8. Verify the app shows a **clear error message** (toast/snackbar/dialog) and **does not crash**.
  9. Navigate to a POI marker (tap/select it or focus it using accessibility navigation).
 10. Verify each POI marker has an accessible **label/description** that the screen reader can read.


  Expected Results: Distinct POIs load successfully, the app does not crash and the labels are shown with accessible messages.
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