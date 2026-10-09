The Map
The map will show the various logic for each mode of game play.  

It can be set to Vertical or Horizontal
- Vertical:
  - <img width="450" height="948" alt="image" src="https://github.com/user-attachments/assets/2510b1b2-f5af-438f-82b3-56b1821a8e55" />
- Horizontal:
  - <img width="1272" height="543" alt="image" src="https://github.com/user-attachments/assets/c85e6aaf-4487-46e3-92b6-f09eb7908f51" />

Game Specific Maps:
- Entrance Shuffle:
  - This option is for advanced seed types where the Entrances are all shuffled
  - These are not auto-tracked, so the user will need to mark the entrances
  - For Marking see [Entrance Shuffle Marking](https://github.com/hutchch/ALTTPR-Tracker/wiki/Entrance-Shuffle-Marking)
  - <img width="1246" height="421" alt="image" src="https://github.com/user-attachments/assets/6a144f15-960c-4d7a-89bd-12ebc7fba65e" />
- Bonk Shuffle (introduced in v1.1.17):
  - This option is for advanced seed types where the various bonk locations could contain an item
  - These are auto-tracked using SDRAM from the game
  - Logic is mapped out int [Bonk Shuffle Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Bonk-Shuffle-Logic)
  - <img width="1248" height="419" alt="image" src="https://github.com/user-attachments/assets/08eb434f-0dda-438f-890e-14ecea130be8" />
- Shop Sanity (introduced in v1.1.17):
  - This option is for advanced seed types where the shops could have a major item.
  - These are not auto-tracked, so the user will need to clear it on the map as they verify
  - <img width="1250" height="420" alt="image" src="https://github.com/user-attachments/assets/85ab9960-3aab-43f9-bbba-e45af3172817" />
- Standard map with Bonk Shuffle and Shop Sanity:
  - <img width="1249" height="414" alt="image" src="https://github.com/user-attachments/assets/4fc35aec-02d5-41ff-9904-ca3915aaae16" />
- Entrance Shuffle with Bonk Shuffle:
  - <img width="1247" height="414" alt="image" src="https://github.com/user-attachments/assets/d754187f-2460-4326-ad7e-f9dc6df9ce19" />
  - NOTE: Shops are part of the entrance shuffle so they don't appear on the map

Settings(introduced in v1.1.17):
- This is to dynamically change the map and ItemTracker without the need to reload the tracker.
- <img width="229" height="522" alt="image" src="https://github.com/user-attachments/assets/e48e6e0d-b167-4f59-9f68-2f140fb20a59" />
- For the various settings See [Launching](https://github.com/hutchch/ALTTPR-Tracker/wiki/Launching-the-Tracker)

### Map tracker:
Colors:
| Color | Meaning |
|-------|---------|
|<img width="21" height="21" alt="image" src="https://github.com/user-attachments/assets/e78211f0-ad34-42e4-85d0-647592293d5e" /> | Available with the Current Items |
|<img width="24" height="24" alt="image" src="https://github.com/user-attachments/assets/560d25c8-2265-48c1-b74e-4b098bfff181" />| Unavailable - Missing required Item |
|<img width="27" height="24" alt="image" src="https://github.com/user-attachments/assets/ad270aba-cbbd-48ff-884e-4ccde3878e21" />| Unavailable but can be seen by the Player|
|<img width="31" height="25" alt="image" src="https://github.com/user-attachments/assets/b1bcb1aa-4c39-406e-aa1e-c978e6a2d55b" />| Possibly obtainable, but Out of Logic|

Dungeon Colors:
| Color | Meaning |
|-------|---------|
|<img width="35" height="41" alt="image" src="https://github.com/user-attachments/assets/caf768dc-d1c9-4d04-9e7e-3d853eaafe88" />| Available with the Current Items, and Clearable|
| <img width="36" height="34" alt="image" src="https://github.com/user-attachments/assets/9412530a-3255-4e95-9b55-e48e116e43b9" />| Accessible, but missing a required Item|
| <img width="34" height="34" alt="image" src="https://github.com/user-attachments/assets/d5e5026d-7208-4e05-a31f-765b340380b5" />|Unavailable |
| <img width="37" height="35" alt="image" src="https://github.com/user-attachments/assets/76312940-5151-40fb-b8c5-e27aa1e220a2" />|Possibly accessible, but Out of Logic|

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