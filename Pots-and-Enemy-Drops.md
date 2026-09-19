# Pots and Enemy Drop
With this mode, the tracker will read the dungeon counts from the Seed. 
A bit of technical information
- Maximum Locations per Dungeon
  - $F65410 (16-bit little-endian at 2i)
- Max Small Key per Dungeon
  - $F65430 (one byte at i)
- Checks done per Dungeon
  - $F5F4C0 (one byte at i) — DungeonLocationsChecked
- Small Keys collected per Dungeon
  - $F5F4E0 (one byte at i) — DungeonCollectedKeys

Slot order for both, and for $F65410/$F65430:
  0 Sewers · 1 HC · 2 EP · 3 DP · 4 CT · 5 SP · 6 PD
  7 MM · 8 SW · 9 IP · 10 TH · 11 TT · 12 TR · 13 GT


***

## Enemy Drops
|Location | Enemy | Keys | Big Key | Map | Compass | Total |
|---|---|---|---|---|---|---|
|HC | 68 | 4 | 1 | 1 | 0 | 74 |
|EP | 50 | 1 | 1 | 1 | 1 | 54 |
|DP | 53 | 1 | 1 | 1 | 1 | 57 |
|TOH | 34 | 1 | 1 | 1 | 1 | 38 |
|CT | 30 | 4 | 0 | 0 | 0 | 34 |
|POD | 57 | 6 | 1 | 1 | 1 | 66 |
|SP | 61 | 1 | 1 | 1 | 1 | 65 |
|SW | 56 | 4 | 1 | 1 | 1 | 63 |
|TT | 71 | 1 | 1 | 1 | 1 | 75 |
|IP | 78 | 4 | 1 | 1 | 1 | 85 |
|MM | 45 | 4 | 1 | 1 | 1 | 52 |
|TR | 30 | 6 | 1 | 1 | 1 | 39 |
|GT | 98 | 5 | 1 | 1 | 1 | 106 |

NOTE:
  There are some enemies that need to be destroyed by a certain weapon
  - <img width="71" height="72" alt="image" src="https://github.com/user-attachments/assets/4ea6d62a-7b69-41d6-9f39-24c67f0f9fe3" />
  - Although these can be destroyed with a sword, they only count if firerod or bombos destroy them
  - I don't make the rules.  This is what I observed while testing the logic. 

***

## Pot Drops
|Location | Pots| Keys | Big Key | Map | Compass | Total |
|---|---|---|---|---|---|---|
|HC | 39 | 1 | 1 | 1 | 0 | 42 |
|EP | 53 | 1 | 1 | 1 | 1 | 57 |
|DP | 49 | 4 | 1 | 1 | 1 | 56 |
|TOH | 39 | 1 | 1 | 1 | 1 | 43 |
|CT | 25 | 2 | 0 | 0 | 0 | 27 |
|POD | 44 | 6 | 1 | 1 | 1 | 53 |
|SP | 62 | 6 | 1 | 1 | 1 | 71 |
|SW | 83 | 4 | 1 | 1 | 1 | 90 |
|TT | 48 | 3 | 1 | 1 | 1 | 54 |
|IP | 54 | 4 | 1 | 1 | 1 | 61 |
|MM | 39 | 5 | 1 | 1 | 1 | 47 |
|TR | 54 | 4 | 1 | 1 | 1 | 61 |
|GT | 109 | 7 | 1 | 1 | 1 | 119 |
***

## Pots and Bones Seed
|Location | Pots/Enemy| Keys | Big Key | Map | Compass | Total |
|---|---|---|---|---|---|---|
|HC | 102 | 4 | 1 | 1 | 0 | 108 |
|EP | 100 | 2 | 1 | 1 | 1 | 105 |
|DP | 100 | 4 | 1 | 1 | 1 | 107 |
|TOH | 71 | 1 | 1 | 1 | 1 | 42 |
|CT | 55 | 4 | 0 | 0 | 0 | 59 |
|POD | 96 | 6 | 1 | 1 | 1 | 105 |
|SP | 117 | 6 | 1 | 1 | 1 | 126 |
|SW | 137 | 5 | 1 | 1 | 1 | 145 |
|TT | 115 | 3 | 1 | 1 | 1 | 121 |
|IP | 129 | 6 | 1 | 1 | 1 | 138 |
|MM | 82 | 6 | 1 | 1 | 1 | 91 |
|TR | 79 | 6 | 1 | 1 | 1 | 88 |
|GT | 187 | 8 | 1 | 1 | 1 | 198 |

---
# Pottery shuffle & enemy drops — v1.1.18
The map will show locations
<a target="_blank" href="https://img.ge/en/uGzZvtkGIvDxADd"><img  src="https://img.ge/i/tk83q2.png" alt="image.png"/></a>

Here is the Lumberjack pot:
- <a target="_blank" href="https://img.ge/en/ZkFompPaiRoG9Ad"><img  src="https://img.ge/i/JoiW817.png" alt="image.png"/></a>

Combined with other checks as well:
- <a target="_blank" href="https://img.ge/en/P91pPLwSHKbOzSZ"><img  src="https://img.ge/i/nwHYI75.png" alt="image.png"/></a>

Three related shuffles put items in places that are not chests:

| Shuffle | What becomes a location | Setting |
|---|---|---|
| **Key Drop** | the handful of pots and enemies that hold a *small key, big key or map/compass* | Pottery = Keys / Cave + Keys, Enemy Drop = Keys |
| **Pottery Shuffle** | *every* pot in the selected pool (~830 pots game-wide) | Pottery = Cave / Reduced / Clustered / Non-empty / Dungeon / Lottery |
| **Enemy Drop** | *every* underworld enemy (~1,175 drops) | Enemy Drop = Underworld |

Key Drop is a named-location feature — the drops appear by name on the dungeon
hover card (`KEYDROP_LOCS` in `js/dngpanel.js`) and are documented in
`DUNGEON-LOGIC-README.md`. This file covers the two *bulk* shuffles, where
hundreds of locations exist and naming each one on a card is not useful.

---

## 1. The settings and what they derive

Launcher (`index.html`) has two dropdowns:

```
Pottery Shuffle : None | Keys | Cave | Cave + Keys | Reduced |
                  Clustered | Non-empty | Dungeon | Lottery
Enemy Drop      : None | Keys | Underworld
```

Those two values drive six legacy boolean flags, which is what the rest of the
tracker actually reads. The derivation lives in `index.html` (`getSettings`) and
is mirrored by `applyDropModes()` in `map.html` for the Seed Options menu:

| Flag | True when |
|---|---|
| `alttp-pottery` | (the mode name itself, verbatim) |
| `alttp-keydrop` | Pottery is `keys` or `cavekeys` |
| `alttp-pot-drops` | Pottery is any *full* mode: `cave`, `cavekeys`, `reduced`, `clustered`, `nonempty`, `dungeon`, `lottery` (`POTTERY_FULL`) |
| `alttp-enemy-keydrop` | Enemy Drop is `keys` |
| `alttp-enemy-drops` | Enemy Drop is `all` (labelled "Underworld") |
| `alttp-keydrop-all`, `alttp-pots-bones` | never — the two combined toggles were retired when the dropdowns landed |

Which modes shuffle pots **inside dungeons** matters for the dungeon hover card:

```js
POTTERY_DUNGEON_MODES = { dungeon, lottery, reduced, clustered, nonempty }
```

`cave`, `cavekeys` and `keys` do not touch dungeon pots, so a dungeon card shows
no pot rows in those modes even though pot markers appear out on the map.

The settings reach the two windows three ways, all of which are idempotent:
the map's URL query string at launch, `localStorage`, and a
`{type:'setting'}` BroadcastChannel relay when they are changed from the map's
gear menu.

---

## 2. Where the bits live

Both shuffles publish into one SRAM block, the same one Key Drop uses:

```
KEYDROP_START = SAVEDATA_START + 0x7018 = $F66018
KEYDROP_LEN   = 0x4a0
    +0x000 .. +0x24F   pot drops      (2 bytes per room, room*2)
    +0x250 .. +0x49F   enemy drops    (same layout)
```

`js/items.js` issues that read whenever `anyKeyDropFlag() || potteryFlag()`,
stores the array as `window._lastKeyDropData`, calls
`window.updateKeyDropFlags(data)` and broadcasts `{type:'keydrops'}` so the map
gets the same array without a second WebSocket.

The map never reads this block itself. If the item tracker is closed, pot and
drop rows show as un-collected — logic still works, progress does not.

### The per-dungeon counters

In a drop mode the tracker stops counting its own location bits and takes both
halves of every dungeon's `x/y` from the cartridge. Counting bits can only ever
undercount here: these shuffles add locations the tracker has no table for.

| What | Address | Layout | Read by |
|---|---|---|---|
| Max locations per dungeon | `$F65410` | **16-bit little-endian**, at `2i` | `processSeedCounts` |
| Max small keys per dungeon | `$F65430` | one byte, at `i` | `processSeedCounts` |
| Checks done per dungeon | `$F5F4C0` | **one byte**, at `i` | `checksDoneFor` |
| Small keys collected per dungeon | `$F5F4E0` | one byte, at `i` | `processInventoryData` |

Slot order is the same for all four, and matches the ROM's own:

```
0 Sewers   1 HC   2 EP   3 DP   4 CT   5 SP   6 PD
7 MM       8 SW   9 IP  10 TH  11 TT  12 TR  13 GT
```

`$F65410` and `$F65430` are contiguous, so one `0x30` read at `$F65410` covers
both. `$F5F4C0` and `$F5F4E0` sit inside the `0x500` room read the tracker
already issues, so they cost nothing.

> **Corrected in v1.1.19.** The checks-done table was documented and read as
> `$F5F4B0` at `2i` — wrong twice. `$7EF4B0` is `DungeonAbsorbedKeys` (14 × one
> byte, ending `$7EF4BD`, then two reserved bytes); the locations-checked table
> is `DungeonLocationsChecked` at `$7EF4C0`, and its entries are one byte, not
> two. Swamp Palace (slot 5) was reading `$7EF4BA`, Tower of Hera's absorbed key
> count; Ganon's Tower read Hera's location count. The displayed figure then
> froze, because the high-water mark keeps whatever the bit counting reached
> before the counter overwrote it — 51 of 81 on a Swamp Palace that had been
> cleared out. Addresses are from z3randomizer `sram.asm`, which is the
> authority; two earlier notes described `$F5F403` and `$F5F474` as "item-count
> seen" and "key-count seen" flags, but those are `CompassCountDisplay` and
> `MapCountDisplay`, per-dungeon HUD bitfields, and nothing reads them.

Whether any of `$F65410` is believed is decided by `seedCountsUsable()`, not by
a flag in SRAM: outside a drop mode each row's location total must match what
the tracker computed, and inside one — where there is nothing to check against —
the whole block has to be plausible and non-empty before any row is taken.

---

## 3. The location table — `js/potlocations.js`

71 KB, generated, **not hand-edited**. Converted from Muffins Tracker 2.0
(`../alttptracker-react_rewrite`): `src/data/sramLocations.ts` for the SRAM
bits, `src/data/logic/logic_regions.ts` for the requirements. Regenerate from
those rather than patching it.

```
window.POT_LOCATIONS[roomId] = {
  name : "Eastern Big Key",     // room name from the source
  dng  : "ep",                  // dungeon key, or null outside one
  pots : [[offset, mask, label, isKeyPot?, reqIndex?], …],
  drops: [[offset, mask, label, isKeyPot?, reqIndex?], …]
}
```

| | |
|---|---|
| Rooms | 221 |
| Pots | 831 (19 of them key pots) |
| Enemy drops | 1,175 |
| Distinct requirements | 20 entries in `POT_REQS` (index 0 = none) |
| Pots carrying a requirement | 786 |
| Rooms attributed to a dungeon | 166 — hc 19, ip 21, gt 20, mm 16, tr 14, pod 13, ep 12, sp 12, tt 11, dp 9, sw 8, toh 6, ct 5 |

`offset` indexes the **key-drop block**, absolute — pots already sit in the
first half and drops already carry their `+0x250`, so no adjustment is applied
when reading them (unlike named Key Drop entries, which are stored as
`{kind:'drop'}` and get `+0x250` at read time).

`dng` comes from the room name's prefix, because the source has no dungeon field
for these types. A room whose name does not start with a dungeon word is treated
as overworld and gets a map marker instead of a card row.

`reqIndex` points into `POT_REQS`, where each entry is
`[openRequirement, invertedRequirement]`:

```
''            nothing needed
'a+b'         all of
'a|b'         any of
{allOf/anyOf} a nested tree, for the handful that need one
```

The reference logic covers 1,514 of the 2,006 locations; the rest default to
free.

---

## 4. Logic — what gates a pot

Two independent gates, both applied everywhere a pot is drawn or counted:

**Can you get to the room?** `potEntranceReachable(name)` calls
`window.EntLogic.checkEntranceAvailability(name, window._entLogicItems(), prizes)`
— the same entrance logic the entrance markers use, so pots follow the selected
Logic Mode (No Glitches / OWG / HMG / No Logic) for free.

> This is deliberately the *entrance* test, not `entranceUnavailable()`, which
> returns false whenever entrance shuffle is off and would paint every pot green.

**Do you hold what the pot asks for?** `window.potReqMet(reqIndex)` in
`js/dngpanel.js` evaluates the requirement with `evalPotReq` / `potToken`:

| Token | Means |
|---|---|
| `moonpearl`, `hammer`, `boots`, `bomb`, `cape`, `byrna`, `somaria`, `hookshot`, `flippers` | the item |
| `lantern` | `items.lamp` |
| `glove` | gloves ≥ 1 |
| `canHitSwitch` | bomb, sword, hammer, bow, boomerang, somaria, byrna, fire rod or ice rod |
| `canExtendMagic` | half magic **or** a bottle — an approximation of the reference tracker's magic budget |
| anything else | **true** — an unknown token never blocks |

`canExtendMagic|16` carries its own pipe, so it is matched before `|` is treated
as "any of".

**The known ceiling:** there is no region graph. The reference tracker models
933 regions and their exits; this tracker checks "can you reach the entrance"
and "do you hold the items", nothing in between. A pot behind a big-key door
inside a reachable dungeon therefore reads as available. That is the one piece
of pot logic still to port.

---

## 5. On the map

Pots attach to the map in two ways.

**Rooms that already have a check dot** get their pots as extra hover rows.
`checkSubsFor(id)` folds them into the same `CHECK_SUBS` shape the multi-chest
caves use, with kind `'potloc'`; `checkSubSummary` then drives both the dot's
colour and its quadrant fill, so a cave with 2 chests and 5 pots is one dot with
one combined count. Two lookup tables handle the awkward cases:

```js
POT_ROOM_TO_CHECK = {           // room whose pots belong to an existing check
  'Sick Kids House'        : 68,   // check's flag is an NPC flag, not a room flag
  'Blinds Hideout'         : 15,   // 0x119 is the rest of Blind's Hut (0x11d)
  'Hookshot Cave (Middle)' : 22,
  'Superbunny Cave (Bottom)': 11,
  'Old Man Cave (East)'    : 75
};
POT_CHECK_SKIP = { 21: 1 };     // Hookshot Cave Bot. R — check 22 lists them
```

**Rooms with no check at all** — Lumberjack's House, for instance — get a marker
of their own, placed on the entrance that leads there. `ENTRANCES` already has
every door's position, so this costs a lookup rather than a new table. Marker
positions apply `ENT_OFFSET_X/Y = -2.0`, because the entrance table's
coordinates sit 2% down and right of where the doors draw. Sub-rooms fold into
their parent by name (`Old Man House Back`, `Bumper Cave (bottom)`), so a cave's
pots land on one marker rather than three overlapping ones.

Colours come from the same two gates as everything else: the header word in
`showPotHover` and the dot colour in `refreshPotDots` both read
`potEntranceReachable` and `potReqMet`, so the hover can never disagree with the
dot under it.

---

## 6. On the dungeon hover card

`dropRollup(key)` in `js/dngpanel.js` (exposed as `window.dungeonDropRollup`)
returns one row per room, appended below the dungeon's named chests:

```
Eastern Big Key      3/9
Eastern Courtyard    0/12
```

* pot entries are included when the mode is in `POTTERY_DUNGEON_MODES`
* enemy entries are included when Enemy Drop = Underworld
* neither on → no rows at all, and `js/potlocations.js` is never even loaded

Row colour, from `done`, `total` and `blocked` (blocked = not taken *and*
`potReqMet` false):

| Condition | Shown as |
|---|---|
| `done >= total` | cleared |
| everything left is blocked | unavailable |
| some blocked | possible |
| otherwise | inherits the dungeon's own status |

**Enemizer collapses the enemy side.** When enemizer is on, which enemy died in
which room is randomised, so naming the room tells you nothing. Every enemy drop
in the dungeon folds into a single row instead, while pots stay listed per room:

```
Eastern Rupees       0/2
…
Enemies              0/57
```

**Hyrule Castle** has no dungeon square, so its rollup is reached from the map's
check hovers instead — `CHECK_SUB_DUNGEON` maps checks 96, 98 and 104 to `hc`
and `dungeonRollupRows(id)` appends the same rows there. It is the same
function, so the two can never drift.

---

## 7. Loading and gating

`js/potlocations.js` is **not** in a `<script>` tag. It is fetched on demand:

```js
window.potDataNeeded()      // pottery !== 'none' || enemyDrops === 'yes'
window.ensurePotLocations(cb)  // injects the script once, then rebuilds dots,
                               // refreshes logic and any open hover card
```

The map calls it at startup when the settings need it, and again from
`applyDropModes()` the moment either dropdown is changed — so switching Pottery
Shuffle on mid-session works without a reload, and a seed with no pottery never
pays the 71 KB.

Both `js/dngpanel.js` and `js/potlocations.js` are versioned (`?v=NNNN`).
**Bump the version whenever either changes** — Electron caches `file://` scripts
across relaunches and a stale copy fails silently.

---

## 8. Known gaps

1. **No region reachability** — section 4. The single biggest source of
   optimistic pot colours.
2. **Unknown requirement tokens return true**, same convention as the entrance
   logic. Safe direction (never hides something obtainable), but not exact.
3. **Pot progress needs the item tracker open** — the map does not read the
   key-drop SRAM block itself.
4. **Mode pools are not modelled.** The tracker treats every full pottery mode
   the same: `POT_LOCATIONS` lists all ~830 pots, so Reduced, Clustered and
   Non-empty show the full pool rather than their actual subset. The cartridge's
   per-dungeon totals (`$F65410` / `$F5F4C0`, section 2) are the accurate count
   in those modes; the room rows are an upper bound.