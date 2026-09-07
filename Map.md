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
- <img width="439" height="300" alt="image" src="https://github.com/user-attachments/assets/99c1a019-40a1-4ffa-a37a-c12e0c320f21" />

Map will show a yellow stripe if the boss is unknown.
- <img width="122" height="114" alt="image" src="https://github.com/user-attachments/assets/96d607fe-7016-4088-b087-e72e94c17f1d" />
- <img width="92" height="81" alt="image" src="https://github.com/user-attachments/assets/40c8c73c-c9ab-4926-842c-d397dcca1623" />

The red stripe is if the boss is known, but the required items to beat the boss are not obtained.
 - <img width="145" height="132" alt="image" src="https://github.com/user-attachments/assets/e7098e6a-2d08-4bde-ada5-f1be156b46b4" />
 - <img width="92" height="77" alt="image" src="https://github.com/user-attachments/assets/1c08edbf-6152-4a05-a34d-6633fe18e9fc" />

A yellow dungeon with a red stripe = The dungeon is accessible, missing required items (lamp for example) but can be completed with a glitch. The boss is known, but do not have the required items to clear the boss
 - <img width="146" height="134" alt="image" src="https://github.com/user-attachments/assets/45996fc4-6e9e-4bb6-86d6-34f17ef49d48" />
 - Boss is marked, and can complete
   - <img width="109" height="90" alt="image" src="https://github.com/user-attachments/assets/41f661dc-29e3-4aa7-8328-067fbc71e985" />

Cleared:
The map will automatically clear the check when they are obtained.
 - <img width="364" height="124" alt="image" src="https://github.com/user-attachments/assets/ae314b15-7c0c-4392-9e5a-8ab0c044df2e" />
The Dungeons will show Cleared if the boss is defeated and all items are collected
 - <img width="109" height="103" alt="image" src="https://github.com/user-attachments/assets/aebc62b2-5fb8-4263-823f-210c896b9360" />
If the Boss is defeated, but all items are not collected, it will show a light grey color
 - <img width="101" height="103" alt="image" src="https://github.com/user-attachments/assets/08b29a4e-de33-46f7-9e27-6d0d0a389bd3" />
 - With v1.1.18 - if there are items remaining it will show in a quadrant, and no longer show a light grey. 
   - <img width="286" height="292" alt="image" src="https://github.com/user-attachments/assets/5a666d19-efda-4e21-aa75-5072196dbac2" />
   - <img width="286" height="292" alt="image" src="https://github.com/user-attachments/assets/75fc48d6-f863-4875-8bd4-3477257ec195" />


Hovering the mouse over the check will provide the name
 - <img width="213" height="76" alt="image" src="https://github.com/user-attachments/assets/694736df-48d7-40d8-a9b7-de16bf0c0c0d" />
 - A change with v1.1.18 the checks can be seen
   - <img width="228" height="70" alt="image" src="https://github.com/user-attachments/assets/9cc9d664-3dd8-4e6e-9c2e-27f7385d7435" />
   - <img width="249" height="145" alt="image" src="https://github.com/user-attachments/assets/34331011-4a4d-4d2b-afa8-1f8bc388035c" />


If you right click a check, you can mark the 
 - <img width="249" height="185" alt="image" src="https://github.com/user-attachments/assets/e1cc2be6-c5fd-4696-8ec6-53a6b2e4908f" />
 - <img width="124" height="89" alt="image" src="https://github.com/user-attachments/assets/73fd9468-23c8-4e6a-96e1-d16a5a625fb2" />

As with any tracker, the user can click on the checks to clear them or reset.
To reset all checks press the “New Game” and all checks will reset. 

<img width="342" height="64" alt="image" src="https://github.com/user-attachments/assets/87bbccb4-acf8-4a25-978a-37c7f26d1d04" />

If the check has been cleared in the game, it will automatically clear. This is handy if the user cleared a check, but wants to reset the map to see what checks were skipped. 