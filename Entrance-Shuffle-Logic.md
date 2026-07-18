 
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

# Entrance Shuffle Logic

This document explains how the tracker's entrance shuffle system determines which overworld regions and entrances are accessible based on connectors, labels, and items.

---

## Core Concepts

### Connectors
A **connector** is a pair of entrances linked together (`window._entConnections`). When you mark two entrances as connected, the tracker treats both ends as physically reachable — granting access to the overworld region surrounding each entrance.

### Labels
A **label** marks a physical entrance with an identifier. There are two kinds:

**Multi-exit / connector labels** — confirm the player has overworld access to the surrounding region. These include:
- `HC M`, `HC W`, `HC E` — Hyrule Castle multi-exit
- `DP M`, `DP W`, `DP E` — Desert Palace multi-exit
- `TR`, `TR M`, `TR W`, `TR E` — Turtle Rock entrances
- `SW E`, `SW W` — Skull Woods multi-exit
- `Link`, `Sanc`, `Mount` — passthrough labels (LW cave exits)

**Dungeon-destination labels** — identify *what dungeon* is behind an entrance, but do **not** confirm overworld access to the surrounding area. These are:
`EP`, `DP`, `ToH`, `AT`, `CT`, `PoD`, `SP`, `SW`, `TT`, `IP`, `MM`, `GT`

> Example: Labeling the Archery Game entrance as `EP` means EP is through that door — it does **not** mean the player can walk around the Village of Outcasts. West Dark World access still requires Titan's Mitts.

---

## Region Grant System

### `refreshSyntheticRegions()`
This function runs whenever the entrance map updates. It builds `window._entSyntheticFoundRegions` — the list of overworld regions the player can currently reach via connectors/labels.

**Step 1 — Direct grants from labels and connectors:**
- Every entrance with a multi-exit label has its `ENT_ENTRANCE_REGION` region added to the found list.
- Every entrance in a connector pair has its region added.
- Dungeon-destination labels (`EP`, `DP`, etc.) are filtered out and grant nothing.

**Step 2 — Item-conditional cascades:**
Regions chain into adjacent regions when the player has the right items.

| Condition | Result |
|---|---|
| West Dark World found | → South Dark World (unconditional) |
| Upper West Death Mountain found + Mirror | → Upper Dark Death Mountain + Lower West/East Dark DM |
| Lower West Death Mountain found + Mirror | → Lower West Dark Death Mountain |
| Lower East Dark DM found + Mirror | → Lower East Death Mountain (LW) |
| Lower West Dark DM found + Mirror | → Lower West Death Mountain (LW) |
| Upper Dark DM found + Mirror | → Upper East Death Mountain (LW) |
| Upper Dark DM found | → Lower East Dark DM + Lower West Dark DM |
| Isolated East Dark DM Ledge found | → Lower East Dark DM (fall) |
| Isolated East Dark DM Ledge + Mirror | → Upper East Death Mountain (LW warp) |
| East Dark World found + Mirror | → Hyrule Castle Balcony (open mode) |
| East Dark World + pearl + mobility (glove/hammer/flippers) | → North East Dark World |
| North East Dark World + pearl + mobility | → East Dark World |
| Dark World Shop found + pearl + hammer | → West Dark World + South Dark World |

> **Dark World Shop note:** "Found" means either a direct connector to Dark World Shop, or any multi-exit label placed on Dark World Shop (e.g. `DP W`, `HC M`, `TR`). Moonpearl and hammer are required regardless — the label/connector confirms the entrance location, not the ability to navigate the overworld.

**Step 3 — Entrance markers update:**
`ent_logic.js` reads `_entSyntheticFoundRegions`. Any region in that list is treated as accessible before item logic even runs — `stateOfEntrance()` checks the found regions list first, then falls back to standard item-based functions like `canReachEastDarkWorld()`.

---

## Special Cases

### Passthrough Labels (Link / Sanc / Mount)
These labels appear on Dark World entrances to indicate the player can exit into a Light World cave (bunny-form super-bunny usage). In **open mode**, the DW overworld region around that entrance is granted. In **inverted mode**, these labels are suppressed — a bunny-form DW entrance does not confirm LW region access.

### Hyrule Castle Balcony (Entrance Shuffle Mode)
In entrance shuffle, a connector to an HC entrance (`HC W`, `HC E`, `HC M`) puts the player inside a cave interior, not on the East Dark World overworld. The cascade that normally grants East Dark World from HC Balcony is suppressed in entrance shuffle mode so that Palace of Darkness and other East DW entrances don't incorrectly become accessible.

### TR Entrance B
The label `TR` refers to **Turtle Rock Entrance B** — a multi-exit connector label. It is intentionally **excluded** from the dungeon-destination label filter and grants the physical region of the labeled entrance, exactly like `TR M`, `TR W`, and `TR E`.

---

## Key Files

| File | Purpose |
|---|---|
| `map.html` | `refreshSyntheticRegions()`, `ENT_ENTRANCE_REGION` map, connector/label state |
| `logic/ent_logic.js` | `stateOfEntrance()`, `canReachEastDarkWorld()`, `canReachSouthDarkWorld()`, etc. |
| `logic/ref_chests.js` | Check dot logic; reads `_entSyntheticFoundRegions` and `hasFoundEntranceName()` |

---

## Data Structures

| Variable | Description |
|---|---|
| `window._entConnections` | Array of connector pairs: `[["Entrance A", "Entrance B"], ...]` |
| `window._entSyntheticFoundRegions` | Regions reachable via connectors/labels + item cascades |
| `window._entSyntheticFoundEntrances` | Entrances recognized as found via multi-exit dungeon label groups |
| `ENT_ENTRANCE_REGION` | Maps entrance names to their overworld region string |
