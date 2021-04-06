# Goals
- Allow the player to solve gameplay scenarios by editing the behaviour of game objects in a way that replicates basic programming patterns. A successful system would encourage lateral thinking, an iterative process and a feeling of improvement and optimisation.
- Create the feeling of “editing the game” through an engine interface
# Needs
## Initial Design
When the player selects an [[Editable Objects]] from their inventory in [[Engine Mode]], a pop-up UI element displays the inside logic of the objects and on what rules they are currently operating on. The player can freely edit these rules by dragging [[Code Blocks]] from their inventory to the object’s interface and vice versa. An energy meter limits the amount of [[Code Blocks]] a certain object can have, this parameter is private to each object's class. The [[Code Blocks]] in the player’s inventory are automatically arranged and divided in sections. The [[Code Blocks]] in the object’s chip can be arranged by the player but they will always start from the top, following downwards.

![image|600](https://user-images.githubusercontent.com/60530605/110259039-843b3d80-7f9d-11eb-9d21-2bf09d6945ed.png)
# Constraints
- This is the foundational mechanic of the game and will drive the rest of development. This needs to "work" before many other processes start
# Reference
## Opening Chips displays their internal logic
### Dreams
<iframe width="560" height="315" src="https://www.youtube.com/embed/2PEKbFi-aWo?start=289" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Glitchspace
<iframe width="560" height="315" src="https://www.youtube.com/embed/YVHuoW42c_E" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## [[Code Blocks]] that are arranged to give commands to objects
### Rabbids Coding
<iframe width="560" height="315" src="https://www.youtube.com/embed/0SpiiPRYjWo?start=1437" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Scratch
 <iframe width="560" height="315" src="https://www.youtube.com/embed/1jHvXakt1qw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

# Extentions Ideas
- When the player imparts a new action to [[Golems]], a UI overlay is displayed on the ground that previews their entire programming
- The player can save snippets of codes that they created as their own [[Code Blocks]] for later re-use