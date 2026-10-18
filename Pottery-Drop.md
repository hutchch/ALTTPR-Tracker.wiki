# Pottery Drop
<img width="360" height="218" alt="image" src="https://img.ge/i/Exg9M11.png" alt="image.png"/>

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

For Logic see [Pots and Enemy Drop Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Pots-and-Enemy-Drops#pot-drops)

## Pot Drops (Per Dungeon)
|Location | Pots| Keys | Big Key | Map | Compass | Total |
|---|---|---|---|---|---|---|
|HC | 39 | 1 | 1 | 1 | 0 | 42 |
|EP | 53 | 1 | 1 | 1 | 1 | 57 |
|DP | 49 | 4 | 1 | 1 | 1 | 56 |
|TOH | 39 | 1 | 1 | 1 | 1 | 43 |
|CT | 25 | 2 | 0 | 0 | 0 | 27 |
|POD | 44 | 6 | 1 | 1 | 1 | 53 |
|SP | 62 | 6 | 1 | 1 | 1 | 71 |
|SW | 83 | 4 | 1 | 1 | 1 | 90 |
|TT | 48 | 3 | 1 | 1 | 1 | 54 |
|IP | 54 | 4 | 1 | 1 | 1 | 61 |
|MM | 39 | 5 | 1 | 1 | 1 | 47 |
|TR | 54 | 4 | 1 | 1 | 1 | 61 |
|GT | 109 | 7 | 1 | 1 | 1 | 119 |
***

## Pot Drops (Caves)
<img alt="image" src="https://img.ge/i/792ff10.png"/>