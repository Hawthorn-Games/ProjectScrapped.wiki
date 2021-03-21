# Gameplay
Code Blocks are the nodes that the player can use to reprogram the behaviour of [[Editable Objects]]. These are available in the player’s inventory. They are a finite resource, the player can’t “spawn” an infinite amount of Code Blocks from their belt, if they need a specific Code Block and they don’t have it they will need to scavenge it from [[Editable Objects]]. Each Code Block has a different impact on the energy use of [[Editable Objects]] depending on their “complexity”. Code Blocks are grouped into three different categories.
1. **Variables/Tags**: This category of Code Blocks is used to define entities within the world such as “Enemy X”, “Character Y”, “Player” so that an Editable Object is aware of those entities and modifies its behaviour accordingly. (Example: “| If  ⇒  Enemy X ⇒  Engage ⇒   Shoot  | If  ⇒  Player ⇒  Disengage |”)
2. **Flow of Control**: This category of Code Blocks is used to control how and when the other Code Blocks will be called. This category will be formed by classic programming statements such as “Ifs”, “While” or “For”.
3. **Actions**: When the logic calls an “Action” Code Block, the [[Editable Objects]] will perform their own implementation of that action.

# Code Block List
## Flow Of Control
| Name     | Energy Use | Description                                                                                                                       | Variables                                              |
| -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| For Loop | -          | The player can insert other Code Blocks inside a For Loop to repeat them for the number of times specified in the For Loop itself | Repeats (Open Input)                                   |
| If/Else  | -          | The player can choose whether to run code inside an If block, depending on wethere the statement is true or false                 | Facing [Tag], Next To [Tag], Above [Object], Can [Perform Action] |
### If/Else specifics
- **Facing/NextTo [Tag]**
	- Empty Space
	- Pushable/Pullable
	- Hittable
	- Placeable
	- Color (Golems, Wheelbarrows)
- **Above [Object]**
	- Empty Space
	- Button 
- **Can [Perform Action]**
	- Move
		- Forward
		- Backward
		- Right
		- Left
## Actions
| Name         | Energy Use | Description                                                      | Variables         |
| ------------ | ---------- | ---------------------------------------------------------------- | ----------------- |
| Wait         | -          | The object doesn't do anything for this call                     | -                 |
| Move         | -          | The object moves in a straight line the specified direction      | Forward, Backward |
| Rotate       | -          | The object stands in place and rotate in the specified direction | Left, Right       |
| Push/Pull    | -          | Object Specific, see [[Golems]]                                  | Push, Pull        |
| Grab/Release | -          | Object Specific, see [[Golems]]                                  | -                 |
| Hit          | -          | Object Specific, see [[Golems]]                                  | -                 |
| Place        | -          | Object Specific, see [[Golems]]                                  | -                 |
| Change Color | -          | Object Specific, see [[Golems]]                                  | -                 |

### Object Implementations
The table below shows what objects "accept" certain actions to be executed on them. Visit the object's pages to read about the specific implementations of such functions.

| Object                           | Grab | Push/Pull | Hit | Place | Change Color |
| -------------------------------- | ---- | --------- | --- | ----- | ------------ |
| [[Golems]]                       | X    | X         |     |       | X            |
| [[Pillars]]                      | X    | X         |     |       |              |
| [[Tree Stumps]]                  |      |           | X   |       |              |
| [[Log Transporters]]             | X    | X         | X   | X     |              |
| [[Logs]]                         | X    | X         | X   |       |              |
| [[WheelBarrows (ex Data Holes)]] | X    | X         |     |       | X            |
