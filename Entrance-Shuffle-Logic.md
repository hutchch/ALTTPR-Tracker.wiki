 
- <img width="997" height="510" alt="image" src="https://github.com/user-attachments/assets/7b6657c7-fddc-4597-8afc-994064f474cf" />
- It is up to the player to mark the entrances.  See [Entrance Marking](https://github.com/hutchch/ALTTPR-Tracker/wiki/Entrance-Shuffle-Marking)

Here's a summary of the current entrance shuffle logic:

General (both modes)
 - Entrance markers turn grey (cleared) automatically when their associated key check is collected 
   — Kid, Smith, Mimic, Bat, Sahas, Spike. 
 - Connectors and labels feed into synthetic region/entrance tracking which drives check dot colors.
 - Label group connectors — when both labels of a pair are placed on any real entrance markers, they act as a through-dungeon connector:
   - HC M + HC W + HC E (any 2 of 3) → all three labeled entrances count as found
   - DP M + DP W + DP E (any 2 of 3) → same
   - TR M + TR W (both) → connector pair
   - TR E + TR B (both) → connector pair
   - SW E + SW W (both) → connector pair
   - SW M alone → unlocks Skull Woods Final Section

Region cascades — finding an entrance in a region grants access to that region's checks:

Any LW entrance found → LW Kakariko area checks become accessible (in inverted, as bunny)
Mirror + directly found LW Death Mountain entrance → grants DW Death Mountain access
Upper DDM → cascades down to Lower West/East DDM

Check-specific logic (inverted entrance shuffle)

- Bottle Merchant (65) — green only with any LW entrance connector (kakarikoConnectorFound)
- Race Minigame (88) — green only with direct connector to Two Brothers House (West)
- Bumper Cave Ledge (91) — green with connector to Bumper Cave (Top), or connector to Death Mountain Return Cave (West) + mirror; otherwise orange
- Pyramid Hole (92) — green with connector/label on HC East, HC West, or Agahnim's Tower + Aga2 defeated
- Water checks (70/74/90/94) — green with flippers + pearl + any lake-area entrance connector
- Flute Boy Spot (95) — green with shovel + LW access
- Lake Hylia Island (94) — green with flippers + LW access (moon pearl)

Non-inverted entrance shuffle
Standard item logic applies for most checks. The main additions are:

- Label groups (HC/DP/TR/SW) work the same way
- Entrance labels — marks the entrance as found
  - There is some logic required to make the entrance turn green
    - Mimic Cave = Needs Hammer
    - Kid = Needs Bottle
    - Sahas = Needs Green Pendant
    - Bat = Needs Magic Powder
    - Smith = Requires Titan's Mitts + MoonPearl
- Pyramid Exit follows same logic as HC South entrance

---
[Dungeon Logic](https://github.com/hutchch/ALTTPR-Tracker/wiki/Logic-Reference#dungeons-entrance-shuffle)
### Dungeons (Entrance Shuffle)

| Dungeon | Green Requirements | Notes |
|---------|----------|--------|
| **EP** | Lamp (+ Bow non-Enemizer) | |
| **DP** | Boots + Glove + Lamp/Firerod | Will Show on "DP N" Label|
| **TOH** | Lamp or Firerod | |
| **CT/Aga1** | Lamp + Sword OR Hammer | + 2 small keys KS/MCK |
| **POD** | Hammer + Lamp + Bow | |
| **SP** | Flippers + Hookshot + Hammer |  |
| **SW** | Firerod (+ Sword) | Will show on "SW" Label |
| **TT** |  Hammer | |
| **IP** | Bombos/Firerod + Hammer + Hookshot + Glove | 2 keys OR 1 key+Somaria (KS/MCK) |
| **MM** | Boots/Hookshot + Somaria + Lamp | |
| **TR** | Somaria + Sword + Firerod + Lamp | Will show on "TR B" Label |
| **GT/Ganon** | | Usually in a dropdown |

---