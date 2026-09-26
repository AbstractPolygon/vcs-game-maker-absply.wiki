The Actions tab is where you build your game's logic with [Blockly](https://developers.google.com/blockly) blocks, organized into categories down the left side (the "toolbox"). This page describes every block, grouped the same way.

<img alt="Desktop 2026-08-28 12-16-40 AM-615" src="images/80afb750-f2e9-4576-8de0-bd0b687e4c20.png" />

## Logic
<img alt="Desktop 2026-08-28 12-15-57 AM-76" src="images/3e6f4cd6-85b0-4ccb-a984-d7184e12e70f.png" />

- **if / if-else** — standard conditional branching.
- **[compare]** — compares two numbers (`=`, `≠`, `<`, `≤`, `>`, `≥`).
- **and / or** — combines two true/false values.
- **not** — inverts a true/false value.
- **true** / **false** — literal boolean values.

## Loops
<img alt="Desktop 2026-08-28 12-16-04 AM-968" src="images/4b159c56-9eca-4e02-9f62-12ac6039e354.png" />

- **repeat [n] times** — runs the connected blocks a fixed number of times.
- **repeat while / repeat until** — runs the connected blocks while (or until) a condition holds.
- **wait [n] frames** — pauses for the given number of video frames (NTSC runs at about 60 frames per second) before continuing.

## Math
<img alt="Desktop 2026-08-28 12-16-09 AM-62" src="images/94e9b650-0edb-42b8-8b36-c0e8e0bf4df0.png" />

- **[number]** — a literal number. Accepts decimal, hex (`$1F` or `0x1F`), or binary (`%1010` or `0b1010`).
- **[a] [+ − × ÷ ^ & | ⊕ %] [b]** — arithmetic and bitwise operators: add, subtract, multiply, divide, power, AND, OR, XOR, and modulo (remainder).
- **Set [variable] to Absolute value of [n]** — sets a variable to the always-positive value of a number.

## Variables

Standard Blockly variable blocks (get/set/change) for your named variables, created via the "Create variable" button in this category. Variable count is limited by the compiled ROM's available RAM - see the Options tab.

## Sprites
<img alt="Desktop 2026-08-28 12-16-14 AM-271" src="images/2fab7ea5-8f51-456d-acf0-cbab2a0faee5.png" />

Player 0/1, Missile 0/1, and the Ball each get a getter, setter, and "change by" block for their properties. Player 0/1 and Missile 0/1 blocks are single combined block types now - a "Player" or "Missile" dropdown on the block itself picks which one, rather than dragging out a separate Player 0 vs. Player 1 (or Missile 0 vs. Missile 1) block. The block recolors to match whichever one is picked (red for Player 0/Missile 0, blue for Player 1/Missile 1, the same colors each used to have as separate blocks) so it's still easy to tell at a glance. The Ball has no twin to combine with, so it keeps its own block type as before. Every block below also has a separate dropdown for which property to read/set (X/Y/Color/etc.):

- **Player 0/1 [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes the player's X/Y position, its live color, its current animation (by number - matches the animation's position in the shared pool on the Sprites tab), or its horizontal flip state.
- **Player 0/1 Height** — reads the pixel height of whichever frame is currently showing. Read-only, always up to date automatically as the animation advances.
- **Player 0/1 set Visibility to [n]** — shows or hides the player. Write-only - there's no matching getter.
- **Player 0/1 Frame** — reads which frame of the current animation is showing right now. Read-only.
- **Missile 0/1 / Ball [X / Y / Height]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes the missile/ball's X/Y position or height.
- **Missile 0/1 set Width to [n]** — sets the missile's width to 1, 2, 4, or 8 pixels, from a plugged-in Number block (a variable, a data table cell, a computed expression) instead of a fixed choice. Write-only - there's no matching getter. Same 1/2/4/8-pixel convention as the dedicated dropdown block below; any other value falls back to 1 pixel.
- **Ball set Width to [n]** — sets the ball's width. Write-only.

**Player 0/1-only blocks:**

- **Player 0/1 Animation [name]** — selects one of the shared pool's animations (defined on the Sprites tab) by name, and reports its number - plug this into the "...Animation set to" block above, or store it in a variable to switch animations at runtime. Player 0 and Player 1's dropdowns offer the same animation list, since both hardware players draw from the same shared pool.
- **Player 0/1 animation [Play/Pause]** — pauses or resumes the current animation's frame advancement.
- **Player 0/1 set width/quantity to [option]** — sets the standard batari Basic NUSIZ options: 1 copy, 2-3 copies at close/medium/wide spacing, a double-sized player, or a quad-sized player.
- **Player 0/1 display ROM noise, offset [n] height [n] rows** — makes the player display raw ROM bytes as its graphic instead of a drawn frame (the classic Yars' Revenge "neutral zone" effect), always reading from bank 1. Leave offset unplugged for an automatically shimmering pattern (it defaults to the frame counter). Keeps overriding the graphic every frame, even over a normal animation set afterward, until "stop ROM noise" is used - it does not affect width/quantity.
- **Player 0/1 stop ROM noise** — switches the player back to showing its normal animation frames, undoing the block above.
- **Player 0/1 rainbow colors, offset [n]** — gives the player a different color on every row, reading real ROM bytes the same way ROM noise does - works with either a normal frame or ROM noise as the graphic. Leave offset unplugged for an automatically shimmering pattern. Turns on a real batari Basic kernel feature that repurposes that player's missile (Missile 0 for Player 0, Missile 1 for Player 1) hardware circuitry, so that missile can no longer be used as a sprite anywhere in the project while this is active - and for Player 0 specifically, paddle input becomes unavailable too.
- **Player 0/1 stop rainbow colors** — stops the override from continuing every frame. With the Options tab's "Enable per-row sprite colors" setting on, the player goes back to each animation frame's declared colors (or the default color if none set); without it, the color just stays wherever rainbow colors last left it, since batari Basic has no way to fully return to a flat color once this kernel feature is active.
- **Fade Player 0/1 color to [color] over [n] frames** — starts fading that player's live color toward the given color over roughly that many frames - same hue as the target, brightness automatically climbing or dropping from wherever it currently is. Only needs to be triggered once - the fade keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, until it reaches the target and stops. Also fades that player's paired missile (Missile 0 for Player 0, Missile 1 for Player 1) for free, since a missile always shares its player's color register on real Atari 2600 hardware. Recolors to match whichever player is picked, same as the other Player blocks above.
- **When Player 0/1 color has finished fading** — runs the connected blocks once, the moment a matching "Fade" block (same Player 0/1 choice) reaches its target color. Does nothing if no matching fade ever runs anywhere in the project.
- **Is Player 0/1 color fade active?** — true while that player's color is in the middle of a "Fade" - from the moment the fade block triggers it until it reaches its target color, false the rest of the time.

**Missile-only:**

- **Missile 0/1 set width to [1/2/4/8] pixels** — sets the missile's width from a fixed dropdown choice. See also the plugged-Number-block version of this same setting in the shared list above, for a runtime-computed width.

**Missile 0/1 and Ball:**

- **Fire Missile 0/1 / Ball from X [x] Y [y] at angle [angle] default [dir] speed [n]** — launches the object from a starting position (e.g. a paired player's X/Y, for a traditional "fire from the player" missile), moving it automatically (a few pixels every frame) until it goes off-screen, where it simply stops - the object's Height/visibility is never touched by this block, so it never changes size or disappears automatically. Angle is 0-7 (0=Up, clockwise to 7=Up-Left), or 0-15 on the same clockwise-from-Up scale if "16 directions" below is checked - plug in a "Joystick direction (8-way)" block to fire toward wherever the joystick is pushed, a plain number for a fixed direction, or a variable. 255 (or anything outside the valid range) means "no clear direction," which falls back to the chosen default direction instead - "default" offers all 16 directions once "16 directions" is checked (just the original 8 otherwise), and an already-picked default is translated onto the new scale automatically when the checkbox is toggled. Every run (re)launches the object immediately, even if a previous shot is still in flight - place this behind a rate limiter (e.g. "every X frames") rather than a condition that's true every frame, or it'll keep resetting the shot instead of letting it fly. The optional "throttle movement" checkbox, when checked AND this block sits directly inside an "every X frames" block, slows the in-flight movement itself down to that same rate instead of always stepping every frame. "16 directions", when checked, adds a halfway point between each of the original 8 compass directions - those extra 8 directions move at full speed on their dominant axis and half speed on the other, the same coarse approximation classic 2600 games (e.g. Combat's ricocheting shells) used instead of real trigonometry; at speed 1 the halfway directions can look identical to their neighbors, since half of 1 rounds down - use a speed of 2 or higher to see all 16 directions clearly.

**Inertia (Player 0/1, Missile 0/1, Ball):**

Velocity-based movement, independent of Fire - an object can use Fire, Inertia, or both together (Bounce below reflects whichever one is active).

- **Accelerate [object] toward direction [dir] by [rate], max speed [n]** — starts accelerating the chosen object toward the given direction - every frame from now on, its velocity moves "rate" closer to that direction's X/Y, up to "max speed" per axis, until "Stop accelerating" runs. Direction is 0-7 (or 0-15 with "16 directions" checked below), the same clockwise-from-Up scale as Fire's angle - plug in a "Joystick direction (8-way)" block for player-controlled thrust, or a plain number for a fixed direction. Running this again while already accelerating just updates the direction/rate/max speed in place, without resetting velocity. Velocity keeps moving the object every frame automatically once accelerated at all, even after "Stop accelerating" - use "Decelerate" to actually slow it back down.
- **Stop accelerating [object]** — stops accelerating the chosen object; its velocity is left exactly where it is (still moving the object every frame) unless "Decelerate" is also turned on for it.
- **Decelerate [object] by [rate]: [Start/Stop]** — Start: every frame from now on, the chosen object's velocity moves "rate" closer to 0 per axis (friction/drag), clamped at exactly 0 so it never overshoots into moving the opposite way, until Stop turns it back off. Independent of Accelerate - an object can accelerate and decelerate at the same time (net effect: whichever rate wins that frame), or decelerate alone to coast to a stop after "Stop accelerating".

**Shared across all five:**

- **Bounce [object]** — reflects the chosen object off of whatever it just collided with, guessing which kind of surface was hit the same way Combat (1977) does: the first frame it's stuck, mirrors as if a vertical wall was hit; if still stuck the next frame, tries a horizontal wall instead; if still stuck after that, gives up guessing and just reverses outright (assume a corner). Reflects Fire's fired direction (Missile/Ball only) and/or Inertia's velocity (any of the 5, see above), whichever the chosen object actually has in use - has no effect on an object using neither. Call this **every frame** the collision persists (not just once) - place it behind whatever collision or screen-edge check decides the object should bounce; it doesn't detect anything by itself, and it needs to keep being called each frame the object is still stuck to tell a continuing collision apart from a brand new one. One combined block with the same 5-way dropdown as Seek below - replaces the older, separate Missile/Ball-only Bounce blocks (old projects using those auto-migrate to this one on load).
- **Seek [Player 0/1 / Missile 0/1 / Ball] to X [x] Y [y] at speed [n]** — moves the chosen object automatically, up to "speed" pixels per axis per frame, toward the given X/Y, arriving when both axes have similar distances left and stopping exactly on arrival. Every run immediately updates the target/speed, even mid-move. The optional "throttle movement" checkbox, when checked AND this block sits directly inside an "every X frames" block, slows the movement itself to that same rate instead of always stepping every frame. One combined block with a 5-way dropdown (Player 0/1, Missile 0/1, Ball) - recolors to match whichever object is picked (each one's own individual color: red/blue for Player or Missile, orange for Ball).
- **[object] arrived at its seek target** — true from the moment a matching Seek block reaches its target X/Y, until that object is given a new Seek target. Always false if no matching Seek block ever runs. Same 5-way dropdown and recoloring as Seek above.

## Input
<img alt="Desktop 2026-08-28 12-16-17 AM-275" src="images/8ab2c058-5156-4f26-88f8-2ff8278fc111.png" />

- **Joystick 0/1 [Up/Down/Left/Right/Fire/Difficulty A/Difficulty B]** — reads a joystick direction, the fire button, or that player's difficulty switch.
- **Joystick 0/1 direction (8-way)** — the 8-way direction currently pushed (0=Up, 1=Up-Right, 2=Right, 3=Down-Right, 4=Down, 5=Down-Left, 6=Left, 7=Up-Left, clockwise from Up), or 255 if centered or pushed in a contradictory combination. Recomputed every time it's read.
- **Keypad 0/1 key [1-9,*,0,#] is pressed** — whether a specific key is currently held on that Atari Keypad/Kids Controller. Recomputed once per frame.
- **Any key is pressed on Keypad 0/1** — whether any key is currently held. Recomputed once per frame.
- **Key ID pressed on Keypad 0/1** — the ID (1-9, then *, 0, # = 10, 11, 12) of whichever key is currently held, or 0 the instant no key is held. Recomputed once per frame.
- **Collided [object] and [object]** — checks whether two objects (Player 0/1, Missile 0/1, Ball, Playfield) collided.
- **Undo last move for [Player 0/1] if it collided with Playfield** — checks last frame's collision result between the chosen player and the Playfield (using real TIA hardware collision detection) and reverts to the position from before that move if it collided. Place this before whatever block(s) actually move the player each frame - it only backs up and restores position, it does not move the player itself. Checks X and Y together (both revert if either axis collided) - it stops dead at a wall rather than sliding along it.
- **Switch [Reset/Select/Color/Black-White]** — reads a console switch.
- **Color [swatch]** — picks a color from the full NTSC palette to plug into any color input elsewhere.
- **Distance X/Y between [object] and [object]** — the X-axis or Y-axis distance between the two chosen objects (Player 0/1, Missile 0/1, Ball), always a positive number regardless of which one is further left/up. Recomputed automatically once per frame.
- **Distance X/Y between [object] and [n]** — same, but against an arbitrary X or Y position (typed in directly, or from a variable/math block) instead of a second object.
- **Random 1..255** — generates a random number between 1 and 255.
- **Random [range]** — generates a random number within one of several preset ranges (0 to 1, up to 1 to 128).
- **Set random seed to [n]** — reseeds the random number generator, so "Random" blocks stop producing the exact same sequence every time the game starts. Clamped to a real byte (0-255) regardless of what's plugged in. A good spot for this is somewhere the value naturally differs between playthroughs, e.g. how many frames the title screen has been showing when the player presses Fire.
- **bit [0-7] of [variable]** — checks if a single bit of a variable is set (1) or clear (0).
- **set bit [0-7] of [variable] to [value]** — sets a single bit of a variable. Accepts true/false or 1/0.
- **[built-in variable]** — reads the current value of a built-in batari Basic variable directly: player0size, player1size, player0frame, player1frame, framecounter (frames since power-on), CTRLPF, NUSIZ0, NUSIZ1, SWCHA, or SWCHB.

## Title
- **Draw title screen** — draws the chosen [Title](Title) tab page to the TV. Call this repeatedly (e.g. every frame of "Title screen update") for as long as you want it shown - it takes over the whole frame itself, so it should be the only thing drawing in that event.
- **Set title screen scroll position of [graphic] to [n]** — scrolls a Title tab graphic that has scrolling enabled (a "Window height" smaller than one frame's height) - 0 shows the very top/first rows, increasing it scrolls further down/through the frame. Only graphics with scrolling enabled appear in the dropdown. If the graphic has more than one animation frame, they keep playing back automatically on their own schedule while this scrolls within whichever frame is currently showing - no separate block needed to drive the animation itself.
- **Set title screen player [0/1] sprite frame to [n]** — changes which frame of a "Player sprites" card's chosen Player 0/1 animation shows (0 = the first frame). Position it with the ordinary "Player 0/1 set X/Y" blocks instead - it's the same hardware sprite, just drawn by the title screen kernel while a title screen is showing.

## Background
<img alt="Desktop 2026-08-28 12-16-20 AM-27" src="images/2dc1dc01-572f-4885-9e2c-6f75dd65dcce.png" />

- **Sprite priority [Sprites above playfield / Playfield above sprites]** — chooses whether the playfield and ball are drawn in front of, or behind, all players and missiles. Changeable at any time during the game.
- **Background [name]** — selects a background by name and reports its number, for plugging into "Background set to" below.
- **Background set to [selection]** — updates the currently displayed background.
- **Background [name]** (statement form) — sets the displayed background directly from a dropdown, without needing a separate select+set pair.
- **Background set [Background/Playfield] color to [color]** — sets the background or playfield color.
- **Get [Background/Playfield] color** — reads the current background or playfield color.
- **Fade [Background/Playfield] color to [color] over [n] frames** — starts fading that color toward the given target color over roughly that many frames - same hue as the target, brightness automatically climbing or dropping from wherever it currently is, whichever direction actually gets closer. Only needs to be triggered once - the fade keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, until it reaches the target and stops.
- **When [Background/Playfield] color has finished fading** — runs the connected blocks once, the moment a matching "Fade" block (same Background/Playfield choice) reaches its target color. Does nothing if no matching fade ever runs anywhere in the project.
- **Is [Background/Playfield] color fade active?** — true while that color is in the middle of a "Fade" - from the moment the fade block triggers it until it reaches its target color, false the rest of the time.
- **Background get pixel at X [x] and Y [y]** — reads a single playfield pixel; can only be used in an "if" statement.
- **Background [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.
- **Background [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.
- **Background [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line of any angle between two playfield points, unlike the Horizontally/Vertically line block above, which only draws straight up/down or left/right.
- **Background playfield height (rows)** — reads the playfield's vertical resolution in rows - the Superchip RAM pfres setting (Options tab) if that's turned on, otherwise the standard 11-row default.
- **Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield pixel column (0-31) or row to the matching Player/Missile/Ball X or Y coordinate.
- **Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a Player/Missile/Ball X or Y coordinate to the matching playfield pixel column (0-31) or row.
- **Background clear all pixels** — turns off every playfield pixel at once, the same as batari Basic's "pfclear".
- **Background scroll [direction]** — scrolls the background left, right, up, down, or up/down by 2 pixels at once.
- **Draw screen** — batari Basic's "drawscreen."

## Score
<img alt="Desktop 2026-08-28 12-16-23 AM-355" src="images/7c9bdcc2-33de-49e0-9ad5-b40bb22408c5.png" />

- **Score** / **Score set to [n]** / **Score change by [n]** — reads, sets, or adds to the six-digit score.
- **Score color** / **Score set color to [color]** / **Score change color by [n]** — reads, sets, or changes the score's color.
- **Fade Score color to [color] over [n] frames** — starts fading the score's color toward the given target, same hue as the target, brightness automatically climbing or dropping from wherever it currently is. Only needs to be triggered once - the fade keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, until it reaches the target and stops.
- **When Score color has finished fading** — runs the connected blocks once, the moment a matching fade reaches its target color. Does nothing if no matching fade ever runs anywhere in the project.
- **Score set background color to [color]** — updates the score row's background color. Only takes effect when the Text Minikernel is in use elsewhere in the project (e.g. a "Show text" block) - the standard score bar's background color is otherwise fixed at compile time on the Score tab.
- **Score digit [1-6]** / **Score digit [1-6] set to [n]** / **Score digit [1-6] change by [n]** — reads, sets, or changes a single score digit (0-9), counting from the left, without changing the other digits. Doesn't wrap or carry into the neighboring digit - keep the result between 0 and 9 yourself.
- **Score Bar [1/2]** / **Score Bar [1/2] set to [n]** / **Score Bar [1/2] change by [n]** — reads, sets, or changes a playfield score bar's binary pattern (style) directly (`%00000000` to `%11111111`, each 1 bit lights up a pixel of the bar). Setting or changing a bar enables the playfield score bars, colored using the score's color.
- **Score Bar [1/2] set health to [0-8]** — enables the playfield score bars, and fills a bar with a solid block of the given width, growing outward from the score (0 = empty, 8 = completely full).
- **Score Bar [1/2] set lives to [0-4]** — enables the playfield score bars, and fills a bar with the given number of evenly spaced dots, growing outward from the score.
- **Score Bar [1/2] change health by [n]** — grows or shrinks a health-style score bar by the given number of units (a literal negative number shrinks it; a variable amount can only grow it, since the bar has no separate stored "current value" to read a sign from).
- **Score Bar [1/2] change lives by [n]** — adds or removes dots from a lives-style score bar (same negative-literal-only-shrinks rule as health above).

## Data
<img alt="Desktop 2026-08-28 12-16-26 AM-74" src="images/ab17c391-e991-493f-adaf-7ec178fbb77d.png" />

- **Data table [name] at index [n]** — reads a value out of a read-only data table set up on the Data tab. The table can only be read, not written to.
- **Data table ID [n] at index [n]** — same lookup, but the table is chosen by typing its ID number (see the ID badge on its card on the Data tab) instead of picking it from a name dropdown - useful when you want to compute which table to read from at runtime rather than hardcoding one.
- **Data table [name] bit [0-7] at index [n]** — checks a single bit (0-7) of a value read out of a read-only data table, letting one byte pack up to 8 true/false flags. Bit 0 is the first (leftmost) digit as you'd type a value like `%10010000` into a table cell, bit 7 the last (rightmost) - not the low/high-order bit in the usual programming sense.
- **Data table ID [n] bit [0-7] at index [n]** — same bit check, table chosen by typing its ID number instead of picking a name. When the table ID itself is a plugged-in value (a variable or Function argument) rather than typed directly, this can be used directly as an "if" condition or combined with other checks - the plain "Data table ID" number block above cannot, when its table ID is dynamic like this.

## Text
<img alt="Desktop 2026-08-28 12-16-28 AM-861" src="images/9813c40e-4d91-46cc-acdc-6df89e934eb5.png" />

- **Show text [name]** — displays a message defined on the Text tab, in place of the score, using the Text Minikernel. Automatically scrolls back and forth if the message is longer than the Text tab's max display width.
- **Show text ID [n]** — displays the message at this position on the Text tab (1 = the first message listed there, and so on) - the number can be a variable or computed value, so the message shown can be picked at runtime. Automatically scrolls if needed.
- **Show text [free-typed text]** — displays a message in place of the score, typed directly rather than picked from the Text tab (A-Z, 0-9, and basic punctuation only). Automatically scrolls if longer than the max display width.
- **Show text row [1/2] [name]** / **Show text row [1/2] ID [n]** / **Show text row [1/2] [free-typed text]** — same as their plain "Show text" counterparts, but write to just one row (1 or 2); the other row is always left blank, since both rows are shown together. Only the message's first line is ever used (no word-wrap or scrolling) - use plain "Show text" instead for a message that needs more than one row.
- **Clear text** — clears the currently displayed Text Minikernel message.
- **Scroll text [name]** / **Scroll text ID [n]** / **Scroll text [free-typed text]** — same as their "Show" counterparts above, with two extra fields ("every [n] frames," "wait [n] at limits") to tune the scroll speed/pause. Only takes effect if the message is actually longer than the max display width - ignored otherwise.
- **Text scroll [Start/Pause/Unpause/Stop/Restart]** — controls the currently shown scrolling message. Start/Unpause resume it from wherever it currently is. Pause freezes it in place. Stop resets it back to the beginning and freezes it there. Restart resets it back to the beginning too, but keeps it scrolling. Has no visible effect on a message that never needed to scroll.
- **Is text scroll at [Left/Right]?** — true while the currently shown message is paused at that end of its scroll range (always true for "Left" on a message that never needed to scroll).
- **Scroll text lines up/down [1 line/2 lines]** — moves the currently shown message up or down by one or two lines, revealing an earlier or later line of a message with more than 2 lines (its "Multiline" text field). Never moves past the first/last line; no effect on a message with 2 or fewer lines.
- **End of text?** — true whenever the "end of message" icon would currently be showing, i.e. there's nothing left below the currently shown message to scroll down to.
- **Text scroll cursor [show/hide]** — shows or hides the scroll cursor (up/down arrows and "end of message" icon) at runtime. Only has an effect if the Text tab's "Show a scroll cursor" switch is on.
- **Text set [row 1/row 2/both] color to [color]** — sets the color of Text Minikernel messages. "Row 2" only matters for a wrapped message's second line, and falls back to row 1's color until explicitly set.
- **Text set scroll cursor color to [color]** / **Text set end icon color to [color]** — sets the color of the blinking scroll cursor, or the "end of message" icon.
- **Fade Text color to [color] over [n] frames** — starts fading the message color toward the given color, same hue as the target, brightness automatically climbing or dropping from wherever it currently is. Only needs to be triggered once - the fade keeps running by itself every frame afterward, until it reaches the target and stops.
- **When Text color has finished fading** — runs the connected blocks once, the moment a matching fade reaches its target color. Does nothing if no matching fade ever runs anywhere in the project.

## Sound
<img alt="Desktop 2026-08-28 12-16-31 AM-330" src="images/63c1bc7e-a29c-4dad-b7be-4172a240bd8f.png" />

- **Play sound effect [name] on [channel]** — plays a named sound effect preset, set up on the Sound tab, on channel 0 or 1.
- **Play sound [type] with frequency [n], volume [n] and duration [n] on [channel]** — starts playing a simple, one-off sound directly, without needing an entry on the Sound tab at all. Type is one of the Atari's 11 distinct AUDC waveforms.

## Music
<img alt="Desktop 2026-08-28 12-16-34 AM-128" src="images/bbfaea4b-5232-4f6e-ba44-43ed93d63512.png" />

- **Play song [name]** — starts (or restarts) playback of a song created on the Music tab. When Loop is unchecked, the song plays once and stops instead of repeating.
- **Play song [id]** — same start/restart behavior, but picks the song by a runtime ID (a variable or computed expression) instead of a fixed dropdown choice - using this anywhere in the project makes every song available to pick from at runtime.
- **Song [name] is playing** — a true/false value, true while that specific song is the one currently playing (including while paused) - plug it into an "if" or anywhere else a true/false value is used. False if it was never started, already stopped, or a different song is playing instead.
- **Song ID [n] is playing** — same check, but the song is chosen by a runtime ID (a variable or computed expression) instead of a fixed dropdown choice - using this anywhere in the project makes every song count toward the check, the same way "Play song [id]" does.
- **Stop music** — immediately stops whatever song is currently playing. A subsequent "Play song" restarts it from the beginning - unlike Pause, there's no way to resume from here.
- **Pause music** — freezes music playback exactly where it is (the currently sounding notes hold, they don't go silent) until "Unpause music" runs.
- **Unpause music** — resumes music playback frozen by "Pause music," continuing exactly where it left off. Has no effect if music isn't currently paused.
- **When song has stopped playing** — runs the connected blocks once, the moment a song played with Loop unchecked reaches its natural end. Never triggers for a looping song, or from the Stop block.
- **When song has stopped playing [name]** / **...[id]** — same trigger, but only fires when the specified song is the one that stopped.
- **When a sequence chip has finished playing** — runs the connected blocks once, the moment ANY Sequence chip (any song) finishes its configured repeat count and the song moves on. Doesn't distinguish which chip.
- **When sequence chip ID [n] has finished playing** — runs the connected blocks once, the moment the chosen song's Sequence chip in this position finishes its configured repeat count and the song moves on - read the position off the small "ID: N" badge next to that chip in the Sequence list (1 = first chip; changes if you reorder, insert, or delete chips before it). Does nothing if that song doesn't have that many chips.
- **When sequence chip ID [n] has finished playing (current song)** — same trigger, but checks whichever song is CURRENTLY playing for a Sequence chip in this position, instead of naming one fixed song - can genuinely fire from more than one song (just never more than one at a time).
- **When a note is played by instrument [name]** — runs the connected blocks once every time any channel starts a new note using this instrument (a Sound tab preset), on any track or song that uses it. Up to 14 distinct instruments can be watched this way project-wide (counting both this block and the ID version below).
- **When a note is played by instrument ID [n]** — same trigger, just chosen by typing its ID number (see the ID badge on its card on the Sound tab) instead of picking it from a dropdown.

## Event
<img alt="Desktop 2026-08-28 12-16-36 AM-729" src="images/a506b7ef-65d8-4ebf-8077-113da027e04a.png" />

- **On [System start / Title screen start / Title screen update / Gameplay start / Gameplay update / Gameover start / Gameover update]** — runs the connected blocks when the given event happens.
- **Change state to [Title screen / Gameplay / Gameover]** — changes the game's current state to the given one.
- **On even frames** / **On odd frames** — runs different connected blocks depending on whether the current frame number is even or odd.
- **Every [n] frames, plus [n]** — runs the connected blocks every few frames (a power-of-2 interval, with an optional offset).
- **Run once** — runs the connected blocks only the first time this is reached. Every time after, they're skipped, no matter how often the surrounding code runs.
- **Define subroutine** / **Call subroutine** — defines a reusable, parameterless block of code, and calls it from elsewhere.
- **Define function** / **function parameter** / **return [value]** / **call function (statement)** / **call function (value)** — defines a reusable block of code that accepts arguments and can return a value, and calls it either as a standalone statement or plugged in anywhere a value is expected.
- **[Comment text]** — inserts a comment into the generated bBasic code. Does not affect how the game runs in any way - purely a note to yourself. The text field is multi-line - press Enter while typing to start a new line.
- **[Comment text]** (wrapper) — groups the connected blocks under a comment label in the generated bBasic code. Purely organizational - everything inside still runs exactly as it would outside this wrapper. Same multi-line text field as the plain Comment block above.

## Examples
<img alt="Desktop 2026-08-27 11-40-22 PM-160" src="images/db43dc35-4f76-4a55-aae0-3efda31c4e6d.png" />

Pre-built drag-in example blocks meant as starting points to learn from or build on.
