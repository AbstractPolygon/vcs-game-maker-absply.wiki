The Title tab holds one or more **title screen pages**: full-screen bitmap graphics drawn with the Titlescreen Kernel, used for a title or menu screen. A page fits up to about 85 double-line or 170 single-line rows.

Beside the tab's heading, the whole title screen's size in ROM (its kernel code and every page) of the 3956 bytes its bank holds: "≈N of 3956 bytes" worked out from the pages, the bytes the last build measured while no page has changed since, or "not in ROM" when no **Draw title screen** block shows it.

<img alt="The Title tab" src="images/ui-title.png" width="800" />

## Toolbar

- See the [Graphic Editor Toolbar](Graphic-Editor-Toolbar) page for a description of graphic editing tool functionality.
- **Quick color palette** — pick a color here to paint with it directly in a graphic's color strip. Shared with the Background and Sprites tabs' quick colors.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/application-export.svg?v=3" width="24" height="34" align="top" alt="application export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/application-import.svg?v=3" width="24" height="34" align="top" alt="application import icon">  
**Export title screen** / **Import title screen** — saves the selected page to a `.vcstitle` file, or loads one as a new page. Importing a page with an existing name replaces that page.

## Pages

<img width="716" height="275" alt="image" src="https://github.com/user-attachments/assets/2d3d545d-d3ef-42d0-8e4a-0bb227272330" />

Click **Add a new title screen page** at the bottom to add a page. Each page has:

- **Page name** — shown in the "Draw title screen" block's dropdown.
- **ID** — the page's number (1 = first). Reordering, deleting or copying pages renumbers them, and blocks, graphic references and Data table cells that name a page follow it.
- **Graphic size** — the 48x1, 48x2 and 96x2 graphics show their size in ROM beside their ID: "≈N bytes" worked out from the picture while you draw, the bytes the last build used until you change it again, or "not in ROM" when the build left it out. Graphics are counted in the order the build lays them out, so a picture, row color list or ball loop shared with an earlier graphic is counted with that one. When the title screen only fits its bank in the compact layout (or the last build used it), the sizes follow that layout.
- **Background color** — the page's background/playfield color, set via the swatch next to its name.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-duplicate.svg?v=3" width="24" height="34" align="top" alt="content duplicate icon">  
**Duplicate this title screen** — copies the page with all its graphics, if enough copies of each graphic type are left in the pool.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/play.svg?v=3" width="24" height="34" align="top" alt="play icon">  
<a id="test-title-screen"></a>**Test this title screen in the emulator** (play icon) — builds just this page into a small test ROM and runs it in the preview.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this page** (or select it and press **Delete**) — asks for confirmation. Only available with more than one page.

Click the chevron in the top-left corner to collapse a page. Drag the strip at the top of a page card to reorder pages.

## Graphics

Each page holds stacked graphic cards, drawn top to bottom. Click **Add graphic** to add one, picking its kernel type:

- **48x1** — 48 pixels wide, 1 scanline per row (half-height pixels), a single color for the whole graphic.
- **48x2** — 48 pixels wide, 2 scanlines per row (square-ish pixels), a separate color per row.
- **96x2** — 96 pixels wide, 2 scanlines per row, a separate color per row.
- **Player sprites** — draws up to 2 Player 0/1 hardware sprites.
- **Score** — draws the game's 6-digit score. See "Score" below.
- **Game select** — "GAME" and the game number. See "Game select" below.
- **Space** — a blank spacer row with no image, for laying out gaps between graphics.

The kernel has 8 copies of each bitmap type (48x1/48x2/96x2), shared across all pages. **Player sprites**, **Score** and **Game select** are limited to one card each in the whole project.

Each bitmap graphic holds one or more **frames** of animation:

- The pixel grid itself, resizable in height via the [Graphic Editor Toolbar](Graphic-Editor-Toolbar)'s "Set height" tool.
- A color strip (48x2/96x2: one color per row; 48x1: one color for the card). Click a swatch to pick a color, or drag across rows. **Clear** resets pixels and colors.
- **Duration** — available once a card has more than one frame: how many game frames this frame is displayed. Minimum 1.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this frame's image** / **Paste copied image onto this frame** — copies or pastes the pixels, row colors, picture background and ball.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Copy this frame's row colors only** / **Paste copied row colors only onto this frame** — copies or pastes just the row colors.

- Drag a frame (not its drawing, fields or buttons) to reorder frames.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this frame** (or select it and press **Delete**) — only available with more than one frame.

- **Window height (0 = no scrolling)** — set it smaller than a frame's height to enable scrolling.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-duplicate.svg?v=3" width="24" height="34" align="top" alt="content duplicate icon">  
**Duplicate this card** — adds a copy of the graphic with all its frames.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this graphic** (or select it and press **Delete**) — asks for confirmation.

Click **Add animation frame** (the **+** beside a card's frames) to add a frame: a copy of the selected frame placed after it, or of the last frame. Click the chevron in the top-left corner to collapse a card; drag its top strip to reorder.

**Import card frames from image files** (image-stack icon, top-right of a bitmap card) imports several images as new frames, sized to the card's width and ordered by number in the file name. **Replace frames** replaces the current frames instead of adding.

To import a sprite strip with an Aseprite `.json`, select a card and use **Import from Aseprite** in the [Graphic Editor Toolbar](Graphic-Editor-Toolbar). A `.json` with more than one frame tag is rejected.

### Animation

A graphic with several frames plays automatically from the moment its page is drawn, each frame for its **Duration** (in game frames), then loops. No trigger block is needed.

The **Play animation once** switch (under **Window height**, off by default) plays the graphic once and keeps its last frame instead of looping.

A graphic's frame Durations can add up to at most 255; the build stops with a message otherwise.

To save ROM, identical pictures and identical row color lists are stored once, including on different graphics. 96x2 graphics share a frame only when pixels and colors both match.

Pixels are drawn in the emulator's proportions, so a circle looks round in the editor and on screen.

Keep frames on a card the same height. Resizing one frame offers to resize all the others.

### Picture background (48-wide graphics)

A 48x1 or 48x2 graphic can have a colored area behind its picture, drawn with the playfield. Each frame can have a different one:

- A swatch under the row color bar sets the picture background color.
- A row of 12 blocks under the frame (4 pixels each) switches the color on or off behind that part of the picture. The right half mirrors the left.
- The canvas previews the result in the frame's empty pixels.
- Clearing a graphic's colors resets the picture background to the page color.

Frames can differ in picture background, so it changes as the animation advances. Block settings last until the next frame starts.

### Ball behind the picture (48x2 graphics)

<a id="ball"></a>The ball can add another color behind a 48x2 graphic. Click the **Ball mode** button on the card and paint the cells where the ball shows: each row can have the ball on or off, where you paint it, with a ball color for the row (a color per two rows on graphics with row colors). Out of Ball mode the canvas shows the ball as the kernel draws it. The Eraser makes a ball line shorter, and the marquee and Move take the ball cells and their colors along, as do Copy, Cut, Paste and Delete of a selection (Ctrl+C, X, V, Delete), Flip, and the frame Copy, Paste and Add frame buttons.

### Two colors, left and right (DPC+)

<a id="two-tone"></a>A 48x2 graphic with **Two colors, left and right (DPC+)** ticked has a second color strip: the left 24 pixels of each row take the left color and the right 24 the right color, drawn the way the AtariAge logo is. Only its first frame is used (no animation, scrolling, window height, ball or picture background). On the other kernels the graphic is drawn as usual.

## Player sprites

A "Player sprites" card draws up to 2 hardware sprites. Pick **Player 0 animation** and/or **Player 1 animation** from your Sprite animations.

The card has two settings for both players, at the top:

- **Window height** — the height of the card's draw region, in scanlines.
- **Scanlines per pixel row** — 1 (sharper, half-height pixels) or 2 (roughly square pixels).

Each player also has:

- **Start X** and **Start Y** — where the sprite starts. Start Y counts from the top of the card's window. Leave a field empty to keep the sprite's current position.
- **Width** — 1x, 2x or 4x (the TIA can only stretch a sprite to these).
- **Fallback color** — used only when the chosen animation doesn't have per-row sprite colors turned on (Options tab).
- **Mirrored** — draws the player flipped left to right.

An animation with several frames plays by itself using each frame's duration. Move the sprites with the **Player 0/1 set X/Y** blocks, and change frames with **Set title screen player sprite frame to**.

## Score

A "Score" card draws the game's 6-digit score in the font chosen on the Score tab, colored by the **Score set color to** block. Nothing is set on the card; "Show remaining CPU cycles as the score" has no effect here. The **Set** and **Fade title screen graphic color** blocks change its color on the title screen; the game's score color comes back after it.

## Game select

A "Game select" card shows "GAME" and the game number, for a game with several variations. The card has:

- **Font** — the Title Screen Kernel's font (5 rows) or a Score tab font (8 rows).
- **Number of games** — 1 to 99; the Change game number block goes round at it.
- **Color** — the Color swatch beside the fields. The Set and Fade title screen graphic color blocks change it too.

The game number starts at 1. Change it with the Game select blocks (for example on a joystick move or the Select switch) and read it with **Game number** once the game starts. Standard and DPC+ kernels; on PXE the blocks work but the card is not drawn.

## Scrolling

Give a graphic a "Window height" smaller than a frame, and only that many rows of the current frame are drawn. **Set title screen scroll position of [graphic] to [n]** moves the window (0 = top).

**Scroll title screen graphic [name] [Up/Down] by [n]** moves the window by n rows. With **stop at edge** checked (default) it stops at the top or bottom edge of the current frame. **When title screen scroll of [name] reaches the Top/Bottom** runs once at that edge.

Scrolling works together with animation: the card keeps cycling its frames while the window slides within the current frame.

## Using title screens from your blocks

On the Actions tab, the **Title** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_draw.png?v=2" width="361" alt="Draw title screen VCSGM Logo">

**Draw title screen** — draws the chosen [Title](Title) tab page. Call every frame it should show; it takes over the whole frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_frame_set.png?v=2" width="935" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:6) to frame 0 hold it false then loop">

**Set title screen graphic [graphic] to frame [n] hold it [ ] then [loop / play once]** — shows one frame of a graphic.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_color_set.png?v=2" width="755" alt="Set title screen graphic Bricks Logo → 48x1 (ID:4) color to ( Color )">

**Set title screen graphic [graphic] color to [n]** — sets the graphic's color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_box_set.png?v=2" width="846" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:3) picture background to behind the picture">

**Set title screen graphic [graphic] picture background to [...]** — sets the background behind a graphic.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_box_color_set.png?v=2" width="878" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:3) picture background color to ( Color )">

**...picture background color to [n]** — sets the color of that background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_bg_set.png?v=1" width="542" alt="Set title screen background color to ( Color )">

**Set title screen background color to [n]** — sets the screen background color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_bg_reset.png?v=1" width="369" alt="Reset title screen background color">

**Reset title screen background color** — puts the background color back.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_end.png?v=1" width="202" alt="End title screen">

**End title screen** — ends the title screen (see [Title](Title#using-title-screens-from-your-blocks)).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_start.png?v=1" width="220" alt="Start title screen">

**Start title screen** — starts the title screen over.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_while_showing.png?v=1" width="317" alt="While title screen is showing">

<a id="while-title-screen-is-showing"></a>**While title screen is showing** — runs the blocks inside every frame while the title screen is drawn. In Title screen start, after Start title screen, the blocks after it wait until End title screen. Draw title screen, When animation finishes and End title screen work inside it.

---

### Animation

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_animate.png?v=2" width="857" alt="Animate title screen graphic VCSGM Logo → 48x2 (ID:6) forward then loop">

**Animate title screen graphic [graphic] [forward / in reverse] then [loop / play once]** — plays a graphic's frames.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_animation_finished.png?v=2" width="793" alt="When title screen graphic VCSGM Logo → 48x2 (ID:6) animation finishes ?">

**When title screen graphic [graphic] animation finishes** — runs once when a play once animation ends.

---

### Behaviors

---

#### Fade

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_color_fade.png?v=2" width="995" alt="Fade title screen graphic VCSGM Logo → 48x2 (ID:3) color to ( Color ) over 60 frames">

**Fade title screen graphic [graphic] color to [color] over [n] frames** — fades a graphic's color.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_window_set.png?v=1" width="830" alt="Set title screen graphic window height to rows">

**Set title screen graphic [graphic] window height to [n] rows** — sets how many rows a scrolling graphic shows at once, from 1 to its frame height.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_set.png?v=1" width="750" alt="Set title screen scroll position of No scrolling graphics configured to 0">

**Set title screen scroll position of [graphic] to [n]** — scrolls a Title graphic with scrolling enabled. 0 is the top; animation keeps playing by itself.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_by.png?v=1" width="865" alt="Scroll title screen graphic No scrolling graphics configured Up by 1 stop at edge true">

**Scroll title screen graphic [graphic] [Up/Down] by [n]** — scrolls a scrolling graphic up or down by n rows; with stop at edge on, it halts at the window edge.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_edge_reached.png?v=1" width="767" alt="When title screen scroll of No scrolling graphics configured reaches the Top ?">

**When title screen scroll of [graphic] reaches the [Top/Bottom]** — runs once when a stop-at-edge scroll lands on the top or bottom edge.

---

### Game select

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/gamenumber_set.png?v=1" width="265" alt="Set game number to 1">

**Set game number to [n]** — sets the game number the Game select card shows.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/gamenumber_change.png?v=1" width="291" alt="Change game number by 1">

**Change game number by [n]** — adds to the game number; past the number of games it goes back to 1, below 1 to the number of games.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/gamenumber_get.png?v=1" width="166" alt="Game number">

**Game number** — the game number (1 at the start). The game can read it after the title screen.

---

### Sprites

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_player_frame_set.png?v=1" width="593" alt="Set title screen player 0 sprite frame to 0 then loop">

**Set title screen player [0/1] sprite frame to [n] then [loop / play once]** — sets which frame of a Player sprites card shows; position it with the Player X/Y blocks.
