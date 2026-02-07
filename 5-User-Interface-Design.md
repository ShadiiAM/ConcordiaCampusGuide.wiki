# 5. User Interface Design

## 5.1 Personas

User personas represent potential users of the Campus Guide application and describe tasks they will perform.

### Persona 1: Regular Student (Tech-Savvy)

**Name**: Sarah Chen
**Age**: 20
**Program**: Computer Science, 3rd year
**Tech Proficiency**: High

#### Background
Sarah is a regular Concordia student who frequently moves between SGW and Loyola campuses for her classes. She's comfortable with technology and uses her smartphone for most daily tasks.

#### Goals
- Quickly navigate to her next class
- Find the fastest route between buildings
- Discover nearby coffee shops between classes
- Access building information efficiently

#### Tasks
- View campus maps and building locations
- Get directions to next class automatically
- Switch between SGW and Loyola campus views
- Find shuttle schedules and stops

---

### Persona 2: New Student / Visitor

**Name**: Alex Thompson
**Age**: 18
**Background**: First-year student, unfamiliar with campus

#### Background
Alex just started at Concordia and finds the campus overwhelming. They often get lost trying to find their classrooms and don't know where campus facilities are located.

#### Goals
- Never be late to class
- Learn campus layout quickly
- Find essential facilities (library, cafeteria, washrooms)
- Understand how to move between campuses

#### Tasks
- Search for buildings by name
- Follow step-by-step navigation
- View building information and photos
- Locate points of interest

---

### Persona 3: Student with Disability

**Name**: Jordan Martinez
**Age**: 22
**Mobility**: Uses wheelchair
**Tech Proficiency**: Medium

#### Background
Jordan is a business student who uses a wheelchair. They need to ensure routes are accessible and avoid stairs. They require extra time to navigate between classes.

#### Goals
- Find accessible routes only
- Identify elevator locations
- Avoid stairs and obstacles
- Plan routes with sufficient time buffer

#### Tasks
- Enable accessibility mode for routing
- View accessible entrance locations
- Find elevators on indoor maps
- Get notifications for extra travel time needed

---

### Persona 4: International Student

**Name**: Yuki Tanaka
**Age**: 23
**Language**: English as second language
**Tech Proficiency**: Medium

#### Background
Yuki is an international student from Japan. While their English is good, they sometimes need extra clarity in navigation instructions.

#### Goals
- Understand directions clearly
- Navigate without language barriers
- Learn campus terminology
- Feel confident finding locations

#### Tasks
- Follow visual navigation cues
- View building photos and landmarks
- Access simple, clear instructions
- Use map-based navigation

---

### Persona 5: Faculty / Staff

**Name**: Dr. Robert Kim
**Age**: 45
**Role**: Professor
**Tech Proficiency**: Medium

#### Background
Dr. Kim teaches at both campuses and frequently has meetings in different buildings. He needs efficient navigation to manage his tight schedule.

#### Goals
- Navigate quickly between offices
- Find meeting rooms efficiently
- Optimize routes to save time
- Access building hours and contact info

#### Tasks
- Get directions to specific rooms
- View indoor floor maps
- Find shortest routes
- Access building contact information

---

## 5.2 Equity

### Accessibility Considerations

The Campus Guide application will be designed to be accessible to diverse user groups:

#### 1. Visual Impairments

**Colorblind Users**
- Avoid relying solely on color to convey information
- Use patterns, icons, and text labels in addition to colors
- Provide high contrast mode
- Test with colorblind simulation tools

**Blind Users**
- Full screen reader support (TalkBack on Android)
- Meaningful content descriptions for all UI elements
- Audio navigation instructions
- Haptic feedback for key actions

#### 2. Hearing Impairments

**Deaf Users**
- Visual indicators for all audio alerts
- Text-based notifications
- Visual turn-by-turn directions
- Vibration alerts for important events

#### 3. Motor Impairments

**Users with Hand Injuries or Limited Dexterity**
- Large tap targets (minimum 48x48 dp)
- Swipe gestures as alternatives to precise taps
- Voice input for search
- Adjustable UI element sizes

**Wheelchair Users**
- Accessibility-focused routing mode
- Elevation information on routes
- Accessible entrance identification
- Elevator and ramp locations

#### 4. Cognitive Considerations

**Users with Cognitive Disabilities**
- Simple, clear language
- Consistent UI patterns
- Step-by-step instructions
- Visual aids and icons

#### 5. Literacy and Language

**Users with Limited Literacy**
- Icon-based navigation
- Visual wayfinding
- Minimal text when possible
- Clear pictographic symbols

**Non-Native English Speakers**
- Clear, simple English
- Visual navigation cues
- Landmark-based directions
- Consistent terminology

#### 6. Economic Accessibility

**Users with Limited Data Plans**
- Offline map caching
- Low-data mode option
- WiFi-preferred downloads
- Data usage indicators

---

## 5.3 Mockups

UI mockups will be created for each user story planned for implementation in each sprint.

### Requirements for Mockups

Each mockup must include:
- Annotations explaining functionality of all buttons, inputs, and outputs
- UI variations based on different personas
- Links to related user stories
- Screen flow diagrams showing navigation
- Accessibility features highlighted

### Sprint 2 Mockups
[Mockups US 1.1](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-1-1_mockups.pdf)

[Mockups US 1.2](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-1-2_mockups.pdf)

[Mockups US 1.3](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-1-3_mockups.pdf)

[Mockups US 1.4](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-1-4_mockups.pdf)

[Mockups US 1.5](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-1-5_mockups.pdf)

[Mockups US 2.1](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-2-1_mockups.pdf)

[Mockups US 2.4](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/US-2-4_mockups.pdf)


#### Mockup Tools

Mockups will be created using:
- Figma

### Product Owner Feedback

#### Feedback Round 1
- Feedback for mockups done for US 1.1 and 1.3: the navigation buttons (arrows to move up/down/right/left) clutters the screen too much. PO suggested to make the buttons optional or retractable.

- Feedback for mockups done for US 1.5: building information pop-up that appears after pressing on a building pin should contain more information. The current ui contained name of building, code of building, and accessibility features of the building. PO suggested we add opening hours.

- Feedback for mockups done for US 2.4: on the map page, user should be able to re-center themselves based on their current location. PO suggested adding a re-center location based on location.

#### Updates Based on Feedback
Updates can be found highlighted in red and labelled as `UPDATE after meeting with PO`.

[Updated mockups for US 1.1 and 1.3](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/%5BUPDATE%5DUS-1-1_mockups.pdf)

[Updated mockups for US 1.5](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/%5BUPDATE%5DUS-1-5_mockups.pdf)

[Updated mockups for US 2.4](https://github.com/ShadiiAM/ConcordiaCampusGuide/blob/main/Documentation/UI%20mockups/Sprint%201/%5BUPDATE%5DUS-2-4_mockups.pdf)

### Sprint 3 Mockups
[Mockups US 2.2](link)

[Mockups US 2.3](link)

[Mockups US 2.5](link)

[Mockups US 2.6](link)

[Mockups US 3.1](link)

[Mockups US 3.3](link)

[Mockups US 3.4](link)


#### Mockup Tools

Mockups will be created using:
- Figma

### Product Owner Feedback

#### Feedback Round 1
Coming after February 8th 2026

#### Updates Based on Feedback
Coming after February 8th 2026

---

## Design Guidelines

### Android Material Design

The application will follow Android Material Design guidelines for:
- Visual consistency
- Intuitive interactions
- Responsive layouts
- Accessibility standards

**Reference**: [Material Design Guidelines](https://material.io/design)

### Color Scheme

*To be defined*

### Typography

*To be defined*

### Iconography

*To be defined*