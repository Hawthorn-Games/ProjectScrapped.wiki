# Goals
- Create an emotional connection between the player and fictional characters 
- Convey details about the world to the player
- Help the player with hints about puzzles and mechanics
# Needs
When the player [[Interaction|interacts]] with an [[Non-Player-Characters|NPC]] that supports it, dialogue will start.
The dialogue box changes depending on the type of NPC:
**Secondary Characters**: full dialogue is initiated, a character portrait, name and dialogue box will appear at the bottom of the screen. The player is locked into the conversation until the end of it and doesn't have control on the character anymore. 
![Dialogue](https://imgur.com/vPBuNjK)
**Tertiary Characters**:  the dialogue box will simply appear above their heads showing the entire line, the player has still control on the character. After an X amount of seconds without interaction, or when the player moves away from the character, the Dialogue Box fades away from the screen. Alternatively, if the character runs out of dialogue lines, dialogue ends and the option to interact again is shown.
![[Dialogue_Tertiary_Mockup.png]]
# Constraints
- Should be easy for the designers to set up dialogue, character names and portraits
# Features
## A Features (Required)
- Interacting with a NPC brings up a dialogue box. A box portrait and name of the character are also displayed on screen. The NPC automatically starts speaking.
- When the end of the phrase is reached the text stops and the game awaits input from the player
- The player can press anywhere on screen or press the interaction key to advance the dialogue, for more context refer to the dialogue chapter in the [[Control-Scheme]] page. If more lines need to be spoken then the next line will be displayed. Otherwise the dialogue will end and the overlay UI elements will disappear.
## B Features (Desired)
## Reference
### Full Dialogue System
[Hades](https://youtu.be/-2b7GGWNz54?t=643) (Minute 10:43)
### Tertiary NPCs Dialogue System
[World to the West](https://www.youtube.com/watch?v=e1olgt39Jjs&list=PLGKJJhcJXlNwcSxUD972UZSaYJ8R62RRd) (Minute 1:03)