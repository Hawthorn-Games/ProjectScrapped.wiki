# ARCHERY
## Goals
- Accentuate the “Adventure” aspects of the game and provide simple combat challenges
- Create more interesting interactions for the player to use with the main mechanic
## Needs
The player’s character is able to use a bow to defend themselves in simple combat scenarios and eventually solve more complex puzzles later in the game. Although they will get better at archery the more they progress, at the beginning of the game they’re just rookies and as such they’re not really efficient at it. Plus, they have only one arrow!
For this mechanic we then need the ability for the player to aim a bow and shoot an arrow in the direction/location they desire, preventing them to shoot again until they recover the arrow. The arrow needs to damage enemies. 
## Constraints
This mechanic is not the focus of the core loop and should only provide additional combat goals on top of the puzzle-solving challenges.
## Features
### A Features (Required)
- The player right-clicks with the mouse, the character will immediately stop in place and start aiming
- The character aims and rotates in the direction of the player’s cursor relative to its position
- A straight white line emanates from the player, showing the trajectory of the arrow
- When the player releases the right mouse button, the character shoots the arrow in the aiming direction.
- If an enemy is hit by the arrow, they will take damage
- When the arrow lands, it stays where it landed until the player picks it up again
- The player is not able to shoot again until they recover the arrow
- To gain back the arrow the player either walks up to it or can recall it by keeping the right mouse button pressed.
### B Features (Desired)
- The player can access the chip of objects from a distance  by shooting the arrow at them. Maybe a power up?
### Reference
- [Titan Souls](https://www.youtube.com/watch?v=boNYezi1RR0)