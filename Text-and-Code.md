# Text and Code

## Why this ROM is tractable

* Script text is **plain Shift-JIS**, CRLF-separated -- no compression or
  custom encoding.
* The game font (`LCFont.NFTR`) already contains proportional Latin letters
  (`A` 6px, `i` 2px, space 3px). **English needs no font hacking.**
* The developers' own notes shipped in the ROM (`text_format_sample.txt`, a
  keyboard readme) and `##...##` comments document field limits.

## The story script

`script/text/ev*.txt`: one file per event, `*<id>` label lines followed by the
message text, with inline control tags (see
[Building from Source](Building-from-Source#control-tags----keep-them-exactly)).

**Text box width:** 228px per line, 216px on the third (beside the arrow).
Every single-byte character is drawn **6px wide** regardless of the font's own
width -- so budgets computed from the font run short by about 1px per narrow
letter. The build re-wraps a box's lines when one is too wide; a one-line box
can't be re-wrapped and must be shortened.

## Menu and UI text

* Loose `.txt` files under `info/`, `text/`, `data_general/` (`work/ui_text.tsv`).
* **Text inside graphics archives:** several menus keep their descriptions as
  Shift-JIS members *inside* NARC archives (15 members in 14 archives: menu
  descriptions, skill descriptions, medal effects, treasure-point names...),
  `work/narc_text.tsv`. Members must not grow.

## The .dat data tables

Every `data_*/*.dat` is a u32 record count then fixed-size records with
NUL-terminated Shift-JIS strings at fixed offsets.

| Table | Records | Size | Field (offset, capacity incl. NUL) |
|---|---|---|---|
| `item_param.dat` | 512 | 108 | name (14, 17), desc (31, 77) |
| `equip_param.dat` | 1048 | 132 | name (18, 17), desc (35, 77) |
| `monster_param.dat` | 264 | 92 | name (56, 17) |
| `monster_boss_param.dat` | 75 | 92 | name (56, 17) |
| `monster_text.dat` | 264 | 172 | desc (8, 124) |
| `cook_param.dat` | 80 | 220 | name (68, 24), desc (92, 128) |

Capacity is in bytes and ASCII is half the width of Shift-JIS, so a 17-byte
field holds 8 Japanese characters or 16 English ones. The bytes after a
string's terminator are exporter garbage; they're zero-filled on write.

## Strings in the program (ARM9 and overlays)

A few short strings are literals in the program itself (the ARM9 binary is
uncompressed, at ROM 0x4000; overlays load at 0x20CC2E0). They're patched in
place, and the original bytes are checked first so a different ROM revision
is refused rather than corrupted.

* **Some are read through a pointer, not at a fixed address.** When a slot is
  too small, search the ROM for the string's RAM address (little-endian u32).
  Hits sitting in a run of similar pointers mean a pointer table: redirect it
  to spare zeroed bytes elsewhere in the same loaded region instead of
  abbreviating.
* **HUD notices are built from fragments**: a pointer table of message pieces
  (26 entries at RAM 0x20A2818), each drawn where the last ended. Translating
  the "main" string isn't enough -- translate every piece the routine draws.
* **Finding a string's user**: its address appears as a literal after a
  function; the `ldr rX, [pc, #imm]` loading it leads to the draw call
  (0x2019A2C is `sprintf`, 0x2042D7C draws a string and returns its width).

## Name-entry keyboard

`info/keyboard/keyboard_<page><mod>.dat`: u32 length, then 12x6 Shift-JIS
characters (full-width space = empty key). A table at 0x20A6424 maps
`page*4 + modifier` to a grid (pages: hiragana, katakana, ABC, symbols;
modifiers: plain, half-voiced, voiced, small). The keyboard keeps its page at
object +0x58; the constructor's `mov r0, #0` (0x2074EC0) is why it opened on
hiragana -- patched to open on ABC. `entrust_name_binary.dat` (the Random!
names) stores each name as six key presses (column, row, page, modifier).

## Passwords

`data_general/secret_pass.dat`: u32 count (45), 124-byte records -- id, gold,
item id + 1, quantity, a 32-byte internal name, then three 24-byte Shift-JIS
lines. Each typed line is copied at 18 bytes (9 full-width characters),
trailing full-width spaces trimmed, and compared exactly (case-sensitive) with
every record -- so any text the keyboard can type works as a password.

## Rebuilding the ROM

* The ROM is 64 MB with about 49 MB used. Files that grow are moved into the
  free tail (from 0x2F9CE00); the file-name table is never rewritten, so paths
  stay stable.
* A rebuild with no changes is byte-identical to the source, header CRC
  included -- the regression test for the rebuilder.
* The ROM banner (header 0x68) holds six UTF-16 titles and a CRC16; flash cart
  and DS menus read it.
