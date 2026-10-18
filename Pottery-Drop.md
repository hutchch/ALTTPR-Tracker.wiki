# Pottery Drop
<img  src="https://img.ge/i/Exg9M11.png" alt="image.png"/>

Pottery option that control which pots (and large blocks) are in the locations pool:

- None: No pots are in the pool, like normal randomizer
- Key Pots: The pots that have keys are in the pool. This is about half of the old keydropshuffle option
- Cave Pots: The pots that are not found in dungeons are in the pool. (Includes the large block in Spike Cave). Does not include key pots.
- Cave + Keys Pots: Both non-dungeon pots and pots that used to have keys are in the pool.
- Reduced Dungeon Pots: Same as Cave+Keys but also roughly a quarter of dungeon pots are added to the location pool picked at random. This is a dynamic mode so pots in the pool will be colored. Pots out of the pool will have vanilla contents.
- Clustered Dungeon Pots: Like reduced but pots are grouped by logical sets and roughly 50% of pots are chosen from those groups. This is a dynamic mode like the above.
- Excludes Empty Pots: All pots that had some sort of objects under them are chosen to be in the location pool. This excludes most large blocks and some pots out of dungeons.
- Dungeon Pots: The pots that are in dungeons are in the pool. (Includes several large blocks)
- Lottery: All pots and large blocks are in the pool.
By default, switches remain in their vanilla location (unless you turn on the legacy option below)

Colorize Pots
- If the pottery mode is dynamic, this option is forced to be on (clustered and reduced). 
- It is allowed to be on in all other pottery modes. Exceptions include "none" where no pots would be colored, and "lottery" where all pots would be. 
- This option colors the pots differently that have been chosen to be part of the location pool. 
- If not specified, you are expected to remember the pottery setting you chose.
Note that Mystery will colorize all pots if lottery is chosen randomly.

