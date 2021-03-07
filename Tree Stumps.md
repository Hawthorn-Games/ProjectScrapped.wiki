# Description
Trees are a gameplay object that the [[Golems]] can chop in order to produce [[Logs]]. 
## Details
| Parameter           | Value   |
| ------------------- | ------- |
| Size                | 1m x 1m |
| Block other objects | Yes        |
## Functions implementation
| Function | Implementation                                                                                                                                                                                                                   |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hit     | When a tree stump is hit by a Golem it disappears into a cloud of smoke. Then two things can happen: if the tree is next to [[Log Transporters]], [[Logs]] will appear on the transporter. If no transporters are close, the [[Logs]] will appear as a physical object where the Tree Stump once was. |
