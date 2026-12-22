<img alt="image" src="https://github.com/user-attachments/assets/26a0b25e-434e-41e7-9dae-42b8cf05e2a3" width="800" />

This tool row appears on every tab with editable graphics. Hotkeys are shown in brackets (pressing one again switches its tool off) and listed on the [Hotkeys](Hotkeys) page. On the Sprites tab, **Image files** moves to the left end, before **History**.

## View

Sits at the left end of the row. What is in it depends on the tab, but every tab has these two:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/magnify-plus-outline.svg?v=3" width="24" height="34" align="top" alt="magnify plus outline icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/magnify-minus-outline.svg?v=3" width="24" height="34" align="top" alt="magnify minus outline icon">  
**Zoom** — resizes the pixel grid.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/grid.svg?v=3" width="24" height="34" align="top" alt="grid icon">  
**Grid toggle** (**'**) — shows/hides the pixel grid overlay.

**Checkerboard toggle** (left of the grid button, on the Playfield, Sprites and Title tabs and in the Score and Text font editors) — on, the pixels that are off show a checkerboard; off, they show the background color behind them. On by default; one setting for every tab.

**Columns toggle** (right end of the toolbar on Sprites, Playfield and Title) — shows cards in one column or several; the choice is kept.

## History

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/undo.svg?v=3" width="24" height="34" align="top" alt="undo icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/redo.svg?v=3" width="24" height="34" align="top" alt="redo icon">  
**Undo** (**Ctrl+Z**) / **Redo** (**Ctrl+Y**) — step through the edits of the tab, saved to the project at once. One list holds the strokes of every canvas of the tab in order, including strokes made before a card was collapsed or the tab was left. The steps remembered are set by the [Undo steps](Options#undo-steps) option (default 99).

## Drawing tools

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/color-swatch.svg?v=3" width="24" height="34" align="top" alt="color swatch icon">  
**Color swatch** — starts empty; click to pick a palette color. It colors the rows you draw on or paint on a row color bar; Eyedropper and Quick colors also set it.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/cursor-move.svg?v=3" width="24" height="34" align="top" alt="cursor move icon">  
**Move** (**V**) — drag a selection to relocate its pixels, leaving transparent cells.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/eraser.svg?v=3" width="24" height="34" align="top" alt="eraser icon">  
**Eraser** (**E**) — erases pixels.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/pencil.svg?v=3" width="24" height="34" align="top" alt="pencil icon">  
**Pencil** (**B**) — the default single-pixel draw tool.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-color-fill.svg?v=3" width="24" height="34" align="top" alt="format color fill icon">  
**Fill** (**G**) — flood-fills the clicked cell's connected region, or the run of same-colored rows on a row color bar.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/eyedropper.svg?v=3" width="24" height="34" align="top" alt="eyedropper icon">  
**Eyedropper** (**I**) — click a graphic or row color bar to put its color in the color swatch.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/line.svg?v=3" width="24" height="34" align="top" alt="line icon">  
<a id="shape-tools"></a>**Line** (**L**) — drag to draw a straight line. Hold **Shift** to snap to 45° angles.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/rectangle.svg?v=3" width="24" height="34" align="top" alt="rectangle icon">  
**Rectangle** (**R**) — drag to draw a rectangle outline. Hold **Shift** to constrain it to a square.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/oval.svg?v=3" width="24" height="34" align="top" alt="oval icon">  
**Oval** (**O**) — drag to draw an oval outline. Hold **Shift** to constrain it to a circle.

Dragging a tool off the canvas cancels that stroke.

## Selection tools

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/select-rectangle.svg?v=3" width="24" height="34" align="top" alt="select rectangle icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/select-circle.svg?v=3" width="24" height="34" align="top" alt="select circle icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/select-polygon.svg?v=3" width="24" height="34" align="top" alt="select polygon icon">  
**Rectangle select** (**M**) / **Circle select** (**C**) / **Polygon select** (**P**) — choose the cells Move, Flip and Delete act on: drag for a box or ellipse, or click vertices and double-click to close a polygon. Hold **Shift** to add to the selection.

Working with a selection:

- Switching from a selection tool or Move to a drawing tool clears the selection.
- **Escape** — clears the current selection (and cancels an in-progress, not-yet-closed polygon).
- **Delete** / **Backspace** — clears the pixels inside the selection (the selection stays).
- **Ctrl+C** / **Ctrl+X** / **Ctrl+V** — copies, cuts or pastes the selected pixels. A paste can go onto another canvas, and arrives as a selection you can move.
- Clicking outside the canvas (not on this toolbar) deselects.

## Mirror and flip

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/reflect-horizontal.svg?v=3" width="24" height="34" align="top" alt="reflect horizontal icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/reflect-vertical.svg?v=3" width="24" height="34" align="top" alt="reflect vertical icon">  
**Mirror draw horizontally** / **Mirror draw vertically** — on/off buttons that mirror each stroke to the other side (both on: all four corners), for Pencil, Eraser, Line, Rectangle, Oval and Fill. The setting is shared by all editors and resets on reload.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/flip-horizontal.svg?v=3" width="24" height="34" align="top" alt="flip horizontal icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/flip-vertical.svg?v=3" width="24" height="34" align="top" alt="flip vertical icon">  
**Flip horizontally** (**Shift+H**) / **Flip vertically** (**Shift+V**) — mirrors the whole graphic, or the selection; a vertical flip also flips row colors. On the Title tab the ball goes along.

## Image files

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=3" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=3" width="24" height="34" align="top" alt="import icon">  
**Export to image** (**Shift+E**) / **Import from image** (**Shift+I**) — saves the current frame as a PNG, or loads pixels from an image file.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/file-import-outline.svg?v=3" width="24" height="34" align="top" alt="file import outline icon">  
**Import from Aseprite** (Sprites and Title tabs only) — imports a sprite strip image plus its `.json` sheet data. Sprites makes an animation per frame tag; Title imports one animation into the selected card.

## Size

Only on tabs where the graphic's row count can be changed.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/human-male-height-variant.svg?v=3" width="24" height="34" align="top" alt="human male height variant icon">  
<a id="set-height"></a>**Set height** (**H**) — opens a menu to resize the graphic, optionally scaling its contents or applying the height to all frames of the animation.

## Quick colors

&#8203;<img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/chevron-down.svg?v=3" width="24" height="34" align="top" alt="chevron down icon"> <img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/plus.svg?v=3" width="24" height="34" align="top" alt="plus icon">  
On the Sprites, Background and Title tabs, the **Quick colors** bar is a shortlist of palette colors: click a swatch, then click or drag across the row color strip. Drag to reorder, Alt-click to remove, plus to add, chevron to collapse.
