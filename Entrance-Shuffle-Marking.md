The entrance shuffle was built to mimic the ALTTP Community Tracker with a few changes
  - For reference here is the ALTTP Community Tracker [Entrance Shuffle Instructions]
(https://alttprtracker.mfns.dev/instructions.html#entrance)
***
_NOTE: Entrance Shuffle the player needs to mark the map.  There is no autotracking for marking entrances._
 - It is up to the player to detirmine if they can defeat an area.  
 - Colors may be off, I have tried to capture all the logic, but there are instances where I may have missed. 
***

### Entrance Markers
Each overworld entrance has a dot on the map. By default they're colored based on logic reachability (red = can't reach, clear = can reach). Once you've physically found an entrance in-game, you assign it a label.

### Labeling an Entrance
Click an entrance marker → a popup appears → type the label code (e.g. Kid, Spike, TR M, HC W). This tells the tracker "this entrance leads to that destination."

### Label Codes
- Single-exit caves: Kid, Smith, Mimic, Bat, Sahas, Spike — named after what's inside
- Dungeon entrances: EP, DP, ToH, PoD, SP, SW, TT, IP, MM, TR M, TR W, TR E, TR B, GT, HC W, HC E, HC S
- Other named caves use their short names

### Connector Pairs
Some labels come in pairs — labeling both sides of a connector unlocks logic for that path:

- TR M + TR W (Turtle Rock main↔west)
- TR E + TR B (Turtle Rock east↔back)

Once both sides are labeled, the tracker treats them as connected for reachability.

### Clearing an Entrance

Click the marker → check the "Cleared" box. The marker dims/changes appearance. Certain key checks auto-clear their entrance when you collect the item — Kid, Smith, Mimic, Bat, Sahas, and Spike all do this automatically when you mark the check in the checklist.

### Notes
Click an entrance → there's a notes field for jotting what you found there.

### Save / Load
Bottom bar has 💾 Save and 📂 Load buttons (entrance shuffle mode only). Saves all labels, connections, cleared state, notes, and check state to a JSON file so you can resume a seed later.

***
Map:
- <img width="867" height="425" alt="image" src="https://github.com/user-attachments/assets/73f7f8bb-397a-4cac-8706-067aa3ec464d" />

Map Pop-up Menu:
- <img width="619" height="343" alt="image" src="https://github.com/user-attachments/assets/aeeceab2-48ed-4c55-a9a5-7b37bdaadf63" />

***
## Light World Dungeons:
 - Hyrule Castle (HC)
   - <img width="134" height="84" alt="image" src="https://github.com/user-attachments/assets/36bd04fa-4e58-42e7-8461-3fc8f971a8da" />
   - HC-M
   - HC-W
   - HC-E
   - If Entrances are marked with these labels, the logic treats it as a connector, as the player can traverse the interior of the castle and exit through the various doors.

 - Castle Tower (CT) also known as Aga Tower
   - CT
     - The label follows the following logic:
       - Red with no sword (hammer if swordless)
       - Yellow if the player has a sword but no lamp
       - Green if the player has a lamp
     - <img width="87" height="55" alt="image" src="https://github.com/user-attachments/assets/a79fd6e6-b393-491a-98e6-cf6b7794982d" />

 - Eastern Palace
   - <img width="73" height="78" alt="image" src="https://github.com/user-attachments/assets/ed68fb0c-276d-4c8f-ae25-5a7c39e61df5" />
   - EP
     - The label follows the following logic:
       - Yellow if no lamp (also bow if non-enemizer)
       - Green if the player has the lamp (also bow if non-enemizer)

 - Desert Palace
   - <img width="103" height="121" alt="image" src="https://github.com/user-attachments/assets/35730d40-20f5-482e-b482-ea3bb86adcda" />
   - Desert Palace Entrance Marking
     - If Entrances are marked with these labels, the logic treats it as a connector, as the player can traverse the interior of the dungeon and exit through the various doors.
     - DP M
     - DP W
     - DP E
   - DP N = This is the Desert Palace North
     - This is the back of desert.  Where the boss is
     - The label follows the following logic:
       - Yellow if no DP Big key + lamp or firerod
       - Green if the player has a fire source and the big key
    
 - Tower of Hera
   - <img width="80" height="53" alt="image" src="https://github.com/user-attachments/assets/8159944e-b974-4a22-b1ca-d56268ee25cb" />
   - ToH
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the lamp or firerod
***
## Dark World Dungeons:
 - Palace of Darkness
   - <img width="79" height="75" alt="image" src="https://github.com/user-attachments/assets/a020598f-8ad1-4dd2-8605-c962b39159f7" />
   - ToH
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the lamp or firerod

 - Swamp Palace
   - <img width="73" height="61" alt="image" src="https://github.com/user-attachments/assets/664ddca3-60de-4cf5-9351-c031430c278e" />
   - <img width="84" height="71" alt="image" src="https://github.com/user-attachments/assets/5b5b0db3-932f-405a-9bdd-3706fafe9280" />
   - SP
     - The label follows the following logic:
       - Red if no Dam connector (This is how the water is drained) + flippers
       - Yellow if no hammer or hookshot
       - Green if the player has the dam marked + flippers + hammer + hookshot

 - Skull Woods
   - <img width="164" height="134" alt="image" src="https://github.com/user-attachments/assets/e49787ea-1da2-4a4a-a0cb-88b9fef1c4b5" />
   - SW M = Skull Woods Main Entrance (Big Chest)
   - SW E = Skull Woods East Entrance (Acts as a Connector to SW W)
   - SW W = Skull Woods West Entrance (Acts as a Connector to SW E)
   - SW = Skull Woods Boss 
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the lamp or firerod

 - Thieves Town
   - <img width="128" height="90" alt="image" src="https://github.com/user-attachments/assets/332665c4-02de-4ac1-bcbc-724d58fe521f" />
   - TT
     - The label follows the following logic:
       - Yellow if no hammer
       - Green if the player has the hammer

 - Ice Palace
   - <img width="67" height="75" alt="image" src="https://github.com/user-attachments/assets/e7b601be-eefd-4253-b602-bb6d16b1f0e6" />
   - IP
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the hammer + hookshot

 - Misery Mire
   - <img width="105" height="72" alt="image" src="https://github.com/user-attachments/assets/29376da2-faba-4cce-b87f-062082c78c92" />
   - MM
     - The label follows the following logic:
       - Red if no hookshot or boots
       - Yellow if the player has hooksot or boots
       - Green if the player has the (hookshot or boots) + lamp + cane of somaria

 - Turtle Rock
   - <img width="189" height="82" alt="image" src="https://github.com/user-attachments/assets/fc2d9d32-2d40-4d65-82d6-35f34ec3e450" />
   - TR M = Turtle Rock Main Entrance (This acts as a connector to TR W)
   - TR W = Turtle Rock West Entrance (This acts as a connector to TR M)
   - TR E = Turtle Rock East Entrance (Big Chest) (This acts as a connector to TR B)
   - TR B = Turtle Rock Back Entrance (Laser bridge) (This acts as a connector to TR E)
     - The label follows the following logic:
       - Yellow if no cane of samaria 
       - Green if the player has the Cane of Somaria and TR big key

 - Ganon's Tower
   - <img width="82" height="61" alt="image" src="https://github.com/user-attachments/assets/7d5c382c-527e-4b2b-9003-adca7649feef" />
   - GT
     - The label follows the following logic:
       - Yellow if found
       - Green if the player has hookshot + hammer + cane of somaria + bow + boots

## Light World Key Locations:
 - Magic Shop
   - <img width="41" height="37" alt="image" src="https://github.com/user-attachments/assets/c5bacc8b-18a4-439c-a6b8-e73c6add2e3c" />
   - Requires Mushroom to turn green
 - Sahasrahla 
   - <img width="48" height="37" alt="image" src="https://github.com/user-attachments/assets/62dc6a00-fcb5-4b9a-becf-ad52c185979a" />
   - Requires Green Pendant to turn green
 - Sick Kid
   - <img width="34" height="44" alt="image" src="https://github.com/user-attachments/assets/ee2e8093-86ce-4781-b11f-023aab96e729" />
   - Requires bottle to turn green
 - Mimic Cave
   - <img width="48" height="40" alt="image" src="https://github.com/user-attachments/assets/82df8d5b-efe2-4ee2-b9fb-287550f94940" />
   - Requires Hammer turn green
 - Black Smith
   - <img width="42" height="40" alt="image" src="https://github.com/user-attachments/assets/ae86d7be-a4b5-457f-8954-df6c77a21624" />
   - Requires Titan's Mitts to turn green
 - Magic Bat
   - <img width="37" height="40" alt="image" src="https://github.com/user-attachments/assets/077a9024-f227-4f6b-823d-79eff02a72a9" />
   - Requires the Powder to turn green
 - Library
   - <img width="43" height="40" alt="image" src="https://github.com/user-attachments/assets/9446b367-fa7a-4d91-87b3-f552f4d954c3" />
   - Requires the boots to turn green
 - Dam
   - <img width="43" height="38" alt="image" src="https://github.com/user-attachments/assets/2c66902b-1a06-4d46-adf0-3c8e1d555105" />


## Dark World Key Locations
 - Big Bomb Shop 
   - <img width="34" height="31" alt="image" src="https://github.com/user-attachments/assets/40c9b0cb-1918-457d-a777-4b3d0e37b2d1" />
   - Requires both red crystals to turn green
 - Bumper Cave
   - <img width="40" height="37" alt="image" src="https://github.com/user-attachments/assets/590785c3-482e-4cfb-a884-146344ac8307" />
   - This is a connector.  
     - Ensure you mark the connector points. 
 - Spike Cave
   - <img width="35" height="32" alt="image" src="https://github.com/user-attachments/assets/79c38245-0744-43bf-99d1-0bddd055fc14" />
   - Requires Hammer + cape or byrna to turn green
 - Hookshot Cave


## Starting Locations:
 - Links House
   - <img width="48" height="46" alt="image" src="https://github.com/user-attachments/assets/0d7e0ef6-d828-4818-96fe-464371e2853d" />
 - Sanctuary
   - <img width="42" height="35" alt="image" src="https://github.com/user-attachments/assets/0514a15f-8afa-426c-83ec-59310bb70e07" />
 - Mountain 
   - <img width="52" height="46" alt="image" src="https://github.com/user-attachments/assets/2fcb7776-5c46-41d7-8e7c-ac72197e7a6a" />

## General Key Locations:
 - Rupee Hoard
   - <img width="27" height="43" alt="image" src="https://github.com/user-attachments/assets/20473d19-5959-489c-80c7-3b9b75722e3d" />
 - Shop
   - <img width="22" height="43" alt="image" src="https://github.com/user-attachments/assets/e0213b4c-78f9-48ac-b3d2-7be18f9366fc" />
 - Dark Room
   - <img width="44" height="42" alt="image" src="https://github.com/user-attachments/assets/21202b10-04ee-43fe-a119-703b77e68342" />
 - Item
   - <img width="35" height="42" alt="image" src="https://github.com/user-attachments/assets/799bdcda-c983-4a3f-b861-c8ee7216d7e4" />
 - Fairy
   - <img width="31" height="39" alt="image" src="https://github.com/user-attachments/assets/9b968531-c659-4af1-9e0e-8bb90ced1a49" />


Add Connector this will connect 2 enterances together.  For example the Two Brothers house, where the wall needs to be bombed, is connecting 2 entrances together.  Use a connector to connect the entrances. 

<img width="623" height="154" alt="image" src="https://github.com/user-attachments/assets/593a0a4f-0780-4f53-bdf5-e767604d5b0c" />

Setting the connector as One Way, will visually show an arrow on the map 

<img width="307" height="183" alt="image" src="https://github.com/user-attachments/assets/76b39f0c-83c4-4841-b25f-d91410e0a311" />

***

Checklist
 - The checklist is a list of all the overworld checks.  
   - The colors are meaningless, as the entrance could be anywhere
   - When the player obtains the check, it will grey out
   - <img width="355" height="900" alt="image" src="https://github.com/user-attachments/assets/a4368335-b776-4111-90d6-141af3fe795f" />

