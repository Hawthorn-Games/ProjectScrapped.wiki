# Description
The developers of the game being so incompetent, they carelessly placed the floor without the dignity of making sure every bit of geometry was consistent. Now the game is littered with holes on the floor that send anything that falls in them in a perpetual dive. That is until its position is reset by int overflowing the Y coordinate, ending up at the top of the map falling down towards the level again.
# Gameplay
Geometry Holes are tiles of various sizes, from 1x1m (small) to 2x2(large)
## Positions
The table below shows where an object is teleported when it falls through a hole

| Object           | Position                       |
| ---------------- | ------------------------------ |
| Player Character | Right next to the hole         |
| Golem            | Original position in the level |
| Pillar           | Original position in the level |
# Reference
## Pokemon
![Pokemon_Hole](https://i.imgur.com/OEYIM8S.gif)