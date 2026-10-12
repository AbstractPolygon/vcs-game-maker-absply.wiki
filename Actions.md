The Actions tab is where you build your game's logic with <a href="https://developers.google.com/blockly" target="_blank" rel="noopener">Blockly</a> blocks, organized into categories down the left side (the "toolbox").

<img alt="Desktop 2026-10-03 5-07-51 PM-164" src="https://github.com/user-attachments/assets/0f9e535b-a593-4358-a92f-95cc83e69951" />

## Search

- **Search** (the first category in the toolbox) — a search field for the block library. Type part of a block's name and the matching blocks appear in the flyout, ready to drag onto the workspace. **Ctrl+B** jumps straight to it.
- **Copy and paste** — **Ctrl+C** / **Ctrl+X** / **Ctrl+V** (**Cmd** on Mac) copy, cut and paste the selected blocks. They also go on the system clipboard, so blocks copied in one browser window can be pasted into another, even when the two windows don't share storage (a different browser or profile, or the desktop app next to the web app). Pasting uses the browser's paste event, so you are never asked for clipboard permission.
- **Search the workspace** — **Ctrl+F** (**Cmd+F** on Mac) opens a search box that finds and highlights blocks already placed on your workspace. **Escape** or the close button closes it.

## Logic

- **if / if-else** — standard conditional branching.
- **[compare]** — compares two numbers (`=`, `≠`, `<`, `≤`, `>`, `≥`).
- **and / or** — combines two true/false values.
- **not** — inverts a true/false value.
- **true** / **false** — literal boolean values.

## Loops

- **repeat [n] times** — runs the connected blocks a fixed number of times.
- **repeat while / repeat until** — runs the connected blocks while (or until) a condition holds.
- **wait [n] frames** — pauses for the given number of video frames (about 60 per second) before continuing.

## Math

- **[number]** — a literal number. Accepts decimal, hex (`$1F` or `0x1F`), or binary (`%1010` or `0b1010`).
- **[a] [+ − × ÷ ^ & | ⊕ %] [b]** — arithmetic and bitwise operators: add, subtract, multiply, divide, power, AND, OR, XOR, modulo. Both slots start as number fields set to 0.
- **Set [variable] to Absolute value of [n]** — sets a variable to the always-positive value of a number.

## Variables

Standard Blockly variable blocks (get/set/change) for your named variables, created via the "Create variable" button in this category. Variable count is limited by available RAM - see the Options tab.

With the DPC+ kernel, the Math category also has **Push [variable]**, **Pull [variable]** and **Stack position [n]** blocks for its 256-byte variable stack.

## Sprites

Player 0/1, Missile 0/1, and the Ball each get a getter, setter, and "change by" block for their properties. Player 0/1 and Missile 0/1 are single combined block types with a dropdown to pick which one, recoloring to match (red for 0, blue for 1). The Ball keeps its own block type.

- **Player 0/1 [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property. The getter block also reads **Visibility** (true while the player is shown), which you can compare with false in a logic block.
- **Player 0/1 Height** — current frame's pixel height. Read-only.
- **Player 0/1 set Visibility to [n]** — shows or hides the player. Write-only.
- **Player 0/1 Frame** — current animation frame. Read-only.
- **Player 0/1 Width/quantity** — the width/quantity code the **Player set width/quantity** block last set, as a number from 0 to 7: 0 one copy, 1 two close copies, 2 two medium copies, 3 three close copies, 4 two wide copies, 5 double-size, 6 three medium copies, 7 quad-size. Read-only (a choice of the Player getter block, along with X, Y, Height, Color, Animation, Horizontal flip and Frame).
- **Players 2 to 9 (DPC+ only)** — with the DPC+ kernel the Player dropdown also lists Players 2 to 9, which have X, Y, Height, Width/quantity, Horizontal flip, Frame, Animation, Visibility and Color, play animations, and can be used in Fire, Seek, Inertia, Bounce, Collided and Undo last move. A Player 2 to 9 starts on screen at a spot spread across the screen and has a fixed starting color; its color can only be set to a fixed color. Collision with Players 2 to 9 compares bounding boxes after the hardware says a virtual sprite was touched, so it is approximate; against the playfield it reports whether any of the virtual sprites touched it.
- **Missile 0/1 / Ball [X / Y / Height]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property.
- **Missile 0/1 set Width to [n]** — sets width (1/2/4/8 px) from a plugged-in value.
- **Ball set Width to [n]** — sets the ball's width.

**Player 0/1-only blocks:**

- **Animation [name]** — looks up an animation by name for "...Animation set to." It takes the color of the player block it is plugged into.
- **Player 0/1 animation [Play/Pause]** — pauses or resumes animation playback.
- **Player 0/1 set width/quantity to [option]** — sets NUSIZ: 1/2/3 copies, double, or quad size.
- **Player 0/1 display ROM noise, offset [n] height [n] rows** — shows raw ROM bytes as the graphic (Yars' Revenge "neutral zone" effect).
- **Player 0/1 stop ROM noise** — undoes ROM noise.
- **Player 0/1 rainbow colors, offset [n]** — gives the player a different color per row.
- **Player 0/1 stop rainbow colors** — stops rainbow colors.
- **Fade Player 0/1 color to [color] over [n] frames** — fades the player's live color to a target.
- **When Player 0/1 color has finished fading** — runs once when a fade completes.
- **Is Player 0/1 color fade active?** — true while a fade is in progress.

**Missile-only:**

- **Missile 0/1 set width to [1/2/4/8] pixels** — sets width from a fixed dropdown.

**Missile 0/1 and Ball:**

- **Fire [Missile 0 / Missile 1 / Ball] from X [x] Y [y] at angle [angle] default [dir] speed [n]** — launches the object and moves it automatically until off-screen. One block covers all three objects through its dropdown (the block turns orange for the Ball).

  **Speed** is a number input, in pixels per frame from 0 to 7: plug in a number block, a variable or any expression. 0 stands still, and anything above 7 is held at 7. A new block comes with a 1 already plugged in. **Throttle movement** (with "every X frames") paces the movement to that rate.

  The **angle** runs clockwise from Up. Plug in a number, a variable, or a "Joystick direction" block; a value outside the valid range (such as 255 from a centered joystick) uses the **default** direction instead. Ticking **16 directions** doubles the angle resolution (it also affects **Accelerate**'s direction in the same way). Angles you already picked are converted when you tick or untick it.

  **8 directions** (the default):

  ![The eight directions, numbered 0 to 7 clockwise from Up](images/angles-8-directions.png)

  | Angle | Direction |
  |---|---|
  | 0 | Up |
  | 1 | Up-Right |
  | 2 | Right |
  | 3 | Down-Right |
  | 4 | Down |
  | 5 | Down-Left |
  | 6 | Left |
  | 7 | Up-Left |

  **16 directions:** the even angles are the eight directions above (doubled), and each odd angle sits halfway between its neighbors, moving at the block's speed along its main direction and at half that speed along the other (at speed 1 that is one pixel every other frame):

  ![The sixteen directions, numbered 0 to 15 clockwise from Up; the bold numbers are the eight main directions](images/angles-16-directions.png)

  | Angle | Direction |
  |---|---|
  | 0 | Up |
  | 1 | Up (leaning right) |
  | 2 | Up-Right |
  | 3 | Right (leaning up) |
  | 4 | Right |
  | 5 | Right (leaning down) |
  | 6 | Down-Right |
  | 7 | Down (leaning right) |
  | 8 | Down |
  | 9 | Down (leaning left) |
  | 10 | Down-Left |
  | 11 | Left (leaning down) |
  | 12 | Left |
  | 13 | Left (leaning up) |
  | 14 | Up-Left |
  | 15 | Up (leaning left) |

  **Check playfield while moving** (checkbox on the Fire block): a fast missile can jump over a thin playfield pixel between one frame and the next and never touch it, so no collision is detected. With the box ticked the object moves one pixel at a time, checks the playfield after each pixel, and stops on the first lit pixel it reaches. It then overlaps that pixel, so your usual **Collided [object] and Playfield** check fires as normal. It costs a little extra time every frame while the object is moving, so leave it off for slow shots.

- **Fire angle of [Missile 0 / Missile 1 / Ball]** — the direction an object that a Fire block launched is travelling in (the same numbers as the Fire block's angle). It changes when **Bounce** turns the object around.
- **Stop fired [object]** — stops a missile or ball that a Fire block launched, leaving it exactly where it is. Its height and visibility aren't touched (use **Missile set Height** to hide it), and a later Fire block launches it again. Does nothing to a player, or to an object no Fire block ever launched.
- **Set fired [Missile 0 / Missile 1 / Ball] speed to [n]** — changes the speed, in pixels per frame, of an object a Fire block launched, while it is moving. The Fire block sets the speed it starts at; this changes it afterward, from the next frame, and the direction stays the same. The speed is held to 0-7. 0 holds the object still without cancelling the Fire, so setting the speed back above 0 moves it again (use **Stop fired** to cancel it). Does nothing to an object no Fire block launched. An object whose Fire blocks all use the same plain number for the speed normally doesn't keep a speed variable; using this block gives it one.

**Inertia (Player 0/1, Missile 0/1, Ball):**

Velocity-based movement, independent of Fire - an object can use either or both (Bounce reflects whichever is active).

- **Accelerate [object] toward direction [dir] by [rate], max speed [n]** — accelerates the object toward a direction each frame, up to max speed, until "Stop accelerating" runs. Re-running updates in place without resetting velocity.
- **Stop accelerating [object]** — stops accelerating; existing velocity keeps moving the object unless Decelerate is also on.
- **Decelerate [object] by [rate]: [Start/Stop]** — Start applies friction toward 0 each frame (clamped, never overshoots) until Stop. Works alongside Accelerate.

**Shared across all five:**

- **Bounce [object] [ ] off screen edges [ ] set angle manually [n]** — reflects the object off whatever it just collided with. Call it every frame the collision persists, not just once.

  Straight up, down, left or right movement flips just that direction. At an angle, the block looks at the playfield pixels beside and above or below the object to tell a vertical wall, a horizontal wall and a corner apart. It works for all 8 and 16 directions. If the object is still stuck a few frames later it turns back around instead. All of this needs one variable per object.

  **Off screen edges**: no collision is needed. Put the block where it runs every frame (for example a Gameplay update event) and the object bounces the moment it goes past the left, right, top or bottom edge of the screen, and a fired missile or ball keeps moving instead of stopping off-screen. The bottom edge follows the playfield height.

  **Set angle manually**: tick it to show a number input (0-7, or 0-15 when the Fire block uses 16 directions, clockwise from Up). A fired missile or ball then leaves the surface at that angle instead of the automatic reflection. It applies to collision bounces only, not to "off screen edges". Untick it and the reflection is automatic again.
- **Seek [Player 0/1 / Missile 0/1 / Ball] to X [x] Y [y] at speed [n]** — moves the object toward a target at up to "speed" px/frame per axis, stopping on arrival. "Throttle movement" (with "every X frames") paces the movement to that rate.
- **[object] arrived at its seek target** — true from arrival until a new Seek target is given.

## Input

- **Joystick 0/1 [Up/Up-Right/Right/Down-Right/Down/Down-Left/Left/Up-Left/Fire/Difficulty A/Difficulty B]** — reads a joystick direction, the fire button, or a difficulty switch. A diagonal is true while both of its directions are pushed. (A diagonal inside a **not** block doesn't build, because batari Basic doesn't accept `!(a && b)`; compare the 8-way direction block below to a number instead.)
- **Joystick 0/1 direction (8-way)** — the current 8-way direction (0=Up, clockwise), or 255 if centered/contradictory.
- **Keypad 0/1 key [1-9,*,0,#] is pressed** — whether a specific key is currently held.
- **Any key is pressed on Keypad 0/1** — whether any key is currently held.
- **Key ID pressed on Keypad 0/1** — the ID of whichever key is held (1-9, then *=10, 0=11, #=12), or 0 if none.
- **Collided [object] and [object]** — checks whether two objects collided (Player 0/1, Missile 0/1, Ball, Playfield).
- **Undo last move for [Player 0/1] if it collided with Playfield** — reverts the player's position if it collided with the playfield last frame. Place before whatever moves the player.
- **Switch [Reset/Select/Color/Black-White]** — reads a console switch. A "was just switched on" mode is true for one frame each time a switch is turned on, so the blocks under it run once per press instead of every frame the switch is held.
- **Color [swatch]** — picks a color from the NTSC palette.
- **Distance X/Y between [object] and [object]** — the always-positive X or Y distance between two objects.
- **Distance X/Y between [object] and [n]** — same, against an arbitrary X or Y value instead of a second object.
- **Random 1..255** — a random number between 1 and 255.
- **Random [range]** — a random number within a preset range.
- **Set random seed to [n]** — reseeds the random generator (clamped 0-255), so runs don't repeat the same sequence.
- **bit [0-7] of [variable]** — checks whether a single bit of a variable is set.
- **set bit [0-7] of [variable] to [value]** — sets a single bit of a variable.
- **[built-in variable]** — reads a built-in batari Basic variable directly: player0size, player1size, player0frame, player1frame, framecounter, CTRLPF, NUSIZ0, NUSIZ1, SWCHA, or SWCHB.

## Title
- **Draw title screen** — draws the chosen [Title](Title) tab page. Call every frame it should show; it takes over the whole frame.
- **Set title screen scroll position of [graphic] to [n]** — scrolls a Title graphic with scrolling enabled. 0 is the top; animation keeps playing on its own.
- **Set title screen player [0/1] sprite frame to [n] then [loop / play once]** — changes which frame of a "Player sprites" card is showing; an animation with several frames plays by itself. Position with the normal Player X/Y blocks.
- **Animate title screen graphic [graphic] [forward / in reverse] then [loop / play once]**, **When title screen graphic [graphic] animation finishes**, **Set title screen graphic [graphic] to frame [n] hold it [ ] then [loop / play once]**, **Set title screen graphic [graphic] color to [n]**, **Set title screen graphic [graphic] picture background to [...]**, **...picture background color to [n]**, **Set title screen background color to [n]**, **Reset title screen background color**, **Fade title screen graphic [graphic] color to [color] over [n] frames** and **End title screen** — see [Title](Title#using-title-screens-from-your-blocks).

## Background

- **Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.
- **Background [name]** — looks up a background by name and reports its number, for "Background set to."
- **Background set to [selection]** — updates the currently displayed background.
- **Background [name]** (statement form) — sets the displayed background directly, without a separate select+set pair.
- **Background set [Background/Playfield] color to [color]** — sets the background or playfield color.
- **Get [Background/Playfield] color** — reads the current background or playfield color.
- **Fade [Background/Playfield] color to [color] over [n] frames** — fades that color toward a target over roughly that many frames. Trigger once; keeps running until it arrives.
- **When [Background/Playfield] color has finished fading** — runs once when a matching fade reaches its target.
- **Is [Background/Playfield] color fade active?** — true while a fade is in progress.
- **Background get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).
- **Background area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle between the two corners is off, for example to see whether all the bricks in a block have been cleared. X is the column (0-31) and Y the row, the same numbers as **Background get pixel**. The corners can be given in either order, and any part of the rectangle outside the playfield is ignored. It reads the pixels one by one (and stops at the first lit one), so a big area takes a while: use it now and then, such as when a brick is cleared, not on every frame. It uses one variable and can't be used inside a custom function.
- **Background [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.
- **Background [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.
- **Background [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line at any angle between two points.
- **Background playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).
- **Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate.
- **Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.
- **Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — works out exactly which playfield pixel a sprite just hit. Put it right after a "Collided [object] and Playfield" check, then read the result with **Playfield collision column** (0-31) and **Playfield collision row**.

  The direction is the way the sprite is travelling: 0-7 clockwise from Up (0 Up, 1 Up-Right, 2 Right, 3 Down-Right, 4 Down, 5 Down-Left, 6 Left, 7 Up-Left), the same numbers as the Fire block's angle and the joystick direction. When the direction is a **Fire angle** block for a Fire block set to 16 directions, it reads the full 0-15 range. 255 (or any other value) means no direction.

  A sprite's position doesn't always land exactly on a pixel, and a missile or ball can be wider than one pixel and taller than one row unit. So the block tries these cells in order and keeps the first lit one: the cells the sprite touches, the cells directly above or below it, the cells beside it in the direction it is moving, and last the diagonal one. A pixel directly above, beside or a little below a sprite moving at an angle is found without needing anything else lit around it.

  If the direction is a Fire angle and **Bounce** has just turned the object around, the block uses the direction from before the bounce, so the pixel that was hit is still found. Combine it with **Background [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall (see the Shoot the Wall example on the Project tab). Projects made before this version may contain an older "moving right / moving down" version of the block; it still works, but takes two true/false inputs instead of one direction, and the new block replaces it in the toolbox.
- **Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.
- **Background clear all pixels** — turns off every playfield pixel at once.
- **Background rainbow colors, offset [n]** — gives every playfield row a different color, reading raw ROM bytes the same way the player rainbow colors block does. Leave the offset unplugged (or plug in the frame counter) for an automatically shimmering pattern, or plug in a number or variable to hold or scroll the pattern yourself. It needs **Playfield row colors** turned on in Options; without it the block does nothing.
- **Background scroll colors [direction]** — scrolls only the playfield row colors and leaves the pixels where they are, with the same Up/Down/Up (2x)/Down (2x) directions and **stop at top/bottom edge** option as Background scroll. It needs per-row playfield colors turned on. With DPC+ the colors move a scanline at a time; the standard kernel moves them a whole playfield row at a time, since each playfield row has one color.
- **Stop background rainbow colors** — stops it and puts the playfield rows back to the row colors of the background that is loaded (the colors set for it on the Background tab). The playfield pixels are left alone.
- **Background scroll [direction]** — scrolls the background left, right, up, down, or up/down by 2 pixels. Down moves the background down and Up moves it up, whatever its height. Up/down can scroll through a background taller than the screen (set its height on the Background tab); "stop at top/bottom edge" stops on the first/last row, otherwise it wraps around. "scroll playfield colors" moves each row's color with its pixels (see the [Background page](Background)).
- **Set background scroll to row [n]** — starts or jumps the scroll at row n of a background taller than the screen (0 = top, clamped to the last scrollable row).
- **When background scroll reaches the [Top/Bottom]** — runs its blocks once each time Up/Down scrolling lands on the top or bottom row.
- **Draw screen** — batari Basic's "drawscreen."

## Score

- **Score** / **Score set to [n]** / **Score change by [n]** — reads, sets, or adds to the six-digit score.
- **Score color** / **Score set color to [color]** / **Score change color by [n]** — reads, sets, or changes the score's color.
- **Fade Score color to [color] over [n] frames** — fades the score's color toward a target over roughly that many frames.
- **When Score color has finished fading** — runs once when a matching fade reaches its target.
- **Score set background color to [color]** — sets the score row's background color (Text Minikernel only).
- **Score digit [1-6]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes a single digit (0-9), left to right. No wrap/carry.
- **Score Bar [1/2]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes a playfield score bar's binary pattern (`%00000000`-`%11111111`).
- **Score Bar [1/2] set health to [0-8]** — fills a bar with a solid block of the given width.
- **Score Bar [1/2] set lives to [0-4]** — fills a bar with evenly spaced dots.
- **Score Bar [1/2] change health by [n]** — grows/shrinks a health-style bar.
- **Score Bar [1/2] change lives by [n]** — adds/removes dots from a lives-style bar.

## Data

- **Data table [name] at index [n]** — reads a value from a read-only Data tab table.
- **Data table ID [n] at index [n]** — same lookup, table chosen by ID instead of name.
- **Data table [name] bit [0-7] at index [n]** — checks a single packed bit of a table value.
- **Data table ID [n] bit [0-7] at index [n]** — same bit check, table chosen by ID.
- **Size of data table [name]** / **Size of data table ID [n]** — how many values the table holds.

## Text

- **Show text [name]** — displays a Text tab message in place of the score, auto-scrolling if it's too long.
- **Show text ID [n]** — same, but the message is chosen by its position on the Text tab (1 = first) so it can be picked at runtime from a variable.
- **Show text [free-typed text]** — same, typed directly instead of picked from the Text tab.
- **Show text row [1/2] [name]** / **...ID [n]** / **...[free-typed text]** — writes only one row (the other stays blank); only the message's first line is used, no word-wrap or scrolling.
- **Clear text** — clears the currently displayed message.
- **Scroll text [name]** / **...ID [n]** / **...[free-typed text]** — like "Show," but adds "every [n] frames"/"wait [n] at limits" fields to tune scroll speed/pause. Ignored if the message already fits.
- **Text scroll [Start/Pause/Unpause/Stop/Restart]** — Start/Unpause resume from where it is; Pause freezes it in place; Stop resets to the start and freezes there; Restart resets but keeps scrolling.
- **Is text scroll at [Left/Right]?** — true while paused at that end (always true for Left on a message that never needed to scroll).
- **Scroll text lines up/down [1 line/2 lines]** — reveals an earlier/later line of a message with more than 2 lines; never scrolls past the first/last line.
- **End of text?** — true whenever the "end of message" icon would be showing.
- **Text scroll cursor [show/hide]** — shows/hides the scroll cursor at runtime (only if the Text tab's "Show a scroll cursor" switch is on).
- **Text set [row 1/row 2/both] color to [color]** — sets message color; Row 2 only matters for a wrapped second line and falls back to Row 1 until set.
- **Text set scroll cursor color to [color]** / **Text set end icon color to [color]** — sets those indicator colors.
- **Fade Text color to [color] over [n] frames** — fades the message color toward a target. Trigger once; keeps running every frame until it arrives.
- **When Text color has finished fading** — runs once when a matching fade reaches its target; does nothing if no fade ever runs.

## Sound

- **Play sound effect [name] on [channel]** — plays a Sound tab preset on channel 0 or 1.
- **Play sound [type] with frequency [n], volume [n] and duration [n] on [channel]** — plays a one-off sound directly, no Sound tab entry needed.

## Music

- **Play song [name]** — starts/restarts a Music tab song. Plays once and stops if Loop is off.
- **Play song [id]** — same, song chosen by a runtime ID.
- **Song [name] is playing** — true while that song is the current one (including paused).
- **Song ID [n] is playing** — same check, song chosen by a runtime ID.
- **Stop music** — stops playback immediately; a later "Play song" restarts from the beginning.
- **Pause music** — freezes playback in place until "Unpause music."
- **Unpause music** — resumes playback frozen by "Pause music."
- **When song has stopped playing** — runs once when a non-looping song ends naturally.
- **When song has stopped playing [name]** / **...[id]** — same, only for the specified song.
- **When a sequence chip has finished playing** — runs once whenever any Sequence chip finishes its repeat count.
- **When sequence chip ID [n] has finished playing** — same, for a specific chip position in a named song.
- **When sequence chip ID [n] has finished playing (current song)** — same, for whichever song is currently playing.
- **When a note is played by instrument [name]** — runs whenever any channel starts a note with this instrument.
- **When a note is played by instrument ID [n]** — same, instrument chosen by ID.

## Event

- **On [System start / Title screen start / Title screen update / Gameplay start / Gameplay update / Gameover start / Gameover update]** — runs the connected blocks when the given event happens.
- **Change state to [Title screen / Gameplay / Gameover]** — changes the game's current state.
- **On even frames** / **On odd frames** — runs different blocks depending on the current frame's parity.
- **Every [n] frames, plus [n]** — runs the connected blocks on a power-of-2 interval, with an optional offset.
- **Run once** — runs the connected blocks only the first time reached; skipped every time after.
- **Define subroutine** / **Call subroutine** — defines and calls a reusable, parameterless block of code.
- **Define function** / **function parameter** / **return [value]** / **call function (statement)** / **call function (value)** — defines and calls a reusable block that accepts arguments and can return a value.
- **[Comment text]** — inserts a comment into the generated code; no effect on the game.
- **[Comment text]** (wrapper) — groups connected blocks under a comment label; everything inside still runs normally.

## Examples

Pre-built drag-in example blocks meant as starting points to learn from or build on.
