Code Blocks are the nodes that the player can use to reprogram the behaviour of an object. These are available in the player’s inventory. They are a finite resource, the player can’t “spawn” an infinite amount of Code Blocks from their belt, if they need a specific Code Block and they don’t have it they will need to scavenge it from an Editable Object. Each Code Block has a different impact on the energy use of Editable Objects depending on their “complexity”. 
Code Blocks are grouped into 3 different categories.

## 1. Variables/Tags
This category of Code Blocks is used to define entities within the world such as “Enemy X”, “Character Y”, “Player” so that an Editable Object is aware of those entities and modifies its behaviour accordingly. (Example: “| If  ⇒  Enemy X ⇒  Engage ⇒   Shoot  | If  ⇒  Player ⇒  Disengage |”)
## 2. Flow of Control
This category of Code Blocks is used to control how and when the other Code Blocks will be called. This category will be formed by classic programming statements such as “Ifs”, “While” or “For”.
## 3. Actions
When the logic of an Editable Object calls an “Action” Code Block, the Object will perform its own implementation of that action.

# Code Block List
## For Loop
Type: Flow Of Control
Energy use: -
Description: the player can insert other Code Blocks inside a For Loop to repeat them for the number of times specified in the For Loop itself  
