# Common
### filter-drop-down.component.tsx
A component that renders a drop down menu to filter for question type. Currently also can conditionally render another drop down menu for a specified location if location is chosen as the question type. This is the starting point for the filters

### location-filter-drop-down.component.tsx
Renders only a location drop down menu. Abstracted this out from the filter-drop-down.component.tsx to make the filter more modular and serves as a foundation for how the filter should be constructed

### locationsList.tsx & questionTypeList.tsx
These lists serves as items to map to the menu items in the dropdown menu

***

# location-questions & revature-questions
### location-questions.component.tsx & revature-questions.component.tsx
These serve as dedicated pages to show all questions that has been passed through each respective filter