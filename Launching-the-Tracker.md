When Launching, select the game style settings and press the Launch buttons. (The Items/Map can be launched separately if the scaling needs to be adjusted).

<img width="537" height="945" alt="image" src="https://github.com/user-attachments/assets/759a3d95-b001-47e3-93d8-6e84b9ac508b" />


Beginning with v1.1.13, the tracker will look for updates and notify when an update is available 
 - <a target="_blank" href="https://img.ge/en/7ht97gSOru2kWED"><img  src="https://img.ge/i/oK6Tf55.png" img width="250" height="150" alt="image.png"/></a>
 
***

## Tracker Launch Settings
Select the settings for the game that was generated.   Each setting has different logic, so for the best experience match the settings on the generated game. 

<a target="_blank" href="https://img.ge/en/VmIZSQZMmCWe6Qe"><img  src="https://img.ge/i/NJY8q20.png" alt="image.png"/></a>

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

<a target="_blank" href="https://img.ge/en/HATNww8TP8qYpq8"><img  src="https://img.ge/i/V1KhC12.png" alt="image.png"/></a>

* Standard: is for Standard settings in the Dungeon Item Shuffle from [alttpr.com](http://alttpr.com/)
  - <a target="_blank" href="https://img.ge/en/72NeygnJWbwJ2fK"><img  src="https://img.ge/i/KRWod62.png" width="650" height="200" alt="image.png"/></a>
* Map/Compasses: Maps and Compasses are shuffled. The map will show a map icon when the map for that dungeon is discovered. 
* Map/Compasses/Small Key: Maps, Compasses and small keys for the dungeons are shuffled. 
* Key Sanity: Maps, Compasses, small keys and big keys for the dungeons are shuffled. 
  - <a target="_blank" href="https://img.ge/en/AlJ4zC9Qd2dMKyn"><img  src="https://img.ge/i/iGHd492.png" img width="450" height="200" alt="image.png"/></a>
 
---
### Goal

**GOAL:** 
The Goal has zero logic features.  It is purely cosmetic and chose not to add to the tracker.  If added, it has no logic behind it. 
 - <a target="_blank" href="https://img.ge/en/Wamd1pcHShsUAc9"><img  src="https://img.ge/i/LTx8t38.png" img width="405" height="460" alt="image.png"/></a>
 - I chose not to have a goal setting in the tracker. Goals: in various trackers the goal setting is almost all cosmetic. The only useful logical item is crystals to open GT.
  -  My take: skip the dropdown; if you want anything, a "Ganon Vulnerable: N / all dungeons" readout beside the GT Requirement is only cosmetic and hold no value in the actual logic. 
  - I chose not to add fluff due to this reason.  Adding a section is meaningless and does nothing in my view, especially if it is only cosmetic.  
  - This may change and I may conform the other trackers, by adding a meaningless dropdown to the launch page. 

**Ganon Tower Crystal Requirement:**
This is the setting that the tracker will use to show if GT is green or not on the map.  Match the “Open Tower” in the Goal settings.

- <a target="_blank" href="https://img.ge/en/SlppfPYC9U86ZTT"><img  src="https://img.ge/i/KevEb73.png" alt="image.png"/></a>
- <a target="_blank" href="https://img.ge/en/pdXkxbgLCQvqI7i"><img  src="https://img.ge/i/MKnL168.png" img width="618" height="75" alt="image.png"/></a>

**Ganon Vulnerable**
The Ganon Vulnerable has zero logic features.  It is purely cosmetic and chose not to add to the tracker.  If added, it has no logic behind it. 

---
### Gameplay

**World State Mode:**
Mode refers to the World state.  Standard is the typical escape, and Open is without escape. 
- <a target="_blank" href="https://img.ge/en/xau4OhIf8sLEpT4"><img  src="https://img.ge/i/Fx8kM17.png" alt="image.png"/></a>

When Generating a Seed it is referenced as:
* <a target="_blank" href="https://img.ge/en/SrzGnkflORPOieO"><img  src="https://img.ge/i/M6IV55.png" alt="image.png"/></a>
* Standard
  - Standard is the typical escape, and Open is without escape. 
* Open 
  - This is Open world.  
    - Player starts at Links House or Sanctuary 
  - The other options Open mode should be sufficient.  See https://alttpr.com/en/options for information. 
* Inverted
  - Inverted World.  Player starts in the Dark World
    - Links House or Dark Sanctuary
* Retro
  - This is a throwback mode to the Original Legend of Zelda
    - See [Retro Mode](https://github.com/hutchch/ALTTPR-Tracker/wiki/Randomizer-Mode#retro-mode)
* Other
  - This is for other play styles.  
    - This is primarily for item tracking.  
    - The work involved in adding these features is very demanding and time consuming.
--

**Pottery Shuffle** 
  - Introduced in v1.1.17, and modified in v1.1.18 to account for more options.
  - <a target="_blank" href="https://img.ge/en/IpTFEPrw6J2It78"><img  src="https://img.ge/i/Br5p679.png" alt="image.png"/></a>
  - see [Pots and Enemy Drops](https://github.com/hutchch/ALTTPR-Tracker/wiki/Pots-and-Enemy-Drops)

**Enemy Drop** 
  - Introduced in v1.1.17 and modified in v1.1.18
  - Key Enemies are those which normally hold keys will drop a random item
  - Underworld are all enemies in the dungeons and some caves where items exists (e.g Mini Moldorm cave, Paradox cave). _Currently not on tracker_
  - <a target="_blank" href="https://img.ge/en/DUEuMK9CZJdwJGR"><img  src="https://img.ge/i/WV7qO14.png" alt="image.png"/></a>
  - see [Pots and Enemy Drops](https://github.com/hutchch/ALTTPR-Tracker/wiki/Pots-and-Enemy-Drops)

**Other Settings**

<a target="_blank" href="https://img.ge/en/Zvcp6l9GgoAwBei"><img  src="https://img.ge/i/w9fKp57.png" alt="image.png"/></a>

Universal Keys
- (Introduced in v1.1.17)
- This options is for advanced seed types where all the small keys can be used in any dungeon.  
 - Keys can be purchased at the shops 
 - Can be found in dungeons
 - Same Dungeon Item Count as the Retro Mode.

Pseudo Boots 
- (introduced in v1.1.16):
- This option is for the advanced seed types where the player begins with boots, but can only run.  The Boots checks such as bonk rocks are not obtainable until the Pegasus Boots are found
 - <a target="_blank" href="https://img.ge/en/mOqmPVDla1bdFG0"><img  src="https://img.ge/i/JHCtA27.png" alt="image.png"/></a>
 - Plus who doesn't love answering a ton of questions like "Why are the boots blue?"

Mirror Scroll 
- (introduced in v1.1.16):
- This option is for advanced seed types where the player begins with a scroll, that allows them to "mirror out" of a dungeon. 
- This is only a quality of life item, and will be replaced by the Mirror when found.
 - <a target="_blank" href="https://img.ge/en/XQ7Uy7REUGZVSxI"><img  src="https://img.ge/i/mOREi69.png" alt="image.png"/></a>
 - And more questions like "What is that map looking thing?"

Shop Sanity 
- (introduced in v1.1.17):
- This option is for advanced seed types where the shops could have a major item.
 - <a target="_blank" href="https://img.ge/en/gKPmyfzNhVTH35Q"><img  src="https://img.ge/i/I4KUO48.png" alt="image.png"/></a>
 - These are not autotracked, so the user will need to clear it on the map as they verify

Bonk Shuffle 
- (introduced in v1.1.17):
- This option is for advanced seed types where the various bonk locations could contain an item
 - <a target="_blank" href="https://img.ge/en/IpEfZ5Qyef4xhlN"><img  src="https://img.ge/i/rLwnK93.png" alt="image.png"/></a>
 - Logic is mapped out int [Bonk Shuffle Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Bonk-Shuffle-Logic)

--

Entrance Shuffle
- (introduced in v1.1.14):
- This is for entrance shuffle mode
  - <a target="_blank" href="https://img.ge/en/tq10st6F8cVELEJ"><img  src="https://img.ge/i/bzjLA12.png" alt="image.png"/></a>
  - See [Entrance Marking](https://github.com/hutchch/ALTTPR-Tracker/wiki/Entrance-Shuffle-Marking)

Boss Shuffle:
- (Introduced in v1.1.11) 
- This option is designed for Boss Tracking 
  - <a target="_blank" href="https://img.ge/en/SQVMozV5tgqyVLE"><img  src="https://img.ge/i/VjLXC70.png" alt="image.png"/></a>
  - Select No if the Seed was generated with Boss Shuffle "None"
  - Select Yes if the Seed was generated with any other option
  - <img width="326" height="200" alt="image" src="https://github.com/user-attachments/assets/3f7228ca-ce98-4011-85c4-5128cd1fee72" />

Enemizer:
- This option is if enemies are random or shuffled.
  - <a target="_blank" href="https://img.ge/en/TDvj1GeBEIHthFZ"><img  src="https://img.ge/i/9vV0c7.png" alt="image.png"/></a>
  - Select No if the Seed was generated with Enemy Shuffle "None"
  - Select Yes if the Seed was generated with any other option
  - <img width="316" height="151" alt="image" src="https://github.com/user-attachments/assets/f924be5c-86da-4217-90ab-108ca1c53a96" />

Swordless:
- This option is if the swordless option was selected. 
 - <a target="_blank" href="https://img.ge/en/eciqCrMdk13mTj3"><img  src="https://img.ge/i/jjt9e33.png" alt="image.png"/></a>
 - By default it is set to No. 

Race Mode:
- Introduced in v1.1.15
- This will set the tracker to be TARC Racing compliant.  
  - <a target="_blank" href="https://img.ge/en/ahUTZPHvalw9gks"><img  src="https://img.ge/i/fJAwn1.png" alt="image.png"/></a>
  - Currently the only questionable feature is the Item Sounds
  - There may be future things that will be added that are not race compliant, and this will shut them off. 

***
PRESETS:
- This provides a way to load presets, such as Lord Seed, which will load enemizer, Boss shuffle and standard World State.
  - Just scroll to the preset to load
  - Hit the "Load Preset" button and all the settings will change
  - <a target="_blank" href="https://img.ge/en/sc8xFx744hdNIYr"><img  src="https://img.ge/i/1UIfs71.png" alt="image.png"/></a>
  - <a target="_blank" href="https://img.ge/en/EmLN8OoqOsuOIh3"><img  src="https://img.ge/i/M90qo48.png" alt="image.png"/></a>

Seed Link: 
- Introduced in (v1.1.17)
- This will pull the meta data from alttpr.com (Only works will alttpr.com, the other sites will not work)
  - <a target="_blank" href="https://img.ge/en/LwvjLXVCQlk8pDP"><img  src="https://img.ge/i/W72kH91.png" alt="image.png"/></a>

***

## Launch the Various Components

<a target="_blank" href="https://img.ge/en/7v5NLPVohWyr3iP"><img  src="https://img.ge/i/QZk7F19.png" alt="image.png"/></a>

- Item Only
  - The Various Settings will effect what is shown
  - This will launch the ItemTracker
  - Used to track Items, Dungeons, and Dungeon Prizes
- Map Only
  - Will Launch the map
  - The Various Settings will effect the logic
- Launch Both
  - This will launch both the ItemTracker and the Map


