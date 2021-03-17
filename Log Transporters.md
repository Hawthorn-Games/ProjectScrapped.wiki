# Overview
"Log Transporters" are gameplay elements that the player can use to create conveyor lines, useul for maximing the Log output of the [[Lumbermill]].
![Lumbermill drawover](https://user-images.githubusercontent.com/60530605/110950208-7853d080-833b-11eb-85b9-426aee1f5adf.jpg)

# Gameplay
- When [[Tree Stumps]] are chopped in a tile that is adjacent to a Log Transporter, [[Logs]] will automatically appear on the Log Transporter
- When a Log Transporter receives [[Logs]], it looks for another connected Log Transporter to pass the [[Logs]] to. If it finds one, the [[Logs]] are trasported to the other Log Transporter and the cycle is repeated.  
- When a line of connected Log Transporters is formed, a single Log can be automatically transported through a long stretch of the puzzle
![straightTransporter|700](https://user-images.githubusercontent.com/60530605/110039140-b5670400-7d38-11eb-8ef3-fd52fe709d34.gif)
![angledTransporter|650](https://user-images.githubusercontent.com/60530605/110039176-c283f300-7d38-11eb-9a5c-a6260941515a.gif)
- If two or more Log Transporters are connected to the same Log Transporter and the Log Transporter receives [[Logs]], the [[Logs]] will only be passed on to a single Log Transporter. If a Log Transporter is connected to [[Log Intakes]], then that transporter is prioritized. Other rules are yet to define and are not urgent considering the possible technical complexity, for now in these situations Transporters should always try to keep a straight line if possible (unlike the gif below).
![twoWaysTransporter|600](https://user-images.githubusercontent.com/60530605/110042587-e72e9980-7d3d-11eb-89db-fa102c4b5339.gif)
- If a Log Transporter receives [[Logs]] but no other transporter is connected, the [[Logs]] fall on the closest available tile as their own object.
- If a Log Transporter receives [[Logs]] and is connected to [[Log Intakes]], the [[Logs]] will always go into the [[Log Intakes]], adding a unit to the puzzle's Log Output

## Details
| Parameter           | Value   |
| ------------------- | ------- |
| Size                | 1m x 1m |
| Block other objects | Yes     |

## Function Implementation
| Function  | Implementation                                    |
| --------- | ------------------------------------------------- |
| Push/Pull | Usual Behaviour                                   |
| Hit       | The Log Transporter disappears in a puff of smoke |
| Grab      | Usual Behaviour                                                  |

# Other Features
## Dynamic Mesh
The Log Transporters are a single Blueprint with a mesh that updates automatically depending on which sides are connected to another Log Transporter. Similar to Minecraft redstone, but with a 3D mesh.
![redstone](https://lh3.googleusercontent.com/SQuv_lrtMGnIyjlqSIU2ERGMOfmlLC8yVWw1FWs5OySR_ISOEDyozKoXmTAk4hlWgg6yBuSZdKtgIzAvtZD8RQ=s400)