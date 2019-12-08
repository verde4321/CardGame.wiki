# 1 Basic Gameplay features

The Use Case "Basic Gameplay features" is a collection of Use Cases that if combined should allow a basic Game to be played.  

The Use Case Diagram of the Collecting Use Case:  
![](uml/gameplay/UCS_UC.png "Use Case Diagram for Settings")  

# 2 Flow of Events
The following flows assume the User is currently viewing the Game View

## 2.1 View Cards
- User is shown his Cards and any Cards or CardStacks currently on the Table

## 2.2 Move Cards
- User puts his finger on a card 
- User moves his finger 
- The Card follows the finger

## 2.2 Draw Cards
- User puts his finger on a CardStack which cards can be drawn from
- User moves his finger
- A Card is drawn from the Stack and placed under the finger
- Drawn Card can be moved around as specified in 2.2

## 2.3 Play Cards
- User can move a Card over a CardStack which cards can be placed upon
- The User removes his finger from the Touchscreen 
- The Card is added to the Stack

## 2.4 Clean Table
- User can move a Card anywhere
- The User removes his finger from the Touchscreen 
- The Card can not be placed at that Location 
- The Card returns to its original Location


# 3 Activity Diagrams
![](uml/gameplay/UCS_Cards.png "Activity Diagram for View Cards")  
![](uml/gameplay/UCS_Move.png "Activity Diagram for Move Cards")
![](uml/gameplay/UCS_Draw.png "Activity Diagram for Draw Cards")
![](uml/gameplay/UCS_Drop.png "Activity Diagram for Play Cards")
![](uml/gameplay/UCS_Clean.png "Activity Diagram for Clean Table")

<!---
## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)
-->

# 4 Preconditions
## 4.1 Navigation to the Game View
The user has to start the app and has to have navigated to the Game View.

<!---
# 5 Postconditions
(n/a)
 
# 5 Extension Points
Every Item that gets added to the Settings will have to receive a Scenario or Flow
-->
