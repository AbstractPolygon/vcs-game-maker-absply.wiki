The Playfield tab (called Background in earlier versions) holds **background graphics** — playfields your game displays with the "Playfield set to" block.

<img alt="The Playfield tab" src="images/ui-playfield.png" width="800" />

<a id="add-background"></a>Click the **+** button in the bottom-right corner to add a new background graphic. A new project starts with one background: a border of lit pixels along all four edges, across every row.

## Toolbar

- See the [Graphic Editor Toolbar](Graphic-Editor-Toolbar) page for a description of graphic editing tool functionality.

&#8203;<img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/xy-labels.svg?v=3" width="24" height="34" align="top" alt="X,Y labels icon">  
**XY toggle** (**Shift+'**) — shows/hides X,Y coordinate labels on the grid overlay. Only available while the pixel grid is on.

- **Quick color palette** — only shown when per-row playfield colors are enabled; pick a color to paint with in a row-color strip. Saved with the project.

## Each background

- **Background name** — shown in the "Background" dropdown wherever you select it in your blocks.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the name or list position. Beside it, the graphic's size in ROM: "≈N bytes" worked out from the picture while you draw, the bytes the last build used until you change it again, or "not in ROM" when the build left it out.
- The pixel grid itself — 32 pixels wide, and as many rows tall as the playfield's current resolution (12 by default, 11 visible).
- **pfres** (DPC+ kernel only, in the same row as the background name) — how many rows this background has on screen, 1 to 192. Left empty it uses the project's pfres from the Options tab.
- **pf color rows** and **bg color rows** (DPC+ kernel only, shown when per-row playfield and background colors are on) — how many rows of colors the strips have, spread over the picture. Left empty it matches the picture's rows. DPC+ changes the colors only every 2 scanlines (PXE once a scanline), so a warning icon shows beside a number whose rows are not a whole number of those: the color bands would come out uneven. Its tooltip lists numbers of rows that give even bands.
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
- **Drawing on a background kept as tiles** — every drawing tool places tiles: the Pencil, Fill, Line, Rectangle and Oval the selected tile (flipped with Flip), the Eraser the empty tile. One Undo step for each stroke. The tile cards themselves draw pixels.
- **Selecting tiles** — on a background kept as tiles, the selection tools select whole cells, and the Move tool drags the tiles in them.
- **Reordering tiles** — drag a tile card's top strip, or, with the Move tool picked and no pixels selected, drag a tile by its picture (also in the tile sheet, below 100% zoom).

The tiles are numbered in the order shown, for the **Set playfield tile** block. Tiles nothing can place are left out of the ROM. On DPC+ the build keeps tiles only when they take fewer bytes than the rows.

## Per-row playfield colors

If the Options tab's "per-row playfield colors" (pfcolors) setting is enabled, each background gets a color strip beside the pixel grid, one color per row. Pick a color in the quick palette, then click or drag across rows to apply it; the Eraser sets a row back to white. On DPC+, **Enable per-row background colors** adds a second strip for the color behind the pixels. **Clear** resets both the pixels and the row colors.

## Using backgrounds from your blocks

On the Actions tab, the **Playfield** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_select.png?v=3" width="263" alt="Playfield Title-Screen">

**Playfield [name]** (statement form) — sets the displayed background directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set.png?v=3" width="453" alt="Playfield set to ( Playfield Title-Screen)">

**Playfield set to [selection]** — updates the currently displayed background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_select.png?v=3" width="255" alt="Playfield Title-Screen">

**Playfield [name]** — looks up a background by name and reports its number, for "Background set to."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20">

**Playfield set [Background/Playfield] color to [color]** — sets the background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color">

**Get [Background/Playfield] color** — reads the current background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area_centered.png?v=1" width="1000" alt="Playfield Set area centered at X 16 Y 10 width 6 height 4 padding 0">

Parts of the rectangle outside the playfield are ignored. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)">

**Playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_dpc_plus_row_height.png?v=1" width="433" alt="Set playfield row height to 2 scanlines">

**Set playfield row height to [n] scanlines** — DPC+ only: sets how many scanlines tall each playfield row is; run it once at the start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=3" width="193" alt="Playfield clear">

**Playfield clear** — turns off every playfield pixel at once.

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

**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / wrap left / wrap right / alternate columns up and down / alternate columns down and up / all up / all down / wrap up / wrap down] [whole playfield]** — shifts playfield pixels one pixel per run in the chosen direction. All left / all right carry a pixel leaving a row on into the next row; wrap left / wrap right bring it back at the other end of the same row; up and down bring the row leaving one edge back in at the other; untick whole playfield to limit it to an area. Standard kernel and DPC+.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_gravity.png?v=1" width="644" alt="Playfield gravity whole playfield fall one row every 2 frames">

<a id="playfield-gravity"></a>**Playfield gravity [ ] whole playfield fall one row every [n] frames** — makes floating playfield pixels fall until they land on a lit pixel or the bottom row, on the whole playfield or (unticked) in an area. 0 frames drops them all at once; otherwise they move down one row every n frames. On DPC+ the coprocessor does it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_gravity_done.png?v=1" width="263" alt="Playfield gravity done">

**Playfield gravity done** — true when no playfield gravity is running or waiting (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_when_gravity_done.png?v=1" width="325" alt="When playfield gravity is done">

**When playfield gravity is done** — runs the blocks inside once, in the frame after the pixels have landed. Put it in code that runs every frame.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up">

**Playfield transition to [background] scrolling [Up/Down]** — starts scrolling another background in over the current one; Playfield scroll blocks moving the same way bring it in row by row. Works on the standard kernel, DPC+ and PXE.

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

**Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — finds which playfield pixel a sprite just hit; use it right after a collision check, then read the column (0-31; 0-39, 0-63 or 0-119 with a wider PXE playfield) and row blocks.

The column and row read 255 when nothing new was hit: when the sprite has a **Bounce** block, from the second frame of the same collision on, so a hit counts once. Leave 255 out of a check such as "column > 20" (column > 20 and column < 255).

The direction is 0-7 clockwise from Up (0 Up, 2 Right, 4 Down, 6 Left); 255 means no direction.

It checks the cells the sprite touches, then the neighboring ones, and keeps the first lit pixel.

Combine it with **Playfield [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row">

**Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.

---

### Draw

The Draw blocks share one drawing engine: their work waits in a queue and is drawn at the end of the frame while there is time left, so a big shape is spread over several frames and the screen does not roll. On DPC+ the coprocessor draws circles and terrain.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_circle.png?v=4" width="1329" alt="Playfield Set circle at X 16 Y 5 radius 4 padding the same on all sides 0 over several frames keep it round on short rows">

**Playfield [Set / Clear / Flip] circle at X [x] Y [y] radius [r] padding [the same on all sides / separate for each side] [ ] over several frames [ ] keep it round on short rows** — sets, clears or flips playfield pixels within the radius (up to 15) of the center; padding leaves edge columns and rows alone (top and bottom up to 255 rows, left and right up to 15). Keep it round adds rows on playfields with short rows so the circle looks round.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill.png?v=1" width="404" alt="Playfield Fill from X 0 Y 0">

**Playfield [Fill / Erase] from X [x] Y [y]** — Fill sets every off pixel joined to that pixel (up, down, left or right) up to the lit pixels; Erase clears every lit pixel joined to it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill_stop.png?v=1" width="229" alt="Stop playfield fill">

**Stop playfield fill** — stops the fill being drawn and drops the fills waiting in the queue.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill_done.png?v=1" width="237" alt="Playfield fill done">

**Playfield fill done** — true when no fill is being drawn or waiting (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_generate_terrain.png?v=1" width="1047" alt="Playfield generate terrain on bottom height min 3 max 6 roughness 2 overhangs 0 caves 0 tile">

**Playfield generate terrain on [bottom / top / left / right] height min [n] max [n] roughness [0-8] overhangs [0-4] caves [0-4] [ ] tile** — random ground along an edge, between the two heights. Overhangs are ledges with a gap below; tile makes the end of the edge come back to the height of its start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_generate_terrain_done.png?v=1" width="317" alt="Playfield all terrain done">

**Playfield [side] terrain done** — true for one frame, the one after the terrain of that side is finished (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_when_terrain_done.png?v=1" width="380" alt="When playfield all terrain is done">

**When playfield [side] terrain is done** — runs the blocks inside once, in the frame after that terrain is finished. Put it in code that runs every frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_speed.png?v=1" width="486" alt="Set playfield draw speed to 0 steps per frame">

**Set playfield draw speed to [n] steps per frame** — how many steps (a pixel or a row) of drawing each frame may take, 1 to 15; 0 draws as fast as the frame allows. Lower is slower, so the picture builds up over more frames.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear">

**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle is off; slow for big areas, and can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1">

**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=4" width="299" alt="Convert playfield X 0 to single-wide sprite">

**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate; the optional column socket (0-31) picks the column for DPC+ Y conversions.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=4" width="398" alt="Convert single-wide sprite X 0 to playfield">

**Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_priority_set.png?v=1" width="510" alt="Sprite priority Sprites above playfield (default)">

**Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.

---

### Tile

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_row_colors.png?v=1" width="427" alt="Change Playfield row colors by 16">

<a id="change-row-colors"></a>**Change [Playfield / Background] row colors by [n]** — DPC+ only: adds a number to the color of every row. 16 is the next hue at the same brightness, so inside an Every x frames block the rows cycle through the hues (palette cycling). Needs per-row colors on in the Options tab.
