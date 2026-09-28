# Save Format

A 64 KB backup file (`.sav`); only 0x0000-0xBAEE is used. The translation
doesn't change it, so Japanese and English saves are interchangeable.
`tools/savefile.py` in the development repository reads and edits it.

## Layout

| Offset | Size | Contents | Checksum at |
|---|---|---|---|
| 0x0000 | 6 | magic `SHAKEJ` | |
| 0x0044 | 2 | settings word | 0xBAD2 |
| 0x0046 | 0x697C | main block (player, items, progress) | 0xBAD4 |
| 0x69C2 | 0x318 | nine world records | 0xBAE8 |
| 0x6CDA | 9 x 0x898 | the nine worlds' dungeon data | 0xBAD6 + 2i |
| 0xBA32 | 0xA0 | block D | 0xBAEA |

Offsets inside the game's own save buffer are file offset - 0x46.

**Checksum:** the Internet checksum -- ones-complement sum of little-endian
u16 words, inverted (an all-zero block gives 0xFFFF). A mismatch sends the
loader to its corrupt-data path, so recompute after any edit.

A save "exists" when the magic matches and the 10 ID bytes at 0x1E46 aren't
all zero.

## Fields found

| File offset | Size | Field |
|---|---|---|
| 0x0046 + id | 1 each | item bag: count per item id (max 255) |
| 0x1E46 | 10 | cartridge / console ID |
| 0x1E50 | 12 | player name (full-width Shift-JIS) |
| 0x1E96 | 4 | gold (u32, clamped to 9,999,999) |
| 0x664A | ... | **statistics block** (what the medals count): |
| 0x670A | 64 | items ever collected: one bit per item id (Collect Medal) |
| 0x6754 | 5 | dungeon area kinds visited: 39 bits (World Medal) |
| 0x679E | 4 | total monsters defeated (u32) |
| 0x67A2 | 43 | **the Almanac**: bits 0-263 monsters, 264-338 bosses |

## World records (0x69C2, nine x 0x58 bytes)

Slot 0 is your own world; slots 1-8 are friends. Meeting a real player adds
exactly one record and one 0x898-byte dungeon block -- nothing else changes.

| Offset | Size | Field |
|---|---|---|
| +0x00 | 8 | world seed (= player ID; the whole world is generated from it) |
| +0x0A | 8 | ID B |
| +0x12 | 12 | name |
| +0x1F | 5 | look: gender, face, hairstyle, hair colour, voice (Character Creator order) |
| +0x24 | 2 | birthday: month, day (from the DS profile) |
| +0x26 | 10 | equipment model keys: weapon, body, head, feet, off-hand |
| +0x44 | 1 | best floor reached |
| +0x45 | 10 | `03` x 10 in a friend's record |

Each dungeon block holds the 50 floors' seeds and types plus a 32-byte
explored map per floor (row 0 bits: floor cleared, treasure point). A friend's
world arrives with the explored maps zeroed.
