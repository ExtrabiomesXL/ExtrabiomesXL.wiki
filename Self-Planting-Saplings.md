In version 3.14.0 we added self planting saplings to EBXL.  Each sapling that is generated when a tree is chopped down has a chance to plant itself and grow into that tree.  The sapling must land on a block that you can plant a sapling on (dirt or grass).  Within approximately 5 minutes, the saplings if not picked up by the player, will either plant itself into the ground or despawn.

For trees that are 2x2, the saplings must land in the 2x2 pattern for them to self plant.  We have made it so that saplings that land on top of each other will try to move to an empty block in an attempt to form the 2x2 pattern.  If a 2x2 pattern does form, the saplings will then have a chance to self plant and grow into a tree.

Because some areas like the Extreme Jungle or Mini Jungle biomes have so many ferns and bushes on the ground, it is recommended that you clear those from the area if you are trying to get the 2x2 tree to plant, so there are more empty blocks.

If you do not want to have the saplings self plant, you can turn the chance to 0 in the EBXL config file.  You can also change the chance they have to self plant.  This is configurable by each tree.

Currently the self planting feature only works on trees and bushes added by EBXL.