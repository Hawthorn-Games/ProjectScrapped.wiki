# Notes
Check out the [First Flayable Playthrough](https://www.youtube.com/watch?v=ESpHL-Bgc0g) for a first implementation of the Logic Editing mechanic!
# Goals
- Allow the player to solve gameplay scenarios by editing the behaviour of game objects in a way that replicates basic programming patterns. A successful system would encourage lateral thinking, an iterative process and a feeling of improvement and optimisation.
- Create the feeling of “editing the game” through an engine interface
# Needs
## Initial Design
When the player interacts with [[Editable Objects]], a pop-up UI element displays the inside logic of the objects and on what rules they are currently operating on. The player can freely edit these rules by dragging [[Code Blocks]] from their inventory to the object’s interface and vice versa. An energy meter limits the amount of [[Code Blocks]] a certain object can have, this parameter is private to each object. The [[Code Blocks]] in the player’s inventory are automatically arranged and divided in sections. The [[Code Blocks]] in the object’s chip can be arranged by the player but they will only be “called” when they are connected to a form of input.

![image|600](https://user-images.githubusercontent.com/60530605/110259039-843b3d80-7f9d-11eb-9d21-2bf09d6945ed.png)

## V0.1.1.0
The [[Code Blocks]] will not need to be connected to any form of input, they will connect automatically as long as they are in the object's chip
## V0.1.2.0
We are switching to an holistic "[[Engine Mode]]", from which the player can open every object's chip. The player won't be interacting with objects directly anymore. 
# Constraints
- This is the foundational mechanic of the game and will drive the rest of development. This needs to "work" before many other processes start
# Reference
[Dreams (PS4)](https://www.youtube.com/watch?v=2PEKbFi-aWo&t=298s) (Opening Chips displays their internal logic)  
[Glitchspace](https://www.youtube.com/watch?v=YVHuoW42c_E) (Opening Chips displays their internal logic)  
[Rabbids Coding](https://www.youtube.com/watch?v=0SpiiPRYjWo&t=1484s) ([[Code Blocks]] that are arranged to give commands to objects)  
[Scratch](https://scratch.mit.edu/projects/editor/?tutorial=getStarted) (Engine with [[Code Blocks]] that can be arranged to give commands)  
# Extentions Ideas
- When the player imparts a new action to [[Golems]], a UI overlay is displayed on the ground that previews their entire programming
- The player can save snippets of codes that they created as their own [[Code Blocks]] for later re-use