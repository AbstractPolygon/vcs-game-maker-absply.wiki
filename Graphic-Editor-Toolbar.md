<img alt="image" src="https://github.com/user-attachments/assets/bbf70fdf-57ba-4cee-9781-f76f10dac31e" />

This tool row appears on every tab with an editable graphics component.

- **Zoom** — resizes the pixel grid.
- **Grid toggle** (**'**) — shows/hides the pixel grid overlay.
- **Undo** / **Redo** — step backward/forward through this graphic's edit history.
- **Move** (**V**) — hold-drag a selection (see the marquee tools below) to relocate its pixels elsewhere on the canvas, leaving the vacated cells transparent.
- **Eraser** (**E**) — erases pixels.
- **Pencil** (**B**) — the default single-pixel draw tool.
- **Fill** (**G**) — flood-fills the clicked cell's connected region.
- **Line** (**L**) — drag to draw a straight line. Hold **Shift** to snap to 45° angles.
- **Rectangle** (**R**) — drag to draw a rectangle outline. Hold **Shift** to constrain it to a square.
- **Oval** (**O**) — drag to draw an oval outline. Hold **Shift** to constrain it to a circle.
- **Rectangle select** (**M**) / **Circle select** (**C**) — drag to select a filled box or ellipse of cells. A plain click with no drag selects nothing. Hold **Shift** while dragging to add the new area to whatever's already selected, instead of replacing it.
- **Polygon select** (**P**) — click to place each vertex, then double-click to close the shape and select everything inside it. Hold **Shift** (held when placing the first point) to add the closed shape to the existing selection instead of replacing it.
- **Escape** — clears the current selection (and cancels an in-progress, not-yet-closed polygon).
- **Flip horizontally** (**Shift+H**) / **Flip vertically** (**Shift+V**) — mirrors the whole graphic.
- **Export to image** (**Shift+E**) / **Import from image** (**Shift+I**) — saves the current frame as a PNG, or loads pixel data in from an image file.
- **Import from Aseprite** (Sprites and Title tabs only) — imports a sprite strip image plus its Aseprite-exported `.json` sheet data. On the Sprites tab this creates a whole new animation for each frame tag defined in the `.json` (or one animation from all frames if there are no tags); on the Title tab it imports into the currently selected card and only supports a single animation (a `.json` with more than one frame tag is rejected). Either way, each frame's duration is converted from the `.json`'s milliseconds to real game frames, and a "Replace animations"/"Replace existing frames" switch controls whether the import lands alongside existing content or replaces it.
- **Set height** (**H**, where the graphic's row count can be changed) — opens a menu to resize the graphic, optionally scaling its contents to fit or applying the new height to every other frame in the same animation at once.
