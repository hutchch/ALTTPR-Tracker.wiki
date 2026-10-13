# Hutch-ALTTPR Tracker — Logic Reference

## Color Legend

| Color | Meaning |
|-------|---------|
| 🟢 Green | All requirements met — fully accessible |
| 🟡 Yellow | Accessible but may not be completable (dark room, missing item, back-entrance only) |
| 🟠 Orange | Visible/reachable but cannot obtain yet |
| 🟣 Purple | Possible with an approved glitch, but out of logic |
| 🔴 Red | Not accessible with current items |
| ⬛ Grey | Cleared |

---

## General Notes

- **Lamp vs Flute**: Lamp is required for dark rooms (green). Without lamp, dark rooms show yellow. Flute counts as light for Death Mountain traversal but NOT for dark rooms.
- **Swordless mode**: Hammer replaces sword requirements where noted.
- **Enemizer**: When Enemizer is OFF, bow is required for Eastern Palace.
- **Medallions**: MM and TR require the assigned medallion item to be obtained. If all three medallions (Bombos, Ether, Quake) are obtained, assignment doesn't matter. If unassigned (no right-click label), dungeon stays red.

---

## Standard / Open Mode

### Region Access

| Region | Requirements |
|--------|-------------|
| Death Mountain (climb) | Glove OR Flute |
| Death Mountain (east) | (Glove OR Flute) + (Hookshot OR Mirror+Hammer) |
| DW North West | Moon Pearl + (Titans Mitt OR Glove+Hammer OR Aga+Hookshot route) |
| DW East | Moon Pearl + (Agahnim OR Hammer+Glove OR Titans+Flippers) |
| DW South | Moon Pearl + (Titans Mitt OR Glove+Hammer OR Aga+Hookshot route) |

### Dungeons

| Dungeon | Access Requirements | Green Requirements |
|---------|--------------------|--------------------|
| **EP** | Always | Lamp (+ Bow if non-Enemizer) |
| **DP** | Book OR (Mirror+Flute+Titans Mitt) | Boots + Glove + Lamp/Firerod |
| **TOH** | (Flute+Mirror) OR (Flute+Hook+Hammer) OR (Lamp+Glove+Mirror) OR (Lamp+Glove+Hook+Hammer) | Lamp or Firerod |
| **HC** | Always | Lamp |
| **CT** | Lamp + Master Sword OR Cape | Access Requirements (+ 2 small keys KS/MCK) | 
| **POD** | Moon Pearl + DW East | Hammer + Lamp + Bow |
| **SP** | Moon Pearl + Mirror + Flippers + DW South | Hookshot (+ Hammer) |
| **SW** | Moon Pearl + DW NW | Firerod (+ Sword) |
| **TT** | Moon Pearl + DW NW | Hammer |
| **IP** | Moon Pearl + Flippers + Titans Mitt + Bombos/Firerod | Hammer+Hookshot OR Hammer+Somaria; 2 keys OR 1 key+Somaria (KS/MCK) |
| **MM** | Flute + Titans Mitt + assigned Medallion + Boots/Hookshot | Somaria + Lamp |
| **TR** | Moon Pearl + Hammer + Titans Mitt + Somaria + assigned Medallion + Sword | Firerod + Lamp |
| **GT** | N crystals (configurable 1–7) | N crystals |


## The rules, dungeon by dungeon

Rows are in the order the panel lists them — the order a player normally meets them.
"—" means no requirement beyond entering the dungeon.

### Eastern Palace

| Location | Requirement | Without it |
|---|---|---|
| Cannonball Chest | — | |
| Map Chest | — | |
| Compass Chest | — | |
| Big Chest | big key | unavailable |
| Big Key Chest | lamp; Key Drop: 2 small keys | no lamp: **out of logic**; Key Drop, 1 key: possible |
| Boss | big key; bow unless enemizer | unavailable |
| | then lamp or fire rod | **out of logic** |

### Desert Palace

| Location | Requirement | Without it |
|---|---|---|
| Map Chest | — | |
| Compass Chest | 1+ small key | possible with gloves, else unavailable |
| Big Key Chest | 1+ small key | possible with gloves, else unavailable |
| Torch | boots | **visible only** |
| Big Chest | big key | unavailable |
| Boss | big key + gloves + (lamp or fire rod) + boss item | unavailable |

### Tower of Hera

| Location | Requirement | Without it |
|---|---|---|
| Basement Cage | — | |
| Map Chest | — | |
| Big Key Chest | 1+ small key **and** (fire rod or lamp) | unavailable |
| Compass Chest | big key | **out of logic** with hookshot + (bombs or boots), else unavailable |
| Big Chest | big key | unavailable |
| Boss | big key + boss item | unavailable |

### Agahnim's Tower

| Location | Requirement | Without it |
|---|---|---|
| Room 03 | — | |
| Dark Maze | 1+ small key | unavailable |
| Boss | 2 small keys | unavailable |

In Key Sanity the *dungeon itself* reads unavailable until both keys are held, so the reachability guard shows every CT line as unavailable until then — Room 03 included, despite having no requirement of its own.

### Palace of Darkness

| Location | Requirement | Without it |
|---|---|---|
| Shooter Room | — | |
| The Arena - Bridge | 1+ small key | unavailable |
| The Arena - Ledge | (bow unless enemizer) + (bombs or boots) | unavailable |
| Map Chest | bow unless enemizer | unavailable |
| Stalfos Basement | 1+ small key | unavailable |
| Compass Chest | 1 key + bow (or enemizer) → possible; 2 keys → possible, 4+ → available | unavailable |
| Dark Basement - Left | as Compass Chest | unavailable |
| | then lamp or fire rod | **out of logic** |
| Dark Basement - Right | as above | |
| Harmless Hellway | 2 keys → possible, 6 → available | unavailable |
| Big Key Chest | 2 keys → possible, 6 → available | unavailable |
| Dark Maze - Top | 2 keys → possible, 6 → available | unavailable |
| | then lamp | **out of logic** |
| Dark Maze - Bottom | as above | |
| Big Chest | big key; 2 keys → possible, 6 → available | unavailable |
| | then lamp | **out of logic** |
| Boss | big key + bow + hammer + boss item; 1 key → possible, 6 → available | unavailable |

### Swamp Palace

Everything past the entrance wants the hammer, and missing it is **out of logic** rather than unavailable.

| Location | Requirement | Without it |
|---|---|---|
| Entrance | — | |
| Map Chest | 1+ small key | unavailable |
| Compass Chest | hammer | **out of logic** |
| West Chest | hammer | **out of logic** |
| Big Key Chest | hammer | **out of logic** |
| Big Chest | big key | unavailable |
| | then hammer | **out of logic** |
| Flooded Room - Left | hookshot | unavailable |
| | then hammer | **out of logic** |
| Flooded Room - Right | as above | |
| Waterfall Room | as above | |
| Boss | hookshot + boss item | unavailable |
| | then hammer | **out of logic** |

**Key Drop** (six keys). Items as above; the key counts:

| Location | Out of logic | Possible | Available |
|---|---|---|---|
| Map Chest, Pot Row Pot Key | | | 1 |
| Trench 1 Pot Key | | | 2 |
| Compass Chest | 2 | | 3 |
| Hookshot Pot Key, Trench 2 Pot Key, Big Chest | 2 | | 3 |
| West Chest, Big Key Chest | 3 | 4 | 6 |
| Flooded Rooms, Waterfall Room, Waterway Pot Key | 3 | 4 | 5 |
| Boss | 4 | 5 | 6 |

### Skull Woods

| Location | Requirement | Without it |
|---|---|---|
| Map Chest | — | |
| Pot Prison | — | |
| Compass Chest | — | |
| Pinball Room | — | |
| Big Key Chest | — | |
| Big Chest | big key | unavailable |
| Bridge Room | fire rod — entrance shuffle: nothing beyond the SW label | unavailable |
| Spike Corner Key Drop (Key Drop) | fire rod + sword; 3 small keys | 1–2 keys: possible |
| Boss | fire rod + sword (not swordless) + boss item — entrance shuffle: fire rod, or lamp + bombs. Keys are assumed spent the worst way, so green needs every key: Key Sanity 1 → possible, all 3 → available; Key Drop 2 → possible, all 5 → available. The map square stays yellow until then. | fewer keys: unavailable |

Entrance shuffle, on the map: each section also needs its entrance label placed — **SW M** for Map Chest, West Lobby Pot Key, Pot Prison, Compass Chest, Pinball Room and Big Chest; **SW E** or **SW W** for Big Key Chest; **SW** for Bridge Room, Spike Corner Key Drop and Boss. Without it the line is unavailable. (The item tracker has no labels to read and doesn't gate this.)

### Thieves' Town

| Location | Requirement | Without it |
|---|---|---|
| Map Chest | — | |
| Ambush Chest | — | |
| Compass Chest | — | |
| Big Key Chest | — | |
| Attic | big key; Key Drop: 3 small keys | unavailable; Key Drop, 2 keys: possible |
| Blind's Cell | big key; Key Drop: 1 small key | unavailable |
| Big Chest | big key + 1 small key + hammer; Key Drop: 3 small keys | unavailable; Key Drop, 2 keys: possible |
| Boss | big key + boss item; Key Drop without Boss Shuffle: 3 small keys | unavailable; Key Drop, 2 keys: possible |

### Ice Palace

| Location | Requirement | Without it |
|---|---|---|
| Compass Chest | — | |
| Big Key Chest | hammer; Key Drop: 3 small keys + hammer + hookshot (2 keys → possible) | unavailable; cane of somaria (Key Drop: + 1 small key) → out of logic |
| Spike Room | — | |
| Map Chest | hammer | unavailable |
| Freezor Chest | — | |
| Iced T Room | — | |
| Big Chest | big key; hookshot or cane of somaria, unless every small key is held | unavailable; no hookshot/cane → out of logic (one small key short → possible) |
| Boss | big key + boss item; Key Sanity: 2 keys → available, or 1 key with the cane of somaria; Key Drop: hammer + 6 keys → available, 2–5 keys → possible; hookshot or cane of somaria, unless every small key and the big key are held | unavailable; no hookshot/cane → out of logic |

### Misery Mire

| Location | Requirement | Without it |
|---|---|---|
| Bridge Chest | — | |
| Spike Chest | — | |
| Compass Chest | lamp or fire rod (Key Drop too) | unavailable |
| Main Lobby | — | |
| Map Chest | — | |
| Big Key Chest (Cutscene) | lamp or fire rod | unavailable |
| Big Chest | big key | unavailable |
| Boss | big key + cane of somaria + boss item | unavailable |

**Key Drop** (six keys; the last key door, at the back, leads nowhere that matters, so nothing needs the sixth):

| Location | Possible | Available |
|---|---|---|
| Main Lobby | | 1 |
| Conveyor Crystal Key Drop | 1 | 3 |
| Fishbone Pot Key | 1 | 4 |
| Map Chest | 1 | 5 |
| Compass Chest, Big Key Chest | 2 | 5 |

On the map, the marker stays yellow until five keys are held (all of them but the useless one).
| | then lamp | **out of logic** |

### Turtle Rock

| Location | Requirement | Without it |
|---|---|---|
| Compass Chest | — | |
| Roller Room - Left | fire rod | unavailable |
| Roller Room - Right | fire rod | unavailable |
| Chain Chomps | 1+ small key (Key Drop: 2) | unavailable |
| Pokey 2 Key Drop (Key Drop) | 3 small keys | unavailable |
| Big Key Chest (Lava) | **no big key needed**; 2 keys → possible, all 4 → available (Key Drop: 4 → possible, 6 → available) | unavailable |
| Big Chest | big key + 2+ small keys (Key Drop: 3) | unavailable |
| Crystaroller Room | big key + 2+ small keys (Key Drop: 3) | unavailable |
| Eye Bridge ×4 | big key; 2 keys → possible, 3+ → available (Key Drop: 3 → possible, 5+ → available); lamp | unavailable; no lamp → out of logic |
| Boss | big key + boss item; 3 keys → possible, 4 → available | unavailable |

### Ganon's Tower

No Boss line — Agahnim 2 isn't tracked.

| Location | Requirement | Without it |
|---|---|---|
| Hope Room - Left / Right | — | |
| Tile Room | cane of somaria | unavailable |
| Bob's Torch | boots | unavailable |
| DMs Room ×4, Map Chest, Firesnake Room, Randomizer Room ×4, Bob's Chest, Big Key Chest, Big Key Room L/R | hammer + hookshot; keys below | unavailable |
| Compass Room ×4 | cane of somaria + fire rod; keys below | unavailable |
| Big Chest | big key; keys below | unavailable |
| Mini Helmasaur Room L/R | big key | unavailable |
| Pre-Moldorm Chest | big key (+ bow unless enemizer); 1 key → possible, 3 → available (Key Drop: 1 → possible, 7 → available) | unavailable |
| Validation Chest | big key + hookshot (+ bow unless enemizer); 1 key → possible, all 4 → available (Key Drop: 2 → possible, all 8 → available) | unavailable |

**Small keys** (keys spent the worst way; from the key-logic review sheet, Oct 2026), written possible / available:

| Location | Key Sanity (4 keys) | Key Drop (8 keys) |
|---|---|---|
| DMs Room ×4, Map Chest | 1 / 3 | 1 / 6 |
| Double Switch Pot Key | — | 1 / 6 |
| Firesnake Room | 1 / 3 | 2 / 6 |
| Randomizer Room ×4, Bob's Chest, Big Key Chest, Big Key Room L/R | 2 / 3 | 3 / 6 |
| Compass Room ×4 | 2 / 3 | 1 / 6 |
| Conveyor Star Pits Pot Key | — | 1 / 6 |
| Big Chest | 2 / 3 | 2 / 6 |

---


---
## Boss Items Required

| Boss | Green Requirements |
|---------|--------------------|
| Armos Knights | Bow OR Fire Rod OR Hammer OR Ice Rod OR Byrna OR Somaria OR Sword |
| Lanmolas | Bow OR Fire Rod OR Hammer OR Ice Rod OR Byrna OR Somaria OR Sword |
| Moldorm | Hammer OR Sword |
| Helmasaur King | Bombs AND (Sword or Bow) OR Hammer |
| Arrghus | Hookshot AND (Bow OR Fire Rod OR Hammer OR Ice Rod OR Sword) |
| Mothula | Fire Rod OR Hammer OR Byrna OR Somaria OR Sword |
| Blind | Byrna OR Somaria OR Hammer OR Sword |
| Kholdstare | (Fire Rod OR Bombos) AND (Hammer OR Sword) |
| Vitreous | Bow OR Hammer OR Sword |
| Trinexx | Fire Rod AND Ice Rod AND (Hammer OR Sword) |
---
## Inverted Mode

### Key Differences
- **DW is the home world** — no Moon Pearl needed to navigate DW
- **LW requires Moon Pearl + portal access**
- **Aga1 is at GT's DW Death Mountain location**
- **Ganon is at CT's LW location**
- **Flute must be activated in LW** — requires LW Village access to use for DW travel

### LW Access Routes (Inverted)

| Route | Requirements |
|-------|-------------|
| **LW Village Portal** | Moon Pearl + (Aga1 defeated OR Titans Mitt OR Glove+Hammer) |
| **LW DM left side** | Glove only (no pearl) — Old Man, Spectacle Rock Cave |
| **LW DM top-left** | Pearl + Hammer + (Glove+Hookshot OR Titans Mitt+Hammer) — Ether Tablet, TOH, Spectacle Rock |
| **LW DM right side** | Pearl + Glove + (Titans Mitt OR Hookshot) — Spiral Cave, Paradox Cave, Mimic Cave, Floating Island |

### DW Access Routes (Inverted)

| Region | Requirements |
|--------|-------------|
| DW Death Mountain | Glove OR (Flute + LW Village Access) |
| DW East | Hammer OR (Flute + LW Village Access) OR Flippers |
| DW North West | Always (home world) |
| DW South | Always (home world) |
| DW Mire | (Flute + LW Village Access) OR (Mirror + LW Village Access) |

### Overworld Checks (Inverted — notable changes)

| Check | Requirements | Notes |
|-------|-------------|-------|
| King's Tomb | Titans Mitt + Boots | Mirror route not available |
| Old Man | DW DM (Glove) + Lamp | Shown on DW map |
| Spectacle Rock Cave | DW DM (Glove) | Green/yellow based on lamp |
| Spectacle Rock | DW DM (Glove) → orange; top-left access → green/yellow | Always visible from left side DM |
| Spiral Cave | DW DM + right side LW DM | Green/yellow based on lamp |
| Paradox Cave | DW DM + right side LW DM | Green/yellow based on lamp |
| Floating Island | DW DM + right side LW DM | Green/yellow based on lamp |
| Mimic Cave | Right side LW DM + Hammer | Hammer required for chest |
| Ether Tablet | Top-left LW DM + Book + Master Sword (or Swordless Hammer) | Orange without weapon |
| Bombos Tablet | LW Village + Book + weapon | No mirror needed |
| Hookshot Cave Bottom | DW DM + (Boots OR Hookshot) | Green/yellow based on lamp |
| Hookshot Cave Top (3) | DW DM + Hookshot | Green/yellow based on lamp |
| Super Bunny Cave | DW DM | Green with lamp, yellow without |
| Mire Shed | LW Village + (Flute OR Mirror) | — |
| Checkerboard Cave | LW Village | No flute or mirror needed |
| Cave 45 | LW Village | No mirror needed |
| Desert West Ledge | LW Village → orange; + Book → green | Always visible with LW access |
| Lake Hylia Island | LW Village + Flippers | No mirror needed |
| Graveyard Ledge | LW Village | No mirror needed |
| Bumper Cave Ledge | Always orange; LW Village + Mirror + Cape → green | DW check, always visible |
| Magic Bat | Powder + Hammer | No mirror needed |
| Hammer Pegs | Hammer + Mirror OR Titans Mitts + LW Village | — |
| Blacksmith | Mirror OR Titans Mitts + LW Village | — |
| Purple Chest | Mirror OR Titans Mitts + LW Village | — |
| Pyramid | DW East (Hammer OR Flute+LW OR Flippers) | Aga1 defeat does not give DW East access |

### Dungeons (Inverted)

| Dungeon | Location | Access | Green Requirements |
|---------|----------|--------|--------------------|
| **EP** | LW | LW Village | Lamp (+ Bow non-Enemizer) |
| **DP** | LW | LW Village + Book (mirror route unavailable) | Boots + Glove + Lamp/Firerod |
| **TOH** | LW DM top-left | Pearl + Hammer + (Glove+Hookshot OR Titans+Hammer) | Lamp or Firerod |
| **HC** | LW | LW Village | Lamp |
| **CT/Aga1** | DW DM (GT position) | DW DM + Lamp + Sword OR Hammer OR Cape | + 2 small keys KS/MCK |
| **POD** | DW | DW East (Hammer OR Flute+LW OR Flippers) | Hammer + Lamp + Bow |
| **SP** | DW | Mirror + Flippers + DW South | Hookshot |
| **SW** | DW | Always | Firerod (+ Sword) |
| **TT** | DW | Always | Hammer |
| **IP** | DW | Flippers + Bombos/Firerod (no Titans Mitt needed) | Hammer+Hookshot; 2 keys OR 1 key+Somaria (KS/MCK) |
| **MM** | DW Mire | LW Village + (Flute OR Mirror) + Medallion + Boots/Hookshot | Somaria + Lamp |
| **TR** | DW DM | **Front entrance**: DW DM + Somaria + Medallion + Sword | Firerod + Lamp |
| | | **Back entrance**: DW DM + Pearl + (Titans+Hammer OR Hookshot) + Mirror → yellow | — |
| **GT/Ganon** | LW (CT position) | LW Village + N crystals | N crystals |

### Key Sanity / MCK — CT Checks (Inverted)

| Check | Requirements |
|-------|-------------|
| CT Room 03 (109) | DW DM access → yellow without lamp/flute, green with lamp/flute |
| CT Dark Maze (110) | DW DM + Lamp + 1 small key |
| Aga1 dungeon marker | DW DM + Lamp + Sword/Hammer/Cape + 2 small keys |

---

## Key Sanity / MCK Additional Requirements (All Modes)

| Dungeon | Small Keys | Big Key | Notes |
|---------|-----------|---------|-----------|
| DP | 1 | KS only | |
| TOH | 1 | KS only | |
| CT | 2 | — | |
| POD | 6 | KS only | Possible with 5 Small Keys |
| SP | 1 | KS only | |
| SW | — | KS only | |
| TT | 1 | KS only | |
| IP | 2 keys OR 1 key + Somaria | KS only | |
| MM | — | KS only | |
| TR | 4 | KS only | Possible with 3 Small Keys |

---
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

## Medallion Assignment (MM / TR)

- Right-click **Bombos**, **Ether**, or **Quake** on the item tracker to assign it to MM, TR, or BOTH
- The dungeon shows **red** until the assigned medallion is obtained
- If **all three** medallions are obtained, assignment doesn't matter
- If **unassigned** (no label), dungeon stays red until assigned

---
