When Launching, select the game style settings and press the Launch buttons. (The Items/Map can be launched separately if the scaling needs to be adjusted).

<img width="537" height="945" alt="image" src="https://github.com/user-attachments/assets/759a3d95-b001-47e3-93d8-6e84b9ac508b" />


Beginning with v1.1.13, the tracker will look for updates and notify when an update is available 
 - <img width="237" height="129" alt="image" src="https://github.com/user-attachments/assets/131aaccc-a882-44ab-88b1-5c84a255baba" />
 
***

## Tracker Launch Settings
Select the settings for the game that was generated.   Each setting has different logic, so for the best experience match the settings on the generated game. 

<img width="222" height="325" alt="image" src="https://github.com/user-attachments/assets/c9151890-35fa-43a3-a739-c0772a642f41" />

## CONNECTION:

_The connection is SNI or QUSB2SNES socket information.  The ports are the default._

---

### ITEM API:
This is the OpenAPI configuration.  See [OpenAPI Feature](https://github.com/hutchch/ALTTPR-Tracker/wiki/OpenAPI-Feature)

---
## DISPLAY:

---
## SETTINGS:
Settings are the game mode configuration for the seed. 

### **Dungeon Item Modes:** 

Dungeon Item Mode is for the Dungeon Item Shuffle from the generated seed.  
- Typical Randomizers should be standard. These settings correspond to the seed settings from [alttpr.com](http://alttpr.com/)

<img width="399" height="169" alt="image" src="https://github.com/user-attachments/assets/4f6b2b7e-1916-4769-af2f-3dfdb2b1d46b" />

* Standard: is for Standard settings in the Dungeon Item Shuffle from [alttpr.com](http://alttpr.com/)
  - <img width="458" height="100" alt="image" src="https://github.com/user-attachments/assets/9df7678a-a047-4050-93ec-a4557f583109" />
* Map/Compasses: Maps and Compasses are shuffled. The map will show a map icon when the map for that dungeon is discovered. 
* Map/Compasses/Small Key: Maps, Compasses and small keys for the dungeons are shuffled. 
* Key Sanity: Maps, Compasses, small keys and big keys for the dungeons are shuffled. 
  - <img width="346" height="138" alt="image" src="https://github.com/user-attachments/assets/f9f2b1a4-a06d-433d-b8c4-86e3033f3ca9" />
---
### Goal

**GOAL:** 
The Goal has zero logic features.  It is purely cosmetic and chose not to add to the tracker.  If added, it has no logic behind it. 
 - <img width="368" height="439" alt="image" src="https://github.com/user-attachments/assets/a55f9f52-b1ad-457f-b957-1d15ed22b7c7" />
 - I chose not to have a goal setting in the tracker. Goals: in various trackers the goal setting is almost all cosmetic. The only useful logical item is crystals to open GT.
  -  My take: skip the dropdown; if you want anything, a "Ganon Vulnerable: N / all dungeons" readout beside the GT Requirement is only cosmetic and hold no value in the actual logic. 
  - I chose not to add fluff due to this reason.  Adding a section is meaningless and does nothing in my view, especially if it is only cosmetic.  
  - This may change and I may conform the other trackers, by adding a meaningless dropdown to the launch page. 

**Ganon Tower Crystal Requirement:**
This is the setting that the tracker will use to show if GT is green or not on the map.  Match the “Open Tower” in the Goal settings.
- <img width="405" height="49" alt="image" src="https://github.com/user-attachments/assets/3b441ceb-e85f-4a98-bc60-1ba3551efa94" />
- <img width="618" height="75" alt="image" src="https://github.com/user-attachments/assets/bc905755-470e-4716-afed-35e40f3c9835" />

**Ganon Vulnerable**
The Ganon Vulnerable has zero logic features.  It is purely cosmetic and chose not to add to the tracker.  If added, it has no logic behind it. 
- <img width="351" height="79" alt="image" src="https://github.com/user-attachments/assets/e2791478-eb2e-46c4-be47-07e9ba09d88a" />

---
### Gameplay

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
--

**Pottery Shuffle** 
  - Introduced in v1.1.17, and modified in v1.1.18 to account for more options.
  - <img width="455" height="320" alt="image" src="https://github.com/user-attachments/assets/40bd3742-dce2-49c5-bc89-93964cd0b9f8" />
  - see [Pots and Enemy Drops](https://github.com/hutchch/ALTTPR-Tracker/wiki/Pots-and-Enemy-Drops)

**Enemy Drop** 
  - Introduced in v1.1.17 and modified in v1.1.18
  - Key Enemies are those which normally hold keys will drop a random item
  - Underworld are all enemies in the dungeons and some caves where items exists (e.g Mini Moldorm cave, Paradox cave). _Currently not on tracker_
  - <img width="456" height="127" alt="image" src="https://github.com/user-attachments/assets/3a11104f-4222-405d-a8c4-378db7ed6afa" />
  - see [Pots and Enemy Drops](https://github.com/hutchch/ALTTPR-Tracker/wiki/Pots-and-Enemy-Drops)

**Other Settings**

<img width="462" height="202" alt="image" src="https://github.com/user-attachments/assets/217ec711-5834-429c-949e-2c48420e04a5" />

Universal Keys
- (Introduced in v1.1.17)
- This options is for advanced seed types where all the small keys can be used in any dungeon.  
 - <img width="121" height="33" alt="image" src="https://github.com/user-attachments/assets/7d9a6b40-0fdf-4220-9dd8-760deed5cdab" />
 - Keys can be purchased at the shops 
 - Can be found in dungeons
 - Same Dungeon Item Count as the Retro Mode.

Pseudo Boots 
- (introduced in v1.1.16):
- This option is for the advanced seed types where the player begins with boots, but can only run.  The Boots checks such as bonk rocks are not obtainable until the Pegasus Boots are found
 - <img width="131" height="41" alt="image" src="https://github.com/user-attachments/assets/d054da34-29e2-4cdd-aef1-c872009c482c" />
 - <img width="80" height="77" alt="image" src="https://github.com/user-attachments/assets/1ad2c552-61c5-4bef-b8e0-2d974a6036b4" />
 - Plus who doesn't love answering a ton of questions like "Why are the boots blue?"

Mirror Scroll 
- (introduced in v1.1.16):
- This option is for advanced seed types where the player begins with a scroll, that allows them to "mirror out" of a dungeon. 
- This is only a quality of life item, and will be replaced by the Mirror when found.
 - <img width="135" height="37" alt="image" src="https://github.com/user-attachments/assets/d7618652-11e6-461a-a2c9-980a3a3aa501" />
 - <img width="70" height="72" alt="image" src="https://github.com/user-attachments/assets/d6a185a7-e831-41fe-9d6c-4554e15e882c" />
 - And more questions like "What is that map looking thing?"

Shop Sanity 
- (introduced in v1.1.17):
- This option is for advanced seed types where the shops could have a major item.
 - <img width="967" height="535" alt="image" src="https://github.com/user-attachments/assets/65aeb0d6-7149-4d4b-82db-ad4d5d1f97a5" />
 - These are not autotracked, so the user will need to clear it on the map as they verify

Bonk Shuffle 
- (introduced in v1.1.17):
- This option is for advanced seed types where the various bonk locations could contain an item
 - <img width="964" height="506" alt="image" src="https://github.com/user-attachments/assets/f8474de6-cb41-4048-b88b-dea5d1b44ece" />
 - Logic is mapped out int [Bonk Shuffle Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Bonk-Shuffle-Logic)

--

Entrance Shuffle
- (introduced in v1.1.14):
- This is for entrance shuffle mode
  - <img width="215" height="37" alt="image" src="https://github.com/user-attachments/assets/b207087e-32a9-49e8-a2b1-8f5a06a09d6f" />
  - See [Entrance Marking](https://github.com/hutchch/ALTTPR-Tracker/wiki/Entrance-Shuffle-Marking)

Boss Shuffle:
- (Introduced in v1.1.11) 
- This option is designed for Boss Tracking 
  - <img width="205" height="37" alt="image" src="https://github.com/user-attachments/assets/aba82877-4c01-4302-a6f5-9a9474c55dca" />
  - Select No if the Seed was generated with Boss Shuffle "None"
  - Select Yes if the Seed was generated with any other option
  - <img width="326" height="200" alt="image" src="https://github.com/user-attachments/assets/3f7228ca-ce98-4011-85c4-5128cd1fee72" />

Enemizer:
- This option is if enemies are random or shuffled.
  - <img width="216" height="30" alt="image" src="https://github.com/user-attachments/assets/c82e77b7-81be-4466-84b6-70c37a844909" />
  - Select No if the Seed was generated with Enemy Shuffle "None"
  - Select Yes if the Seed was generated with any other option
  - <img width="316" height="151" alt="image" src="https://github.com/user-attachments/assets/f924be5c-86da-4217-90ab-108ca1c53a96" />

Swordless:
- This option is if the swordless option was selected. 
 - <img width="178" height="30" alt="image" src="https://github.com/user-attachments/assets/0e611fce-896f-42f6-9bfa-7ba88340693f" />
 - <img width="343" height="65" alt="image" src="https://github.com/user-attachments/assets/fa19dacf-29b9-4fb4-9fbc-b5f30ae96474" />
 - By default it is set to No. 

Race Mode:
- Introduced in v1.1.15
- This will set the tracker to be TARC Racing compliant.  
  - <img width="235" height="50" alt="image" src="https://github.com/user-attachments/assets/0ee9dd52-131f-4c98-a673-2918ef2a5c4d" />
  - Currently the only questionable feature is the Item Sounds
  - There may be future things that will be added that are not race compliant, and this will shut them off. 

***
PRESETS:
- This provides a way to load presets, such as Lord Seed, which will load enemizer, Boss shuffle and standard World State.
  - Just scroll to the preset to load
  - Hit the "Load Preset" button and all the settings will change
  - <img width="246" height="162" alt="image" src="https://github.com/user-attachments/assets/d2c7bb45-0235-4d69-bfdd-66db808c8530" />

Seed Link: 
- Introduced in (v1.1.17)
- This will pull the meta data from alttpr.com (Only works will alttpr.com, the other sites will not work)
  - <img width="495" height="39" alt="image" src="https://github.com/user-attachments/assets/769e3f06-fb35-421b-abca-382c7459ef4c" />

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


