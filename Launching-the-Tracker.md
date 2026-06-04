When Launching, select the game style settings and press the Launch buttons. (The Items/Map can be launched separately if the scaling needs to be adjusted).

<img width="571" height="978" alt="image" src="https://github.com/user-attachments/assets/baa7c1c2-ba34-4b8b-adaa-a603e0c155b7" />

Beginning with v1.1.13, the tracker will look for updates and notify when an update is available 
 - <img width="237" height="129" alt="image" src="https://github.com/user-attachments/assets/131aaccc-a882-44ab-88b1-5c84a255baba" />
 
***

## Tracker Launch Settings
Select the settings for the game that was generated.   Each setting has different logic, so for the best experience match the settings on the generated game. 

### CONNECTION:

<img width="398" height="142" alt="image" src="https://github.com/user-attachments/assets/5642494f-01a4-4dec-b9e4-fcdfbf46cb7b" />

_The connection is SNI or QUSB2SNES socket information.  The ports are the default._

### DISPLAY:

### SETTINGS:
Settings are the game mode configuration for the seed. 

**Dungeon Item Modes:**

Dungeon Item Mode is for the Dungeon Item Shuffle from the generated seed.  Typical Randomizers should be standard. These settings correspond to the seed settings from [alttpr.com](http://alttpr.com/)

<img width="399" height="169" alt="image" src="https://github.com/user-attachments/assets/4f6b2b7e-1916-4769-af2f-3dfdb2b1d46b" />

* Standard: is for Standard settings in the Dungeon Item Shuffle from [alttpr.com](http://alttpr.com/)
  - <img width="458" height="100" alt="image" src="https://github.com/user-attachments/assets/9df7678a-a047-4050-93ec-a4557f583109" />
* Map/Compasses: Maps and Compasses are shuffled. The map will show a map icon when the map for that dungeon is discovered. 
* Map/Compasses/Small Key: Maps, Compasses and small keys for the dungeons are shuffled. 
* Key Sanity: Maps, Compasses, small keys and big keys for the dungeons are shuffled. 
  - <img width="346" height="138" alt="image" src="https://github.com/user-attachments/assets/f9f2b1a4-a06d-433d-b8c4-86e3033f3ca9" />


**Ganon Tower Crystal Requirement:**
This is the setting that the tracker will use to show if GT is green or not on the map.  Match the “Open Tower” in the Goal settings.
- <img width="405" height="49" alt="image" src="https://github.com/user-attachments/assets/3b441ceb-e85f-4a98-bc60-1ba3551efa94" />
- <img width="618" height="75" alt="image" src="https://github.com/user-attachments/assets/bc905755-470e-4716-afed-35e40f3c9835" />

**World State Mode:**
Mode refers to the World state.  Standard is the typical escape, and Open is without escape. 
- <img width="393" height="82" alt="image" src="https://github.com/user-attachments/assets/65515823-7aa4-4e94-ace7-9bfdb84d5bad" />

When Generating a Seed it is referenced as:
* <img width="313" height="47" alt="image" src="https://github.com/user-attachments/assets/63b0ca9c-fba3-4589-8346-5e99636fbfed" />
* Standard
  - Standard is the typical escape, and Open is without escape. 
  - <img width="358" height="123" alt="image" src="https://github.com/user-attachments/assets/6e322a57-6e56-4811-b7a6-345c45b44f26" />
* Open 
  - This is Open world.  
    - Player starts at Links House or Sanctuary 
  - <img width="349" height="107" alt="image" src="https://github.com/user-attachments/assets/dfb6f45f-fd11-4628-a2f1-3ab46ebd5ab0" />
  - The other options Open mode should be sufficient.  See https://alttpr.com/en/options for information. 
* Inverted
  - Inverted World.  Player starts in the Dark World
    - Links House or Dark Sanctuary
  - <img width="347" height="110" alt="image" src="https://github.com/user-attachments/assets/b4817456-9b95-4cf9-bc11-85becae0b527" />
* Other
  - This is for other play styles.  
    - This is primarily for item tracking.  The Map doesn't support Entrance Shuffle, ShopSanity, or Retro
    - The work involved in adding these features is very demanding and time consuming.

Boss Shuffle:
This option is designed for Boss Tracking (Introduced in v1.1.11) 
 - <img width="288" height="34" alt="image" src="https://github.com/user-attachments/assets/9ee8d9b2-8bea-491d-bed9-ac1b5ffff6a3" />
 - Select No if the Seed was generated with Boss Shuffle "None"
 - Select Yes if the Seed was generated with any other option
 - <img width="326" height="200" alt="image" src="https://github.com/user-attachments/assets/3f7228ca-ce98-4011-85c4-5128cd1fee72" />

Enemizer:
This option is if enemies are random or shuffled.
 - <img width="311" height="42" alt="image" src="https://github.com/user-attachments/assets/3c9b578c-e0f0-4a99-a165-f3dbed604f49" />
 - Select No if the Seed was generated with Enemy Shuffle "None"
 - Select Yes if the Seed was generated with any other option
 - <img width="316" height="151" alt="image" src="https://github.com/user-attachments/assets/f924be5c-86da-4217-90ab-108ca1c53a96" />

Swordless:
This option is if the swordless option was selected. 
 - <img width="304" height="38" alt="image" src="https://github.com/user-attachments/assets/1a140212-350e-45d3-9d8f-cfb8d25b6239" />
 - <img width="343" height="65" alt="image" src="https://github.com/user-attachments/assets/fa19dacf-29b9-4fb4-9fbc-b5f30ae96474" />
 - By default it is set to No. 

***

## Launch the Various Components

<img width="430" height="71" alt="image" src="https://github.com/user-attachments/assets/fb6cee98-baf8-46bc-ae68-54dc2e08bf22" />

- Item Only
  - The Various Settings will effect what is shown
  - This will launch the ItemTracker
  - Used to track Items, Dungeons, and Dungeon Prizes
- Map Only
  - Will Launch the map
  - The Various Settings will effect the logic
- Launch Both
  - This will launch both the ItemTracker and the Map