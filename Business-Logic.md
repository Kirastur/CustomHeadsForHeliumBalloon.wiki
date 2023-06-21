A primary devlopment target is not to modify the map. So we don't want to place a _player skull_ into the world and move this block around. And a _Falling Block_ doesn't have a _BlockState_, so you cannot change the default head to a custom head. So there is no simple way to achieve this goal.

We found the following solution:
1. Create a Falling Block
1. Use Lib's Disguises to disguise the falling block with an armorstand
1. Place the custom head as head of the armorstand
1. Make the armorstand invisble

To make the armorstand pass solid blocks, we had to change a global setting of Lib's Disguises (set the FakeBoundingBox for Armorstands to "0, 0, 0"). If you are interested in the implementation details, look at the function `HeadElement.modifySpawn()`.




