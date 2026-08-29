# Pots and Enemy Drop
With this mode, the tracker will read the dungeon counts from the Seed. 
A bit of technical information
- Maximum Locations per Dungeon
  - $F65410 (16-bit little-endian at 2i)
- Max Small Key per Dungeon
  - $F65430 (one byte at i)
- Checks done per Dungeon
  - $F5F4B0 (byte at 2i)
- Small Keys collected per Dungeon
  - $F5F4E0 (one byte at i) 
- Item-Count Seen flag
  - $F5F403
- Key-Count Seen flag
  - $F5F474 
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