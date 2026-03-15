# 7. Defect Tracking Report

## Overview

All bugs and defects are tracked as GitHub issues with the label "bug". This page provides links to bug reports organized by sprint and release.

## Bug Reporting Process

### Creating Bug Reports

Each bug report should include:

1. **Clear Title**: Concise description of the issue
2. **Steps to Reproduce**: Detailed steps to recreate the bug
3. **Expected Behavior**: What should happen
4. **Actual Behavior**: What actually happens
5. **Environment**: Device, OS version, app version
6. **Screenshots/Videos**: Visual evidence when applicable
7. **Severity**: Critical, High, Medium, Low
8. **Priority**: P0 (Blocker), P1 (High), P2 (Medium), P3 (Low)

### Bug Labels

- `bug`: General bug label
- `critical`: Bugs that block major functionality
- `regression`: Previously working feature now broken
- `wontfix`: Decided not to fix
- `duplicate`: Duplicate of another issue

---

## Release 1

### Sprint 1 Bug Reports

**Duration**: Jan 12 - Jan 25, 2026

**Summary**:
- Total Bugs: 0
- Fixed: 0
- Remaining: 0

---

### Sprint 2 Bug Reports

**Duration**: Jan 26 - Feb 8, 2026

- [Old pin marker remains on SGW campus and persists across campus switches](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/146)  `Medium`  `Functionality` `Fixed`
  - **Description:** An old (legacy) map pin with an outdated design is staying visible on the SGW Campus. It does not go away when switching between campus (Loyola/SGW) back and forth.

  - **Steps to reproduce:** Launch the app -> Wait for the SGW map to fully load -> Old pin maker appears -> Switch to Loyola Campus -> Switch back to SGW Campus -> Pin still appearing

  - **Root cause:** A marker was hardcoded directly on the `onMapReady()`, so it could not be removed by the overlay system when switching campus.

  - **Fix:** remove from `onMapReady()` the hardcoded `addMarker()`

 - **Fixing PR:** [#152](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/152)

  - **Device:** Pixel 9A (Emulator), Android 14



- [At max Text size value, "Directions" doesn's fit in the bottom menu](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/147)  `Low` `UI/UX`

  - **Description:** When setting the font size to maximum in the accessibility settings, the word "Directions", found in the bottom navigation bar, doesn't fit and the 's' gets pushed to a new line.

  - **Steps to reproduce:** Go to accessibility settings -> Set the font size to maximum -> Go back to the main menu screen -> "Directions" is split across two different lines

  - **Root cause:** The nav bar labels did not have a maximum text size limit. Therefore, they were overflowing at large font sizes

  - **Device:** Google Pixel 8, Android 16

- [User settings page renders too high when accessed from map screen, blocking back button](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/148)  `High` `UI/UX`

  - **Description:** When opening the user settings from the map screen, the page's content is pushed too high, which covers the back button and makes it impossible to go back. Opening the same page from the home screen works fine.

  - **Steps to reproduce:** Launch the app -> Go to the map screen -> Tap the 'Account' icon -> Page content is too high and the back button gets blocked

  - **Root cause:** The map screen was not properly applying the padding for the system bars. The settings page layout would shift upward compared to when it was opened from the home screen

  - **Device:** Pixel 9A (Emulator), Android 14

- [Screen ocasionally gets stuck and shakes when accessing building information pop up](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/160)  `Low` `UI/UX`
  - **Description**: When opening the information pop up menu in the extended view, if the view is capable of filling the screen there is a chance that swiping upwards causes the menu to shake uncontrollably
  - **Steps to reproduce the bug**: Open the app -> Open the map -> Click on a building -> Tap the View More Button -> Swipe up from the top part of the building until it starts shaking.
  - **Fix**: [#175](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/175) refactored the app to make the map screen composable and removed all map markers as there was too much clutter. This inadvertently fixed the issue.
- [Clicking on polygon's markers does not display the building informations](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/168)  `Medium` `Functionality`
  - **Description**: Clicking on polygon's markers does not display the building information, as opposed to clicking on the polygons directly.
  - **Steps to reproduce the bug**: Open the app -> Open the map -> Click on a building's marker -> The information does not display
  - **Fix**: [#175](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/175) refactored the app to make the map screen composable and removed all map markers as there was too much clutter. This fixed the issue as there were no longer any map markers.
- [When changing building, the old highlighted one stays highlighted](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/169)  `Medium` `Functionality`
  - **Description**: When changing building, the old highlighted one stays highlighted. This does not happen if the user steps outside than enter another building. Only happens when the user step from one building directly into an other.
  - **Steps to reproduce the bug**: Open the app -> Open the map -> Accept the location permissions -> Set the location to one building -> Set the location to another building -> The 2 are highlighted
  - **Fix**: [#172](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/172) was made to fix the issue by modifying the code to reset all overlays to default style before checking which building is hit.

**Summary**:
- Total Bugs: 6
- Fixed: 1
- Remaining: 5

---

## Release 2

### Sprint 3 Bug Reports

#### Original New Bugs:

- [User settings does not save after closing app bug](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/173)  `Medium` `UI/UX` `Fixed`
  - **Description**: After changing accessibility settings (such as font size, bold text, colorblind mode, etc.) and closing the application, the accessibility settings will reset to default when launching the app again.
  - **Steps to reproduce the bug**: Open the app -> Go to the accessibility screen -> change the settings -> close the application -> relaunch the application -> settings will be back to default (before they were modified)
  - **Root Cause**: no persistence, therefore the application resets all settings values to default on launch
  - **Fix**: DataStore persistence was implemented. The settings are now saved whenever they are changed and are loaded on launch. The file `AccessibilityPreferencesTest.kt` was added to test and verify persistence.
  - **Device**: Every devices) 



- [Clicking on Map Markers creates a GoogleMaps Hyperlink Button](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/179)  `Low` `UI/UX`
  - **Description**: Tapping a map marker causes Google Map's deeplink button to appear at the bottom-right of the screen. If accidently clicked, this will result in the user exiting the app.

  - **Steps to reproduce the bug**: Go to the map's screen -> Search "Concordia University" -> Press Enter -> Tap/click a map marker -> Google map button appears at the bottom-right corner of the screen

  - **Device**: Pixel 3, Android 16 (API 36) 

  - **Fix:** No fix yet, to be implemented



- [Accessibility direction buttons are open by default when loading the app](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/180) `Low` `UI/UX`

  - **Description:** The accessibility direction controls are fully expanded whenever the application loads, regardless of the state they were previously left in by the user

  - **Steps to reproduce:** Open the application -> Wait for the map screen to fully load -> The accessibility directional buttons are already expanded

  - **Device**: Every device

  - **Fix:** No fix yet, to be implemented




- [Accessibility direction button open when switching between tabs](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/181) `Low` `UI/UX`
  - **Description**: Once the user returns to the map menu, the accessibility navigation buttons open regardless on whether or not they were open before.
  - **Steps to reproduce the bug**: Open the app -> Go to the map page -> Ensure the accessibility controls are closed -> leave the map page to any other page/tab -> Go back to the map page -> Observe how the accessibility controls are expanded/opened
  - **Root Cause**: The accessibility buttons are coded to be open by default.
  - **Fix**: No fix yet, to be implemented.


- [Calendar Page UI is not visible when loaded in phone emulator](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/186) `Medium` `UI/UX` `Functionality`
    - **Description**: When running just the software emulator, the UI in the calendar page is visible. It is covered when the app is run in a phone emulator with the actual phone borders. This renders the functionality of the date picker useless.
  - **Steps to reproduce the bug**: Open the app -> Go to the calendar screen
  - **Fix**: No fix yet, to be implemented.

#### Bugs fixed from previous sprint(s):

- [At max Text size value, "Directions" doesn's fit in the bottom menu](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/147)  `Low` `UI/UX` `Fixed`
  - **Fix:** Implemented text scaling constraints via the `AccessibleText()` component. The navigation labels now correctly scale and remain fully readable, even at maximum font size.
  - **Fixing PR:** [#177](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/177) — Commit `c3c9156` – *Fix font sizing so it fits correctly*


- [User settings page renders too high when accessed from map screen, blocking back button](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/148)  `High` `UI/UX` `Fixed`
  - **Fix:** Ensured consistent Scaffold configuration across all navigation paths and applied proper system bars padding, regardless of the origin screen.
 
  - **Fixing PR:** [#177](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/177)

- [When changing building, the old highlighted one stays highlighted](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/169) `Medium` `Functionality` `Fixed`
  - **Description**: When a user moves directly from one building to another without going outside first, both buildings would remain highlighted at the same time instead of only the current one.
  - **Steps to Reproduce**: Open the map → Accept location permissions → Set location to one building → Set location to another building directly → Both buildings are now highlighted.
  - **Root Cause**: The map overlay reset logic only triggered when a user left a building to an outdoor area. Moving directly between buildings would skip the de-highlight step, leaving the previous building's overlay active.
  - **Fix**: All polygon overlays are now reset to their default style before evaluating which building the user is currently in, ensuring only one building is highlighted at a time.
  - **Fixing PR**: [#172 – fix(map): old building no longer stays highlighted on direct building switch](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/172) — Commit `b307aff`




**Summary**:
- Total Bugs: 8
- Fixed: 3
- Remaining: 5

---

### Sprint 4 Bug Reports

#### Bugs persisting from previous sprint(s):
- [Calendar Page UI is not visible when loaded in phone emulator](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/186) `Medium` `UI/UX` `Functionality`
- [Accessibility direction buttons are open by default when loading the app](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/180) `Low` `UI/UX`
- [Accessibility direction button open when switching between tabs](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/181) `Low` `UI/UX`

#### Bugs fixed from previous sprint(s):

- [User settings does not save after closing app bug](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/173)  `Medium` `UI/UX` `Fixed`
  - **Fix:** Implemented proper data persistence for user settings using SharedPreferences/DataStore and ensured settings are saved immediately when changed. Then added proper initialization to load saved settings on app launch
  - **Fixing PR:** [#177](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/177)

- [Clicking on Map Markers creates a GoogleMaps Hyperlink Button](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/179)  `Low` `UI/UX`

#### New Original bugs found:
- None were found this sprint

**Summary**:
- Total Bugs: 5
- Fixed: 2
- Remaining: 3

---

## Release 3

### Sprint 5 Bug Reports

#### Bugs fixed from previous sprint(s):
- [Calendar Page UI is not visible when loaded in phone emulator](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/186) `Medium` `UI/UX` `Functionality` `Fixed`
  - **Fix:** Refactored the code, making the calendar page anchored to the bottom of the screen and added spacers to mitigate issues with varying phone types. 
  - **Fixing PR:** [#201](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/201)

- [Accessibility direction buttons are open by default when loading the app](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/180) `Low` `UI/UX` `Fixed`

  - **Fix:** Set visibleControls variable as false.
 
  - **Fixing PR:** [#216](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/216)
- [Accessibility direction button open when switching between tabs](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/181) `Low` `UI/UX` `Fixed`
 
  - **Fix:** Introduced view model that stores visibleControls boolean value outside map screen to maintain between screen switches.
  - **Fixing PR:** [#216](https://github.com/ShadiiAM/ConcordiaCampusGuide/pull/216)

**Summary**:
- Total Bugs: 3
- Fixed: 3
- Remaining: 0

---

### Sprint 6 Bug Reports

**Summary**:
- Total Bugs: TBD
- Fixed: TBD
- Remaining: TBD

---

## Bug Analysis

### Common Bug Categories

- Functionality 
- UI/UX

### Root Cause Analysis

[Old pin marker remains on SGW campus and persists across campus switches](https://github.com/ShadiiAM/ConcordiaCampusGuide/issues/146)   
A static marker was left in the OnMapReady Callback method causing it to create a persistant marker.
<img width="773" height="213" alt="image" src="https://github.com/user-attachments/assets/dc1e7101-a3ec-43fc-8313-628fd2d4db77" />


### Prevention Strategies

---

## Bug Severity Definitions

### Critical (P0)
- Application crashes
- Data loss
- Security vulnerabilities
- Complete feature failure

### High (P1)
- Major functionality broken
- Significant user impact
- No workaround available

### Medium (P2)
- Feature partially broken
- Workaround available
- Moderate user impact

### Low (P3)
- Minor issues
- Cosmetic problems
- Low user impact
- Nice-to-fix items

---

## Metrics

Defects by Status

| Status | Count |
| ------------- | ------------- |
| Total Defects | 11 |
| Open Defects  | 4 |
| Fixed Defects | 7 |
| Reoppened Defects | 0 |
| Closed Defects | 7 |
| Won't Fix | 0 |

Defects by Severity

| Severity | Count |
| ------------- | ------------- |
| Critical | 0 |
| High  | 1 |
| Medium | 5 |
| Low  | 5 |

Defect by category

| Type | Count |
| ------------- | ------------- |
| UI/UX | 7 |
| Functionality| 3 |
| Both | 1 |

### Bug Trends



### Quality Goals

- Fix all P0 bugs before sprint end
- Fix 90%+ of P1 bugs before sprint end
- Maintain low regression rate (<5%)
- Reduce average time to fix

---

## All Bugs

[View All Open Bugs](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=is%3Aissue+is%3Aopen+label%3Abug)

[View All Closed Bugs](https://github.com/ShadiiAM/SOEN390-Project-W26/issues?q=is%3Aissue+is%3Aclosed+label%3Abug)