# 1 Create Multiplayer Game

<!--- ## 1.1 Description -->
The Use Case "Create Multiplayer Game" describes to Process use to setup a Multiplayer Game which may be joined by other Users of the Application.

# 2 Flow of Events
<!--- ## 2.1 Basic Flow -->
- User starts the Process by selecting the Option on the Main Menu
- User is asked which Type of Game should be played
- Selected Game determines Maximum Player amount
- If there is a AI available for the Selected Game the User may select to fill up free Spots with AI based Opponents
- At least 2 Users are required for a Multiplayer Game to start  
- Once enough Players are present the User may choose to start the Game

# 3 Activity Diagram
![](uml/UCS-Multiplayer.png "Activity Diagram for Settings")

<!---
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
-->
<!---
## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)
-->

# 4 Preconditions
## 4.1 Starting the application
The user has to start the app and he has to be in the main menu.

<!---
# 5 Postconditions
(n/a)
--> 
 
# 5 Extension Points
There are not Extension Points planned at the moment
