The entrance shuffle was built to mimic the ALTTP Community Tracker with a few changes
  - For reference here is the ALTTP Community Tracker [Entrance Shuffle Instructions]
(https://alttprtracker.mfns.dev/instructions.html#entrance)
***
_NOTE: Entrance Shuffle the player needs to mark the map.  There is no autotracking for marking entrances._
 - It is up to the player to detirmine if they can defeat an area.  
 - Colors may be off, I have tried to capture all the logic.
   - Green is accessable
   - Orange can be seen
   - Yellow maybe possible 
   - Red not accessible
***

### Entrance Shuffle Settings
Entrance shuffle adds the option of tracking how overworld entrances (and their underworld/interior counterparts) are linked. You can link entrances a variety of ways and you have the option to quickly mark entrances as junk, dark caves or even add "pins" to the location to help you remember to revisit the location later.

Learn about the randomizer's entrance shuffle options under the Entrance Shuffle section of [alttpr.com/en/options](https://alttpr.com/en/options)

Entrances are shuffled and the option to track entrances is enabled on the Light World and Dark World maps. Rigth Click the Map icon to toggle to tracking entrances, a menu will appear. Tap on the appropriate link text, then select the link you would like to create.

Example: You enter Blind's Hideout and discover it links to Eastern Palace. You can then follow these steps to track the link:

- Right click "Blind's Hideout" from the map
  - <img width="152" height="57" alt="image" src="https://github.com/user-attachments/assets/6bd638e0-362c-4987-b501-1b60427def21" />
- Click on Connector button
  - <img width="147" height="82" alt="image" src="https://github.com/user-attachments/assets/796ad578-37c8-49cd-82b7-60a7aa70b0ff" />
- Click on the destination in this example "Eastern Palace Entrance"
- The link is now created, and visually shown on the map
  - <img width="612" height="80" alt="image" src="https://github.com/user-attachments/assets/e8458162-9b06-43d8-9442-fe487028b111" />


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
 ### Hyrule Castle (HC)
   - <img width="134" height="84" alt="image" src="https://github.com/user-attachments/assets/36bd04fa-4e58-42e7-8461-3fc8f971a8da" />
   - HC-M
     - <img width="384" height="244" alt="image" src="https://github.com/user-attachments/assets/8bb51e3b-eda4-4446-93d3-11e9f53ce193" />
   - HC-W
     - <img width="388" height="251" alt="image" src="https://github.com/user-attachments/assets/51c6f5f0-bb47-4bb5-934c-d3d1d7e46615" />
   - HC-E
     - <img width="386" height="249" alt="image" src="https://github.com/user-attachments/assets/bf4fcfd9-e499-4da3-b14f-0d486021d9a6" />
   - If Entrances are marked with these labels, the logic treats it as a connector, as the player can traverse the interior of the castle and exit through the various doors.

 ### Castle Tower (CT) also known as Aga Tower
   - <img width="87" height="55" alt="image" src="https://github.com/user-attachments/assets/a79fd6e6-b393-491a-98e6-cf6b7794982d" />
   - CT
     - <img width="362" height="245" alt="image" src="https://github.com/user-attachments/assets/ff7e1706-2c51-476f-86e8-3d8f7685de11" />
     - The label follows the following logic:
       - Red with no sword (hammer if swordless)
       - Yellow if the player has a sword but no lamp
       - Green if the player has a lamp

 ### Eastern Palace
   - <img width="73" height="78" alt="image" src="https://github.com/user-attachments/assets/ed68fb0c-276d-4c8f-ae25-5a7c39e61df5" />
   - EP
     - <img width="372" height="258" alt="image" src="https://github.com/user-attachments/assets/0dda5473-064d-45a4-9df1-dc3936905ac9" />
     - The label follows the following logic:
       - Yellow if no lamp (also bow if non-enemizer)
       - Green if the player has the lamp (also bow if non-enemizer)

 ### Desert Palace
   - <img width="103" height="121" alt="image" src="https://github.com/user-attachments/assets/35730d40-20f5-482e-b482-ea3bb86adcda" />
   - Desert Palace Entrance Marking
     - If Entrances are marked with these labels, the logic treats it as a connector, as the player can traverse the interior of the dungeon and exit through the various doors.
     - DP M
       - <img width="382" height="239" alt="image" src="https://github.com/user-attachments/assets/7b666a73-02b8-4636-a5c3-804fe5c790cd" />
     - DP W
       - <img width="378" height="251" alt="image" src="https://github.com/user-attachments/assets/9fe5f3bb-6086-4392-8877-dfb57a33e6dd" />
     - DP E
       - <img width="355" height="230" alt="image" src="https://github.com/user-attachments/assets/07e43fba-987d-4b1f-a118-07edee793be9" />
     - DP N = This is the Desert Palace North
       - <img width="380" height="261" alt="image" src="https://github.com/user-attachments/assets/038f3cde-07ab-4b31-8b22-a03a2819818c" />
       - This is the back of desert.  Where the boss is
       - The label follows the following logic:
         - Yellow if no DP Big key + lamp or firerod
         - Green if the player has a fire source and the big key
    
 ### Tower of Hera
   - <img width="80" height="53" alt="image" src="https://github.com/user-attachments/assets/8159944e-b974-4a22-b1ca-d56268ee25cb" />
   - ToH
     - <img width="378" height="246" alt="image" src="https://github.com/user-attachments/assets/baa9577a-ae7b-4e40-9eff-c0d0eb034512" />
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the lamp or firerod
***
## Dark World Dungeons:
 ### Palace of Darkness
   - <img width="79" height="75" alt="image" src="https://github.com/user-attachments/assets/a020598f-8ad1-4dd2-8605-c962b39159f7" />
   - PoD
     - <img width="372" height="255" alt="image" src="https://github.com/user-attachments/assets/6f76433e-30ad-4b4a-a624-cefb242db796" />
     - The label follows the following logic:
       - Yellow if no bow, hammer, or either lamp or firerod
       - Green if the player has the each item

 ### Swamp Palace
   - <img width="73" height="61" alt="image" src="https://github.com/user-attachments/assets/664ddca3-60de-4cf5-9351-c031430c278e" />
   - <img width="84" height="71" alt="image" src="https://github.com/user-attachments/assets/5b5b0db3-932f-405a-9bdd-3706fafe9280" />
   - SP
     - <img width="378" height="270" alt="image" src="https://github.com/user-attachments/assets/9a3032aa-6599-4479-a7a8-6c637173eb0d" />
     - The label follows the following logic:
       - Red if no Dam connector (This is how the water is drained) + flippers
       - Yellow if no hammer or hookshot
       - Green if the player has the dam marked + flippers + hammer + hookshot

 ### Skull Woods
   - <img width="164" height="134" alt="image" src="https://github.com/user-attachments/assets/e49787ea-1da2-4a4a-a0cb-88b9fef1c4b5" />
   - SW M = Skull Woods Main Entrance (Big Chest)
     - <img width="339" height="231" alt="image" src="https://github.com/user-attachments/assets/ceb6c7d4-037b-4c2b-814a-88dce0cab1f1" />
   - SW E = Skull Woods East Entrance (Acts as a Connector to SW W)
     - <img width="326" height="235" alt="image" src="https://github.com/user-attachments/assets/d1be0021-55f4-42fe-ad31-2c5d44bd5890" />
   - SW W = Skull Woods West Entrance (Acts as a Connector to SW E)
     - <img width="379" height="257" alt="image" src="https://github.com/user-attachments/assets/24ed6380-7e29-4517-993c-0f62b5dd9ab3" />
   - SW = Skull Woods Boss 
     - <img width="360" height="257" alt="image" src="https://github.com/user-attachments/assets/18dd699c-ecdd-4e4a-89af-ef7b9eb93998" />
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the lamp or firerod

 ### Thieves Town
   - <img width="128" height="90" alt="image" src="https://github.com/user-attachments/assets/332665c4-02de-4ac1-bcbc-724d58fe521f" />
   - TT
     - <img width="377" height="265" alt="image" src="https://github.com/user-attachments/assets/ae1f6d34-7c49-4d1b-a5f3-ddb24b8b8758" />
     - The label follows the following logic:
       - Yellow if no hammer
       - Green if the player has the hammer

 ### Ice Palace
   - <img width="67" height="75" alt="image" src="https://github.com/user-attachments/assets/e7b601be-eefd-4253-b602-bb6d16b1f0e6" />
   - IP
     - <img width="370" height="259" alt="image" src="https://github.com/user-attachments/assets/cf65f767-fafe-4a8c-aac1-c393a142ecf3" />
     - The label follows the following logic:
       - Yellow if no lamp or firerod
       - Green if the player has the hammer + hookshot

 ### Misery Mire
   - <img width="105" height="72" alt="image" src="https://github.com/user-attachments/assets/29376da2-faba-4cce-b87f-062082c78c92" />
   - MM
     - <img width="374" height="268" alt="image" src="https://github.com/user-attachments/assets/e4dec0b6-6a65-4f7a-9bd3-aa07f6429847" />
     - The label follows the following logic:
       - Red if no hookshot or boots
       - Yellow if the player has hooksot or boots
       - Green if the player has the (hookshot or boots) + lamp + cane of somaria

 ### Turtle Rock
   - <img width="189" height="82" alt="image" src="https://github.com/user-attachments/assets/fc2d9d32-2d40-4d65-82d6-35f34ec3e450" />
   - TR M = Turtle Rock Main Entrance (This acts as a connector to TR W)
     - <img width="558" height="365" alt="image" src="https://github.com/user-attachments/assets/314d1097-d654-4b94-b458-40589684e367" />
   - TR W = Turtle Rock West Entrance (This acts as a connector to TR M)
     - <img width="453" height="345" alt="image" src="https://github.com/user-attachments/assets/501c27b4-e89b-4038-ace4-6b4e2f85c373" />
     - This is typically where the laser eyes are.
   - TR E = Turtle Rock East Entrance (Big Chest) (This acts as a connector to TR B)
     - <img width="404" height="345" alt="image" src="https://github.com/user-attachments/assets/c4838e9a-49f9-4dcf-8ef6-79faadc4acf4" />
   - TR B = Turtle Rock Back Entrance (Laser bridge) (This acts as a connector to TR E)
     - <img width="542" height="356" alt="image" src="https://github.com/user-attachments/assets/508654bb-9c04-4b47-b819-9c09d1d0f3ce" />
     - The label follows the following logic:
       - Yellow if no cane of samaria 
       - Green if the player has the Cane of Somaria and TR big key

 ### Ganon's Tower
   - <img width="82" height="61" alt="image" src="https://github.com/user-attachments/assets/7d5c382c-527e-4b2b-9003-adca7649feef" />
   - GT
     - <img width="371" height="262" alt="image" src="https://github.com/user-attachments/assets/82bec8c4-e162-4d2e-83f1-744054beb829" />
     - The label follows the following logic:
       - Yellow if found
       - Green if the player has hookshot + hammer + cane of somaria + bow + boots

## Light World Key Locations:
 ### Magic Shop
   - <img width="41" height="37" alt="image" src="https://github.com/user-attachments/assets/c5bacc8b-18a4-439c-a6b8-e73c6add2e3c" />
   - Requires Mushroom to turn green
   - <img width="353" height="248" alt="image" src="https://github.com/user-attachments/assets/7f4510fb-fe20-4f15-a2a8-0e481f055aff" />
   - When the check is cleared it will clear the Green square and leave the Label above the entrance. - IN-PROGRESS

 ### Sahasrahla 
   - <img width="48" height="37" alt="image" src="https://github.com/user-attachments/assets/62dc6a00-fcb5-4b9a-becf-ad52c185979a" />
   - Requires Green Pendant to turn green
   - <img width="329" height="242" alt="image" src="https://github.com/user-attachments/assets/76d94a9a-2a0f-4ac5-8eb3-8a0394751003" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 - Sick Kid
   - <img width="34" height="44" alt="image" src="https://github.com/user-attachments/assets/ee2e8093-86ce-4781-b11f-023aab96e729" />
   - Requires bottle to turn green
   - <img width="334" height="244" alt="image" src="https://github.com/user-attachments/assets/d9fa6130-a1a8-44cb-8bed-4b24e2657987" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 ### Mimic Cave
   - <img width="48" height="40" alt="image" src="https://github.com/user-attachments/assets/82df8d5b-efe2-4ee2-b9fb-287550f94940" />
   - Requires Hammer turn green
   - <img width="358" height="252" alt="image" src="https://github.com/user-attachments/assets/b323abb7-b610-4fcc-870a-3c7bf3673324" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS
 
 ### Black Smith
   - <img width="42" height="40" alt="image" src="https://github.com/user-attachments/assets/ae86d7be-a4b5-457f-8954-df6c77a21624" />
   - Requires Titan's Mitts to turn green
   - <img width="329" height="237" alt="image" src="https://github.com/user-attachments/assets/d1b0bcf4-587d-4202-bf9d-259e93da932c" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 ### Magic Bat
   - <img width="37" height="40" alt="image" src="https://github.com/user-attachments/assets/077a9024-f227-4f6b-823d-79eff02a72a9" />
   - Requires the Powder to turn green
   - <img width="358" height="250" alt="image" src="https://github.com/user-attachments/assets/2726a756-8124-45c1-8cf9-22ac40f7b000" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 ### Library
   - <img width="43" height="40" alt="image" src="https://github.com/user-attachments/assets/9446b367-fa7a-4d91-87b3-f552f4d954c3" />
   - Requires the boots to turn green
   - <img width="347" height="247" alt="image" src="https://github.com/user-attachments/assets/aacbd440-1f69-4808-8c8b-8c9752afd0e0" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 ### Dam
   - <img width="43" height="38" alt="image" src="https://github.com/user-attachments/assets/2c66902b-1a06-4d46-adf0-3c8e1d555105" />
   - The Sunken Treasure check relies on this being marked
   - Swamp Palace Logic requires this to be marked to show available.
   - <img width="362" height="258" alt="image" src="https://github.com/user-attachments/assets/b2f5dc5b-c4de-4ae4-8986-c11ad303be19" />

***
## Dark World Key Locations
 ### Big Bomb Shop 
   - <img width="34" height="31" alt="image" src="https://github.com/user-attachments/assets/40c9b0cb-1918-457d-a777-4b3d0e37b2d1" />
   - Requires both red crystals to turn green
   - <img width="309" height="240" alt="image" src="https://github.com/user-attachments/assets/51e984ce-df23-45c0-8bef-6e94d315f5a2" />

 ### Bumper Cave
   - <img width="40" height="37" alt="image" src="https://github.com/user-attachments/assets/590785c3-482e-4cfb-a884-146344ac8307" />
   - This is a connector.  
     - Ensure you mark the connector points. 
   - <img width="365" height="261" alt="image" src="https://github.com/user-attachments/assets/892d6edb-73a5-4543-bd4b-fae6bcf5edac" />
   - <img width="356" height="256" alt="image" src="https://github.com/user-attachments/assets/455b5c76-ec08-455e-9cc9-df23e6992617" />

 ### Spike Cave
   - <img width="35" height="32" alt="image" src="https://github.com/user-attachments/assets/79c38245-0744-43bf-99d1-0bddd055fc14" />
   - This is a connector.  
     - Ensure you mark the connector points. 
   - Requires Hammer + cape or byrna to turn green
   - <img width="368" height="268" alt="image" src="https://github.com/user-attachments/assets/78f1dbdf-178d-48c6-b3b5-9ebb65cbcd71" />
   - <img width="351" height="253" alt="image" src="https://github.com/user-attachments/assets/02a36aee-de13-41a0-b961-0811ca3d05fe" />
   - When the check is cleared it will clear the entrance off the map. - IN-PROGRESS

 ### Hookshot Cave
   - <img width="75" height="59" alt="image" src="https://github.com/user-attachments/assets/d0f211a4-cc0c-4ba1-abc6-6ec6d10acfa3" />
   - This is a connector.  
     - Ensure you mark the connector points.
   - Requires the hook shot to turn green
   - <img width="361" height="264" alt="image" src="https://github.com/user-attachments/assets/a06baffd-2578-4952-8118-2b6aed225fd3" />


## Starting Locations:
 - Links House
   - <img width="48" height="46" alt="image" src="https://github.com/user-attachments/assets/0d7e0ef6-d828-4818-96fe-464371e2853d" />
   - <img width="360" height="258" alt="image" src="https://github.com/user-attachments/assets/29bacfc2-9a0c-4238-beff-9f899a54f0ab" />
 - Sanctuary
   - <img width="42" height="35" alt="image" src="https://github.com/user-attachments/assets/0514a15f-8afa-426c-83ec-59310bb70e07" />
   - <img width="362" height="254" alt="image" src="https://github.com/user-attachments/assets/bd25c789-f9d2-40d9-b7d1-82e70f1bd0ab" />
 - Mountain 
   - <img width="52" height="46" alt="image" src="https://github.com/user-attachments/assets/2fcb7776-5c46-41d7-8e7c-ac72197e7a6a" />
   - <img width="322" height="241" alt="image" src="https://github.com/user-attachments/assets/9bfa85f2-1218-4b2e-872c-738df3130b93" />
   - This is a connector.  
     - Ensure you mark the connector points. 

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

