# Goals
- Create an emotional connection between the player and fictional characters 
- Convey details about the world to the player
- Help the player with hints about puzzles and mechanics
# Needs
When the player uses the [[Player Interaction]] on [[Non Player Characters]] that support it, dialogue will start.
The dialogue box changes depending on the type of NPC:
## Secondary Characters
Full dialogue is initiated, a character portrait, name and dialogue box will appear at the bottom of the screen. The player is locked into the conversation until the end and doesn't have control on the character anymore. 

![Dialogue_Mockup|600](https://user-images.githubusercontent.com/60530605/109397827-a47d5380-7930-11eb-926d-6ec88a19bcf1.png)

## Tertiary Characters
The dialogue box will simply appear above the character's head showing the entire line, the player has still control on the character. After an X amount of seconds without interaction, or when the player moves away from the character, the Dialogue Box fades away from the screen. Alternatively, if the character runs out of dialogue lines, dialogue ends and the option to interact again is shown.

![Dialogue_Tertiary_Mockup|800](https://user-images.githubusercontent.com/60530605/109397832-b2cb6f80-7930-11eb-8b37-685a584ab926.png)

# Constraints
- Should be easy for the designers to set up dialogue, character names and portraits
# Features
## A Features (Required)
### Basic integration
- Interacting with [[Non Player Characters]] brings up a dialogue box. A box portrait and name of the character are also displayed on screen. The [[Non Player Characters]] automatically displays the sentence.
- The game awaits input from the player
- The player can press anywhere on screen or press the interaction key to advance the dialogue, specified in the [[Control Scheme]] page. If more lines need to be spoken then the next line will be displayed. Otherwise the dialogue will end and the overlay UI elements will disappear.
### Multi-Character Dialogue
- Two character can be speaking to each other, meaning that the designers can change the portrait, the name and the voice of the character speaking without ending the dialogue by assigning an ID to the speaker. 
### Triggering Admin Access
- The designers are able to trigger the unlocking of a new prefab when the dialogue ends (see [[Gaining Access to an Editable Object]]).
## B Features (Desired)
### Dynamic Camera
- When dialogue starts the camera gently zooms in the two characters interacting. The camera then goes back to its original place when dialogue ends.
- The position of the camera can be adjustable by designers but always has a "default" position
### Letter by letter
- Instead of display the whole sentence immediately, each line is slowly "written" by showcasing a single, new character every X seconds
- The player can jump to the end of the phrase by pressing the Interaction Key
### Animation
- Insteand of just popping up, the dialogue box enters the screen with an animation. It can slide from the bottom or the side of the screen, for example.
## Reference
### Full Dialogue System
[Hades](https://youtu.be/-2b7GGWNz54?t=643) (Minute 10:43)
### Tertiary NPCs Dialogue System
[World to the West](https://www.youtube.com/watch?v=e1olgt39Jjs&list=PLGKJJhcJXlNwcSxUD972UZSaYJ8R62RRd) (Minute 1:03)