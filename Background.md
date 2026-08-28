The Background tab holds **background graphics** — playfield images your game displays with the "Background set to" block. Each is drawn as a pixel grid using the Atari's playfield hardware (the same pixels on the left/right halves of the screen mirror or repeat each other, per batari Basic's usual playfield rules).

Click the **+** button in the bottom-right corner to add a new background.

## Toolbar

- **Zoom** — resizes every graphic's pixel editor.
- **Grid toggle** — shows/hides the pixel grid overlay.
- **XY toggle** — shows/hides X,Y coordinate labels on the grid overlay.
- **Quick color palette** — only shown when per-row playfield colors are enabled (see below); pick a color here to paint with it directly in a background's own row-color strip.

## Each background

- **Background name** — shown in the "Background" dropdown wherever you select it in your blocks.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the name or list position.
- The pixel grid itself — 32 pixels wide, and as many rows tall as the playfield's current resolution (11 rows by default, or the Options tab's own Superchip RAM "pfres" setting if that's enabled). Every background shares this same row count; it isn't set per-background.

Click the chevron in the top-left corner to collapse a background down to just its name row. Drag the strip at the top of a card to reorder backgrounds in the list.

### Card toolbar

- **Copy this background's image** / **Paste copied image onto this background** — copies (or pastes) the pixel data and, if per-row colors are on, the row colors too.
- **Copy this background's row colors only** / **Paste copied row colors only** — (only shown with per-row playfield colors enabled) copies just the color strip, leaving the pixel image alone.
- **Delete this background** — asks for confirmation, then removes it. Only shown when there's more than one background in the project.

## Per-row playfield colors

If the Options tab's "per-row playfield colors" (pfcolors) setting is enabled, each background gets its own color strip alongside the pixel grid — one color per row, instead of a single playfield color for the whole graphic. Use the quick color palette above the list to pick a color, then click a row's swatch to apply it (or paint them directly in the strip). Turning this option off doesn't delete any colors already picked - they're kept in case it's turned back on later.

## Using backgrounds from your blocks

On the Actions tab, the Background category has blocks for:

- **Background** / **Background set to [name]** — read or select which background is currently shown, picked from a dropdown of names.
- **Background set [Background/Playfield] color to [color]** / **Get [Background/Playfield] color** — set or read the background or playfield color directly.
- **Fade [Background/Playfield] color to [color] over [n] frames** — starts fading that color toward the given target, same hue, brightness automatically climbing or dropping from wherever it currently is. Only needs to be triggered once - the fade keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, until it reaches the target and stops.
- **When [Background/Playfield] color has finished fading** — runs the connected blocks once, the moment a matching fade reaches its own target color.
- **Is [Background/Playfield] color fade active?** — true from the moment a matching fade triggers until it reaches its target, false otherwise.
- **Background get pixel at X [x] and Y [y]** — reads a single playfield pixel (usable in an "if" statement).
- **Background [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.
- **Background [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.
- **Background clear all pixels** — turns off every playfield pixel at once.
- **Background playfield height (rows)** — reads the playfield's current vertical resolution (11 by default, or the Superchip pfres setting).
- **Background scroll [direction]** — scrolls the whole playfield left, right, up, down, or up/down by 2 pixels at once.
- **Draw screen** — batari Basic's own "drawscreen" - renders the current frame. Every project needs one of these in its main loop.

See the [Actions tab's Background category](Actions#background) for every Background block: selecting/setting the current background, reading/setting/fading the background or playfield color, reading/changing individual pixels or drawing lines, clearing the playfield, scrolling, reading the playfield's row count, and Draw screen.
