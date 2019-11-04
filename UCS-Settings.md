# 1 View and Change of Settings

The Use Case "View/Change Settings" is a collection of Use Cases individual to each Setting that can be viewed and or changed.  
This includes inter alia, Display Options, Legal Texts and Account Options.

# 2 Flow of Events
The following flows assume the User is currently viewing the Settings Menu

## 2.1 Change Language Flow
- User selects "Change Language" Option
- User gets presented a List of supported Languages.
- User selects a Language
- Language gets changed if it is not identical to the one currently in use
- User gets returned to the Settings Menu

The User can cancel the Flow and return to the Settings Menu at any Point before selecting a new Language.

## 2.2 View Privacy Policy Flow
- User selects "View Privacy Policy" Option
- User gets shown the Privacy Policy of the Application.
- User can optionally click on a link referring them to the Privacy Policy of Google and returns to the Privacy Policy of the Application afterwards
- User closes the Privacy Policy of the Application and returns to the Settings Menu

The User can cancel the Flow and return to the Settings Menu or close the Application at any Point.

## 2.3 Logout Flow
- User selects "Logout" Option
- The User is asked to confirm this action with a prompt
- The Application contacts the Server to request an invalidation of the current accessToken linked to the Account
- If the invalidation is successful the User gets logged out of the Account
- If the invalidation fails the User gets shown an Error Message informing him of the Reason 

The "Logout" Option is only available if the User is currently logged in with an account, it is grayed out otherwise.  
The User can abort the Flow using the confirmation Prompt.

## 2.4 Edit Account Flow
- User selects "Edit Account" Option
- The User is asked to Enter a new Username with a prompt
- The Application contacts the Server to request a change of the Username of the Account
- If the change is successful the User is returned to the Settings Menu
- If the change fails the User gets shown an Error Message informing him of the Reason 

The User can abort the Flow using the confirmation Prompt.

## 2.5 Change Color Scheme Flow
- User selects "Change Color Scheme" Option
- User gets presented a List of available Color Schemes.
- User selects a Color Scheme
- Color Scheme gets changed if it is not identical to the one currently in use
- User gets return to the the Settings Menu

The User can cancel the Flow and return to the Settings Menu at any Point before selecting a new Color Scheme.

# 3 Activity Diagrams
The Activity of the Collecting Use Case:  
![](uml/settings/UCS-Settings-UC.png "Activity Diagram for Settings")  

The Activity Diagrams for the specific Use Cases:  
![](uml/settings/UCS-Settings-Language.png "Activity Diagram for Change Language")
![](uml/settings/UCS-Settings-PP.png "Activity Diagram for View Privacy Policy")
![](uml/settings/UCS-Settings-Logout.png "Activity Diagram for Logout")
![](uml/settings/UCS-Settings-Account.png "Activity Diagram for Edit Account")
![](uml/settings/UCS-Settings-Color.png "Activity Diagram for Change Color Scheme")

<!---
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
-->

<!---
## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)
-->

# 4 Preconditions
## 4.1 Starting the application
The user has to start the app and has to have navigated to the Settings menu.

<!---
# 5 Postconditions
(n/a)
-->
 
# 5 Extension Points
Every Item that gets added to the Settings will have to receive a Scenario or Flow
