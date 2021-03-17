# Overview
The ultimate goal of the [[Golems]]	in the [[Lumbermill]] is to chop [[Tree Stumps]] to gain Logs and bring them to the [[Lumbermill]]'s walls, either by hand or by placing/moving [[Log Transporters]].
# Gameplay
A log spawns when [[Tree Stumps]] are chopped by [[Golems]].
## Details
| Parameter           | Value   |
| ------------------- | ------- |
| Size                | 1m x 1m |
| Block other objects | Yes        |
## Function Implementation
| Function  | Implementation                                                                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Push/Pull | Usual Behaviour. If pushed against [[Log Transporters]], the Log will appear on the Log transporter it has been pushed against. If pushed against [[Log Intakes]], the Log will be dropped in it |
| Grab      | Usual Behaviour. If pushed against [[Log Transporters]], the Log will appear on the Log transporter it has been pushed against. If pushed against [[Log Intakes]], the Log will be dropped in it |
| Hit       | The Log disappears in a puff of white smoke                                                                                                                                                      |
