The Map
The map will show the various logic for each mode of game play.  

It can be set to Vertical or Horizontal
- Vertical:
  - <img width="450" height="948" alt="image" src="https://img.ge/i/DrozJ18.png" />
- Horizontal:
  - <img width="1272" height="543" alt="image" src="https://img.ge/i/s4DwT36.png" />

Game Specific Maps:
- Entrance Shuffle:
  - This option is for advanced seed types where the Entrances are all shuffled
  - These are not auto-tracked, so the user will need to mark the entrances
  - For Marking see [Entrance Shuffle Marking](https://github.com/hutchch/ALTTPR-Tracker/wiki/Entrance-Shuffle-Marking)
  - <img width="1246" height="421" alt="image" src="https://img.ge/i/uhhgc56.png" />
- Bonk Shuffle (introduced in v1.1.17):
  - This option is for advanced seed types where the various bonk locations could contain an item
  - These are auto-tracked using SDRAM from the game
  - Logic is mapped out int [Bonk Shuffle Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Bonk-Shuffle-Logic)
  - <img width="1248" height="419" alt="image" src="https://img.ge/i/3i4Py74.png" />
- Shop Sanity (introduced in v1.1.17):
  - This option is for advanced seed types where the shops could have a major item.
  - These are not auto-tracked, so the user will need to clear it on the map as they verify
  - <img width="1250" height="420" alt="image" src="https://img.ge/i/PoxoF95.png" />
- Standard map with Bonk Shuffle and Shop Sanity:
  - <img width="1249" height="414" alt="image" src="https://img.ge/i/WA8Sb14.png" />
- Entrance Shuffle with Bonk Shuffle:
  - <img width="1247" height="414" alt="image" src="https://img.ge/i/X4QHz30.png" />
  - NOTE: Shops are part of the entrance shuffle so they don't appear on the map

Settings(introduced in v1.1.17):
- This is to dynamically change the map and ItemTracker without the need to reload the tracker.
- <img width="229" height="522" alt="image" src="https://img.ge/i/mFjAk76.png" />
- For the various settings See [Launching](https://github.com/hutchch/ALTTPR-Tracker/wiki/Launching-the-Tracker)

### Map tracker:
Colors:
| Color | Meaning |
|-------|---------|
|<img width="21" height="21" alt="image" src="https://img.ge/i/nla3a0.png" /> | Available with the Current Items |
|<img width="24" height="24" alt="image" src="https://img.ge/i/GAtSt26.png" />| Unavailable - Missing required Item |
|<img width="27" height="24" alt="image" src="https://img.ge/i/582Id43.png" />| Unavailable but can be seen by the Player|
|<img width="31" height="25" alt="image" src="https://img.ge/i/GklbD67.png" />| Possibly obtainable, but Out of Logic|

Dungeon Colors:
| Color | Meaning |
|-------|---------|
|<img width="35" height="41" alt="image" src="https://img.ge/i/HIa2q90.png" />| Available with the Current Items, and Clearable|
| <img width="36" height="34" alt="image" src="https://img.ge/i/9P7u66.png" />| Accessible, but missing a required Item|
| <img width="34" height="34" alt="image" src="https://img.ge/i/gnxro22.png" />|Unavailable |
| <img width="37" height="35" alt="image" src="https://img.ge/i/4eUoc38.png" />|Possibly accessible, but Out of Logic|

### Boss Select 
- Click the circle (Either right or left click to select)
- <img width="439" height="300" alt="image" src="https://img.ge/i/NazPj52.png" />

Map will show a yellow stripe if the boss is unknown.
- <img width="122" height="114" alt="image" src="https://img.ge/i/Z7j8R35.png" />
- <img width="92" height="81" alt="image" src="https://img.ge/i/ocCNw18.png" />

The red stripe is if the boss is known, but the required items to beat the boss are not obtained.
 - <img width="145" height="132" alt="image" src="https://img.ge/i/n76fb82.png" />
 - <img width="92" height="77" alt="image" src="https://img.ge/i/2D6hf50.png" />

A yellow dungeon with a red stripe = The dungeon is accessible, missing required items (lamp for example) but can be completed with a glitch. The boss is known, but do not have the required items to clear the boss
 - <img width="146" height="134" alt="image" src="https://img.ge/i/hPHFL30.png" />
 - Boss is marked, and can complete
   - <img width="109" height="90" alt="image" src="https://img.ge/i/yldIP12.png" />

Dungeon Cleared (All items collected on Left, and missing an item on Right)
- <img width="313" height="291" alt="image" src="https://img.ge/i/gnCjo88.png" />

v1.1.18 Introduces the ability to see the dungeon chests
- <img width="272" height="297" alt="image" src="https://img.ge/i/dBRuM66.png" />
- Can skip chests by clicking on the check
  - <img width="220" height="242" alt="image" src="https://img.ge/i/5escm42.png" />
  - <img width="211" height="241" alt="image" src="https://img.ge/i/TrWA720.png" />
  - It will remove the check from the count and mark it as skipped. (Only useful if it is an item.  if map or compass then it can be ignored). 