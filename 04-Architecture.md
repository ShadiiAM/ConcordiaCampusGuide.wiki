# 4. Architecture

## 4.1 Overview of the Architecture

### Architectural Style

The Concordia Campus Guide follows a Layered Architecture pattern, emphasizing Separation of Concerns (SoC) and scalability. This structure ensures that UI components, business rules, and external data integrations remain decoupled, facilitating independent testing and future maintenance.

### Current Architectural Layers
- Presentation Layer (ui): Utilizes Jetpack Compose for a modern, declarative UI. This layer is divided into components (reusable UI widgets like buttons and search bars) and screens (high-level layouts representing app states).
- Business/Domain Layer (ui/map): Contains the core logic for map manipulation, coordinate processing, and building localization. This layer acts as the "brain" of the application, managing how data from external APIs is interpreted and displayed.
- Data Integration: As the application currently functions as a client for external services (Concordia API and Google Maps API) without a local database, this layer focuses on data fetching and JSON parsing using high-performance coroutines.

### Architectural Evolution
While the current structure is layered, the project is designed with a future transition toward a Macro-services Architecture in mind. As the feature set expands, integrating disparate services like real-time shuttle tracking, calendar synchronization, and indoor navigation, the app will move toward a modular service-based model to handle increased complexity without monolithic bloat.

### Rationale for the Layered Approach
- Separation of Concerns: By isolating business logic from UI code, we ensure the codebase remains readable.
- Testability: Each layer can be tested in isolation. We utilize Mockito for mocking dependencies and Robolectric for JVM-level testing, ensuring that business logic can be verified without launching a full device emulator.
- Scalability: A layered approach is the industry standard for modern Android development, providing a stable foundation that allows multiple developers to work on different features simultaneously without merge conflicts.

---

## 4.2 Domain Model

<img width="952" height="683" alt="image" src="https://github.com/user-attachments/assets/07cf6981-93f9-4719-aab4-29199c110fe1" />
---

## 4.3 Component Diagram

The component diagram will show the major components of the system and their interactions.

Component diagram can also be viewed through this link for reference: [component diagram](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/Component%20Diagrams/Component_Diagram_Sprint_1.png)

<img width="1464" height="1133" alt="Component_Diagram_Sprint_1" src="https://github.com/user-attachments/assets/4dd61499-589a-4891-aac8-757b552f335c" />


---

## 4.4 ER Diagram

*To be added if applicable*

If the application uses a database to persist data, an Entity-Relationship diagram will be provided here.

**Note**: This section is only applicable if the software uses a database.

---

## 4.5 Class Diagram

![class-diagram (2)](https://github.com/user-attachments/assets/a10e1fc4-7981-4f37-b339-9d4b293df75e)

---

## 4.6 Design Patterns

*To be documented as design patterns are implemented*

### Release 1
### 1. Presentation Layer (MVVM & UI Patterns)
**Observer Pattern (StateFlow / Compose State):**

* **Implementation**: Used extensively for UI state management. For example, in `MapsActivity.kt`, `selectedBuildingInfo` is a `mutableStateOf` that Compose "observes" to show the building details bottom sheet.

* **Usage:** ViewModel-to-UI communication (though some state currently resides in the Activity, it follows the reactive observation principle).


**Composition Pattern (Jetpack Compose):**

* **Implementation:** The entire UI is built using composable functions (e.g., `SearchBarWithProfile`, `CampusToggle`).

* **Usage:** Nesting small UI components into larger screens.

**Overlay / Decorator Pattern (GeoJson):**

* **Implementation:** `GeoJsonOverlay.kt` and `GeoJsonStyleMapper.kt` act as a layer on top of the Google Map to "decorate" it with campus-specific data (building polygons and markers).

### 2. Behavioral Patterns

**Strategy Pattern (Styling):**

* **Implementation**: `GeoJsonStyleMapper.kt` and `GeoJsonStyle.kt`.

* **Usage**: The app applies different styling "strategies" (e.g., `defaultOverlayStyle()` vs. `highlightedOverlayStyle()`) depending on whether a user is inside a building or just viewing the map.

**Callback Pattern:**

* **Implementation**: `OnMapReadyCallback` and `LocationCallback`.

* **Usage**: Asynchronous event handling for Google Maps and Location Services.

### 3. Creational Patterns

**Singleton Pattern / Object Expression:**

* **Implementation**: `MarkerIconFactory.kt` is defined as a Kotlin object.

* **Usage**: Ensures a single point of access for generating and caching map marker icons, preventing redundant bitmap creation.

**Factory Method:**

* **Implementation**: `BuildingInfo.fromJson(props)` in `BuildingInfo.kt`.

* **Usage**: A factory-style method to instantiate domain models from raw JSON properties.

### 4. Data Layer Patterns

**Data Mapper / Parser:**

* **Implementation**: `GeoJsonParser.kt` and `GeoJsonStyleMapper.kt`.

* **Usage**: Decouples the raw GeoJSON data format from the internal domain models and Google Maps styles.

**References**:
- [Software Design Patterns](https://en.wikipedia.org/wiki/Software_design_pattern)
- [Security Patterns](https://en.wikipedia.org/wiki/Security_pattern)

 ### Release 2

  Between Sprint 3 and Sprint 4, several new patterns were introduced and existing ones were extended.

  

  #### 1. Extract Class (Fowler) — PR #198

  `MapScreen` was getting too large. All shuttle logic (stop retrieval, operational checks, next departure) got pulled out into its own class: `ShuttleTracker.kt`.

  `ShuttleTracker` takes a `ShuttleDataSource` via constructor. `MapScreen` just calls its methods.

  

  #### 2. Strategy Pattern — extended — PR #198

  `ShuttleDataSource` is a `fun interface` with one method: `getShuttleStops()`.
  `StaticShuttleDataSource` is used in production.
  In tests, a lambda is injected instead — `ShuttleTracker` doesn't change.

  This extended the Strategy already used in Release 1 for `GeoJsonStyleMapper`, now applied to the shuttle data layer as well.

  

  #### 3. Introduce Parameter Object (Fowler) — PR #198

  Stop fields (id, name, campus, latLng, description) were being passed around individually.
  They got grouped into a single `ShuttleStop` data class.

  

  #### 4. Factory Pattern — extended — PR #198

  `ShuttleMarkerFactory` was added as a Kotlin `object` (Factory + Singleton).
  It renders blue rounded-rectangle shuttle stop markers with a downward triangle tip using Canvas/Paint.
  This reused the same pattern as `MarkerIconFactory` from Release 1, but produces visually distinct shuttle markers.

  

  #### 5. Repository Pattern — PR #175, extended in PR #197

  `DirectionsRepository` is an interface. `GoogleRoutesRepository` implements it — handles HTTP calls, JSON parsing, and errors.
  The UI only depends on the interface.

  In Sprint 4 (PR #197), `GoogleRoutesRepository` was extended to support TRANSIT mode and better JSON parsing for cross-campus routes. The interface stayed exactly the same.

 

  #### 6. Singleton Pattern — extended — PR #203

  `ShuttleSchedule` was added as a Kotlin `object`.
  It holds the full Winter 2026 timetable (Mon–Thu and Friday) for SGW and Loyola.
  Loaded once, reused everywhere.

  

  #### 7. Sealed Class State Machine — PR #175

  `DirectionsStep` is a sealed class with four subtypes:
  `PickDestination` → `ConfirmDestination` → `PlanRoute` → `ShowingRoute`

  Kotlin forces you to handle every case in a `when` block — no missing states at runtime.

  ---

  #### How Patterns Grew Sprint by Sprint

   | Sprint | Patterns Added | PRs |                                                                                                                                                                                                     
  |--------|---------------|-----|                                                                                                                                                                                                      
  | Sprint 1 | None — everything in `MapsActivity` | — |
  | Sprint 2 | Factory, Adapter, Strategy, Singleton, Observer | #125, #142 |                                                                                                                                                           
  | Sprint 3 | Repository, Sealed Class State Machine, Activity→Compose refactor | #175 |                                                                                                                                               
  | Sprint 4 | Extract Class, Strategy (shuttle), Factory extended, Parameter Object, Singleton (schedule), Repository extended, Utility object | #197, #198, #203 |


---


## 4.7 External Libraries

### Technology Stack

Based on the project requirements, the following technology stack is planned:

#### Platform and Language
- **Platform**: Android-only
- **Language**: Kotlin
- **IDE**: Android Studio

#### Mapping and Location Services
- **Google Maps SDK**: For map display and outdoor navigation
- **Android Location Services**: For user location tracking
- **Google Directions API**: For route calculations

#### Backend Services
- **Firebase** (if needed):
  - Authentication
  - User preferences storage
  - Data caching

#### Testing Tools
- **JUnit**: Unit testing framework
- **Mockito**: Mocking framework
- **Espresso**: UI testing
- **Appium**: Cross-platform testing (if needed)
- **JaCoCo**: Code coverage analysis

#### CI/CD and Quality
- **GitHub Actions**: Continuous integration and deployment
- **SonarQube/SonarCloud**: Code quality analysis
- **CodeCov**: Test coverage reporting

### Library Research and Selection
For our mapping and location services, we looked into using Google Maps, Mapbox, and Android Location Services. We ultimately decided to go with Google Maps since we were most familiar with it. Also, it would be able to integrate with the Google Maps Android Utility Library which we would use for the GeoJSON building overlays. Google Maps is also very well documented and widely used so if ever we ran into issues there would be good resources for us to refer to.

For the UI interface, we looked into XML and Jetpack Compose. We decided to go with Jetpack Compose because our UI would require state management and Compose would allow us a higher degree of reusability. Also, Google now recommends using Compose for Android UI development so should we run into any issues, we would have the most up to date documentation we could refer to for any problems. 

Other libraries that we looked into are the ones offered in Kotlin such as Coroutine and Serialization. Both of these libraries will help us in the development of our app. They are well documented and have extensive resources for us to refer to.

Reference links:
[Google Maps](https://developers.google.com/maps/documentation/android-sdk/start)
[MapBox](https://docs.mapbox.com/android/maps/guides/)
[XML vs Compose](https://medium.com/@YodgorbekKomilo/jetpack-compose-vs-xml-in-android-a-detailed-comparison-aa411f5391d9)
[XML](https://developer.android.com/reference/android/util/Xml)
[Compose](https://developer.android.com/develop/ui/compose/documentation)
[Coroutines library](https://kotlinlang.org/docs/coroutines-basics.html)
[Serialization library](https://kotlinlang.org/docs/serialization.html#libraries)

## Diagram Hosting

All diagrams can be created using online tools such as:
- [draw.io](https://draw.io)
- [Lucidchart](https://www.lucidchart.com)
- [PlantUML](https://plantuml.com)