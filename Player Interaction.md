# Goals
- (==Outdated==) Allow the player to access a GameObject’s Chip and edit it’s properties
- Allow the player to speak to NPCs
- Allow the player to access Developer Comments
- Restrain the amount of GameObjects the player can access at any given moment, so as to create more interesting gameplay scenarios
# Needs
The player can approach an object in the world and press the Interaction Key (see [[Control Scheme]]) to start an Interaction, which is diverse depending on the object.
## List of Interactable Objects
| Object                    | Implementation            | Notes          |
| ------------------------- | ------------------------- | -------------- |
| [[Non Player Characters]] | Start [[Dialogue System]] |                |
| [[Editable Objects]]      | Start [[Logic Editing]]   | ==(Outdated)== |
# Constraints
- The object thas is currently selected needs to be clear. How does the player select what they want, if many interactable objects are close to each other?
# Features
## A Features (Required)
- The player has a cursor that can be moved around the screen
    - Player gets close to Object & has moused over it
    - The Object is outlined
    - Selectable sound effect plays
- Player clicks on the object
    - The player’s character turns toward the object
    - The player’s character interacts with the object
    - Interaction sound effect plays
## B Features (Desired)
# Reference
[Divinity: Original Sin II](https://www.youtube.com/watch?v=faMmAGy0ma0)
