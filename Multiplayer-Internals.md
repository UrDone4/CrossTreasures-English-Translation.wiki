# Multiplayer Internals

Mapped by static analysis of the ARM9 and overlays, then confirmed with real
local-wireless sessions between two emulator instances. Addresses are ARM9
RAM addresses (load base 0x2000000); overlays load at 0x20CC2E0.

## What the game has

* **Local wireless only** -- no Nintendo Wi-Fi Connection code at all.
* Modes and where their code lives:

| Mode | Code |
|---|---|
| Multi Player (Invite / Go Visit) | overlay 10 |
| Playing a dungeon together | overlay 0 |
| Gift Trade | overlay 4 |
| World Cross (Dungeon Merge / World Cross) | overlay 7 + ARM9 |
| Co-op Quest | overlay 3 (Download Play host) |

* **The stack:** Nintendo's WM library (0x200F000-0x2012000; functions
  labelled from the command dispatcher at 0x200F5E8), the Download Play (MB)
  library around 0x2012000-0x2016000, a wrapper like Nintendo's sample `wh.c`
  (0x2068380-0x2069A00), and the game's comm manager around 0x2023000.
* The wrapper starts **DataSharing** with port 13, up to 4 players, 120 bytes
  each, every frame, double mode -- a **per-frame lockstep**. Each frame waits
  for every player's block, so internet latency would slow the game to a crawl
  or trip timeouts; this is the main obstacle to any online approach.

## Co-op Quest guests

The four guest programs (`child/child001-004.srl`) are complete small games
with their files in a NARC inside their own ARM9. Most files match the main
ROM's, so they could in principle be translated -- but each ends in Nintendo's
RSA signature, and a retail DS verifies it before booting a Download Play
guest. **A translated guest would not boot on real hardware**, so they're left
as they are.

## Worlds and friends

* The save holds **nine world records** (slot 0 yours, 1-8 friends) and nine
  dungeon blocks -- see [Save Format](Save-Format).
* **A world is generated from its seed.** The record's first 8 bytes seed the
  game's LCG (x = x * 0x5D588B656C078965 + 0x269EC3), which derives all 50
  floor seeds; each 5-floor block's dungeon theme is then picked from
  `world_decide.dat` by weight, reseeded with that block's first floor seed.
  (Modelled exactly: it reproduces the floor seeds of real saves.)
* Every fifth floor is the fixed monument floor.
* **The connection check** (`0x206CE4C`): monument k needs *your own* best
  floor >= 5k + 5, then an occupied friend slot whose best floor is at least
  that too. Because your own progress gates it, friends at floor 50 "keep
  pace" automatically.
* `0x206D568` counts occupied friend slots -- the **Cross Medal** (Bronze /
  Silver / Gold at 1 / 4 / 8 friends). Medals are only awarded when you
  report to the King.
* The **World Medal** counts dungeon *area kinds* visited (39 bits), not
  friends' worlds.
* On a friend's island, their character is built from their record: look
  bytes, birthday (their star sign follows from it) and the five equipment
  model keys.

## How the built-in friends are made

Two hooks, both checked against the original bytes before patching:

* after a save loads, the game rebuilds all nine worlds (`0x204E7B4`);
* a new game builds your world (`0x206A784`).

Both now pass through a small routine that fills **empty** friend slots only.
For each built-in friend whose join floor your best floor has reached, it
copies your record, writes their world seed, name, look, birthday, gear model
keys, a distinct ID byte, best floor 50 and the friend marker, then has the
game generate their world from the seed. Occupied slots -- real friends -- are
never touched.

* **Space:** about 330 bytes of code and a ~230-byte table, placed in the
  Download Play library's compiled-out debug strings (nothing points there;
  before the autoload region).
* **World coverage:** the eight seeds were searched so that between them the
  friends' worlds include every theme option of every 5-floor block -- all 28
  dungeon themes -- so every theme-specific item is obtainable.
* **Gear:** picked per class from `equip_param.dat` (weapon type and armour
  series by name, rank matched to the join floor).

The NoFriends patch is the same build without this routine.
