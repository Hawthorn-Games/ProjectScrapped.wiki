# Goals
- An "all in one" UI tool: main menu, pause menu, gameplay interactions
- Reinforce the idea of the player "editing the game"
- Improve the UX by allowing the player an holistic approach to[[Logic Editing]]
# Needs
## Initial Design
The player can enter "Engine Mode" by pressing the Engine Mode Key on the keyboard, specified in the [[Control Scheme]] page. In this mode the player will get access to an **heavily** simplified version of a Game Engine User Interface, where they will able to perform various actions depending on context.
# Features
## A Features (Required)
### [[Logic Editing]]
#### Accessing Golems Chips
The player can access golems in Engine Mode. Do UI sketches before documenting.
#### Dynamic Camera
When the player is in a puzzle and they press the Engine Mode Key, the camera blends to an higher, zoomed out position to let the player get a better view of the puzzle. The camera is also detached from the [[Player Character]] and the player is able to pan across the room using the default Movement Keys.
### Main Menu
The player can use the Engine Interface as a Main Menu.

## B Features (Desired)
### [[Logic Editing]]
#### Accessing single objects
When the player enters Engine Mode, [[Editable Objects]] are highlighted. The player can click on any of them and when they do a tab showing the Chip of the object is displayed. The player can now edit the Chip of the single object, rather than their Class.
# Constraints
# Reference
## Unity Engine Interface
### Entire Engine UI  
![Engine Mode example](https://user-images.githubusercontent.com/60530605/109557708-5bfc9c00-7ad0-11eb-9cf8-79e5406dfbd8.png)
### Save Game / Quit Game
![SaveGame](https://user-images.githubusercontent.com/60530605/109557403-fd372280-7acf-11eb-921d-369142542218.png)
### Resume/Pause Buttons  
![PlayStop](https://user-images.githubusercontent.com/60530605/109557506-1c35b480-7ad0-11eb-9d21-1a76d6461d6d.png)
# Extention Ideas
- **Asset Placement**: the player is able to drag and drop assets from the Asset Tab to the world.
- **Property Editing**: the player is able to edit various properties of the object like texture, collision, mass or other settings.