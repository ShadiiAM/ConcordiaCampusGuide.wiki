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

The domain model will illustrate the key entities and their relationships within the Campus Guide system. The class named 'Class' will be renamed to 'Lecture' because it is a reserved keyword. To be updated in the wiki.

<img width="1464" height="1133" alt="image" src="https://github.com/user-attachments/assets/9a48bf8c-a779-4f23-9bc6-3d00dfe93fab" />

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
#### 1. Mapping Engine & GIS Utilities
- Investigated: Google Maps SDK, Mapbox SDK, OpenStreetMap (osmdroid).
- Selected: Google Maps SDK for Android (play-services-maps)
- Justification:
  - Familiarity & Ecosystem: Most Android developers are familiar with the Google Maps API, and it integrates seamlessly with the Google Maps Android API Utility Library (used for our GeoJSON building overlays).
  - Data Accuracy: For a campus in Montreal, Google Maps provides superior base-map detail and reliability compared to OpenStreetMap.
  - Cost: Mapbox has moved to a stricter "pay-per-map-load" model which could be prohibitive for a large student user base, whereas Google Maps provides a generous free tier for educational/development purposes.

#### 2. UI Framework & Design System
- Investigated: XML Layouts (Legacy), Jetpack Compose.
- Selected: Jetpack Compose (BOM 2026.01.00)
- Justification:
  - Declarative Power: Our "Campus Toggle" and "Accessibility Overlay" require complex state management. Compose handles state-to-UI updates  much more efficiently than imperative XML.
  - Material 3: We selected androidx.compose.material3 to leverage the latest Google design standards, ensuring the app looks modern and is accessible by default (e.g., easy scaling of touch targets).
  - Future-Proofing: Google has shifted primary support to Compose; choosing it ensures we have access to the latest updates and library versions.

#### 3. Location Services
- Investigated: Android Framework Location API, Google Play Services Fused Location Provider.
- Selected: Fused Location Provider (play-services-location)
- Justification:
  - Battery Efficiency: The Fused Location Provider manages various sensors (GPS, Wi-Fi, Cell) to find the most power-efficient way to track the user during shuttle trips.
  - API Ease of Use: It provides a much simpler "high-level" API compared to the raw Android LocationManager, which requires significant boilerplate to handle provider switching.

#### 4. Concurrency & Background Processing
- Investigated: RxJava, Kotlin Coroutines.
- Selected: Kotlin Coroutines (kotlinx-coroutines-android)
- Justification:
  - Idiomatic Kotlin: Coroutines are the native way to handle concurrency in Kotlin. Since our project is 100% Kotlin, it prevents the "callback hell" associated with traditional async tasks.
  - Lightweight: Crucial for parsing large GeoJSON building files on an IO dispatcher without freezing the UI (main) thread during campus switching.

#### 5. Data Parsing & Networking
- Investigated: Jackson, Gson, Kotlin Serialization, org.json.
- Selected: org.json (for GeoJSON) & Kotlin Serialization (for APIs)
- Justification:
  - GeoJSON Compatibility: The Google Maps Utility library expects JSONObject, making org.json the most direct path for our building data.
  - Type Safety: We chose Kotlin Serialization for future Calendar API integration because it is type-safe and significantly faster than Gson or Jackson on Android.
---

## Diagram Hosting

All diagrams can be created using online tools such as:
- [draw.io](https://draw.io)
- [Lucidchart](https://www.lucidchart.com)
- [PlantUML](https://plantuml.com)