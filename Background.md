The Playfield tab (called Background in earlier versions) holds **background graphics** — playfields your game displays with the "Playfield set to" block.

<img alt="Desktop 2026-10-03 5-09-54 PM-565" src="https://github.com/user-attachments/assets/512e367a-e79c-42f7-8eea-d2b0b8987d50" width="800" />

<a id="add-background"></a>Click the **+** button in the bottom-right corner to add a new background graphic. A new project starts with one background: a border of lit pixels along all four edges, across every row.

## Toolbar

- See the [Graphic Editor Toolbar](Graphic-Editor-Toolbar) page for a description of graphic editing tool functionality.

&#8203;<img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/xy-labels.svg?v=3" width="24" height="34" align="top" alt="X,Y labels icon">  
**XY toggle** (**Shift+'**) — shows/hides X,Y coordinate labels on the grid overlay. Only available while the pixel grid is on.

- **Quick color palette** — only shown when per-row playfield colors are enabled; pick a color to paint with in a row-color strip. Saved with the project.

## Each background

- **Background name** — shown in the "Background" dropdown wherever you select it in your blocks.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the name or list position.
- The pixel grid itself — 32 pixels wide, and as many rows tall as the playfield's current resolution (12 by default, 11 visible).
- **pfres** (DPC+ kernel only, in the same row as the background name) — how many rows this background has on screen, 1 to 192. Left empty it uses the project's pfres from the Options tab.
- **pf color rows** and **bg color rows** (DPC+ kernel only, shown when per-row playfield and background colors are on) — how many rows of colors the strips have, spread over the picture. Left empty it matches the picture's rows.
- **Columns toggle** (DPC+ kernel only, in the card's top-right corner) — gives each of the four playfield columns (8 pixels wide) a separate number of rows. Turning it off gives all four the same rows again.

<a id="reorder-backgrounds"></a>Click the chevron in the top-left corner to collapse a background card. Drag the strip at the top of a card to reorder backgrounds; they are renumbered and blocks that use their IDs are updated, except background numbers held in a variable or calculation.

### Card toolbar

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this background's image** / **Paste copied image onto this background** — copies or pastes the pixel data and, if per-row colors are on, the row colors too.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this background's row colors only** / **Paste copied row colors only** — (only shown with per-row playfield colors enabled) copies just the color strip. The **P** buttons handle playfield row colors, the **B** buttons background row colors.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this background** (or select it and press **Delete**) — asks for confirmation, then removes it. Only shown when there's more than one background.

<a id="preview-background"></a>The **Play** button on a background card (left of the delete button) previews just that background in the emulator without changing your ROM.

## Tiles

With **Keep backgrounds as tiles** on (Options tab), the Playfield tab has a **Tiles (beta 0.5)** section above the backgrounds. A tile is a piece of a playfield column (8 pixels wide) a number of rows tall; a tile used many times is in the ROM once.

- **Playfield to tiles** — makes tiles from the backgrounds and converts them in one step. Choose the **Tile width** (8, 16 or 32 pixels), the **Height** (Best, or 1 to 127 rows) and **Replace existing tiles**.
- **Back to pixels** — keeps the backgrounds as pixels again, and asks whether to delete the tiles.
- **Stamp** (in the toolbar) — select a tile and click a background card to put it in a cell; **Flip** (**X**) stamps it flipped left to right.
- **Set height** (**H**) on a tile sets the rows of every tile.

The tiles are numbered in the order shown, for the **Set playfield tile** block. Tiles nothing can place are left out of the ROM. On DPC+ the build keeps tiles only when they take fewer bytes than the rows.

## Per-row playfield colors

If the Options tab's "per-row playfield colors" (pfcolors) setting is enabled, each background gets a color strip beside the pixel grid, one color per row. Pick a color in the quick palette, then click or drag across rows to apply it; the Eraser sets a row back to white. On DPC+, **Enable per-row background colors** adds a second strip for the color behind the pixels. **Clear** resets both the pixels and the row colors.

## Using backgrounds from your blocks

On the Actions tab, the **Playfield** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_select.png?v=3" width="263" alt="Playfield Title-Screen">

**Playfield [name]** (statement form) — sets the displayed background directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area_centered.png?v=1" width="1000" alt="Playfield Set area centered at X 16 Y 10 width 6 height 4 padding 0">

Parts of the rectangle outside the playfield are ignored. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)">

**Playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_dpc_plus_row_height.png?v=1" width="433" alt="Set playfield row height to 2 scanlines">

**Set playfield row height to [n] scanlines** — DPC+ only: sets how many scanlines tall each playfield row is; run it once at the start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=2" width="290" alt="Playfield clear all pixels">

**Playfield clear all pixels** — turns off every playfield pixel at once.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/draw_screen.png?v=1" width="129" alt="Draw screen">

<a id="draw-screen"></a>**Draw screen** — batari Basic's "drawscreen."

---

### Behaviors

---

#### Fade

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_rows_from.png?v=2" width="892" alt="Fade Playfield rows from color ( Color ) up/down to row colors over 30 frames">

**Fade [Playfield/Background] rows from [color] up/down to row colors over [n] frames** — fades each row from the chosen color to its row color over about n frames; needs per-row colors enabled.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_to.png?v=2" width="646" alt="Fade Background color to ( Color ) over 30 frames">

**Fade [Background/Playfield] color to [color] over [n] frames** — fades that color toward a target over about n frames; trigger once.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_finished.png?v=2" width="470" alt="When Background color has finished fading ?">

**When [Background/Playfield] color has finished fading** — runs once when a matching fade reaches its target.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_active.png?v=2" width="399" alt="Is Background color fade active?">

**Is [Background/Playfield] color fade active?** — true while a fade is in progress.

---

#### Offset

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_offset.png?v=2" width="660" alt="Playfield offset alternate rows left and right true whole playfield">

**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / all up / all down] [whole playfield]** — shifts playfield pixels one pixel per run in the chosen direction, wrapping around; untick whole playfield to limit it to an area. Standard kernel and DPC+.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up">

**Playfield transition to [background] scrolling [Up/Down]** — starts scrolling another background in over the current one; Playfield scroll blocks moving the same way bring it in row by row. Standard kernel only.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll.png?v=2" width="1011" alt="Playfield scroll ↑ Up false stop at top/bottom edge false scroll playfield colors false scroll background colors">

**Playfield scroll [direction]** — scrolls the background left, right, up, down, or up/down by 2 pixels; up/down can stop at the edge or wrap.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_colors.png?v=2" width="950" alt="Playfield scroll colors ↑ Up false stop at top/bottom edge true playfield colors true background colors">

**Playfield scroll colors [direction]** — scrolls only the playfield row colors, leaving the pixels in place; needs per-row playfield colors.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_position.png?v=2" width="289" alt="Playfield scroll position">

**Playfield scroll position** — how many rows Up/Down scrolling has moved the shown background from its top row (0 = top).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_set_row.png?v=2" width="344" alt="Set playfield scroll to row 0">

**Set playfield scroll to row [n]** — starts or jumps the scroll at row n of a background taller than the screen (0 = top, clamped to the last scrollable row).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_reset.png?v=3" width="255" alt="Reset playfield scroll">

**Reset playfield scroll** — moves the scroll back to the top row, the same as Set playfield scroll to row 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_edge_reached.png?v=2" width="431" alt="When playfield scroll reaches the Bottom ?">

**When playfield scroll reaches the [Top/Bottom]** — runs its blocks once each time Up/Down scrolling lands on the top or bottom row.

---

### Collision

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_direction.png?v=2" width="719" alt="Find playfield pixel Missile 0 collided with moving in direction 2">

**Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — finds which playfield pixel a sprite just hit; use it right after a collision check, then read the column (0-31) and row blocks.

The direction is 0-7 clockwise from Up (0 Up, 2 Right, 4 Down, 6 Left); 255 means no direction.

It checks the cells the sprite touches, then the neighboring ones, and keeps the first lit pixel.

Combine it with **Playfield [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row">

**Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear">

**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle is off; slow for big areas, and can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set.png?v=3" width="453" alt="Playfield set to ( Playfield Title-Screen)">

**Playfield set to [selection]** — updates the currently displayed background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_select.png?v=3" width="255" alt="Playfield Title-Screen">

**Playfield [name]** — looks up a background by name and reports its number, for "Background set to."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20">

**Playfield set [Background/Playfield] color to [color]** — sets the background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color">

**Get [Background/Playfield] color** — reads the current background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1">

**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=3" width="607" alt="Convert playfield X 0 to single-wide sprite">

**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate; the optional column socket (0-31) picks the column for DPC+ Y conversions.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=3" width="605" alt="Convert single-wide sprite X 0 to playfield">

**Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_priority_set.png?v=1" width="510" alt="Sprite priority Sprites above playfield (default)">

**Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.

---

#### Draw

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_circle.png?v=3" width="875" alt="Playfield Set circle at X 16 Y 5 radius 4 padding the same on all sides 0 left 0 right 0 top 0 bottom 0">

**Playfield [Set / Clear / Flip] circle at X [x] Y [y] radius [r] padding [the same on all sides / separate for each side]** — sets, clears or flips playfield pixels within the radius (up to 15) of the center; padding leaves edge columns and rows alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area.png?v=4" width="603" alt="Playfield Set area from X 0 Y 0 to X 3 Y 3">

**Playfield [Set / Clear / Flip] area [from / centered at] ...** — sets, clears or flips every playfield pixel in a rectangle, given in one of two ways:

- **from** X [x1] Y [y1] **to** X [x2] Y [y2] — the rectangle between two corners.
- **centered at** X [x] Y [y] **width** [w] **height** [h] — a rectangle of that size around the point; **padding** leaves edge columns and rows alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_pixel.png?v=2" width="457" alt="Playfield Set pixel at X 0 and Y 1">

**Playfield [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_line.png?v=2" width="584" alt="Playfield Set line from X 0 Y 0 to X 4 Y 4">

**Playfield [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line at any angle between two points.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_hv_line.png?v=2" width="653" alt="Playfield Horizontally Set 4 pixels at X 0 and Y 1">

**Playfield [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.

---

#### Tile

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_tile_set.png?v=1" width="550" alt="Set playfield tile at column 0 row 0 to tile 0">

**Set playfield tile at column [n] row [n] to tile [n]** — puts a tile in the playfield (column 0 to 3); needs **Keep backgrounds as tiles** on.

---

### VFX

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/screen_shake.png?v=1" width="319" alt="Shake screen for 20 frames">

**Shake screen for [n] frames** — shakes the screen up and down by one scanline for n frames (at most 127); trigger once.


<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors.png?v=3" width="649" alt="Playfield rainbow colors, offset 0">

**Playfield rainbow colors, offset [n]** — gives every playfield row a different color; needs **Playfield row colors** on in Options.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors_stop.png?v=2" width="317" alt="Stop playfield rainbow colors">

**Stop playfield rainbow colors** — stops the rainbow and restores the background's row colors.
