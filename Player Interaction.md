# Goals
- (==Outdated==) Allow the player to access a GameObject’s Chip and edit it’s properties
- Allow the player to speak to NPCs
- Allow the player to access Developer Comments
- Restrain the amount of GameObjects the player can access at any given moment, so as to create more interesting gameplay scenarios
# Needs
The player can approach an object in the world and press the Interaction Key (see [[Control Scheme]]) to start an Interaction, which is different depending on the object.
## List of Interactable Objects
| Object                    | Implementation            | Notes             |
| ------------------------- | ------------------------- | ----------------- |
| [[Non Player Characters]] | Start [[Dialogue System]] |                   |
| [[Editable Objects]]      | Start [[Logic Editing]]   | (Outdated design) |
| [[Efficiency Doors]]             | Try to open Door          |                   |
| [[Developer Messages]]    | Read message              | Non priority                  |
# Constraints
- The object thas is currently selected needs to be clear. How does the player select what they want, if many interactable objects are close to each other?
# Features
## A Features (Required)

## B Features (Desired)
# Reference
[Divinity: Original Sin II](https://www.youtube.com/watch?v=faMmAGy0ma0)
