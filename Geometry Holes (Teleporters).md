# Description
The developers of the game being so incompetent, they carelessly placed the floor without the dignity of making sure every bit of geometry was consistent. Now the game is littered with holes on the floor that send anything that falls in them in a perpetual dive. That is until its position is reset by int overflowing the Y coordinate, ending up at the top of the map falling down towards the level again.
# Gameplay

The Holes function as follows:
- An object "falls" into a Geometry Hole
- That object is teleported to another location (depending on the object)
- The object can be seen falling from the sky onto the floor again in the specified location
## Positions
The table below shows what objects can fall in the Geometry Holes, and where they're teleported

| Object               | Position                       |
| -------------------- | ------------------------------ |
| [[Player Character]] | Right next to the hole         |
| [[Golems]]           | Original position in the level |
| [[Pillars]]          | Original position in the level |
## Details
| Parameter           | Value                     |
| ------------------- | ------------------------- |
| Size                | Variable:1m x 1m, 2m x 2m |
| Block other objects | No                        |
# Constraints
- No Gameplay Object can fall on top of another Gameplay Object. This needs to be considered: if for example any one of the [[Golems]] falls into a Geometry Hole but their original position is now obstructed with another Golem or Pillar, the Golem should search for a tile right next to the original one until it finds one that is empty
# Reference
## Pokemon
![Pokemon_Hole](https://i.imgur.com/OEYIM8S.gif)
# Extention Ideas
- We could have Geometry Holes of different sizes, maybe we could place them next to each other and make weird shapes out of them, but we'd need to be careful about the implementation. Where does the player fall, if the Geometry Hole has a particular shape?