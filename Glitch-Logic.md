# Glitch logic modes — v1.1.18

No Glitches is the tracker's native logic and is documented everywhere else
(`DUNGEON-LOGIC-README.md`). This file covers only the other three Logic Mode
settings: **Overworld Glitches**, **Hybrid Major Glitches** and **No Logic** —
what they change, what they deliberately do *not* change, and what is still
missing.

---

## 1. Where the setting lives

| Place | Value |
|---|---|
| Launcher (`index.html`) | `#logicmode-select` → `noglitches` / `overworldglitches` / `hybridglitches` / `nologic` |
| Saved as | `localStorage['alttp-logic-mode']`, plus `logicMode` in the saved settings blob |
| Passed to the map as | `map.html?…&logic=<mode>` |
| Read at runtime as | `window.trackerSettings.logicMode` |

Every launcher preset sets `logicMode: 'noglitches'`. The map reads the query
string first and falls back to localStorage, so opening `map.html` by hand
still honours the last launch.

---

## 2. What a glitch mode actually swaps

**Only the entrance logic table.** `map.html` loads three tables and picks one
before `logic/ent_logic.js` runs:

```
logic/ref_logic_entrances.js      → window.logic_entrances       (No Glitches)
logic/ref_logic_entrances_owg.js  → window.logic_entrances_owg   (OWG)
logic/ref_logic_entrances_hmg.js  → window.logic_entrances_hmg   (HMG — alias of OWG)
```

`selectLogicSet()` copies the chosen set onto `window.logic_entrances` (the
name `ent_logic.js` reads) and keeps the untouched no-glitch set on
`window.logic_entrances_noglitches`.

Everything that follows from entrance reachability therefore *does* change with
the mode:

* entrance marker colours (`entranceUnavailable` → `EntLogic.checkEntranceAvailability`)
* the entrance hover card's status line
* pottery / enemy-drop markers, which gate on the same reachability call

What does **not** change:

* the ~110 hand-written overworld check rules in `map.html` (`checkLogic[id]`)
* the dungeon rules in `js/dngpanel.js` (`LOC_RULES`)
* boss and key logic

So in OWG/HMG the entrances open up but an overworld check dot is still coloured
by its no-glitch rule. That is the known gap — item 3 of the glitch work.

**HMG is currently OWG.** Upstream `owg/logic_entrances.js` and
`hmg/logic_entrances.js` are byte-identical (checked Sep 2026); the two modes
diverge only in `logic_nondungeon_checks` and the dungeon logic, neither of
which this tracker consumes yet. When check logic gains glitch variants, HMG
needs its own table.

---

## 3. What the glitch table changes — all 19 entrances

Of 140 entrances, 19 differ from No Glitches. The pattern is almost always "or
you can boots-clip / mirror-clip in".

| Entrance | What OWG adds |
|---|---|
| Bumper Cave (Top) | Reachable from West DW via bunny citrus, or boots clip + moon pearl (No Glitches: `never` in Open) |
| Bumper Cave (Bottom) | Boots clip replaces the glove |
| Cave 45 | Boots clip instead of South DW + mirror |
| Capacity Upgrade | No requirement at all (was flippers, or Ice Palace + mirror) |
| Checkerboard Cave | Boots clip instead of South West DW + mirror + glove |
| Dark Death Mountain Ledge (East) / (West) | Upper DDM + moon pearl + boots clip, instead of only "found the other side" |
| Death Mountain Return Cave (West) | Boots clip; also possible in Inverted, where No Glitches says `never` |
| Desert Palace Entrance (North) | Boots clip; in Inverted, boots clip + moon pearl from South DW |
| Desert Palace Entrance (East) | South West DW + mirror (No Glitches: `never`) |
| Desert Palace Entrance (West) | Boots clip; Inverted reachable straight from Light World |
| Ganons Tower | Boots clip + moon pearl gets you in **without the crystals** |
| Graveyard Cave | Boots clip from Lower West DM instead of West DW + pearl + mirror |
| Hype Cave | Uses the Inverted South DW region test in Open too |
| Kings Grave | Boots clip from Lower West DM as a third route |
| Old Man Cave (West) | Boots clip instead of the glove |
| Pyramid Fairy | Mirror + boots clip from Lower West DM — no big bomb needed |
| Turtle Rock | Boots clip instead of mitts |
| Waterfall of Wishing | No requirement at all (was flippers) |

---

## 4. The catch: unknown requirement tokens evaluate to **true**

`bigRequirementSwitch()` in `logic/ent_logic.js` ends with:

```js
case "never": return false;
default: return true;
```

The glitch table introduces tokens that switch does not know:

| Token | Where | Currently evaluates as |
|---|---|---|
| `canBootsClip` | 15 of the 19 entrances above | **true** |
| `canBunnyCitrus` | Bumper Cave (Top) | **true** |
| `canRech\|Inverted Upper Dark Death Mountain` | both DDM Ledge entries, Inverted | **true** — upstream typo for `canReach` |

Practical effect: in OWG/HMG every boots-clip route is considered satisfied even
with no boots, so those 15 entrances read available from the start. That is
permissive, not wrong-in-the-other-direction — nothing is hidden that should be
shown — but it is not real logic.

The fix is three lines in `bigRequirementSwitch`, whenever you want it:

```js
case "canBootsClip":   return !!items.boots;
case "canBunnyCitrus": return !!items.boots;            // bunny-citrus clip needs boots
case "canRech":        // upstream typo — treat as canReach
```

(the last one needs handling in the `canReach|` splitter rather than the switch).
Leaving them true is a deliberate "glitch modes are advisory" choice; changing
them makes OWG a real logic mode.

---

## 5. No Logic

Handled separately, and not by touching any rule. `applyNoLogic()` in
`map.html` wraps the three colour functions after they are all defined:

```js
window.checkColor        → 'green' (null still means hidden)
window.dungeonColor      → 'green'
window.entranceUnavailable → false
```

Wrapping rather than branching inside ~110 rules is the point: a wrapper cannot
miss one. Cleared state still wins, because that comes from SRAM, not logic.
Note `null` is preserved — a check hidden by settings (OnlyADKD, shopsanity off)
stays hidden in No Logic.

---

## 6. What is still missing

1. **Glitch-aware check logic** — the ~110 `checkLogic[id]` functions have no OWG
   variants. Reference data exists: `alttptracker-main/data/logic/owg/` and
   `/hmg/` each carry `logic_nondungeon_checks.js`.
2. **Real `canBootsClip`** — section 4.
3. **A separate HMG table** — section 2.
4. **Region reachability** — `canReach|<region>` is resolved by `ent_logic.js`'s
   own region tests, not by the reference tracker's 933-region graph, so glitch
   routes through regions the tracker does not model are approximated.

---

## 7. Goal settings — do we need them?

Short answer: the reference tracker's Goal setting is **almost entirely
cosmetic**, and the one piece of it that is real logic we already have.

In `alttptracker-main`, `flags.goals` (G/F/A/P/T/H/O) does two things:

* sets `flags.opentowercount` — crystals needed to open GT. This is the only
  goal-derived value that reaches logic: `chests.js` does
  `crystalCheck() >= flags.opentowercount`, and `owdungeondata.js` uses it to
  relax GT rules when the count is below 7. **We already expose this as the
  "Ganon's Tower Requirement" dropdown**, and `ent_logic.js` uses it in
  `canOpenGT`.
* sets `flags.ganonvulncount` and a CSS class on the Ganon icon — crystals
  needed to hurt Ganon, 8 meaning "all dungeons". This is display only; no rule
  reads it.

The React rewrite carries `goal: "ganon" | "fast_ganon" | "dungeons" |
"pedestal" | "triforce_hunt"` in its settings slice, but nothing in
`src/lib/logic` reads it either.

So adding a Goal dropdown buys:

* a Ganon-vulnerability readout ("Ganon after 7 crystals" / "all dungeons"),
  which is a nice display but changes no colour;
* Pedestal and Triforce Hunt as *labels* — to make them mean anything the
  tracker would need a goal item/indicator (pendant count for pedestal, triforce
  pieces for triforce hunt), which is new work, not ported work.

Recommendation: skip the dropdown. If you want the Ganon readout, a
"Ganon Vulnerable" number beside the existing GT Requirement dropdown gets 90%
of the value for one select and one label.
