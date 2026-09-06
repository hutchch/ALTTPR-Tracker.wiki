# Dungeon & check hover logic — v1.1.18

Hovering a dungeon (on the map, or on the item tracker when **Show Dungeon Chests** is on) shows a
card listing every chest in that dungeon with its own status. Hovering an overworld check dot shows
the check's name and status, plus one line per chest for the caves that hold several.

This document describes what the logic says and where it lives.

---

## 1. Where the code is

| File | Holds |
|---|---|
| `js/dngpanel.js` | Everything shared: the location lists, SRAM flag tables, `LOC_RULES`, the renderer, the CSS, the panel element |
| `map.html` | Its host hooks (logic colour, completion, boss check), `CHECK_SUBS` for overworld caves, `showCheckHover` |
| `itemtracker.html` | Its host hooks (live counts, item states, boss check) and the settings that gate the hover |

Both pages load the module as `js/dngpanel.js?v=NNNN`. **Bump that `?v=` whenever the module changes** —
Electron caches `file://` scripts across relaunches, and a stale copy fails silently.

---

## 2. Status vocabulary

| Word | Colour | Meaning |
|---|---|---|
| `available` | green | In logic — go get it |
| `possible` | yellow | Reachable, but not guaranteed (usually keys that may be wanted elsewhere) |
| `visible only` | orange | You can see it but can't take it yet |
| `out of logic` | purple | Doable, but not something the tracker calls in logic |
| `unavailable` | red | Not obtainable yet |
| `cleared` | grey, struck through | Autotracking saw this chest opened |
| `defeated` | grey, struck through | The boss is down |
| `need boss item` | red | The chosen boss's required item is missing |

## 3. How a line's status is decided

In order of precedence:

1. **Cleared** — the location's own SRAM bit is set. Read live from the latest room data, so the card
   can never disagree with `dumpDungeonChests()`.
2. **Boss defeated** — for the Boss line once the dungeon's boss is down.
3. **Its rule in `LOC_RULES`** — the tables in section 5.
4. **The dungeon's own status** — if no rule is written for that location.

**The reachability guard.** A rule decides its line outright, up or down — a chest with no
requirements reads `available` even while the dungeon as a whole is only `possible`. The exception:
if the dungeon itself is *visible only*, *out of logic* or *unavailable*, the line takes the worse of
the two. Nothing ever claims to be available inside a dungeon you can't enter.

**A completed dungeon changes nothing.** Finishing a dungeon does not mark its chests cleared — only
its own SRAM bit does that. A chest the tracker never saw opened keeps showing its ordinary status.

**The dungeon's own availability is never affected by any of this.** The map marker's colour comes
from `dungeonColor()` exactly as it always did; these rules only affect lines on the card.

## 4. What a rule can test

`item(name)` for any tracked item — `bow, boomerang, hookshot, bomb, mushroom, powder, firerod,
icerod, bombos, ether, quake, lamp, hammer, shovel, flute, net, book, somaria, byrna, cape, mirror,
boots, gloves, flippers, moonpearl, sword, shield, tunic, agahnim`

| | |
|---|---|
| `bigkey` | that dungeon's big key |
| `keys` | small keys held for that dungeon |
| `enemizer` | enemizer on/off (anything but `no` counts as on) |
| `bossOk` | the picked boss's item requirement, or null when no boss is chosen |
| `base` | the dungeon's own status class |

---

## 5. The rules, dungeon by dungeon

Rows are in the order the panel lists them — the order a player normally meets them.
"—" means no requirement beyond entering the dungeon.

### Eastern Palace

| Location | Requirement | Without it |
|---|---|---|
| Cannonball Chest | — | |
| Map Chest | — | |
| Compass Chest | — | |
| Big Chest | big key | unavailable |
| Big Key Chest | lamp | **out of logic** |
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

In Key Sanity the *dungeon itself* reads unavailable until both keys are held, so the reachability
guard shows every CT line as unavailable until then — Room 03 included, despite having no requirement
of its own.

### Palace of Darkness

| Location | Requirement | Without it |
|---|---|---|
| Shooter Room | — | |
| The Arena - Bridge | 1+ small key | unavailable |
| The Arena - Ledge | (bow unless enemizer) + (bombs or boots) | unavailable |
| Map Chest | bow unless enemizer | unavailable |
| Stalfos Basement | 1+ small key | unavailable |
| Compass Chest | 2+ small keys | unavailable |
| Dark Basement - Left | 3+ small keys | unavailable |
| | then lamp or fire rod | **out of logic** |
| Dark Basement - Right | as above | |
| Harmless Hellway | 3 keys → possible, 4+ → available | unavailable |
| Big Key Chest | 3+ small keys | unavailable |
| Dark Maze - Top | 3 keys → possible, 4+ → available | unavailable |
| | then lamp | **out of logic** |
| Dark Maze - Bottom | as above | |
| Big Chest | big key; 3 keys → possible, 4+ → available | unavailable |
| | then lamp | **out of logic** |
| Boss | big key + bow + hammer + boss item; 4 keys → possible, 5+ → available | unavailable |

### Swamp Palace

Everything past the entrance wants the hammer, and missing it is **out of logic** rather than
unavailable.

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

### Skull Woods

| Location | Requirement | Without it |
|---|---|---|
| Map Chest | — | |
| Pot Prison | — | |
| Compass Chest | — | |
| Pinball Room | — | |
| Big Key Chest | — | |
| Big Chest | big key | unavailable |
| Bridge Room | fire rod | unavailable |
| Boss | fire rod + 1 small key + boss item | unavailable |

### Thieves' Town

| Location | Requirement | Without it |
|---|---|---|
| Map Chest | — | |
| Ambush Chest | — | |
| Compass Chest | — | |
| Big Key Chest | — | |
| Attic | big key | unavailable |
| Blind's Cell | big key | unavailable |
| Big Chest | big key + 1 small key | unavailable |
| Boss | big key + boss item | unavailable |

### Ice Palace

| Location | Requirement | Without it |
|---|---|---|
| Compass Chest | — | |
| Big Key Chest | hammer | unavailable |
| Spike Room | — | |
| Map Chest | hammer | unavailable |
| Freezor Chest | — | |
| Iced T Room | — | |
| Big Chest | big key | unavailable |
| Boss | big key + 1 small key + boss item | unavailable |

### Misery Mire

| Location | Requirement | Without it |
|---|---|---|
| Bridge Chest | — | |
| Spike Chest | — | |
| Compass Chest | lamp or fire rod | unavailable |
| Main Lobby | — | |
| Map Chest | — | |
| Big Key Chest (Cutscene) | lamp or fire rod | unavailable |
| Big Chest | big key | unavailable |
| Boss | big key + cane of somaria + boss item | unavailable |
| | then lamp | **out of logic** |

### Turtle Rock

| Location | Requirement | Without it |
|---|---|---|
| Compass Chest | — | |
| Roller Room - Left | fire rod | unavailable |
| Roller Room - Right | fire rod | unavailable |
| Chain Chomps | 1+ small key | unavailable |
| Big Key Chest (Lava) | 2+ small keys — **no big key needed** | unavailable |
| Big Chest | big key + 2+ small keys | unavailable |
| Crystaroller Room | big key + 2+ small keys | unavailable |
| Eye Bridge ×4 | big key; 2 keys → possible, 3+ → available | unavailable |
| Boss | big key + boss item; 3 keys → possible, 4 → available | unavailable |

### Ganon's Tower

No Boss line — Agahnim 2 isn't tracked.

| Location | Requirement | Without it |
|---|---|---|
| Hope Room - Left / Right | — | |
| Tile Room | cane of somaria | unavailable |
| Bob's Torch | boots | unavailable |
| DMs Room ×4, Map Chest, Firesnake Room, Randomizer Room ×4, Bob's Chest, Big Key Chest, Big Key Room L/R | hammer + hookshot | unavailable |
| Compass Room ×4 | cane of somaria + fire rod | unavailable |
| Big Chest, Mini Helmasaur Room L/R, Pre-Moldorm Chest | big key | unavailable |
| Validation Chest | big key + hookshot | unavailable |

---

## 6. Overworld checks

A check dot shows its name and the map's own status for it. Fourteen caves also list their individual
chests, each with its own cleared mark from SRAM:

Mini Moldorm Cave (5) · Kakariko Well (5) · Blind's Hut (5) · Paradox Cave (7, split Lower/Upper) ·
Hype Cave (5) · Sahasrahla's Hut (3) · Hookshot Cave (3) · Mire Shed (2) · Super Bunny Cave (2) ·
Waterfall Fairy (2) · Pyramid Fairy (2) · Escape Sewers (3) · Hyrule Castle (3) · Uncle + Passage (2)

Sub-chests show the parent check's status unless a per-chest rule in `CHECK_SUB_RULES` (map.html)
says otherwise. A rule only applies while the cave itself is reachable, and can only downgrade a line.

| Check | Chest | Requirement | Without it |
|---|---|---|---|
| Kakariko Well | Top | bombs (the bombable wall) | unavailable |
| Blind's Hut | Top | bombs | unavailable |
| Paradox Cave | Upper - Left | bombs | unavailable |
| Paradox Cave | Upper - Right | bombs | unavailable |

In a cave that has rules, a chest **without** one is free by definition and reads `available` even
while the check as a whole is only possible.

**The check's own colour reflects partial access**: all three read *possible* (yellow) without bombs
and *available* (green) with them, because some but not all of their chests are obtainable. Kakariko
Well and Blind's Hut are otherwise free in a normal world and need light-world village access in
**inverted**; Paradox Cave still needs east Death Mountain, and reads *out of logic* without a light
source. None of the three is gated on bombs outright any more — most of their chests never needed them.

The other eleven caves have no per-chest rules yet.

---

## 7. Autotracking

Cleared marks come from SRAM room flags: `offset = roomId * 2` for chests 1–4 (masks
`0x10 0x20 0x40 0x80`), the next byte for chests 5–7 (`0x01 0x02 0x04`) and the boss bit (`0x08`).
Agahnim is the exception — the game counts him at `0x3c5 >= 3`.

The card reads these bytes **live** at render time and stores nothing across launches, so a mark can
never outlive the seed that produced it. With no emulator attached there are no cleared marks at all
and every line simply shows its status.

`dumpDungeonChests('tt')` in the map window's console (⌥⌘I) prints each location with its raw byte
and verdict — the exact source the card renders from.

---

## 8. Settings

| Setting | Where | Default | Effect |
|---|---|---|---|
| Show Dungeon Chests | item tracker → Dungeon Background | off | Gates the **whole** dungeon hover on the item tracker. The map always hovers. |
| Show Boss | item tracker → Dungeon Background | on | Boss circles on the slots. Unrelated to the hover. |

---

## 9. Changing the logic

Rules live in `LOC_RULES` in `js/dngpanel.js`, keyed by dungeon then by location name.

```js
'Big Chest': function (c) { return c.bigkey ? 'available' : 'unavail'; },
```

A rule returns `'available'`, `'possible'`, `'visible'`, `'ool'`, `'unavail'`, `'bossitem'`, or
`null` to fall through to the dungeon's status.

**The location names are the binding keys.** They must match `DUNGEON_LOCATIONS` exactly — that same
string binds the SRAM flag and the rule. Reordering rows is free; renaming one silently unbinds both.
For a display-only rename use `DUNGEON_LOC_LABELS` (that's how MM's "Big Key Chest (Cutscene)" and
TR's "Big Key Chest (Lava)" work while their keys stay `Big Key Chest`).

Shared helpers keep repeated requirements in one place: `podKeyed` / `trKeyed` for the key tiers,
`gtMain` / `gtCompass` / `gtBigKey` for Ganon's Tower.

**Run from source while iterating** — `npm start` in the version folder. Patching files into the built
app in `dist/` is what caused several rounds of stale-file confusion.
