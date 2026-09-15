The Title tab holds one or more **title screen pages** — full-screen bitmap graphics drawn with the Titlescreen Kernel, typically used for a title/menu screen. Each page fits up to ~85 double-line rows or ~170 single-line rows.

## Toolbar

- **Zoom** — resizes every graphic's pixel editor.
- **Grid toggle** — shows/hides the pixel grid overlay.

## Pages

Click **Add a new title screen page** at the bottom to add a page. Each page has:

- **Page name** — shown in the "Draw title screen" block's dropdown.
- **ID** — a permanent number, separate from the name or list position.
- **Background color** — the page's own background/playfield color, set via the swatch next to its name.
- **Delete this page** — asks for confirmation. Only shown when there's more than one page.

Click the chevron in the top-left corner to collapse a page down to just its name row. Drag the strip at the top of a page card to reorder pages in the list.

## Graphics

Each page holds one or more stacked graphic cards, drawn top to bottom. Click **Add graphic** to add one, picking its kernel type:

- **48x1** — 48 pixels wide, 1 scanline per row (half-height pixels), a single color for the whole graphic.
- **48x2** — 48 pixels wide, 2 scanlines per row (square-ish pixels), a separate color per row.
- **96x2** — 96 pixels wide, 2 scanlines per row, a separate color per row.
- **Player sprites** — draws up to 2 real Player 0/1 hardware sprites, reusing animations already drawn on the Sprites tab. See "Player sprites" below.
- **Score** — draws the game's own 6-digit score. See "Score" below.
- **Space** — a blank spacer row with no image, for laying out gaps between graphics.

The kernel supports 8 pre-built copies of each bitmap type (48x1/48x2/96x2). That pool of 8 is shared across every page in the project - once all 8 copies of a type are used up across all pages combined, no more graphics of that type can be added anywhere in the project. **Player sprites** and **Score** are each limited to a single card project-wide (not a pool of 8) - only one of each can exist across every page combined.

Each bitmap graphic has:

- The pixel grid itself, resizable in height via the pixel editor's "Set height" tool.
- A color strip (48x2/96x2: one color per row; 48x1: a single color) - click a row's swatch to open the palette, or click-and-drag across rows to paint several at once. **Clear** resets both the pixels and the colors back to their defaults.
- **Window height (0 = no scrolling)** — set smaller than the graphic's full height to enable scrolling (see below).
- **Delete this graphic** — asks for confirmation.

Click the chevron in the top-left corner to collapse a graphic card. Drag the strip at the top of a card to reorder graphics within their page.

## Player sprites

A "Player sprites" card draws up to 2 real hardware sprites - pick a **Player 0 animation** and/or **Player 1 animation** from dropdowns of your already-drawn Sprites tab animations (both dropdowns offer the same shared pool; leave either at "None" to only draw one). Each also has:

- **Fallback color** — used only when the chosen animation doesn't have its own per-row sprite colors turned on (Options tab).
- **Window height** — how tall the card's own draw region is, in scanlines (independent of either sprite's own height).
- **Scanlines per pixel row** — 1 (sharper, half-height pixels) or 2 (roughly square pixels).

Position each sprite with the ordinary **Player 0/1 set X/Y** blocks (Actions tab) - it's the same hardware sprite, just drawn by the title screen kernel instead of the normal game kernel while a title screen is showing. Pick which animation frame shows with **Set title screen player sprite frame to** (see below).

## Score

A "Score" card draws the game's own 6-digit score, using whichever font is currently selected on the Score tab and colored via the Score category's **Score set color to** block (Actions tab) - there's nothing to configure on the card itself. The Options tab's "Show remaining CPU cycles as the score" (cyclescore) has no effect here - it only overlays the standard game kernel's own score drawing, which a title screen never calls.

## Scrolling

Give a graphic a "Window height" smaller than its full image height, and only that many rows are drawn on screen at once. Use the **Set title screen scroll position of [graphic] to [n]** block at runtime to move the visible window through the image - 0 shows the very top, increasing it scrolls further down. Only graphics with scrolling enabled appear in that block's dropdown.

## Using title screens from your blocks

On the Actions tab, the Title category has blocks for:

- **Draw title screen** — draws the chosen page. Call this every frame for as long as you want it shown (e.g. from "Title screen update").
- **Set title screen scroll position of [graphic] to [n]** — scrolls a graphic that has scrolling enabled.
- **Set title screen player sprite frame to [n]** — changes which frame of a "Player sprites" card's chosen Player 0/1 animation shows (0 = the first frame).

Drawing a title screen takes over the whole frame itself (its own vsync/vblank/overscan) - don't also draw backgrounds/sprites or call "Draw screen" in the same event as "Draw title screen".

See the [Actions tab's Title category](Actions#title) for every Title block.
