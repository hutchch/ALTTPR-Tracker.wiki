The other settings are specific features in the game.
These can be launched from either the main launch window or the  map settings.
- From the Launcher:
  - <img width="360" height="218" alt="image" src="https://img.ge/i/6TU4P25.png" />
- From the Map Settings:
  - <img width="360" height="618" alt="image" src="https://img.ge/i/ml94E79.png" />

---
## Universal Keys
Small keys are no longer dungeon-specific and can be used to open key doors in any dungeon. They are no longer locked to their respective dungeons and may be found anywhere (e.g. in the overworld). Keys under pots and keys dropped by enemies remain unchanged. Ten keys have been removed from the item pool (fifteen on harder difficulties). Big keys, maps and compasses remain dungeon-specific and have not been randomized outside of their respective dungeons.

In this mode, the small keys can be used in any dungeon.  The tracker will show the number of keys required for the dungeon. 

<img width="760" height="218" alt="image" src="https://img.ge/i/tJW4h3.png" />


## Pseudo Boots
- Dashing is allowed without the boots item however doors and certain rocks remain un-openable until boots are found. 
- Items that require boots are still unattainable. 
- Specific sequence breaks like hovering and water-walking are not allowed until boots are found. 
- Bonk distance is shortened to prevent certain pits from being crossed. 
- Finding boots restores all normal behavior.
<img width="60" height="70" alt="image" src="https://img.ge/ib/JHCtA27.png" />

## Mirror Scroll
- Start with a “Mirror Scroll” (it looks like a map).
- Allows the player to "mirror" to the dungeon entrance
- A dumbed-down mirror that only works in dungeons, not the overworld, and can’t erase blocks like the Mirror.

<img width="60" height="70" alt="image" src="https://img.ge/ib/mOREi69.png" />

## Shop Sanity
This mode items could be in the 11 shops

This can be rolled using the SahasrahBot 
```
/alttp preset preset:shopsanity
```

### LIGHT WORLD SHOPS
1.  Kakariko Shop
2.  Lake Hylia Shop
3.  Capacity Upgrade Fairy
4.  Potion Shop
5.  Paradox Cave Shop (bombable wall)

<img width="777" height="770" alt="image" src="https://img.ge/i/9vkhb83.png" />


### DARK WORLD SHOPS
1.  Dark World Lumberjacks Shop
2.  Dark World Death Mountain Shop
3.  Dark World Potion Shop
4.  Red Shied Shop
5.  Village of Outcasts Shop
6.  Dark World Lake Hylia Shop

<img width="757" height="767" alt="image" src="https://img.ge/i/i2OFk4.png" />


## Bonk Shuffle
This adds 42 new item locations to the game. These bonk locations are limited to the ones that drop a static item in the vanilla game.

- Bonk Locations consist of some trees, rocks, and statues
  - 33 Trees
  - 8 of the tree locations require Agahnim to be defeated to access the item
  - 6 Rocks
  - 1 of the rocks drops 2 items
  - 2 Statues
  - 1 of them is the Cold Fairy Statue next to Ice Rod Cave
- Bonk locations can be collected by bonking into them with the Pegasus Boots or using the Quake Medallion
- One of the bonk locations are guaranteed to have a full magic decanter
- Some of the drops can be farmed repeatedly, but only increments the collection rate once
- All of the bonk trees have been given an alternate color (and all non-bonk trees are reverted to normal tree color)
- Some screens are coded to change the "alternate tree color", some of them are strange (just how the vanilla game does it)
- Rocks and statues are unable to be made to have a different color
- See [Bonk Shuffle Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Bonk-Shuffle-Logic) 
<img src="https://img.ge/ib/rLwnK93.png" alt="image.png"/>

## Random Prize Shuffle
- This option freely shuffles the prizes throughout the world. While the dungeon prizes can end up anywhere, they still are assigned to a specific dungeon. 
- When you defeat the boss of a certain dungeon, checking the map on the overworld will reveal the location WHERE you can find the prize, an example shown [here](https://zelda.codemann8.com/images/shared/prizemap-all.gif). 
- Finding the map will still reveal WHAT the prize is. 
- If you defeated a boss but haven't collected the map for that dungeon, the prize will be indicated by a red X, example shown [here](https://zelda.codemann8.com/images/shared/prizemap-boss.gif). 
- If you collected a map but haven't defeated the boss yet, the icon indicator on the map will be shown on the top edge (for LW dungeons) or the bottom edge (for DW dungeons), but it will show you WHAT the prize is for that dungeon, an example of that is shown [here](https://zelda.codemann8.com/images/shared/prizemap-map.gif).

## Door Shuffle 
In the launcher's Other Settings: None, Basic or Crossed.
Chests and keys are tracked as counts — there's no room-by-room mapping.

<img width="360" height="170" alt="image" src="https://img.ge/i/GIUtk84.png" />

- **Basic** 
  -(rooms shuffled within each dungeon). Plays by the normal rules:
    - counts, map colors and the hover card's chest list are all as without doors. 
    - The card just adds a Door Shuffle row.
- **Crossed** 
  - (rooms mixed between dungeons).
  - *Map colours.* 
    - With no telling how a dungeon is laid out, any dungeon you aan get into is 
    - **yellow**, 
    - **green** once the bow, hookshot, bombs, firerod, a glove, lamp, hammer, flippers, cane of somaria and boots (for the torches you bonk) are all in hand — plus, where keys are shuffled, all of the dungeon's small keys (once the game has shown how many) and its big key — and **red** only when the way in is shut. The same in every world state. "The way in" is the normal rule with everything a dungeon only needs inside counted as held: fire rod, cane of somaria, boots, bow, small keys and big keys. For Agahnim's Tower that leaves the barrier (master sword or cape) — the lamp and a swordless hammer are inside too. The Hyrule Castle dots on the map (Escape Sewers, Hyrule Castle, Dark Cross) are castle rooms, so they follow the castle's color.

*Hover card* 
  - No per-chest list — where a chest sits no longer says what reaches it — and no marker quadrants.

*Counts* 
  - Each dungeon's chest and key totals read **?** until the game shows them; then they fill in from the seed. 
  - Autotracking counts with the game's own per-dungeon tallies instead of room flags, which point at whichever dungeon a room ended up in. Without autotracking, click the count as usual. 
  - Once shown, a total stays: a save & quit no longer puts the dungeons (and CT) back to **?**. 
  - New Game clears them for the next seed.
**Agahnim's Tower** gets the same treatment: under Crossed it can hold chests and more than two keys, so the CT key box reads **n/?** and the CT chest box (normally hidden) shows **n/?** until the game reveals CT's counts.
  - <img width="760" height="218" alt="image" src="https://img.ge/i/5419Z82.png">
 
**What the item count includes.** The game's HUD shows every location in the dungeon:
  -  small keys included. When small keys aren't shuffled the tracker takes the keys off, so a HUD reading of 9 items and 3 keys shows
  here as **6** items and **3** keys. The map, compass and big key are **not** taken off — they're among the 6 (unlike the other modes, where the item count leaves them out). This is how the reference tracker counts it too:
  under Crossed a dungeon may not have a big key at all, so only the key count is known for certain. With small keys shuffled nothing is taken off and the item count matches the HUD.
- Also on the map: **Settings → Doors**, under Enemy Drop. Changing it there updates the item tracker's counts straight away, no relaunch.
- Saved with custom presets; every preset that doesn't mention it turns it off, like the rest of Other Settings.

Presets
**Three door presets** all crossed doors with pseudo boots: 
- **Beginner Doors** (Standard, no dungeon items shuffled), 
- **Intermediate Doors** (Standard, small and big keys shuffled) and
- **Crisscross** (Open, entrance shuffle, full keysanity, shop sanity — its random GT requirement has no setting here, so it starts at 7).

**Seed Link** 
Now sets Door Shuffle from the seed: 
- an avianart or gwaa seed says vanilla, basic or crossed (partitioned counts as crossed); 
- alttpr.com seeds have none.
