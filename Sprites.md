The Sprites tab defines a shared pool of **animations**: named sequences of drawn frames that your game switches between at runtime. Either player can play any animation.

## Toolbar

- See the [Graphic Editor Toolbar](Graphic-Editor-Toolbar) page for a description of graphic editing tool functionality.

&#8203;<img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/xy-labels.svg?v=3" width="24" height="34" align="top" alt="X,Y labels icon">  
**XY toggle** (**Shift+'**) — shows or hides X,Y coordinate labels on the grid overlay. Only available while the pixel grid is on.

- **Quick color palette** — shown only when per-row sprite colors are on (Options tab): pick a color to paint a frame's row-color strip. Shared with the Background tab.

## Animations

<a id="add-animation"></a>Click the **+** button in the bottom-right corner to add a new animation. Each card has:

- **Animation name** — shown in the "Animation" dropdown wherever you select it in your blocks.
- **ID** — a permanent number, separate from the name or list position.
- **Preview scale (1x/2x/4x)** — stretches the frame previews on this tab to show a wider player. Display only; the game is unchanged.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this animation** (or select it and press **Delete**) — asks for confirmation. Only available with more than one animation.

Click the chevron in the top-left corner to collapse an animation; drag its top strip to reorder. Reordering or deleting animations updates the blocks, Data table cells and title screen Player cards that name one, so they keep the same animation. The ID badge counts from 0.

## Frames

Each animation holds one or more frames, each 8 pixels wide:

- <a id="frame-duration"></a>**Duration** — how many game frames this pose is displayed before the next one.
- The pixel grid, resizable in height (up to 128 rows) with the [Graphic Editor Toolbar](Graphic-Editor-Toolbar)'s "Set height" tool. The screen displays only about 96 rows.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this frame's image** / **Paste copied image onto this frame** — copies or pastes the pixels and, with per-row colors on, the row colors.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this frame's row colors only** / **Paste copied row colors only** — available with per-row sprite colors on; copies just the color strip.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this frame** (or select it and press **Delete**) — only available with more than one frame.

### Previewing an animation

<a id="preview-animation"></a>The **Play** button on an animation card previews it in the emulator without changing your ROM.

Click **Add animation frame** (the **+** after the frames) to add a frame: a copy of the selected frame placed after it, or of the last frame.

<a id="reorder-frames"></a>To reorder frames, drag the grab strip above a frame's Duration onto another frame.

<a id="import-animation-frames"></a>**Import animation frames** (image-stack icon, top-right of an animation card) imports several images as new frames, ordered by number in the file name. "Replace existing frames" replaces the current frames instead of adding.

To import a sprite strip with an Aseprite `.json` as new animations, use **Import from Aseprite** in the [Graphic Editor Toolbar](Graphic-Editor-Toolbar).

### Resizing a frame's height

Resizing one frame with the [Graphic Editor Toolbar](Graphic-Editor-Toolbar)'s "Set height" tool can apply the same resize to every other frame in the animation.

## Per-row sprite colors

If "Enable per-row Player 0/1 sprite colors" (Options tab) is on for either player, each frame gets a color strip with one color per row. Pick a color in the quick palette, then click or drag across rows. Colors are kept if the option is turned off. **Clear** resets pixels and colors.

Both players start on the first animation in the list (animation 0) when the game boots.

## Using a player from your blocks

On the Actions tab, in the Sprites category, each block below is a single combined type with a Player 0/Player 1 dropdown (rather than a separate block per player) - it recolors to match whichever one is picked (red for Player 0, blue for Player 1):

- <a id="player-blocks"></a>**Player [0/1] [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — reads, sets or changes the player's position, color, animation number or flip. Setting Animation shows a **loop** checkbox (default on).
- **Player [0/1] Height** — reads the pixel height of the current frame (read-only).
- **Player [0/1] set Visibility to [n]** — shows or hides the player. The Player getter can read **Visibility** back.
- **Player [0/1] Frame** — reads which frame of the current animation is playing (read-only).
- **Player [0/1] set animation to [name]** / **...set animation to ID [n]** — sets the animation by name, or by any number as the animation's 0-based list position. Both have the **loop** checkbox.
- **Player [0/1] current animation ID** — reads the playing animation's list position (read-only).
- **Animation [name]** — picks an animation by name and reports its number, to plug into a "set Animation to" block or a variable.
- **restart** (checkbox on the two one-step "set animation" blocks) — on (default) starts the animation at its first frame; off continues from the current position.
- <a id="animation-loop"></a>**loop** (checkbox on every way of setting an animation) — on (default) replays the animation; off plays it once and stays on the last frame.
- **When Player [0/1] animation has finished, do [...]** — runs once when a non-looping animation reaches its last frame. Never fires for a looping animation.
- **Player [0/1] animation [Play/Pause]** — pauses or resumes the animation's frame advancement.
- <a id="player-width-quantity"></a>**Player [0/1] set width/quantity to [option]** — sets the standard NUSIZ options: normal, 2-3 copies, double-sized or quad-sized.
- **Player [0/1] display ROM noise, offset [n] height [n] rows** — displays raw ROM bytes as the player's graphic. Leave offset unplugged for a shimmering pattern. Lasts until "stop ROM noise".
- **Player [0/1] stop ROM noise** — goes back to normal animation frames.
- **Player [0/1] rainbow colors, offset [n]** — gives the player a different color on every row. Uses that player's missile, which becomes unavailable; for Player 0, paddle input is lost too.
- **Player [0/1] stop rainbow colors** — stops the rainbow and restores the frame's colors (per-row colors on) or a plain white table.
- **Fade Player [0/1] color to [color] over [n] frames** / **When Player [0/1] color has finished fading** / **Is Player [0/1] color fade active?** — fades the player's color (and its missile's) toward a target. On DPC+ the target must be a fixed color.

Player 0 and Player 1 can also **Seek** toward a target X/Y and use collision blocks; see their categories on the Actions tab.

See the [Actions tab's Sprites category](Actions#sprites) for every Player 0/1 block: position/color/animation/visibility, width/quantity, ROM noise, rainbow colors, color fading, plus the Seek and collision blocks shared with Missile 0/1 and the Ball.
