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

<a id="unused-backgrounds"></a>A background that no block ever switches to is left out of the ROM. The first background always stays, and every background stays when one is picked from a variable or calculated value.

On the Actions tab, the Background category has blocks for:

- **Playfield** / **Playfield set to [name]** — read or select which background is currently shown.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color"><br>**Playfield set [Background/Playfield] color to [color]** / **Get [Background/Playfield] color** — set or read the background or playfield color directly.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_to.png?v=2" width="646" alt="Fade Background color to ( Color ) over 30 frames"><br>**Fade [Background/Playfield] color to [color] over [n] frames** — fades that color toward the target. Only needs to be triggered once; the fade keeps running until it reaches the target.
- **Fade playfield rows from [color] up/down to playfield colors over [n] frames** — fades every playfield row from the chosen color to its row color. Needs per-row playfield colors on; triggered once, and switching backgrounds cancels it.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_finished.png?v=2" width="470" alt="When Background color has finished fading ?"><br>**When [Background/Playfield] color has finished fading** — runs the connected blocks once when a matching fade reaches its target.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_active.png?v=2" width="399" alt="Is Background color fade active?"><br>**Is [Background/Playfield] color fade active?** — true from when a matching fade triggers until it reaches its target.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1"><br>**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (usable in an "if" statement).
- <a id="background-area-clear"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear"><br>**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle is off. X is the column (0-31); it is slow for big areas, so use it now and then, and not in a custom function.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_pixel.png?v=2" width="457" alt="Playfield Set pixel at X 0 and Y 1"><br>**Playfield [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_hv_line.png?v=2" width="653" alt="Playfield Horizontally Set 4 pixels at X 0 and Y 1"><br>**Playfield [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_line.png?v=2" width="584" alt="Playfield Set line from X 0 Y 0 to X 4 Y 4"><br>**Playfield [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line of any angle between two playfield points.
- <a id="convert-playfield-sprite"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=3" width="607" alt="Convert playfield X 0 to single-wide sprite"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=3" width="605" alt="Convert single-wide sprite X 0 to playfield"><br>**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** / **Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts between a playfield column (0-31) or row and the matching sprite X or Y coordinate, and back. On DPC+, an optional **column** socket picks which column's rows to use.
- <a id="find-playfield-pixel"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row"><br>**Find playfield pixel [sprite] collided with, moving in direction [n]** / **Playfield collision column** / **Playfield collision row** — finds the playfield pixel a Player, Missile or Ball just collided with. See the [Actions page](Actions) for the direction value.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=2" width="290" alt="Playfield clear all pixels"><br>**Playfield clear all pixels** — turns off every playfield pixel at once.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors.png?v=3" width="649" alt="Playfield rainbow colors, offset 0"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors_stop.png?v=2" width="317" alt="Stop playfield rainbow colors"><br>**Playfield rainbow colors, offset [n]** / **Stop playfield rainbow colors** — gives every playfield row a shimmering color, and restores the row colors. Needs **Playfield row colors** on in Options. See the [Actions page](Actions).
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)"><br>**Playfield height (rows)** — reads the playfield's current vertical resolution (11 by default).
- <a id="background-scroll"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll.png?v=2" width="1011" alt="Playfield scroll ↑ Up false stop at top/bottom edge false scroll playfield colors false scroll background colors"><br>**Playfield scroll [direction]** with two checkboxes, **stop at top/bottom edge** and **scroll playfield colors** — scrolls the whole playfield left, right, up, down, or up/down by 2 pixels at once.
  - **Scroll playfield colors** (off by default, needs per-row playfield colors) moves each row's color with its pixels when scrolling up/down. Tick it on every scroll block that should move the colors.
  - A background can be taller than the screen (toolbar Set height, up to 64 rows). **Stop at edge** stops on the first/last row; without it the scroll wraps around.
  - Position tracking is only paid for when needed, and always for a tall background.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_colors.png?v=2" width="950" alt="Playfield scroll colors ↑ Up false stop at top/bottom edge true playfield colors true background colors"><br>**Playfield scroll colors [direction]** with **stop at top/bottom edge** — scrolls only the row colors, not the pixels. Needs per-row playfield colors on.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_offset.png?v=2" width="660" alt="Playfield offset alternate rows left and right true whole playfield"><br>**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / all up / all down] [whole playfield]** — moves the playfield pixels one pixel per run, wrapping round. Untick **whole playfield** to move just an area. Works on the standard kernel and DPC+.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up"><br>**Playfield transition to [background] scrolling [Up/Down]** — scrolls another background in a row at a time instead of swapping to it; see [the Actions tab](Actions#playfield).
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_set_row.png?v=2" width="344" alt="Set playfield scroll to row 0"><br>**Set playfield scroll to row [n]** — starts the scroll at row n of a background taller than the screen; 0 is the top (the default). A row past the last is clamped.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_edge_reached.png?v=2" width="431" alt="When playfield scroll reaches the Bottom ?"><br>**When playfield scroll reaches the [Top/Bottom]** — runs the blocks inside each time Up/Down scrolling reaches the top or bottom row.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/draw_screen.png?v=1" width="129" alt="Draw screen"><br>**Draw screen** — batari Basic's "drawscreen", which renders the current frame. Every project needs one in its main loop.

See the [Actions tab's Playfield category](Actions#playfield) for every Playfield block: selecting/setting the current background, reading/setting/fading the background or playfield color, reading/changing individual pixels or drawing lines, converting between playfield and sprite coordinates, clearing the playfield, scrolling, reading the playfield's row count, and Draw screen.
