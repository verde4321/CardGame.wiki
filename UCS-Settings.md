# 1 Change of Configuration Options

## 1.1 Description
>short description 

# 2 Flow of Events
## 2.1 Basic Flow
- User does smth
- step by step what happens

### 2.1.1 Activity Diagram
![Activity Diagram for Settings](xxx.png)

### 2.1.2 Mock-up
![Mock-up for Settings](xxx.png)

### 2.1.3 Narrative
```gherkin
Feature: Change Settings

  Background:
    I started the application

  Scenario: open new operation dialog
    Given I am on the "Settings" page
    When I press the "color" button
    Then something happens
```

<!---
## 2.2 Alternative Flows
(n/a)
-->

# 3 Special Requirements
(n/a)

# 4 Preconditions
## 4.1 Starting the application
The user has to start the app and has to have navigated to the Settings menu.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
Every Item that gets added to the Settings will have to receive a Scenario or Flow
