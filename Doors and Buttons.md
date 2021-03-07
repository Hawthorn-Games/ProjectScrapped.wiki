# Overview
Closed doors are the current placeholder goal for the player in each puzzle. These doors only open when all the buttons in the room are pressed.

![image|600](https://user-images.githubusercontent.com/60530605/110259000-56ee8f80-7f9d-11eb-8bfa-b58f63f09748.png)

For more details on puzzle design visit the [[Puzzle Infrastructure]] page.
# Gameplay
Each puzzle room is distinct and clearly divided from the others, much like in Portal.
- In each room, a closed door prevents the player from making progress.
- In each room, there are one or more buttons on the floor that can be pressed by having either [[Golems]] or [[Pillars]] step on them
- The only way to open the door is to press every button present in the room simultaneously
- If any of the buttons is depressed, the door will open again
## Button Details
| Parameter           | Value   |
| ------------------- | ------- |
| Size                | 1m x 1m |
| Block other objects | No      | 

## Door Details
| Parameter           | Value   |
| ------------------- | ------- |
| Size                | 1m x 1m |
| Block other objects | Yes      | 