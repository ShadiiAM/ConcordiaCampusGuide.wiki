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

*To be added*

Class diagrams will follow object-oriented design principles:
- Include abstraction where needed
- Design classes to depend on abstractions
- Reduce overall system coupling
- Make the design easier to extend

Class diagrams may be split into smaller sub-diagrams based on package/component structure.

**Note**: If the design does not follow object-oriented paradigm, alternative diagrams will be used after consulting with the course instructor.

---

## 4.6 Design Patterns

*To be documented as design patterns are implemented*

This section will present design patterns implemented in the design, including:
- Gang of Four patterns
- Concurrency patterns
- Security patterns
- Framework-specific patterns (Android patterns)

Each pattern will include:
- Justification for its use
- Extension mechanisms it provides
- How it benefits the software evolution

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

*To be filled with detailed research on alternative libraries*

For each major functionality, multiple library options will be researched and compared based on:
- **Familiarity**: Team experience with the library
- **Security**: Known vulnerabilities and security practices
- **Update Frequency**: Active maintenance and recent releases
- **Ease of Use**: API clarity and documentation quality
- **Cost**: Licensing fees and usage costs
- **Community Support**: Stack Overflow presence, GitHub stars, etc.

#### Google Maps SDK Alternatives
*Research to be documented*

#### Firebase Alternatives
*Research to be documented*

#### Navigation Library Options
*Research to be documented*

---

## Diagram Hosting

All diagrams can be created using online tools such as:
- [draw.io](https://draw.io)
- [Lucidchart](https://www.lucidchart.com)
- [PlantUML](https://plantuml.com)

Links to diagrams will be provided here with public access for the instructor.