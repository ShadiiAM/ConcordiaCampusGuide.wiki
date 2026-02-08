# Refactoring Report

## Overview
Brief description of the refactoring efforts across all the sprints and throughout development. This keeps track of changes made to keep our code maintainable and easily readable.

## Motivation
Some of the problems that existed in our code include factors such as copied UI code throughout the document to perform the same task across different screens. The most egregious offender or worst case was the reuse of the navigation Bar UI code. The code was simply copied to fit across different screens to perform and look the same.

## Refactoring Techniques Used
- Replace Duplicated Code with Method Call: named the function and had it referenced instead of rewritten across different pages.

- Replace Duplicated Code with Parameterized Method: The content of the navbar that was changeable across pages was refactored into a parameter with alterable modifiers.

- Centralization of Shared Logic: the code is now only called once in the mainActivity page, but still affects all desired screens
----------------------------------

## Example Code:

Before
-------------------
<img width="560" height="777" alt="image" src="https://github.com/user-attachments/assets/f3441970-ec3e-452d-95ca-2d294814978c" />


After
--------------------
<img width="535" height="331" alt="image" src="https://github.com/user-attachments/assets/38d2dd06-5a26-4905-9258-39b7d0fbaae8" />


## Impact

The changes resulted in many benefits:
- Easier testing: centralized logic can be tested once instead of per screen
- Improved consistency: UI behavior and styling remain uniform across the app
- Higher maintainability: changes to new UI code will now propagate automatically to all screens
- Better readability: screens are shorter and focus only on their unique content

## Verification
In order to ensure that no changes altered the functionality of the system, all code had to be properly refactored and re-referenced. Then the unit tests and espresso tests previously written would have to pass and accomplish the same checks. Finally, a human-controlled test would be run to make sure that the app still looks the same as previously and still has the same functionality by going through the app on an emulator and looking for any differences.

Once all these tests passed, that confirms the refactoring didn't mess up any functionality or change the app end result except through removing difficult-to-maintain and hard-to-read code.