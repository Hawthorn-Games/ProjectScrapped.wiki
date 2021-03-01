# Description
Golems are ancient creatures that the new inhabitants of the world can't fully comprehened, even though they didn't hesitate to promptly use them for their most laborious tasks. All the golems the inhabitants found are today "employed" in the local [[Lumbermill]], where they work hard to sustain the excessive wood conspumption of Lake [[Village]], but no one heard from the [[Lumbermill]] after a mysterious event seems to have made the Golems rogue.

![Golem_Isometric|400](https://user-images.githubusercontent.com/60530605/109397776-608a4e80-7930-11eb-8b21-0c2497d0a3f7.png)

These once powerful enemies used to have an elaborated AI with diverse and elegant attack patterns that made the most out of the combat system, that is until (Developer Name) accidentally deleted it when trying to implement the new and shiny Lobster Enemies.

Now these golems sit still in the [[Lumbermill]], no longer able to audaciously fight the player. Instead, they could be more useful when re-programmed to actually complete their tasks and continue sustaining Lake [[Village]] with their precious Wood.
# Gameplay
Golems are the primary gameplay element of the [[Lumbermill]] level. The player can access them using the [[Logic Editing|Logic Editing]] mechanic and give them commands to make them complete [[Puzzles]].
## Code Blocks
These are the [[Code Blocks]] available to the Golems, when editing their logic. For the entire list, see [[Code Blocks]].

| Code Block      | Functionality                                                                                                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Flow of control | Usual                                                                                                                                                                                                   |
| Move (Forward)  | Usual                                                                                                                                                                                                   |
| Move (Backward) | Usual                                                                                                                                                                                                   |
| Rotate (Left)   | Usual                                                                                                                                                                                                   |
| Rotate (Right)  | Usual                                                                                                                                                                                                   |
| Push            | If an object that can be pushed is in front of the golem, the golem will punch it. The object will move by 1 exact meter away from the golem. This action can currently be used on: [[Pillars]], Golems |
| Pull            | The golem moves backward by 1 meter, if an object that can be pulled is in front of the golem, the golem will drag the object with him. This action can currently be used on: [[Pillars]], Golems       |
## Details
- Golems belong to a specific colour, observable in their Lumberjack shirts. Every golem of the same colour will operate on the same logic, so when a blue Golem moves, every other blue Golem moves and so on.
- Golems can change colour when they step on a [[Data Holes]]
- Along with [[Pillars]], Golems are the only object heavy enough to activate [[Doors and Buttons]]

# Extention Ideas
- Golems could go "rogue" in specific situations and start attacking the player in classic top-down action dynamics