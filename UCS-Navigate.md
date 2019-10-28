# 1 Navigation of the App

## 1.1 Description
>short description 

# 2 Flow of Events
## 2.1 Basic Flow
- User does smth
- step by step what happens

### 2.1.1 Activity Diagram
![Activity Diagram for Navigation](xxx.png)

### 2.1.2 Mock-up
![Mock-up for Navigation](xxx.png)

### 2.1.3 Narrative
```gherkin
Feature: Navigate the App

  Background:
    I started the application

  Scenario: open new operation dialog
    Given I am on the "main" page
    When I press the "start game" button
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
The user has to start the app and he has to be at the menu page.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
Every Item that gets added to a Menu and links to another Activity will have to receive a Scenario or Flow
