# Graphics Formats

Most of the game's on-screen text outside dialogue is **painted into
graphics**, so translating it means repainting pixels. Two kinds of graphics
carry it.

## Background layers: NCCG / NCCL / NCSC

The precursor to the better-known NCGR / NCLR / NSCR. Magics are **not**
byte-reversed and nothing is compressed in this game.

| File | Block | Contents |
|---|---|---|
| `NCCG` (tiles) | `CHAR` | +8 u32 width in tiles, +12 u32 height, then 8x8 tiles (32 bytes each at 4bpp) |
| | `ATTR` | one attribute byte per tile |
| | `LINK` | name of the `.ncl` it pairs with |
| `NCCL` (palette) | `PALT` | +8 colours per bank, +12 bank count, +16 BGR555 colours |
| `NCSC` (screen map) | `SCRN` | +8 u32 width in tiles, +12 u32 height, then one u16 per cell |
| | `ESCR` | same geometry, one u32 per cell |
| | `LINK` | name of the `.ncg` it pairs with |

Screen cell: bits 0-9 tile index, 10 H-flip, 11 V-flip, 12-15 palette bank.
Data offsets are derived from the geometry (the data size must equal
width x height x unit size), which both finds the data and validates the parse.

Screens live loose under `info/` or inside NARC archives as consecutive
`NCCG, NCCL, NCSC` triples; each file's `LINK` names its partner.

### Repainting a background: four constraints

1. **Tiles are shared.** The screen map reuses one tile in many cells, so
   painting into a tile paints everywhere it's used. Any cell that gets text
   needs its own copy of its tile first.
2. **The tile count can't grow.** The game uploads only the original number of
   tiles to video memory; tiles past it show whatever else is loaded there
   (it appeared as coloured blocks with other animation moving under them).
   Free tiles come from clearing the Japanese: erased lettering tiles become
   identical flat background, and merging duplicates frees their slots. The
   order matters: clear -> find the cells the English needs -> merge the
   rest -> give the text cells private copies -> draw.
3. **Palette banks vary per cell.** A fixed palette index looks different in
   cells using different banks, so colours are given as RGB and resolved per
   cell. Where a cell's bank lacks the ink colour entirely, the cell can move
   to a neighbouring bank that has it.
4. **Screens share tile sets.** Several screens are separate maps over one
   tile set; a tile used by the same cell on a sibling screen is painted for
   both, so siblings must get identical labels (or private tiles).

When the pool is still short, near-identical tiles are merged ("lossy"
merges). A stray off-colour pixel *beside* a label is usually one; comparing
the painted layer with the original outside the label boxes should show zero
differences.

### Erasing the Japanese

Only the lettering is erased: the brown ink, its antialiasing, and a thin halo.
Each erased pixel takes the colour of the nearest matching clean pixels along
its row, column or diagonals, so stripes, curves and icons behind the text
survive. The antialiasing colours of the Japanese also reveal what background
the artist drew it over -- useful where the layer itself is transparent.

## Sprite banks: NCGR / NCLR / NCER

Buttons, tabs, pills and tags are sprites (OBJ). The banks use **1D tile
mapping**: a sprite's tiles run consecutively from its base index. Decoding
them as a 2D grid gives overlapping garbage (a giveaway: OAM source rectangles
that overlap).

Repainting must stay inside a cell's own OAM entries, and two traps apply:

* one sheet tile can be drawn several times in a cell (a bar of repeated
  middle tiles), so text drawn into it repeats along the bar;
* different cells can share tiles (a title and the pills below it sharing a
  border strip), so a clear box that reaches the strip damages every cell that
  uses it.

The same sprite sheet often exists several times in the ROM (the equipment
tags exist five times). Byte-search a graphic across the ROM before assuming
one copy is the only one.

## Special cases

* **Title logo** (`info/title/title_rog_000`): an **8bpp** NCCG, 768 tiles,
  identity map -- misread as noise if decoded as 4bpp. The start prompt is
  painted directly into it.
* **Boss nameplates** (`info/bossname/bossname0NN`): 4bpp, 16x4 tiles in
  reading order, no screen map, one palette.
* **Greyed screens behind pop-ups** can be a bare `.nsc` that reuses the
  normal screen's tiles plus private grey copies; translated by recolouring
  the finished English through the colour correspondence of the two originals.
* **World Cross hint strips**: the background layer is the *enabled* state and
  the sprite overlay the *greyed* one.

## The battle-screen skill art

Each class's battle screen has three pages of four triangular buttons, each
with a small illustration behind the skill name. Removing the Japanese leaves
holes in the illustration, and no copy of the uncovered art exists anywhere
(the Skills screen uses identical lettering; no motif is repeated). The holes
were **redrawn by hand**.

To publish that without distributing the game's art, the repository stores:

* `art/<class>_page<N>_mask.png` -- white where the lettering was (a shape
  only);
* `art/<class>_page<N>_paint.png` -- the pixels the artist changed (alpha 0 =
  unchanged, alpha 1 = made transparent).

`tools/prepare.py` renders the original triangles from your ROM and applies
mask and paint to recreate the full images the build uses -- exactly (verified
pixel for pixel). The Co-op Quest battle screen's extra single-skill layers
are the same drawings and reuse the same redraws.
