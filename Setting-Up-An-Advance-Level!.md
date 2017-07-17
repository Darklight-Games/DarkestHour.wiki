Okay so I wanted this to be a comprehensive guide on how to setup an Advance map. I will keep updating this until it is pretty solid and useful even for me. So lets break down what is needed for Advance game type.

# General Specifications
1) Main spawns (Axis and Allies)
2) Sometimes initial spawns (forward spawns to make battles happen earlier)
3) Objectives that sequence correctly
4) A setup phase manager (very important to have setup correctly)
5) Black boundaries (prevent players from leaving assembly areas)
6) Setting the `DH_LevelInfo` to use rally points, constructions, and be game-type `Advance`
7) Setting the `DH_LevelInfo` to have infinite time and enough reinforcements
8) Proper vehicle load-outs (has supply trucks)
9) Adjust role specific additional spawn time

# Requirements:
Advance is a game type that has a unique flow that is determined by the players. It requires a certain level of complexity to the level and a level large enough to allow for the rules governing the Rally Points and Platoon HQs. The level needs to be large, but also have enough cover to allow for these things to work well.

# Preparation:
To start off you need to make sure the level is prepared to add game play to.  A level ready to be game play prepped does not have the following:
 spawns, spawnpoints, playerstarts, RO or DHSpawnAreas, ad

# Main Spawn Actors:
Copy this text [here](https://pastebin.com/w26YsJz2) and then paste into the editor to add 174 actors which make up both the Axis and Allied main spawns.
