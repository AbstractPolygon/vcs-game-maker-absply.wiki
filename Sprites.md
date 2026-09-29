The Sprites tab defines a single, shared pool of **animations** — named sequences of drawn frames your game switches between at runtime. Either hardware player (Player 0 or Player 1) can be set to play any animation in the pool; there's no longer a separate tab per player.

## Toolbar

- **Zoom** — resizes every frame's pixel editor.
- **Grid toggle** (**'**) — shows/hides the pixel grid overlay. **Shift+'** also shows/hides X,Y coordinate labels on it.
- **Quick color palette** — only shown when either player's per-row sprite colors option is enabled (Options tab); pick a color here to paint with it directly in a frame's row-color strip. Shared with the Background tab's quick colors.

### Drawing tools

This same tool row appears on every tab with a pixel editor (Sprites, Background, Title, and the Score/Text tabs' custom font editors) - documented once here.

- **Undo** / **Redo** — step backward/forward through this frame's edit history.
- **Move** (**V**) — hold-drag a selection (see the marquee tools below) to relocate its pixels elsewhere on the canvas, leaving the vacated cells transparent.
- **Eraser** (**E**) — paints with the background color.
- **Pencil** (**B**) — the default single-pixel draw tool.
- **Fill** (**G**) — flood-fills the clicked cell's connected region.
- **Line** (**L**) — drag to draw a straight line. Hold **Shift** to snap to 45° angles.
- **Rectangle** (**R**) — drag to draw a rectangle outline. Hold **Shift** to constrain it to a square.
- **Oval** (**O**) — drag to draw an oval outline. Hold **Shift** to constrain it to a circle.
- **Rectangle select** (**M**) / **Circle select** (**C**) — drag to select a filled box or ellipse of cells. A plain click with no drag selects nothing. Hold **Shift** while dragging to add the new area to whatever's already selected, instead of replacing it.
- **Polygon select** (**P**) — click to place each vertex, then double-click to close the shape and select everything inside it. Hold **Shift** (held when placing the first point) to add the closed shape to the existing selection instead of replacing it.
- **Escape** — clears the current selection (and cancels an in-progress, not-yet-closed polygon).
- **Flip horizontally** (**Shift+H**) / **Flip vertically** (**Shift+V**) — mirrors the whole graphic.
- **Export to image** / **Import from image** — saves the current frame as a PNG, or loads pixel data in from an image file.
- **Set height** (**H**, where the graphic's row count can be changed) — opens a menu to resize the graphic, optionally scaling its contents to fit or applying the new height to every other frame in the same animation at once.

## Animations

Click the **+** button in the bottom-right corner to add a new animation. Each card has:

- **Animation name** — shown in the "Animation" dropdown wherever you select it in your blocks.
- **ID** — a permanent number, separate from the name or list position.
- **Preview scale (1x/2x/4x)** — stretches how wide the frame previews *render* on this tab only, to sanity-check what a NUSIZ-doubled/quadrupled player (the "set width/quantity" block, see below) would actually look like on real hardware. Doesn't touch the sprite's stored pixel data or change anything about the compiled game - purely a display aid.
- **Delete this animation** — asks for confirmation. Only shown when there's more than one animation.

Click the chevron in the top-left corner to collapse an animation down to just its name row. Drag the strip at the top of a card to reorder animations in the list.

## Frames

Each animation holds one or more frames, each 8 pixels wide:

- **Duration** — how many game frames this pose is shown before advancing to the next one in the animation.
- The pixel grid itself, resizable in height via the pixel editor's "Set height" tool.
- **Copy this frame's image** / **Paste copied image onto this frame** — copies (or pastes) the pixel data and, if per-row sprite colors are on, the row colors too.
- **Copy this frame's row colors only** / **Paste copied row colors only** — (only shown with per-row sprite colors enabled) copies just the color strip, leaving the pixel image alone.
- **Delete this frame** — only shown when the animation has more than one frame.

Click **Add animation frame** (the **+** at the end of the frame list) to append a new frame, prefilled with a copy of the previous frame's graphic.

**Import animation frames** (the image-stack icon, top-right of an animation card) picks several image files at once and imports each as a new frame, one image per frame. Files with a number in their name (e.g. `walk1.png`, `walk2.png`) are ordered by that number; otherwise they're used in whatever order they were selected in. A "Replace existing frames" switch in the popover controls whether the imported frames land alongside the animation's current frames or replace them outright.

### Resizing a frame's height

Changing one frame's height via the pixel editor's "Set height" tool can optionally apply that same resize to every other frame in the same animation at once, keeping every pose in an animation the same height without resizing each one by hand.

## Per-row sprite colors

If the Options tab's "Enable per-row Player 0/1 sprite colors" setting is turned on for *either* player, each frame gets its color strip alongside the pixel grid - one color per row, instead of a single flat sprite color. This is still two independent, per-hardware-player toggles (Player 0's costs missile0 + paddle input; Player 1's costs missile1) - turning on either one is enough to show the color-strip editing UI here, since the underlying frame data (and its `rowColors`) is shared between whichever player happens to be playing that animation. Use the quick color palette above the list to pick a color, then click a row's swatch to apply it, or click-and-drag across rows to paint several at once. Turning both options off doesn't delete any colors already picked - they're kept in case one is turned back on later. **Clear** on the pixel editor resets both the pixels and the row colors back to their defaults.

## Using a player from your blocks

On the Actions tab, in the Sprites category, each block below is a single combined type with a Player 0/Player 1 dropdown (rather than a separate block per player) - it recolors to match whichever one is picked (red for Player 0, blue for Player 1):

- **Player [0/1] [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — read, set, or change the player's position, color, current animation (by number - see "Animation [name]" below), or horizontal flip state.
- **Player [0/1] Height** — reads the pixel height of whichever frame is currently showing (read-only). Always up to date automatically, even mid-animation.
- **Player [0/1] set Visibility to [n]** — show or hide the player (write-only - there's no matching getter).
- **Player [0/1] Frame** — reads which frame of the current animation is showing right now (read-only).
- **Animation [name]** — selects one of the shared pool's animations by name and reports its number, for plugging into either player's "set Animation to" block above (or a variable, to switch animations at runtime based on game logic). The same dropdown/animation list is offered for both Player 0 and Player 1's "Animation [name]" blocks, since they now read from the same pool.
- **Player [0/1] animation [Play/Pause]** — pauses or resumes the current animation's frame advancement.
- **Player [0/1] set width/quantity to [option]** — sets the standard batari Basic NUSIZ options: normal, 2-3 copies at various spacings, double-sized, or quad-sized.
- **Player [0/1] display ROM noise, offset [n] height [n] rows** — makes the player display raw ROM bytes as its graphic instead of a drawn frame (the classic Yars' Revenge "neutral zone" effect). Leave offset unplugged for an automatically shimmering pattern. Keeps overriding the graphic every frame, even over a normal animation, until "stop ROM noise" is used. Doesn't affect width/quantity.
- **Player [0/1] stop ROM noise** — switches back to showing normal animation frames.
- **Player [0/1] rainbow colors, offset [n]** — gives the player a different color on every row, using the same "read raw ROM bytes" trick as ROM noise (works with either a normal frame or ROM noise as the graphic). This repurposes Missile 0/1's hardware circuitry, so that missile can no longer be used as a sprite while this is active - and for Player 0 specifically, paddle input becomes unavailable too.
- **Player [0/1] stop rainbow colors** — stops the override. With the Options tab's per-row sprite colors setting on, the player goes back to each animation frame's declared colors; without it, the color just stays wherever rainbow colors last left it (batari Basic has no way to fully undo this once triggered).
- **Fade Player [0/1] color to [color] over [n] frames** / **When Player [0/1] color has finished fading** / **Is Player [0/1] color fade active?** — fades that player's live color toward a target color over roughly the given number of frames, same hue as the target, brightness automatically climbing or dropping toward it; also fades that player's paired missile for free, since a missile always shares its player's color register on real hardware.

Player 0 and Player 1 can also **Seek** toward a target X/Y automatically (shared with Missile 0/1 and the Ball) and use collision detection blocks - see their categories on the Actions tab for details.

See the [Actions tab's Sprites category](Actions#sprites) for every Player 0/1 block: position/color/animation/visibility, width/quantity, ROM noise, rainbow colors, color fading, plus the Seek and collision blocks shared with Missile 0/1 and the Ball.
