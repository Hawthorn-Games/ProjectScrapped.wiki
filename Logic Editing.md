# Notes
Check out the [First Flayable Playthrough](https://www.youtube.com/watch?v=ESpHL-Bgc0g) for a first implementation of the Logic Editing mechanic!
# Goals
- Allow the player to solve gameplay scenarios by editing the behaviour of game objects in a way that replicates basic programming patterns. A successful system would encourage lateral thinking, an iterative process and a feeling of improvement and optimisation.
- Create the feeling of “editing the game” through an engine interface
# Needs
When the player interacts with [[Editable Objects]], a pop-up UI element displays the inside logic of the objects and on what rules they are currently operating on. The player can freely edit these rules by dragging [[Code Blocks]] from their inventory to the object’s interface and vice versa. An energy meter limits the amount of [[Code Blocks]] a certain object can have, this parameter is private to each object. The [[Code Blocks]] in the player’s inventory are automatically arranged and divided in sections. The [[Code Blocks]] in the object’s chip can be arranged by the player but they will only be “called” when they are connected to a form of input.
# Constraints
- This is the foundational mechanic of the game and will drive the rest of development. This needs to "work" before many other processes start
# Features
## A Features (Required)
- When the player interacts with an Editable Object it's Chip opens, along with the player's inventory
- The player can drag and drop [[Code Blocks]] from their Inventory to the Object's Chip and vice versa
- The object edited changes behaviour depending on the [[Code Blocks]] in it’s chip
## B Features (Desired)
- The mouse icon changes when the player is grabbing an object
- Automatically arrange [[Code Blocks]] in the player’s inventory
# Reference
[Dreams (PS4)](https://www.youtube.com/watch?v=2PEKbFi-aWo&t=298s) (Opening Chips displays their internal logic)  
[Glitchspace](https://www.youtube.com/watch?v=YVHuoW42c_E) (Opening Chips displays their internal logic)  
[Rabbids Coding](https://www.youtube.com/watch?v=0SpiiPRYjWo&t=1484s) (Code Blocks that are arranged to give commands to objects)  
[Scratch](https://scratch.mit.edu/projects/editor/?tutorial=getStarted) (Engine with Code Blocks that can be arranged to give commands)  
[Opus Magnum](https://www.youtube.com/watch?v=Uj689znjxpg) (Open-Ended puzzle design where the player turns inputs and manipulates them into different outputs in the most efficient way possible)