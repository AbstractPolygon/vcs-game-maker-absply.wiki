The Actions tab is where you build your game's logic with [Blockly](https://developers.google.com/blockly) blocks, organized into categories down the left side (the "toolbox").

<img alt="Desktop 2026-10-03 5-07-51 PM-164" src="https://github.com/user-attachments/assets/0f9e535b-a593-4358-a92f-95cc83e69951" width="800" />

## Drawers

Some categories have drawers inside them that group their blocks. A category with drawers shows an arrow: click the arrow to open or close the drawers with one click, or double-click the category's name. Clicking the name once only shows the blocks that sit directly in the category, so moving between a category and its drawers never folds one by accident. The drawers inside a drawer (such as Sprites > Behaviors > Fire) work the same way. The drawers are in alphabetical order.

- **Input**
  - **Collision** — the Collided, Sprite overlap and Undo last move blocks.
  - **Joystick** — the Joystick button, direction and fire pattern blocks.
  - **Keypad** — the Keypad key, any key and key ID blocks.
  - **Utility** — the Distance blocks.
- **Title**
  - **Animation** — Animate title screen graphic and its animation finished block.
  - **Behaviors** — **Fade** (the card color fade) and **Scroll** (scroll set, scroll by, scroll reaches the top or bottom and the window height).
  - **Sprites** — the title screen player sprite frame block.
- **Sprites**
  - **Animation** — set animation (by name and ID), animation ID, select, playback and animation finished.
  - **Behaviors** — **Bounce**, **Fade** (the Player color fade), **Fire** (Fire, Stop fired, Fired off screen, Set fired speed, Fire angle), **Inertia** (Accelerate, Decelerate, Gravity), **Lock** (Lock and Unlock), **Move** (Move to X Y and its arrived block), **Platform** (Platform, the jumping/falling/on the ground/moving check and jumps made) and **Scroll** (scroll with the playfield).
  - **Pooling** — the Sprite pool blocks (DPC+ kernel).
  - **VFX** — display ROM noise and the Player rainbow colors blocks.
- **Playfield**
  - **Behaviors** — **Fade**, **Offset** and **Scroll** (Playfield scroll and its colors, position, set row, reset and edge blocks, and the transition).
  - **Collision** — the Playfield collision pixel, column and row blocks.
  - **Utility** — Playfield set (background and color), get color and pixel, area is clear, pixel and sprite conversions and Set sprite priority. **Draw** (circle, area, pixel and line blocks) and **Tile** (Set playfield tile, shown only when the backgrounds are kept as tiles) are inside it.
  - **VFX** — Shake screen and the Playfield rainbow colors blocks.
- **Music**
  - **Note** — the note played blocks.
  - **Sequence** — the sequence chip finished and playing blocks.
- **Score**
  - **Behaviors** — Fade Score color, Flash Score and the fade finished block.
  - **Utility** — all the Score Bar blocks.
- **Event**
  - **Function** — Function define, parameter, return and call blocks.
  - **Label** — Label and Go to label.
  - **State** — the On [event] block and Change state.
  - **Subroutine** — Subroutine define, call and return.

The block descriptions below are still grouped by the main categories.

## Search

- <a id="block-search"></a>**Search** (the first category in the toolbox) — a search field for the block library. Type part of a block's name and the matching blocks appear in the flyout, ready to drag onto the workspace. **Ctrl+B** jumps straight to it.
- <a id="workspace-search"></a>**Search the workspace** — **Ctrl+F** (**Cmd+F** on Mac) opens a search box that finds and highlights blocks already placed on your workspace. **Escape** or the close button closes it.

## Logic

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/controls_if.png?v=1" width="85" alt="if ? do ?">

**if / if-else** — standard conditional branching.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/logic_compare.png?v=1" width="156" alt="0 = 0">

**[compare]** — compares two numbers (`=`, `≠`, `<`, `≤`, `>`, `≥`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/logic_operation.png?v=1" width="260" alt="true and true">

**and / or** — combines two true/false values.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/logic_negate.png?v=1" width="75" alt="not ?">

**not** — inverts a true/false value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/logic_boolean.png?v=1" width="93" alt="true">

**true** / **false** — literal boolean values.

## Loops

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/controls_repeat_ext.png?v=1" width="193" alt="repeat 10 times do ?">

**repeat [n] times** — runs the connected blocks a fixed number of times.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/controls_whileUntil.png?v=1" width="164" alt="repeat while ? do ?">

**repeat while / repeat until** — runs the connected blocks while (or until) a condition holds.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/wait_frames.png?v=1" width="184" alt="wait 30 frames">

<a id="wait-frames"></a>**wait [n] frames** — pauses for the given number of video frames (about 60 per second) before continuing.

## Math

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_number.png?v=1" width="67" alt="123">

**[number]** — a literal number. Accepts decimal, hex (`$1F` or `0x1F`), or binary (`%1010` or `0b1010`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_arithmetic.png?v=1" width="156" alt="0 + 0">

**[a] [+ − × ÷ ^ & | ⊕ %] [b]** — arithmetic and bitwise operators: add, subtract, multiply, divide, power, AND, OR, XOR, modulo. Both slots start as number fields set to 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_abs_set.png?v=1" width="288" alt="Set i to Absolute value of ?">

**Set [variable] to Absolute value of [n]** — sets a variable to the always-positive value of a number.

## Variables

Standard Blockly variable blocks (get/set/change) for your named variables, created via the "Create variable" button in this category. Variable count is limited by available RAM - see the Options tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_push.png?v=1" width="263" alt="push item onto the stack">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_pull.png?v=1" width="263" alt="pull item from the stack">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_stack_position.png?v=1" width="289" alt="set the stack position to 255">

With the DPC+ kernel, the Math category also has **Push [variable]**, **Pull [variable]** and **Stack position [n]** blocks for its 256-byte variable stack.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_keep_safe.png?v=1" width="342" alt="keep item safe on the stack while">

**Keep [variable] safe on the stack while** — DPC+ only: puts the variable's value on the stack, runs the blocks inside, then puts the value back, so the blocks inside can use the variable for something else. Put one inside another to keep several variables safe (the last one pushed is the first one pulled). A block inside that leaves early (Return, Go to label) skips the pull and leaves the stack out of step. On the other kernels the blocks inside just run.

With the DPC+ kernel, variables that do not fit in memory go in the stack's 256 bytes first (a part at its bottom is left free for Push and Keep safe blocks; none when the project has a Stack position block), then in the display memory the playfield does not use.

## Sprites

Player 0/1, Missile 0/1, and the Ball each get a getter, setter, and "change by" block for their properties. Player 0/1 and Missile 0/1 are single combined block types with a dropdown to pick which one, recoloring to match (red for 0, blue for 1). The Ball has a separate block type.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_get.png?v=1" width="232" alt="Player 0 ↔ X">

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set.png?v=1" width="323" alt="Player 0 set ↔ X to 1 true loop"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_change.png?v=1" width="350" alt="Player 0 change ↔ X by 1 true loop">

**Player 0/1 [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property. The getter block also reads **Visibility** (true while the player is shown), which you can compare with false in a logic block.

**Player 0/1 Height** — current frame's pixel height. Read-only.

**Player 0/1 set Visibility to [n]** — shows or hides the player. Write-only.

**Player 0/1 Frame** — current animation frame. Read-only.

**Player 0/1 Width/quantity** — the width/quantity code the **Player set width/quantity** block last set, as a number from 0 to 7: 0 one copy, 1 two close copies, 2 two medium copies, 3 three close copies, 4 two wide copies, 5 double-size, 6 three medium copies, 7 quad-size. Read-only (a choice of the Player getter block, along with X, Y, Height, Color, Animation, Horizontal flip and Frame).

**Players 2 to 9 (DPC+ only)** — with the DPC+ kernel the Player dropdown also lists Players 2 to 9, which have X, Y, Height, Width/quantity, Horizontal flip, Frame, Animation, Visibility and Color, play animations, and can be used in Fire, Seek, Inertia, Bounce, Collided and Undo last move. A Player 2 to 9 starts on screen at a spot spread across the screen and has a fixed starting color; its color can only be set to a fixed color. Collision with Players 2 to 9 compares bounding boxes after the hardware says a virtual sprite was touched, so it is approximate; against the playfield it reports whether any of the virtual sprites touched it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_get.png?v=1" width="241" alt="Missile 0 ↔ X">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_set.png?v=1" width="324" alt="Missile 0 set ↔ X to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_change.png?v=1" width="350" alt="Missile 0 change ↔ X by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_get.png?v=1" width="169" alt="Ball ↔ X">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_set.png?v=1" width="261" alt="Ball set ↔ X to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_change.png?v=1" width="287" alt="Ball change ↔ X by 1">

**Missile 0/1 / Ball [X / Y / Height]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property. With the DPC+ kernel the Missile 0/1 blocks also have a **Color** option (read and set), because each missile has a separate color register there; on the standard kernel a missile is always drawn in its player's color. A Height of 0 hides a DPC+ missile, and a Height of 1 draws it on every other line.

**Missile 0/1 set Width to [n]** — sets width (1/2/4/8 px) from a plugged-in value.

**Ball set Width to [n]** — sets the ball's width.

**Player 0/1-only blocks:**

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_select.png?v=2" width="275" alt="animation Paddle">

**Animation [name]** — looks up an animation by name for "...Animation set to." It takes the color of the player block it is plugged into.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_playback.png?v=1" width="359" alt="Player 0 animation ▶ Play">

**Player 0/1 animation [Play/Pause]** — pauses or resumes animation playback.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_size.png?v=1" width="627" alt="Player 0 set width/quantity to 1 copy of player and missile.">

**Player 0/1 set width/quantity to [option]** — sets NUSIZ: 1/2/3 copies, double, or quad size.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rom_noise.png?v=1" width="606" alt="Player 0 display ROM noise, offset 0 height 8 rows">

**Player 0/1 display ROM noise, offset [n] height [n] rows** — shows raw ROM bytes as the graphic (Yars' Revenge "neutral zone" effect).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rom_noise_stop.png?v=1" width="312" alt="Player 0 stop ROM noise">

**Player 0/1 stop ROM noise** — undoes ROM noise.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rainbow_colors.png?v=1" width="398" alt="Player 1 rainbow colors, offset 0">

**Player 0/1 rainbow colors, offset [n]** — gives the player a different color per row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rainbow_colors_stop.png?v=1" width="327" alt="Player 1 stop rainbow colors">

**Player 0/1 stop rainbow colors** — stops rainbow colors.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_to.png?v=1" width="659" alt="Fade Player 0 color to ( Color ) over 30 frames">

**Fade Player 0/1 color to [color] over [n] frames** — fades the player's live color to a target. With the DPC+ kernel the player's missile fades along with it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_finished.png?v=1" width="483" alt="When Player 0 color has finished fading ?">

**When Player 0/1 color has finished fading** — runs once when a fade completes.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_active.png?v=1" width="412" alt="Is Player 0 color fade active?">

**Is Player 0/1 color fade active?** — true while a fade is in progress.

**Missile-only:**

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_size.png?v=1" width="373" alt="Missile 0 set width to 1 pixels">

**Missile 0/1 set width to [1/2/4/8] pixels** — sets width from a fixed dropdown.

**Missile 0/1 and Ball:**

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_fire.png?v=2" width="1636" alt="Fire Missile 0 from X 0 Y 0 at angle 0 default Up speed 1 false throttle movement false 16 directions false check playfield while moving">

<a id="fire-block"></a>**Fire [Missile 0 / Missile 1 / Ball] from X [x] Y [y] at angle [angle] default [dir] speed [n]** — launches the object and moves it automatically until off-screen. One block covers all three objects through its dropdown (the block turns orange for the Ball).

**Speed** is a number input, in pixels per frame from 0 to 7: plug in a number block, a variable or any expression. 0 stands still, and anything above 7 is held at 7. A new block comes with a 1 already plugged in. **Throttle movement** (with "every X frames") paces the movement to that rate.

The **angle** runs clockwise from Up. Plug in a number, a variable, or a "Joystick direction" block; a value outside the valid range (such as 255 from a centered joystick) uses the **default** direction instead. Ticking **16 directions** doubles the angle resolution (it also affects **Accelerate**'s direction in the same way). Angles you already picked are converted when you tick or untick it.

**8 directions** (the default):

<img alt="The eight directions, numbered 0 to 7 clockwise from Up" src="images/angles-8-directions.png" width="400">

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

<img alt="The sixteen directions, numbered 0 to 15 clockwise from Up; the bold numbers are the eight main directions" src="images/angles-16-directions.png" width="400">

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

<a id="fire-check-playfield"></a>**Check playfield while moving** (checkbox on the Fire block): a fast missile can jump over a thin playfield pixel between one frame and the next and never touch it, so no collision is detected. With the box ticked the object moves one pixel at a time, checks the playfield after each pixel, and stops on the first lit pixel it reaches. It then overlaps that pixel, so your usual **Collided [object] and Playfield** check fires as normal. It costs a little extra time every frame while the object is moving, so leave it off for slow shots.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_fire_angle_get.png?v=1" width="290" alt="Fire angle of Missile 0">

**Fire angle of [Missile 0 / Missile 1 / Ball]** — the direction an object that a Fire block launched is traveling in (the same numbers as the Fire block's angle). It changes when **Bounce** turns the object around.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_fire_stop.png?v=1" width="276" alt="⏹ Stop fired Player 0">

**Stop fired [object]** — stops a missile or ball that a Fire block launched, leaving it exactly where it is. Its height and visibility aren't touched (use **Missile set Height** to hide it), and a later Fire block launches it again. Does nothing to a player, or to an object no Fire block ever launched.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_fire_offscreen.png?v=2" width="417" alt="Fired Player 0 has gone off screen">

**Fired [object] has gone off screen** — true once an object a Fire block launched has left the screen and stopped there (it is then hidden in the top left corner, so it never shows up on the other side), and it stays true until a Fire block launches it again. It is not true when Stop fired or a collision stopped the object. Use it as the condition of an If block. With DPC+ the bottom edge is line 212.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_fire_speed_set.png?v=1" width="372" alt="Set fired Missile 0 speed to 1">

**Set fired [Missile 0 / Missile 1 / Ball] speed to [n]** — changes the speed, in pixels per frame, of an object a Fire block launched, while it is moving. The Fire block sets the speed it starts at; this changes it afterward, from the next frame, and the direction stays the same. The speed is held to 0-7. 0 holds the object still without cancelling the Fire, so setting the speed back above 0 moves it again (use **Stop fired** to cancel it). Does nothing to an object no Fire block launched. An object whose Fire blocks all use the same plain number for the speed normally doesn't keep a speed variable; using this block gives it one.

**Inertia (Player 0/1, Missile 0/1, Ball):**

Velocity-based movement, independent of Fire - an object can use either or both (Bounce reflects whichever is active).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_accelerate.png?v=1" width="1013" alt="Start Accelerate Player 0 toward direction 0 by 1 , max speed 10 false 16 directions false Fine">

**Accelerate [object] toward direction [dir] by [rate], max speed [n]** — accelerates the object toward a direction each frame, up to max speed, until "Stop accelerating" runs. Re-running updates in place without resetting velocity.

**Stop accelerating [object]** — stops accelerating; existing velocity keeps moving the object unless Decelerate is also on.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_decelerate.png?v=1" width="499" alt="Start Decelerate Player 0 by 1 false Fine">

**Decelerate [object] by [rate]: [Start/Stop]** — Start applies friction toward 0 each frame (clamped, never overshoots) until Stop. Works alongside Accelerate.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_gravity.png?v=1" width="944" alt="Start Gravity Player 0 speed up every 4 frames, max fall speed 4 bounce keeps 100%">

**[Start/Stop] Gravity [object] speed up every [n] frames, max fall speed [n] bounce keeps [%]** — Start: from now on the player, missile or ball is pulled down. Its fall speed (pixels a frame) grows by 1 every so many frames (1, 2, 4, 8, 16 or 32; another number is taken down to one of these, and a variable is the number of frames less 1) up to the max fall speed, and it moves by that on top of its Fire movement, so a fired object follows a curve. Start also sets the fall speed to 0, so run it when the object is fired. **Bounce keeps**: when a Bounce block turns the object back from something above or below it, the fall speed turns round and keeps this much of its size (100% never settles; less loses height at every bounce). Gravity does not look at the playfield by itself: use a Bounce block when it hits something. Stop: gravity is off and the fall speed is 0.

**Shared across all five:**

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_bounce.png?v=2" width="1122" alt="Bounce Player 0 false off screen edges false set angle manually 0">

<a id="bounce"></a>**Bounce [object] [ ] off screen edges [ ] set angle manually [n]** — reflects the object off whatever it just collided with. Call it every frame the collision persists, not just once.

Straight up, down, left or right movement flips just that direction. At an angle, the block looks at the playfield pixels beside and above or below the object to tell a vertical wall, a horizontal wall and a corner apart. It works for all 8 and 16 directions. If the object is still stuck a few frames later it turns back around instead. All of this needs one variable per object.

**Off screen edges**: no collision is needed. Put the block where it runs every frame (for example a Gameplay update event) and the object bounces the moment it goes past the left, right, top or bottom edge of the screen, and a fired missile or ball keeps moving instead of stopping off-screen. The bottom edge follows the playfield height.

**Set angle manually**: tick it to show a number input (0-7, or 0-15 when the Fire block uses 16 directions, clockwise from Up). A fired missile or ball then leaves the surface at that angle instead of the automatic reflection. It applies to collision bounces only, not to "off screen edges". Untick it and the reflection is automatic again.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_seek_to.png?v=4" width="859" alt="Move Player 0 to X 80 Y 50 at speed 1 throttle movement false one axis at a time false">

<a id="seek"></a>**Move [Player 0/1 / Missile 0/1 / Ball] to X [x] Y [y] at speed [n]** (called Seek in older versions) — moves the object toward a target at up to "speed" px/frame per axis, stopping on arrival. "Throttle movement" (with "every X frames") paces the movement to that rate. **One axis at a time** makes it move along X until it is in the target column, then along Y, never both in the same frame (unticked, it moves both together and arrives diagonally).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_seek_arrived.png?v=1" width="425" alt="Player 0 arrived at its seek target">

**[object] arrived at its seek target** — true from arrival until a new Seek target is given.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation.png?v=2" width="709" alt="Player 0 set animation to Paddle true restart true loop">

**Player 0/1 set animation to [name]** — Sets the chosen player's active animation by name, in one step. "restart" on (the default) plays the new animation from its first frame, or from the frame you pick in **at frame [n]** next to it (1, the default, is the first frame; the animation then plays on from that frame); off carries on from the current position in the animation that was playing. "loop" on (the default) replays it from the start every time it ends; off plays it once and leaves it on its last frame (see "Player animation has finished" to react to that moment).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation_id.png?v=1" width="585" alt="Player 0 set animation to ID 0 true restart true loop">

**Player 0/1 set animation to ID [n]** — Sets the chosen player's active animation directly by its numeric list position (0-based, top to bottom) - for a fixed animation picked by name instead, see "set animation to" above. "restart" on (the default) plays the new animation from its first frame; off carries on from the current position in the animation that was playing. "loop" on (the default) replays it from the start every time it ends; off plays it once and leaves it on its last frame (see "Player animation has finished" to react to that moment).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_id_get.png?v=1" width="373" alt="Player 0 current animation ID">

**Player 0/1 current animation ID** — Reads the chosen player's currently playing animation as its numeric list position (0-based, top to bottom) - for a fixed animation's ID by name instead, see "Player animation [name]", which does the reverse (name to ID).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_finished.png?v=1" width="426" alt="When Player 0 animation has finished ?">

**When Player 0/1 animation has finished** — Runs the connected blocks once, on the single frame the animation ends on: the moment a non-looping animation (see the "loop" checkbox on the Set Animation blocks) reaches its last frame and stops. Never fires for a looping animation (the default), which never actually stops.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_lock.png?v=1" width="653" alt="Lock Player 1 to Player 0 at X offset 8 Y offset 0">

**Lock [sprite] to [sprite] at X offset [n] Y offset [n]** — Makes the first sprite follow the second one, the given number of pixels to the right (X) and down (Y) of it (a negative number goes left or up), every frame until it is unlocked. When the second sprite is a player facing left (flipped), the first one is put on the other side of it and flipped too, so a sword stays in the same hand.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_unlock.png?v=1" width="240" alt="Unlock Player 1">

**Unlock [sprite]** — Lets a sprite locked to another one move freely again; it stays where it is.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_scroll_with_playfield_set.png?v=1" width="523" alt="Player 0 set scroll with playfield to true">

**[object] set scroll with playfield to [true/false]** — Turns automatic playfield-scroll following on or off for this object. While on, every "Background scroll" block using Up/Down/Up (2x)/Down (2x) also shifts this object's Y position by the same amount, so it stays in the same spot relative to the scrolling background instead of the screen. Has no effect on Left/Right scrolling. Accepts true/false or 1/0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_scroll_with_playfield_get.png?v=1" width="443" alt="Is Player 0 scrolling with playfield?">

**Is [object] scrolling with playfield?** — True while this object currently has playfield-scroll following turned on (see "set scroll with playfield to").

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer.png?v=1" width="1285" alt="Platform Player 0 jump speed 4 gravity 1 max fall speed 4">

**Platform [sprite] jump speed [n] gravity [n] max fall speed [n] allow [ ] multi-jump up to [n] jumps [ ] stop at walls left and right** — A platformer jump with gravity, for Players 0 and 1, Players 2 to 9 on DPC+, Missile 0, Missile 1 and the Ball. Put it inside an **if** block (with **Joystick 0 Fire**, say): each time that runs the sprite jumps, and from then on, every frame, the sprite is pulled down by gravity and stops on top of a lit playfield pixel (and under one above it). A new press is needed for each jump; with multi-jump on it can jump again in the air, up to the number of jumps set (at most 4). The numbers are sockets for number, math or variable blocks: jump speed and max fall speed are 1 to 16 pixels a frame, gravity is 1 to 16 eighths of a pixel a frame. The sprite is put exactly on top of the pixels (never overlapping them), and a sprite standing on a pixel does not move at all, so it does not jitter. Walking off an edge makes the sprite fall and counts as a jump used. Left and right are moved by the other blocks; with **stop at walls left and right** ticked, a move left or right that would put the sprite's whole box in a lit pixel is taken back, so the sprite stops against a wall (not needed with an **Undo last move** block for the same sprite). The code is written in assembly and keeps its numbers, speed and state in five bytes a sprite.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer_jumps.png?v=1" width="285" alt="Player 0 jumps made">

**[sprite] jumps made** — How many jumps a sprite moved by the Platform block has made since it last stood on the ground: 0 on the ground, 1 after the first jump, 2 after a second one in the air (with multi-jump on), up to 4. Walking off an edge counts as a jump used. Use it with a comparison block in an if block, for example "jumps made = 2".

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer_state.png?v=1" width="303" alt="Is Player 0 jumping">

**Is [sprite] jumping / falling / on the ground / moving?** — True while a sprite moved by the Platform block is going up, coming down, standing on a playfield pixel, or (moving) has changed its x or y in the last frame. Use it in an if block, to change the animation for each, for example.

### Sprite pool (DPC+)

A sprite pool is a group of the players 2 to 9 handed out as they are needed, for shots, enemies or pickups. The blocks inside a pool block act on the "pool sprite" (choose it in a Player block's player list). Players that play the same animations share one copy of the animation code and its tables, so a pool costs little more ROM than one player.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_define.png?v=1" width="391" alt="Sprite pool ID 1: players 2 to 9">

**Sprite pool ID [n]: players [first] to [last]** — makes a pool: gives the players from the first to the last the ID, so the other Sprite pool blocks only name the ID. Put it once, anywhere (System start is a good place); it does nothing while the game runs. Two pools should not share a player.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_spawn.png?v=1" width="433" alt="Sprite pool ID 1 spawn in a free sprite">

**Sprite pool ID [n] spawn in a free sprite** — takes the first free (hidden) sprite of the pool, shows it and runs the blocks inside with it as the pool sprite: set its position and look there. When every sprite of the pool is in use the blocks under **if no sprite is free** run instead. Hide the pool at the start of the game with **Release all sprites in pool**.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_each.png?v=1" width="388" alt="For each active sprite in pool ID 1">

**For each active sprite in pool ID [n]** — runs the blocks inside once for each sprite of the pool that is shown, with that sprite as the pool sprite.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release.png?v=1" width="437" alt="Release the pool sprite, set x and y to 0">

**Release the pool sprite, set x and y to 0 [ ]** — hides the pool sprite, so the pool can hand it out again. Only inside a Sprite pool block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release_player.png?v=1" width="546" alt="Release player 2 of pool ID 1, set x and y to 0">

**Release player [n] of pool ID [n], set x and y to 0 [ ]** — makes one sprite of the pool free again (it is hidden), from anywhere: a collision or any other block. The player has to be one of the players of that pool.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release_all.png?v=1" width="553" alt="Release all sprites in pool ID 1, set x and y to 0">

**Release all sprites in pool ID [n], set x and y to 0 [ ]** — hides every sprite of the pool, so all of them are free. Use it at the start of the game.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_full.png?v=1" width="309" alt="Sprite pool ID 1 is full">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_free.png?v=1" width="397" alt="Sprite pool ID 1 has a free sprite">

**Sprite pool ID [n] is full** / **Sprite pool ID [n] has a free sprite** — true while every sprite of the pool is shown, or while at least one is hidden and free to spawn in. Plug it into an if block to spawn only when there is room.

## Input

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_get.png?v=1" width="241" alt="Joystick 0 Up">

**Joystick 0/1 [Up/Up-Right/Right/Down-Right/Down/Down-Left/Left/Up-Left/Fire/Difficulty A/Difficulty B]** — reads a joystick direction, the fire button, or a difficulty switch. A diagonal is true while both of its directions are pushed. (A diagonal inside a **not** block doesn't build, because batari Basic doesn't accept `!(a && b)`; compare the 8-way direction block below to a number instead.)

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_direction8.png?v=1" width="330" alt="Joystick 0 direction (8-way)">

**Joystick 0/1 direction (8-way)** — the current 8-way direction (0=Up, clockwise), or 255 if centered/contradictory.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_get.png?v=1" width="328" alt="Keypad 0 key 1 is pressed">

**Keypad 0/1 key [1-9,*,0,#] is pressed** — whether a specific key is currently held.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_any_pressed.png?v=1" width="351" alt="Any key is pressed on Keypad 0">

**Any key is pressed on Keypad 0/1** — whether any key is currently held.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_id_get.png?v=1" width="316" alt="Key ID pressed on Keypad 0">

**Key ID pressed on Keypad 0/1** — the ID of whichever key is held (1-9, then *=10, 0=11, #=12), or 0 if none.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_get.png?v=3" width="629" alt="Collided Player 0 and Player 0 false use box whole sprite">

**Collided [object] and [object] [ ] use box [whole sprite / 8x8 / 8x4 / 8x2]** — checks whether two objects collided (Player 0/1, Missile 0/1, Ball, Playfield). With **use box** ticked, a player and the Playfield are tested with the player's whole box (its full width and height, whatever pixels are lit in it) instead of the hardware flag; the answer is as of the end of the last frame. The last list picks the part of the sprite that is tested: **whole sprite**, or only its lowest 8, 4 or 2 lines (**8x8**, **8x4**, **8x2**), all of its width (double and quad wide too), for its feet. With the DPC+ kernel the dropdowns also list Players 2 to 9. The hardware flag of DPC+ Player 1 stands for all the virtual sprites (Players 1 to 9) at once, so a project that uses any of Players 2 to 9 compares Player 1 (and Players 2 to 9) by their boxes: for the Playfield with the box test, for another player or a missile or the ball with the boxes (and the hardware flag of the missile or the ball), again as of the end of the last frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_overlap_event.png?v=1" width="533" alt="Sprite Player 0 and Player 1 overlap starts">

<a id="sprite-overlap"></a>**Sprite [object] and [object] overlap [starts / stops]** — true for exactly one frame: the frame in which the two sprites begin to overlap (**starts**), or stop overlapping (**stops**). Use it in an if block to react to the moment of contact or of leaving, once, instead of on every frame the sprites touch. Pick the two sprites in the dropdowns (Player 0/1, Missile 0/1, Ball; with the DPC+ kernel also Players 2 to 9). The sprites overlap when their boxes touch: a player's box is its whole width and height, including the right half of a 16 pixel wide player and the copies of a player with copies. The answer is as of the end of the last frame. Use one block for each pair of sprites; each block takes two bits of memory, which are shared with other blocks of its kind. It is in the Input group of the block list, next to Collided.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_check_position.png?v=3" width="1027" alt="Undo last move for Player 0 if it collided with Playfield, going back 1 frame using the whole sprite">

<a id="undo-last-move"></a>**Undo last move for [Player] if it collided with Playfield, going back [1 frame / 2 frames] using the [whole sprite / 8x8 / 8x4 / 8x2]** — reverts the player's position if it collided with the playfield last frame. Going back 2 frames puts the player where it was two frames ago instead of one (it takes two more variables). Place before whatever moves the player. The last list works as on the Collided block: it can test only the lowest 8, 4 or 2 lines of the player, so the player can walk past things that are higher up. When several of these blocks are for the same player, the whole sprite is used unless every one says 8x8, 8x4 or 8x2 (the most lines of them is used).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_console_switch_get.png?v=1" width="304" alt="Switch Reset is on">

<a id="console-switch"></a>**Switch [Reset/Select/Color/Black-White]** — reads a console switch. A "was just switched on" mode is true for one frame each time a switch is turned on, so the blocks under it run once per press instead of every frame the switch is held.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/color_get.png?v=1" width="168" alt="Color">

**Color [swatch]** — picks a color from the NTSC palette.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_x_get.png?v=1" width="516" alt="↔ Distance X between Player 0 and Player 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_y_get.png?v=1" width="516" alt="↕ Distance Y between Player 0 and Player 0">

<a id="distance-between-objects"></a>**Distance X/Y between [object] and [object]** — the always-positive X or Y distance between two objects.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_x_to_point_get.png?v=1" width="435" alt="↔ Distance X between Player 0 and 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_y_to_point_get.png?v=1" width="435" alt="↕ Distance Y between Player 0 and 0">

**Distance X/Y between [object] and [n]** — same, against an arbitrary X or Y value instead of a second object.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_get.png?v=1" width="172" alt="Random 1 .. 255">

**Random 1..255** — a random number between 1 and 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_range_get.png?v=1" width="173" alt="Random 0 to 1">

**Random [range]** — a random number within a preset range.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_between_get.png?v=4" width="263" alt="Random from 1 to 6">

**Random from [min] to [max]** — a random number from the first number to the second, both included, each equally likely (numbers up to 255; if the first is bigger than the second they swap places). It takes a few steps to work out, so a block that runs every frame is better off with one of the quicker Random blocks when a power of two range is enough.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_seed_set.png?v=1" width="228" alt="Set random seed to 0">

<a id="set-random-seed"></a>**Set random seed to [n]** — reseeds the random generator (clamped 0-255), so runs don't repeat the same sequence.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bit_get.png?v=2" width="283" alt="bit 0 of player0size">

**bit [0-7] of [variable]** — checks whether a single bit of a variable is set.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bit_set.png?v=2" width="417" alt="set bit 0 of player0size to true">

**set bit [0-7] of [variable] to [value]** — sets a single bit of a variable.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/nibble_get.png?v=2" width="345" alt="first 4 bits of player0size">

**[first / last] 4 bits of [variable]** — a number from 0 to 15: the first 4 bits are bits 0 to 3 (the variable AND 15), the last 4 bits are bits 4 to 7 (the variable divided by 16).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/nibble_set.png?v=2" width="437" alt="set first 4 bits of player0size to 0">

**set [first / last] 4 bits of [variable] to [number]** — sets one half of a variable to a number from 0 to 15 and leaves the other half alone. Only the lowest 4 bits of the number are used.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/system_variable_get.png?v=2" width="184" alt="player0size">

**[built-in variable]** — reads a built-in batari Basic variable directly: player0size, player1size, player0frame, player1frame, framecounter, CTRLPF, NUSIZ0, NUSIZ1, SWCHA, or SWCHB. The list also has the variables the blocks of the open project make, such as the Platform block's state, speed and fraction for a player (platState, platSpeed, platFrac), a Seek block's target and speed, and the timer of Clear text after.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_set.png?v=2" width="372" alt="Display RAM area 1 byte 0 set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_change.png?v=2" width="399" alt="Display RAM area 1 byte 0 change by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_get.png?v=2" width="281" alt="Display RAM area 1 byte 0">

**Display RAM area [1-6] byte [0-127] set to [n]** / **change by [n]** / **Display RAM area [1-6] byte [0-127]** — DPC+ only: the display memory has six areas of 128 spare bytes (numbered 0 to 127) that work like variables, so a project can keep another 768 numbers in them. They are not available while the playfield has more than 127 rows or a background scrolls (those use the whole memory), and a get takes a few dozen cycles longer than a normal variable.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_fire_pattern.png?v=2" width="300" alt="Joystick 0 Fire tapped 20 frames">

<a id="joystick-fire-pattern"></a>**Joystick 0/1 Fire [pattern] [n] frames** — Reads the chosen joystick's Fire button press pattern - "frames" means something different depending on which pattern is picked (60 frames = 1 second), and is ignored entirely for "released" (hidden for that pattern - there's nothing to set): • tapped - true for exactly one frame, the instant Fire is pushed down (no waiting for it to be released; "frames" is not used). • held - true on every frame Fire has been continuously held down for at least "frames" so far - stays true for as long as it's still held past that point, not just one frame. • released - true for exactly one frame, the instant Fire goes from held down to released. • double-tapped - true for exactly one frame, the instant Fire is released for the SECOND time within "frames" of the first release. Every release starts (or restarts) its new window; a release that doesn't land inside a still-open window from an earlier release just opens another window instead of triggering this. Doesn't care how long either individual press was held, only the gap between the two releases.

## Title

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_draw.png?v=2" width="361" alt="Draw title screen VCSGM Logo">

**Draw title screen** — draws the chosen [Title](Title) tab page. Call every frame it should show; it takes over the whole frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_set.png?v=1" width="750" alt="Set title screen scroll position of No scrolling graphics configured to 0">

**Set title screen scroll position of [graphic] to [n]** — scrolls a Title graphic with scrolling enabled. 0 is the top; animation keeps playing by itself.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_player_frame_set.png?v=1" width="593" alt="Set title screen player 0 sprite frame to 0 then loop">

**Set title screen player [0/1] sprite frame to [n] then [loop / play once]** — changes which frame of a "Player sprites" card is showing; an animation with several frames plays by itself. Position with the normal Player X/Y blocks.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_animate.png?v=2" width="857" alt="Animate title screen graphic VCSGM Logo → 48x2 (ID:6) forward then loop">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_animation_finished.png?v=2" width="793" alt="When title screen graphic VCSGM Logo → 48x2 (ID:6) animation finishes ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_frame_set.png?v=2" width="935" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:6) to frame 0 hold it false then loop">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_color_set.png?v=2" width="755" alt="Set title screen graphic Bricks Logo → 48x1 (ID:4) color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_box_set.png?v=2" width="846" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:3) picture background to behind the picture">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_box_color_set.png?v=2" width="878" alt="Set title screen graphic VCSGM Logo → 48x2 (ID:3) picture background color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_bg_set.png?v=1" width="542" alt="Set title screen background color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_bg_reset.png?v=1" width="369" alt="Reset title screen background color">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_card_color_fade.png?v=2" width="995" alt="Fade title screen graphic VCSGM Logo → 48x2 (ID:3) color to ( Color ) over 60 frames">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_end.png?v=1" width="202" alt="End title screen">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_start.png?v=1" width="220" alt="Start title screen">

**Animate title screen graphic [graphic] [forward / in reverse] then [loop / play once]**, **When title screen graphic [graphic] animation finishes**, **Set title screen graphic [graphic] to frame [n] hold it [ ] then [loop / play once]**, **Set title screen graphic [graphic] color to [n]**, **Set title screen graphic [graphic] picture background to [...]**, **...picture background color to [n]**, **Set title screen background color to [n]**, **Reset title screen background color**, **Fade title screen graphic [graphic] color to [color] over [n] frames** **End title screen** and **Start title screen** — see [Title](Title#using-title-screens-from-your-blocks).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_by.png?v=1" width="865" alt="Scroll title screen graphic No scrolling graphics configured Up by 1 stop at edge true">

**Scroll title screen graphic [graphic] [Up/Down] by [n]** — Moves a scrolling Title Screen graphic up or down by the given number of rows from its current position (use "Set title screen scroll position" to start anywhere). With "stop at edge" on, scrolling halts when the top of the graphic reaches the top of its window, or the bottom of the graphic reaches the bottom of its window. With more than one animation frame, the edge is that of the frame currently showing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_window_set.png?v=1" width="830" alt="Set title screen graphic window height to rows">

**Set title screen graphic [graphic] window height to [n] rows** — changes how many rows a scrolling Title Screen graphic shows at once (its window) while the title screen runs: 1 to the height of one frame of the graphic. The window starts at the **Window height** set on the Title tab and keeps its top row where it is; if the new window would run past the bottom of the picture, the scroll position moves up so that it does not. The graphics below it on the page move up or down with it. Only graphics with a Window height smaller than the picture appear in the dropdown. A graphic with this block takes a byte of memory and a few bytes of code more.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_scroll_edge_reached.png?v=1" width="767" alt="When title screen scroll of No scrolling graphics configured reaches the Top ?">

**When title screen scroll of [graphic] reaches the [Top/Bottom]** — Runs the connected blocks once, each time a "Scroll title screen graphic" block with "stop at edge" on lands on the top or bottom edge of that graphic. Setting the position directly does not count.

## Playfield

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_priority_set.png?v=1" width="510" alt="Sprite priority Sprites above playfield (default)">

**Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_select.png?v=3" width="255" alt="Playfield Title-Screen">

**Playfield [name]** — looks up a background by name and reports its number, for "Background set to."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set.png?v=3" width="453" alt="Playfield set to ( Playfield Title-Screen)">

**Playfield set to [selection]** — updates the currently displayed background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_select.png?v=3" width="263" alt="Playfield Title-Screen">

**Playfield [name]** (statement form) — sets the displayed background directly, without a separate select+set pair.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20">

**Playfield set [Background/Playfield] color to [color]** — sets the background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color">

**Get [Background/Playfield] color** — reads the current background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_to.png?v=2" width="646" alt="Fade Background color to ( Color ) over 30 frames">

**Fade [Background/Playfield] color to [color] over [n] frames** — fades that color toward a target over roughly that many frames. Trigger once; keeps running until it arrives.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_finished.png?v=2" width="470" alt="When Background color has finished fading ?">

**When [Background/Playfield] color has finished fading** — runs once when a matching fade reaches its target.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_active.png?v=2" width="399" alt="Is Background color fade active?">

**Is [Background/Playfield] color fade active?** — true while a fade is in progress.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1">

**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear">

**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle between the two corners is off, for example to see whether all the bricks in a block have been cleared. X is the column (0-31) and Y the row, the same numbers as **Playfield get pixel**. The corners can be given in either order, and any part of the rectangle outside the playfield is ignored. It reads the pixels one by one (and stops at the first lit one), so a big area takes a while: use it now and then, such as when a brick is cleared, not on every frame. It uses one variable and can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area.png?v=4" width="603" alt="Playfield Set area from X 0 Y 0 to X 3 Y 3">

**Playfield [Set / Clear / Flip] area [from / centered at] ...** — sets, clears or flips every playfield pixel in a rectangle (columns and rows are numbered from 0, the same numbers as Playfield get pixel). The mode in the middle of the block picks how the rectangle is given:

- **from** X [x1] Y [y1] **to** X [x2] Y [y2] — the rectangle between the two corners, which can be given in either order.
- **centered at** X [x] Y [y] **width** [w] **height** [h] — a rectangle of that width and height with the column and row in the middle of it (an even width or height has the extra pixel to the right or below). Its **padding** is how many columns at the left and at the right of the playfield, and how many rows at the top and at the bottom, it leaves alone (0 draws to the edges), one number for all the sides or one for each side.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area_centered.png?v=1" width="1000" alt="Playfield Set area centered at X 16 Y 10 width 6 height 4 padding 0">

Any part of the rectangle outside the playfield is ignored. It draws a row at a time, so a big area takes a while. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_circle.png?v=3" width="875" alt="Playfield Set circle at X 16 Y 5 radius 4 padding the same on all sides 0 left 0 right 0 top 0 bottom 0">

**Playfield [Set / Clear / Flip] circle at X [x] Y [y] radius [r] padding [the same on all sides / separate for each side]** — sets, clears or flips every playfield pixel within the radius (in playfield pixels, up to 15) of the center column and row. A pixel is in the circle when its distance from the center is no more than the radius, and any part of the circle outside the playfield is ignored. The padding is how many columns at the left and right of the playfield, and how many rows at the top and bottom, the block leaves alone: 0 draws to the edges. It can be one number for all the sides or a number for each (left, right, top, bottom). It draws a row at a time, so a big circle takes a while. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_reset.png?v=3" width="255" alt="Reset playfield scroll">

**Reset playfield scroll** — moves the scroll back to the top row of the background, as it is when a background is switched to (the same as Set playfield scroll to row 0). It only does something for a background taller than the screen, and works whether it comes before or after a Set background block in the same event.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_pixel.png?v=2" width="457" alt="Playfield Set pixel at X 0 and Y 1">

**Playfield [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_hv_line.png?v=2" width="653" alt="Playfield Horizontally Set 4 pixels at X 0 and Y 1">

**Playfield [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_line.png?v=2" width="584" alt="Playfield Set line from X 0 Y 0 to X 4 Y 4">

**Playfield [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line at any angle between two points.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)">

**Playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_dpc_plus_row_height.png?v=1" width="433" alt="Set playfield row height to 2 scanlines">

**Set playfield row height to [n] scanlines** — DPC+ only: how many scanlines tall each playfield row is drawn. DPC+ has no default for this, so a block like this has to run somewhere (once at the start is enough). The per-row playfield and background colors follow the same row height. Running it again with another value redraws every row at the new height, for a title screen with other proportions than the game, for example.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_tile_set.png?v=1" width="550" alt="Set playfield tile at column 0 row 0 to tile 0">

**Set playfield tile at column [n] row [n] to tile [n]** — puts a tile in the playfield, in a project with **Keep backgrounds as tiles** on (Options tab): column 0 to 3 (each 8 pixels wide, from the left), row the playfield row (the tile that has that row is replaced), tile its number (shown by the Tiles tool of the Playfield tab). The tile numbers come from the backgrounds and can change when a background is edited. On DPC+, add 128 to a tile number for the tile flipped left to right (with 128 tiles or fewer). On the standard kernel a tile is kept for the column it is in. Collision and the pixel blocks see the new tile. A project with this block always keeps its backgrounds as tiles.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=3" width="607" alt="Convert playfield X 0 to single-wide sprite">

**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate. With DPC+ and playfield columns that have different rows (Playfield tab), the optional **column** socket (an X from 0 to 31) says which playfield column's rows a Y conversion uses.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=3" width="605" alt="Convert single-wide sprite X 0 to playfield">

**Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_direction.png?v=2" width="719" alt="Find playfield pixel Missile 0 collided with moving in direction 2">

**Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — works out exactly which playfield pixel a sprite just hit. Put it right after a "Collided [object] and Playfield" check, then read the result with **Playfield collision column** (0-31) and **Playfield collision row**.

The direction is the way the sprite is traveling: 0-7 clockwise from Up (0 Up, 1 Up-Right, 2 Right, 3 Down-Right, 4 Down, 5 Down-Left, 6 Left, 7 Up-Left), the same numbers as the Fire block's angle and the joystick direction. When the direction is a **Fire angle** block for a Fire block set to 16 directions, it reads the full 0-15 range. 255 (or any other value) means no direction.

A sprite's position doesn't always land exactly on a pixel, and a missile or ball can be wider than one pixel and taller than one row unit. So the block tries these cells in order and keeps the first lit one: the cells the sprite touches, the cells directly above or below it, the cells beside it in the direction it is moving, and last the diagonal one. A pixel directly above, beside or a little below a sprite moving at an angle is found without needing anything else lit around it.

If the direction is a Fire angle and **Bounce** has just turned the object around, the block uses the direction from before the bounce, so the pixel that was hit is still found. Combine it with **Playfield [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall (see the Shoot the Wall example on the Project tab). Projects made before this version may contain an older "moving right / moving down" version of the block; it still works, but takes two true/false inputs instead of one direction, and the new block replaces it in the toolbox.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row">

**Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=2" width="290" alt="Playfield clear all pixels">

**Playfield clear all pixels** — turns off every playfield pixel at once.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors.png?v=3" width="649" alt="Playfield rainbow colors, offset 0">

**Playfield rainbow colors, offset [n]** — gives every playfield row a different color, reading raw ROM bytes the same way the player rainbow colors block does. Leave the offset unplugged (or plug in the frame counter) for an automatically shimmering pattern, or plug in a number or variable to hold or scroll the pattern yourself. It needs **Playfield row colors** turned on in Options; without it the block does nothing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_colors.png?v=2" width="950" alt="Playfield scroll colors ↑ Up false stop at top/bottom edge true playfield colors true background colors">

**Playfield scroll colors [direction]** — scrolls only the playfield row colors and leaves the pixels where they are, with the same Up/Down/Up (2x)/Down (2x) directions and **stop at top/bottom edge** option as Background scroll. It needs per-row playfield colors turned on. With DPC+ the colors move a scanline at a time; the standard kernel moves them a whole playfield row at a time, since each playfield row has one color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_offset.png?v=2" width="660" alt="Playfield offset alternate rows left and right true whole playfield">

**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / all up / all down] [whole playfield]** — moves the pixels of the playfield by one pixel in the chosen direction each time it runs, wrapping round, so the holes in a wall drift along (the shield in Yars' Revenge). A pixel that leaves the end of a row carries on at the start of the next row, and one that leaves the last row comes back on the first; all up and all down wrap the top and the bottom. Alternate rows left and right moves one row left, the next right and so on, so the pixels run along the rows like a belt; alternate rows right and left starts the other way round (the first row goes right, the next left). Untick **whole playfield** to move just an area: **from X [column] Y [row]** to **X [column] Y [row]** (the columns are any of the playfield's columns 0 to 31 and the rows are counted from 0 like Playfield get pixel; the four numbers can be variables or any math block, and a pixel that leaves one edge of the area goes in at the other edge of the next row). Run it every few frames for a slower drift. Only pixels move; per-row colors stay where they are. It works with the standard kernel (with or without Superchip RAM) and DPC+. With DPC+ the coprocessor does the work, for any area and any direction: a 2 row alternate offset every 4 frames costs about 4 scanlines of the frame instead of 16.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors_stop.png?v=2" width="317" alt="Stop playfield rainbow colors">

**Stop playfield rainbow colors** — stops it and puts the playfield rows back to the row colors of the background that is loaded (the colors set for it on the Background tab). The playfield pixels are left alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll.png?v=2" width="1011" alt="Playfield scroll ↑ Up false stop at top/bottom edge false scroll playfield colors false scroll background colors">

**Playfield scroll [direction]** — scrolls the background left, right, up, down, or up/down by 2 pixels. Down moves the background down and Up moves it up, whatever its height. Up/down can scroll through a background taller than the screen (set its height on the Background tab); "stop at top/bottom edge" stops on the first/last row, otherwise it wraps around. "scroll playfield colors" moves each row's color with its pixels (see the [Background page](Background)).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up">

**Playfield transition to [background] scrolling [Up/Down]** — scrolls another background in over the one showing, a row at a time, instead of swapping to it. The block only starts the transition: each **Playfield scroll** block that moves the same way (Up or Down, 1x or 2x) then brings in one more row of the new background, and once its rows have filled the screen it is the background showing and scrolling carries on through it. Up brings the new background in from the bottom, Down from the top. Scrolling the other way waits until the transition is over, and "stop at top/bottom edge" is not checked during it. With "scroll playfield colors" the row colors change over to the new background when the transition is complete. The standard kernel only (DPC+ ignores the block). The backgrounds should have the same height. Using the block makes every background of the project go through the row-loading routine, which costs a little ROM and RAM.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_set_row.png?v=2" width="344" alt="Set playfield scroll to row 0">

**Set playfield scroll to row [n]** — starts or jumps the scroll at row n of a background taller than the screen (0 = top, clamped to the last scrollable row).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_edge_reached.png?v=2" width="431" alt="When playfield scroll reaches the Bottom ?">

**When playfield scroll reaches the [Top/Bottom]** — runs its blocks once each time Up/Down scrolling lands on the top or bottom row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/draw_screen.png?v=1" width="129" alt="Draw screen">

<a id="draw-screen"></a>**Draw screen** — batari Basic's "drawscreen."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_rows_from.png?v=2" width="892" alt="Fade Playfield rows from color ( Color ) up/down to row colors over 30 frames">

**Fade [Playfield/Background] rows from [color] up/down to row colors over [n] frames** — Starts every playfield (or background) row at the brightness of the chosen color and fades each row up or down to its real color from the Background editor, over roughly this many frames. Needs "Enable per-row playfield colors" (Options tab; for the background rows, "Enable per-row background colors" on DPC+) and a color from the color picker block. Only needs to be triggered once. Switching backgrounds cancels it. "Fade color to" does the opposite, from the row colors down to a color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_position.png?v=2" width="289" alt="Playfield scroll position">

**Playfield scroll position** — How many rows Up/Down scrolling has moved the currently shown background from its top row (0 = top). Only updated by "Background scroll" blocks using Up/Down/Up (2x)/Down (2x) - Left/Right don't affect it. Resets to 0 whenever a different background is switched to.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/screen_shake.png?v=1" width="319" alt="Shake screen for 20 frames">

**Shake screen for [n] frames** — Vibrates the whole screen up and down by one scanline, every other frame, for roughly this many frames (at most 127; a longer count is shortened to 127), then stops automatically. Only needs to be triggered once - the shake keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, same as "Fade color to". Triggering it again while already shaking restarts the countdown at the new frame count, rather than stacking.

## Scene

The scenes are made on the [Scene tab](Scene): each holds a playfield and the sprites placed on it, with their positions, colors, widths and animations. The Scene category has two blocks that put a scene on the screen.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set.png?v=1" width="299" alt="Set scene">

**Set scene [scene]** — puts the chosen scene on the screen: its playfield, and each sprite it holds with its position, color, width, animation, direction and whether it is hidden. The list shows the project's scenes and follows renaming, adding and deleting. A sprite that the scene does not hold is left as it was. When the project is built the block is replaced by the ordinary Playfield and Sprites blocks that do the same, so it costs the same ROM as writing them by hand.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set_by_id.png?v=1" width="230" alt="Set scene by ID 1">

**Set scene by ID [n]** — the same, for the scene whose card on the [Data](Data) tab has the number n (the ID badge on the scene's card). n is a number, so it can come from a variable or a calculation, for example the number of the stage the player has reached.

Use them where a stage or a menu starts: in an event such as "Gameplay start", or when the game state changes.

## Score

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_get.png?v=1" width="113" alt="Score">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_set.png?v=1" width="204" alt="Score set to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_change.png?v=1" width="230" alt="Score change by 1">

**Score** / **Score set to [n]** / **Score change by [n]** — reads, sets, or adds to the six-digit score.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_get.png?v=1" width="195" alt="Score color">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_set.png?v=1" width="404" alt="Score set color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_change.png?v=1" width="312" alt="Score change color by 1">

**Score color** / **Score set color to [color]** / **Score change color by [n]** — reads, sets, or changes the score's color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_to.png?v=1" width="583" alt="Fade Score color to ( Color ) over 30 frames">

**Fade Score color to [color] over [n] frames** — fades the score's color toward a target over roughly that many frames.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_finished.png?v=1" width="407" alt="When Score color has finished fading ?">

**When Score color has finished fading** — runs once when a matching fade reaches its target.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_flash.png?v=1" width="780" alt="Flash Score digits color to every 8 frames, 4 times">

**Flash Score [digits / bars / digits and bars] color to [color] every [n] frames, [n] times** — the color given shows for this many frames, then the color the score had for the same number of frames, and so on (a flash is one of each); the score ends in the color it had. It runs by itself once started; started again while it runs, it starts over with the new color. The bars follow the digits unless a **Score bars: set color** block gives them a color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_line_hue_set.png?v=1" width="501" alt="Score line colors: set hue to">

**Score line colors: set hue to [color]** — DPC+ only: changes the hue of the lines of the score and keeps the brightness each line has on the Score tab, so a gradient can be recolored while the game runs. Only the hue of the color is used. Use it when the Score tab gives the lines different colors: then **Score set color** no longer changes them.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bk_color_set.png?v=1" width="501" alt="Score set background color to ( Color )">

**Score set background color to [color]** — sets the score row's background color (Text Minikernel only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_get.png?v=1" width="202" alt="Score digit 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_set.png?v=1" width="293" alt="Score digit 1 set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_change.png?v=1" width="320" alt="Score digit 1 change by 1">

**Score digit [1-6]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes a single digit (0-9), left to right. No wrap/carry.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_get.png?v=1" width="184" alt="Score Bar 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set.png?v=1" width="293" alt="Score Bar 1 set to 255">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change.png?v=1" width="302" alt="Score Bar 1 change by 1">

**Score Bar [1/2]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes a playfield score bar's binary pattern (`%00000000`-`%11111111`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_health.png?v=1" width="399" alt="Score Bar 1 set health to 8 (0-8)">

**Score Bar [1/2] set health to [0-8]** — fills a bar with a solid block of the given width.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_lives.png?v=1" width="391" alt="Score Bar 1 set lives to 3 (0-4)">

**Score Bar [1/2] set lives to [0-4]** — fills a bar with evenly spaced dots.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_health.png?v=1" width="364" alt="Score Bar 1 change health by 1">

**Score Bar [1/2] change health by [n]** — grows/shrinks a health-style bar.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_lives.png?v=1" width="355" alt="Score Bar 1 change lives by 1">

**Score Bar [1/2] change lives by [n]** — adds/removes dots from a lives-style bar.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_color_set.png?v=1" width="457" alt="Score bars: set color to">

**Score bars: set color to [color]** — gives the score bars one flat color. Without this block the bars take the color of the score (on DPC+, the color of each line of the score).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_units.png?v=1" width="238" alt="Score Bar 1 units">

**Score Bar [1/2] units** — how many units a score bar shows: the number of bits set in its pattern (0 to 8). A health bar counts the width of its block, a lives bar counts its dots.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_font_set.png?v=1" width="299" alt="Score set font to primary">

**Score set font to [primary/secondary]** — Switches the score digits to the primary or the secondary font chosen on the Score tab, at once. Does nothing without a secondary font.

## Data

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element.png?v=2" width="416" alt="Data table BG1 at index 0">

**Data table [name] at index [n]** — reads a value from a read-only Data tab table.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element_by_id.png?v=1" width="354" alt="Data table ID 1 at index 0">

**Data table ID [n] at index [n]** — same lookup, table chosen by ID instead of name.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit.png?v=2" width="517" alt="Data table BG1 bit 0 at index 0">

**Data table [name] bit [0-7] at index [n]** — checks a single packed bit of a table value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit_by_id.png?v=1" width="455" alt="Data table ID 1 bit 0 at index 0">

**Data table ID [n] bit [0-7] at index [n]** — same bit check, table chosen by ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size.png?v=2" width="369" alt="Size of data table BG1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size_by_id.png?v=1" width="299" alt="Size of data table ID 1">

**Size of data table [name]** / **Size of data table ID [n]** — how many values the table holds.

## Text

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named.png?v=2" width="299" alt="Show text Default">

**Show text [name]** — displays a Text tab message in place of the score, auto-scrolling if it's too long.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id.png?v=1" width="204" alt="Show text ID 1">

**Show text ID [n]** — same, but the message is chosen by its position on the Text tab (1 = first) so it can be picked at runtime from a variable.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show.png?v=1" width="256" alt="Show text HELLO WORLD!">

**Show text [free-typed text]** — same, typed directly instead of picked from the Text tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_row.png?v=1" width="337" alt="Show text row 1 HELLO WORLD!">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_row.png?v=2" width="380" alt="Show text row 1 Default">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_row.png?v=1" width="276" alt="Show text row 1 ID 1">

**Show text row [1/2] [name]** / **...ID [n]** / **...[free-typed text]** — writes only one row (the other stays blank); only the message's first line is used, no word-wrap or scrolling.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear.png?v=1" width="149" alt="Clear text">

**Clear text** — clears the currently displayed message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear_after.png?v=1" width="319" alt="Clear text after 60 frames">

**Clear text after [n] frames** — put it after any block that shows text (by name, by ID, scrolling, several lines, one row, typed text): the message is cleared once n frames (1 to 255; 60 is about a second) have passed. It clears whatever text is shown then, so run it again after showing another message to give that one its time.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_blink.png?v=1" width="534" alt="Blink text forever, or 3 times, then clear text">

**Blink text [ ] forever, or [n] times, then clear text [ ]** — put it after a block that shows text: the text blinks off and on, at the Blink speed of the Text tab (16 frames when that is Never). Ticked **forever**, it keeps blinking. Unticked, it blinks the number of times (1 to 16) and then stops with the text shown, or cleared when **then clear text** is ticked. It hides the text by giving it the color of the text background, so a row whose color was set separately stays visible.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_scroll.png?v=1" width="771" alt="Scroll text HELLO WORLD! every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_scroll.png?v=2" width="815" alt="Scroll text Default every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_scroll.png?v=1" width="727" alt="Scroll text ID 1 every 20 frames, wait 30 at limits false start at end">

**Scroll text [name]** / **...ID [n]** / **...[free-typed text]** — like "Show," but adds "every [n] frames"/"wait [n] at limits" fields to tune scroll speed/pause. Ignored if the message already fits.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_control.png?v=1" width="229" alt="Text scroll Start">

**Text scroll [Start/Pause/Unpause/Stop/Restart]** — Start/Unpause resume from where it is; Pause freezes it in place; Stop resets to the start and freezes there; Restart resets but keeps scrolling.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_at.png?v=1" width="300" alt="Is text scroll at Left ?">

**Is text scroll at [Left/Right]?** — true while paused at that end (always true for Left on a message that never needed to scroll).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_line_scroll_up.png?v=1" width="317" alt="Scroll text lines up 1 line">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_line_scroll_down.png?v=1" width="335" alt="Scroll text lines down 1 line">

**Scroll text lines up/down [1 line/2 lines]** — reveals an earlier/later line of a message with more than 2 lines; never scrolls past the first/last line.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_end_icon_visible.png?v=1" width="175" alt="End of text?">

**End of text?** — true whenever the "end of message" icon would be showing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_cursor_visible.png?v=1" width="282" alt="Text scroll cursor show">

**Text scroll cursor [show/hide]** — shows/hides the scroll cursor at runtime (only if the Text tab's "Show a scroll cursor" switch is on).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_color.png?v=1" width="439" alt="Text set row 1 color to ( Color )">

**Text set [row 1/row 2/both] color to [color]** — sets message color; Row 2 only matters for a wrapped second line and falls back to Row 1 until set.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_cursor_color.png?v=1" width="490" alt="Text set scroll cursor color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_end_icon_color.png?v=1" width="446" alt="Text set end icon color to ( Color )">

**Text set scroll cursor color to [color]** / **Text set end icon color to [color]** — sets those indicator colors.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_background.png?v=1" width="463" alt="Text set background color to">

**Text set background color to [color]** — sets the background color of the text rows while the game runs (the Background color on the Text tab is the color it starts with). A project with this block draws each text line 1 color clock later than without it, and Clear text and Blink text hide the text with the background color set last.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_fade_to.png?v=1" width="574" alt="Fade Text color to ( Color ) over 30 frames">

**Fade Text color to [color] over [n] frames** — fades the message color toward a target. Trigger once; keeps running every frame until it arrives.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_fade_finished.png?v=1" width="398" alt="When Text color has finished fading ?">

**When Text color has finished fading** — runs once when a matching fade reaches its target; does nothing if no fade ever runs.

## Sound

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_play.png?v=2" width="565" alt="Play sound effect Kick on Ch0">

**Play sound effect [name] on [channel] [loop]** — plays a Sound tab preset on channel 0 or 1. With **loop** ticked (off by default) the sound starts over every time it ends, until another sound is played on the channel or a **Stop sound on** block ends it. The preset's frequency sweep, frequency envelope, arpeggio and volume envelope all play.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/simple_sound_set.png?v=2" width="656" alt="Play sound 0/11 No sound (silent). with frequency 31 , volume 15 and duration 20 on Ch0">

**Play sound [type] with frequency [n], volume [n] and duration [n] on [channel] [loop]** — plays a one-off sound directly, no Sound tab entry needed. **loop** works as on the block above.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_stop.png?v=1" width="299" alt="Stop sound on channel 0">

**Stop sound on [channel]** — silences whatever sound is playing on the channel, a loop included. Music on the channel carries on with its next note.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_max_volume.png?v=1" width="317" alt="Set max sound volume to 15">

**Set max sound volume to [0-15]** — the loudest volume any sound or music note can play at, on every channel, until it is set again. 15 is no limit; the value can be a variable, so sounds can get quieter while something happens.

### AtariVox speech

The [AtariVox](https://store.atariage.com/products/atarivox-speech-synthesizer) is a speech chip in the Player 2 controller port. These blocks make a game talk through it. The preview speaks in both emulators (the speech chip is emulated in each): the AtariVox is plugged in for you while the loaded ROM has a speech block, or turn on **AtariVox** in the [Emulator settings](Emulator#emulator-settings) yourself for a ROM made some other way. The Player 2 joystick can not be used with an AtariVox in the port.

A phrase goes out to the chip one byte a frame while the game runs on; the block returns at once. Each saying block has a choice: **now** stops what is being sent and says the new phrase at once, **after the current phrase** waits for the phrase being sent and the one waiting (a queue of two; a third is dropped). The speech blocks of a project together can have at most 254 different phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_text.png?v=3" width="666" alt="AtariVox say text Example message now">

**AtariVox say text [message]** — speaks a message of the [Text](Text) tab. The text is turned into speech sounds when the project is built, by rules for English (numbers are spoken as words, a comma is a short pause and a full stop a longer one). Most plain words are understood, but not all of them. The play button on the block speaks the message in the editor. The [Text](Text#speech) tab can fix how a message or a word is spoken.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_card.png?v=3" width="400" alt="AtariVox say text card ID 1 now">

**AtariVox say text card ID [number]** — speaks the Text card whose ID is the number (a number typed in the block, a variable or a calculation), so the program chooses which message while it runs. Every card of the project goes in the ROM as speech, so it takes more room than "say text". An ID no card has says nothing. The play button speaks the card when the ID is typed in the block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_number.png?v=3" width="330" alt="AtariVox say number 10 now">

**AtariVox say number [value]** — speaks a number from 0 to 255 as words (a value or variable: the lives left, a level). The words for 0 to 99 and for 100 and 200 take about a kilobyte of ROM, once, however many of these blocks there are.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say.png?v=3" width="667" alt="AtariVox say phonemes HE EH LE OWWW now">

**AtariVox say phonemes [words]** — speaks a phrase of sounds separated by spaces, for a phrase that has to be exactly right. The words are:

| Kind | Words | What they do |
| --- | --- | --- |
| Allophones | IY, IH, EH, AY, UW, OWWW, MM, SO, HE and so on | The sounds of speech. HE EH LE OWWW is "hello". |
| Sound effects | R0 to R9, A0 to A9, B0 to B9, C0 to C9, D0 to D11, M0, M1, M2 | R robot, A alarm, B beeps, C biological, D tones, M0 sonar ping, M1 pistol shot, M2 "wow". |
| Pauses | PAUSE30, PAUSE60, PAUSE90, PAUSE200, PAUSE700, PAUSE1000 | A silence of that many milliseconds. |
| Speech changes | FAST, SLOW, STRESS, RELAX | Change how the words after them are spoken. |
| Settings | VOLUME n, SPEED n, PITCH n, BEND n, DELAY n | A number from 0 to 254 after the word. |
| Any byte | #n | The byte n (0 to 254) as it is. |

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_voice.png?v=3" width="367" alt="AtariVox set volume (0-127) to 90">

**AtariVox set [volume / speed / pitch / bend] to [number]** — changes the voice for the phrases after it: volume 0 to 127, speed 0 to 127, pitch 0 to 255, bend 0 to 15. It goes in the queue like a phrase, so it comes in its place between phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice.png?v=1" width="303" alt="AtariVox use voice">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice_id.png?v=1" width="285" alt="AtariVox use voice ID 1">

**AtariVox use voice [voice]** / **AtariVox use voice ID [n]** — puts the AtariVox in a voice of the [Vox](Vox) tab (its volume, speed, pitch and bend), from the next phrase on, until another voice or setting is chosen. It goes in the queue of the speech blocks, between the phrases in the order the blocks ran. With ID, the voice is the one whose card shows that ID (a number or a variable); an ID no voice has does nothing, and every voice goes in the ROM, a few bytes each.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_stop.png?v=3" width="302" alt="AtariVox stop sending speech">

**AtariVox stop sending speech** — stops sending the rest of the phrase. What the chip has already been sent is still spoken.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_busy.png?v=3" width="389" alt="AtariVox is still being sent a phrase">

**AtariVox is still being sent a phrase** — true while the bytes of a phrase are still going to the chip (it may go on speaking a little after that).

#### AtariVox memory

An AtariVox also holds a 32 KB memory chip, for a high score or a setting kept between plays. A project with one of these blocks has the AtariVox plugged in for the preview.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_save.png?v=3" width="562" alt="AtariVox memory: save 0 in slot 0">

**AtariVox memory: save [value] in slot [number]** — keeps a byte (0 to 255) in a slot from 0 to 255. It waits for the chip to finish writing (a few milliseconds), so save at a quiet moment, not every frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_load.png?v=3" width="597" alt="AtariVox memory: load slot 0 into item">

**AtariVox memory: load slot [number] into [variable]** — reads the byte of a slot into a variable. A memory that does not answer (no AtariVox plugged in) leaves the variable as it was. A slot never saved holds 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_check.png?v=1" width="461" alt="AtariVox memory: is there a memory? set item">

**AtariVox memory: is there a memory? set [variable]** — sets the variable to 1 when a memory answers on the controller port (an AtariVox or SaveKey is plugged in), 0 when not, so a game can leave out its saving and loading. It takes a few lines of the picture: do it once. In the preview the memory is there while the AtariVox is.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_add.png?v=1" width="585" alt="AtariVox high scores: add the score, set item to its place">

**AtariVox high scores: add the score, set [variable] to its place** — adds the score of the game to a table of the 10 best scores kept in the memory, and sets the variable to the place it takes (1 to 10), or 0 when it is not among the 10 best or there is no memory. The table is made when the memory is new. A score equal to one in the table goes below it. Saving takes some tens of milliseconds, so the picture can jump: do it once, when the game is over.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_get.png?v=1" width="603" alt="AtariVox high scores: put place 1 of the table in the score">

**AtariVox high scores: put place [n] of the table in the score** — puts the score of a place of the table (1 is the best) in the score, to show it. It replaces the score of the game, so show the table when the game is over. A place nobody has taken is 0. With no memory the score is left as it was.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_clear.png?v=1" width="381" alt="AtariVox high scores: clear the table">

**AtariVox high scores: clear the table** — sets all 10 places of the table to 0.

In the editor's emulators the memory lasts until the page is closed; a real AtariVox keeps it.

## Music

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song.png?v=2" width="280" alt="Play song Title Screen Loop true">

**Play song [name]** — starts/restarts a Music tab song. Plays once and stops if Loop is off.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song_by_id.png?v=1" width="246" alt="Play song 1 Loop true">

**Play song [id]** — same, song chosen by a runtime ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing.png?v=2" width="282" alt="Song Title Screen is playing">

**Song [name] is playing** — true while that song is the current one (including paused).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing_by_number.png?v=1" width="274" alt="Song ID 1 is playing">

**Song ID [n] is playing** — same check, song chosen by a runtime ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_stop_song.png?v=1" width="178" alt="⏹ Stop music">

**Stop music** — stops playback immediately; a later "Play song" restarts from the beginning.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_pause_song.png?v=1" width="158" alt="Pause music">

**Pause music** — freezes playback in place until "Unpause music."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_unpause_song.png?v=1" width="176" alt="Unpause music">

**Unpause music** — resumes playback frozen by "Pause music."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped.png?v=1" width="345" alt="⏹ When song has stopped playing ?">

**When song has stopped playing** — runs once when a non-looping song ends naturally.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_id.png?v=2" width="425" alt="⏹ When song has stopped playing Title Screen ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_number.png?v=1" width="390" alt="⏹ When song has stopped playing 1 ?">

**When song has stopped playing [name]** / **...[id]** — same, only for the specified song.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished.png?v=1" width="440" alt="When any sequence chip has finished playing ?">

**When a sequence chip has finished playing** — runs once whenever any Sequence chip finishes its repeat count.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_by_id.png?v=2" width="532" alt="When sequence chip Title Screen ID 1 has finished playing ?">

**When sequence chip ID [n] has finished playing** — same, for a specific chip position in a named song.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_current_song.png?v=1" width="583" alt="When sequence chip ID 1 has finished playing (current song) ?">

**When sequence chip ID [n] has finished playing (current song)** — same, for whichever song is currently playing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played.png?v=2" width="502" alt="When a note is played by instrument Kick ?">

**When a note is played by instrument [name]** — runs whenever any channel starts a note with this instrument.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played_by_id.png?v=1" width="414" alt="When a note is played by instrument ID 1 ?">

**When a note is played by instrument ID [n]** — same, instrument chosen by ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_by_id.png?v=2" width="408" alt="Sequence chip Title Screen ID 1 is playing">

**Sequence chip [song] ID [n] is playing** — True for as long as the chosen song is the one currently playing (including while paused) AND its Sequence position is at this chip - read the position off the small "ID: N" badge next to that chip in the Sequence list (1 = first chip; changes if you reorder, insert, or delete chips before it). False if that song doesn't have that many chips.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_current_song.png?v=1" width="459" alt="Sequence chip ID 1 is playing (current song)">

**Sequence chip ID [n] is playing (current song)** — True for as long as whichever song is CURRENTLY playing has its Sequence position at a chip in this position - checks every song that has a chip in this position, not just one fixed song. Read the position off the small "ID: N" badge next to that chip in the Sequence list (1 = first chip; changes if you reorder, insert, or delete chips before it). False if no song has that many chips, or nothing is playing.

## Event

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_block.png?v=1" width="240" alt="On ▶ System start ?">

**On [System start / Title screen start / Title screen update / Gameplay start / Gameplay update / Gameover start / Gameover update]** — runs the connected blocks when the given event happens.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_change_state.png?v=1" width="291" alt="Change state to Gameover">

<a id="change-state"></a>**Change state to [Title screen / Gameplay / Gameover]** — changes the game's current state.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_frame_even_odd.png?v=2" width="156" alt="On even frames ? On odd frames ?">

<a id="even-odd-frames"></a>**On even frames** / **On odd frames** — runs different blocks depending on the current frame's parity.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_frame_every_n.png?v=1" width="246" alt="Every 2 frames, plus 0 ?">

<a id="every-n-frames"></a>**Every [n] frames, plus [n]** — runs the connected blocks on a power-of-2 interval, with an optional offset.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_run_once.png?v=1" width="132" alt="▶ Run once ?">

<a id="run-once"></a>**Run once** — runs the connected blocks only the first time reached; skipped every time after.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_define.png?v=1" width="236" alt="Subroutine mySubroutine ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_call.png?v=1" width="288" alt="Call No subroutines defined">

**Define subroutine** / **Call subroutine** — defines and calls a reusable, parameterless block of code.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_define.png?v=1" width="201" alt="Function myFunction ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_param_get.png?v=1" width="226" alt="Function argument 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_return.png?v=1" width="122" alt="Return 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_call_statement.png?v=1" width="532" alt="Call function No functions defined 0 ? ? ? ? ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_call.png?v=1" width="540" alt="Call function No functions defined 0 ? ? ? ? ?">

<a id="define-function"></a>**Define function** / **function parameter** / **return [value]** / **call function (statement)** / **call function (value)** — defines and calls a reusable block that accepts arguments and can return a value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_comment.png?v=1" width="159" alt="Add Comment">

**[Comment text]** — inserts a comment into the generated code; no effect on the game.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_comment_wrapper.png?v=1" width="159" alt="Add Comment ?">

**[Comment text]** (wrapper) — groups connected blocks under a comment label; everything inside still runs normally.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_return.png?v=3" width="226" alt="Return from subroutine">

**Return from subroutine** — Ends the subroutine this block is in and goes back to the "Call" block that ran it (batari Basic return). A subroutine also returns by itself after its last block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/label_define.png?v=1" width="148" alt="Label myLabel ?">

**Label [name]** — A named place in the code that a "Go to label" block can jump to, with the blocks inside it. The code goes on with the blocks inside the label and then with the blocks after it. The jump and the label have to be in the same event, subroutine or function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/label_goto.png?v=3" width="306" alt="Go to label No labels defined">

**Go to label [name]** — Jumps to a "Label" block in the same event, subroutine or function (batari Basic goto). Put it at the end of a stack, often inside an "if".

## Prefabs

Pre-built drag-in example blocks (this category was called Examples in earlier versions) meant as starting points to learn from or build on.
