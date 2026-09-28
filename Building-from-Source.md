# Building from Source

The repository holds everything needed to rebuild the patch -- tools, English
translation, redrawn art -- and **no game data**. You supply the Japanese ROM;
a setup step restores what was left out. The result is byte-identical to the
released patch.

## Requirements

* **Python 3.8+**, no extra packages. (On Windows, make sure `python` is a
  real install, not the Microsoft Store stub.)
* **xdelta3**, only to produce `.xdelta` files.
* Your dump of `Cross Treasures (Japan).nds` (checksums on
  [Installing the Patch](Installing-the-Patch)).

## Steps

```sh
# once: check the ROM, extract it, restore the Japanese columns and the battle art
python tools/prepare.py "Cross Treasures (Japan).nds"

# build
python tools/gfx_labels.py apply work/gfx_out     # sprite labels (seconds)
python tools/bg_labels.py apply work/bg_out       # background labels (15-20 min)
python tools/build_patch.py "Cross Treasures (Japan).nds" CrossTreasures_T+En.nds

# the NoFriends variant
CTRES_NO_FRIENDS=1 python tools/build_patch.py "Cross Treasures (Japan).nds" CrossTreasures_T+En_NoFriends.nds
#   (Windows cmd: `set CTRES_NO_FRIENDS=1` on its own line first)

# a patch
xdelta3 -e -9 -S djw -s "Cross Treasures (Japan).nds" CrossTreasures_T+En.nds my.xdelta
```

## What each step does

| Step | Does |
|---|---|
| `prepare.py` | Checks the ROM's SHA-1, dumps its 4,094 files to `extracted/`, refills the `japanese` / `context` columns of the four text tables from those files (the checkers compare them with the English), and rebuilds the full battle-art images from the game's art plus `art/` (the lettering masks and the painted pixels). |
| `gfx_labels.py` | Repaints text in **sprite** banks (buttons, tabs, pills, tags) into `work/gfx_out/`. |
| `bg_labels.py` | Repaints text in **background layers** (menu screens, hint strips, headers, the battle triangles) into `work/bg_out/`. Slow because it searches each screen's tiles to stay within the tile budget. |
| `build_patch.py` | Inserts all text (script, menus, data tables, strings in the program), the repainted graphics, the passwords, the built-in friends and the other code patches, and writes the ROM. |

`build_patch.py` uses the pre-built `work/bg_out/` -- run `bg_labels.py` again
after any background-label change.

## Changing the translation

| What | Where |
|---|---|
| Story and NPC dialogue | `work/script_text.tsv` |
| Menu and screen text | `work/ui_text.tsv`, `work/narc_text.tsv` |
| Items, equipment, monsters, skills, recipes, credits | `work/data_text.tsv` |
| Speaker names, monster names, world names, friends | `work/name_list.py`, `work/enemy_names.py`, `work/world_names.py`, `work/fake_friends.py` |
| Labels painted into graphics | `work/submenu_seeds.py` and the tables in `tools/*_obj.py`, `tools/bg_labels.py` |

Edit the `english` column and rebuild. Then check the text fits:

```sh
python tools/scripttext.py check work/script_text.tsv
python tools/uitext.py check work/ui_text.tsv
python tools/narctext.py check work/narc_text.tsv
python tools/datatext.py check work/data_text.tsv
```

Each must report 0 problems.

### Control tags -- keep them exactly

| Tag | Meaning |
|---|---|
| `<c2<` ... `</c<` | colour span (2, 3, 4, 6, 8) |
| `<pn>`, `>pn>` | the player's name |
| `>host>` | another player-name substitution |
| `<item_0>` ... `<item_NNN>` | an item name |
| `#insitem#`, `#insnumber#`, `#inscook#`, `#insequip#` | inline values |
| `*<id>` lines | message labels -- never translate or reorder |
| `<blank>` | an intentionally empty line (an empty cell means "untranslated") |

Never use an ASCII `%` in text -- the game treats it as a format code. Use the
full-width `％`.

## Tools reference

| Tool | Purpose |
|---|---|
| `ndsfs.py` | ROM filesystem: `list`, `dump`, `get` |
| `rombuild.py` | Rebuilds a ROM with replaced files (grown files move to the free tail) |
| `narc.py` | NARC archives: unpack / replace members |
| `nbg.py`, `bgtext.py` | Background layers (NCCG / NCCL / NCSC): decode, repaint, save |
| `ngfx.py`, `gfxtext.py`, `skill_obj.py` | Sprite banks (NCGR / NCLR / NCER) |
| `nftr.py` | The game font: measuring text |
| `scripttext.py`, `uitext.py`, `narctext.py`, `datatext.py` | Export / check / insert the four text tables |
| `arm9text.py` | Strings and small code patches in the program binary |
| `passwords.py` | The English passwords |
| `fake_friends_rom.py` | The built-in friends (code + data added to the program) |
| `redraw_art.py` | Battle art: mask + painted pixels <-> full images |
| `title_logo.py` | The title screen's start prompt |
