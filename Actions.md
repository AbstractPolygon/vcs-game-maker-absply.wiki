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

The block descriptions below follow the same order: each category, then its drawers.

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

**repeat [n] times** — runs the blocks inside a set number of times.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/controls_whileUntil.png?v=1" width="164" alt="repeat while ? do ?">

**repeat while / repeat until** — repeats the blocks inside while (or until) a condition is true.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/wait_frames.png?v=1" width="184" alt="wait 30 frames">

<a id="wait-frames"></a>**wait [n] frames** — pauses for n video frames (about 60 per second).

## Math

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_number.png?v=1" width="67" alt="123">

**[number]** — a number, in decimal, hex (`$1F`) or binary (`%1010`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_arithmetic.png?v=1" width="156" alt="0 + 0">

**[a] [+ − × ÷ ^ & | ⊕ %] [b]** — arithmetic and bitwise operators: add, subtract, multiply, divide, power, AND, OR, XOR, modulo.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_abs_set.png?v=1" width="288" alt="Set i to Absolute value of ?">

**Set [variable] to Absolute value of [n]** — sets a variable to the positive value of a number.

## Variables

Get, set and change blocks for your named variables, made with the "Create variable" button; the count is limited by RAM.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_push.png?v=1" width="263" alt="push item onto the stack">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_pull.png?v=1" width="263" alt="pull item from the stack">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_stack_position.png?v=1" width="289" alt="set the stack position to 255">

DPC+ also has **Push [variable]**, **Pull [variable]** and **Stack position [n]** blocks for its 256-byte stack.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variables_keep_safe.png?v=1" width="342" alt="keep item safe on the stack while">

**Keep [variable] safe on the stack while** — DPC+ only: saves the variable on the stack while the blocks inside run, then restores it.

On DPC+, variables that do not fit in memory spill into the stack, then unused display memory.

## Sprites

Player 0/1, Missile 0/1, and the Ball each get a getter, setter, and "change by" block for their properties. Player 0/1 and Missile 0/1 are single combined block types with a dropdown to pick which one, recoloring to match (red for 0, blue for 1). The Ball has a separate block type.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_get.png?v=1" width="232" alt="Player 0 ↔ X">

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set.png?v=1" width="323" alt="Player 0 set ↔ X to 1 true loop"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_change.png?v=1" width="350" alt="Player 0 change ↔ X by 1 true loop">

**Player 0/1 [X / Y / Color / Animation / Horizontal flip]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property; the getter also reads **Visibility** (true while shown).

**Player 0/1 Height** — current frame's pixel height. Read-only.

**Player 0/1 set Visibility to [n]** — shows or hides the player.

**Player 0/1 Frame** — current animation frame. Read-only.

**Player 0/1 Width/quantity** — the last width/quantity code set, 0 to 7. Read-only.

**Players 2 to 9 (DPC+ only)** — extra players in the Player dropdown with most of the same properties and blocks; their color can only be set to a fixed color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_get.png?v=1" width="241" alt="Missile 0 ↔ X">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_set.png?v=1" width="324" alt="Missile 0 set ↔ X to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_change.png?v=1" width="350" alt="Missile 0 change ↔ X by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_get.png?v=1" width="169" alt="Ball ↔ X">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_set.png?v=1" width="261" alt="Ball set ↔ X to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_ball_change.png?v=1" width="287" alt="Ball change ↔ X by 1">

**Missile 0/1 / Ball [X / Y / Height]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes that property; DPC+ missiles also have a **Color** option.

**Missile 0/1 set Width to [n]** — sets width (1/2/4/8 px) from a plugged-in value.

**Ball set Width to [n]** — sets the ball's width.

**Player 0/1-only blocks:**

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_size.png?v=1" width="627" alt="Player 0 set width/quantity to 1 copy of player and missile.">

**Player 0/1 set width/quantity to [option]** — sets 1/2/3 copies, double, or quad size.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_size.png?v=1" width="373" alt="Missile 0 set width to 1 pixels">

**Missile 0/1 set width to [1/2/4/8] pixels** — sets width from a fixed dropdown.

**Missile 0/1 and Ball:**

---

### Animation

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation.png?v=2" width="709" alt="Player 0 set animation to Paddle true restart true loop">

**Player 0/1 set animation to [name]** — switches the player to the named animation; "restart" starts it from **at frame [n]**, and "loop" repeats it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation_id.png?v=1" width="585" alt="Player 0 set animation to ID 0 true restart true loop">

**Player 0/1 set animation to ID [n]** — switches the player to an animation by its 0-based list position, with "restart" and "loop" options.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_id_get.png?v=1" width="373" alt="Player 0 current animation ID">

**Player 0/1 current animation ID** — the playing animation's 0-based list position.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_select.png?v=2" width="275" alt="animation Paddle">

**Animation [name]** — looks up an animation by name for the set animation blocks.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_playback.png?v=1" width="359" alt="Player 0 animation ▶ Play">

**Player 0/1 animation [Play/Pause]** — pauses or resumes animation playback.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_animation_finished.png?v=1" width="426" alt="When Player 0 animation has finished ?">

**When Player 0/1 animation has finished** — runs once when a non-looping animation reaches its last frame.

---

### Behaviors

---

#### Bounce

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_bounce.png?v=2" width="1122" alt="Bounce Player 0 false off screen edges false set angle manually 0">

<a id="bounce"></a>**Bounce [object] [ ] off screen edges [ ] set angle manually [n]** — reflects the object off what it just collided with; call it every frame the collision persists.

Works in all 8 and 16 directions and needs one variable per object.

**Off screen edges**: bounces the object off the screen edges with no collision needed; put it where it runs every frame.

**Set angle manually**: leaves the surface at the angle you give (0-7, or 0-15 with 16 directions) instead of reflecting; collision bounces only.

---

#### Fade

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_to.png?v=1" width="659" alt="Fade Player 0 color to ( Color ) over 30 frames">

**Fade Player 0/1 color to [color] over [n] frames** — fades the player's color to a target; on DPC+ its missile fades too.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_finished.png?v=1" width="483" alt="When Player 0 color has finished fading ?">

**When Player 0/1 color has finished fading** — runs once when a fade completes.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_fade_active.png?v=1" width="412" alt="Is Player 0 color fade active?">

**Is Player 0/1 color fade active?** — true while a fade is in progress.

**Missile-only:**

---

#### Fire

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_missile_fire.png?v=2" width="1636" alt="Fire Missile 0 from X 0 Y 0 at angle 0 default Up speed 1 false throttle movement false 16 directions false check playfield while moving">

<a id="fire-block"></a>**Fire [Missile 0 / Missile 1 / Ball] from X [x] Y [y] at angle [angle] default [dir] speed [n]** — launches the object and moves it automatically until off-screen.

**Speed** is 0 to 7 pixels per frame (higher values are held at 7). **Throttle movement** paces the movement.

The **angle** runs clockwise from Up; an out-of-range value uses the **default** direction. **16 directions** doubles the angle resolution.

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

**16 directions:** even angles are the eight directions above (doubled); each odd angle sits halfway between its neighbors:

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

<a id="fire-check-playfield"></a>**Check playfield while moving**: moves one pixel at a time and stops on the first lit playfield pixel, so fast shots cannot skip thin walls; costs extra time.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_fire_stop.png?v=1" width="276" alt="⏹ Stop fired Player 0">

**Stop fired [object]** — stops a fired missile or ball where it is.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_fire_offscreen.png?v=2" width="417" alt="Fired Player 0 has gone off screen">

**Fired [object] has gone off screen** — true once a fired object has left the screen, until it is fired again.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_fire_speed_set.png?v=1" width="372" alt="Set fired Missile 0 speed to 1">

**Set fired [Missile 0 / Missile 1 / Ball] speed to [n]** — changes a fired object's speed (0-7) while it moves; 0 holds it still.

**Inertia (Player 0/1, Missile 0/1, Ball):**

Velocity-based movement, independent of Fire.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_fire_angle_get.png?v=1" width="290" alt="Fire angle of Missile 0">

**Fire angle of [Missile 0 / Missile 1 / Ball]** — the direction a fired object is traveling, using the Fire block's angle numbers.

---

#### Inertia

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_accelerate.png?v=1" width="1013" alt="Start Accelerate Player 0 toward direction 0 by 1 , max speed 10 false 16 directions false Fine">

**Accelerate [object] toward direction [dir] by [rate], max speed [n]** — accelerates the object toward a direction each frame, up to max speed.

**Stop accelerating [object]** — stops accelerating; existing velocity keeps moving the object.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_decelerate.png?v=1" width="499" alt="Start Decelerate Player 0 by 1 false Fine">

**Decelerate [object] by [rate]: [Start/Stop]** — Start applies friction toward 0 each frame until Stop.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_gravity.png?v=1" width="944" alt="Start Gravity Player 0 speed up every 4 frames, max fall speed 4 bounce keeps 100%">

**[Start/Stop] Gravity [object] speed up every [n] frames, max fall speed [n] bounce keeps [%]** — pulls the object down, with fall speed growing up to the maximum; Stop turns it off.

**Shared across all five:**

---

#### Lock

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_lock.png?v=1" width="653" alt="Lock Player 1 to Player 0 at X offset 8 Y offset 0">

**Lock [sprite] to [sprite] at X offset [n] Y offset [n]** — makes the first sprite follow the second at the given pixel offset every frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_unlock.png?v=1" width="240" alt="Unlock Player 1">

**Unlock [sprite]** — lets a locked sprite move freely again.

---

#### Move

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_seek_to.png?v=4" width="859" alt="Move Player 0 to X 80 Y 50 at speed 1 throttle movement false one axis at a time false">

<a id="seek"></a>**Move [Player 0/1 / Missile 0/1 / Ball] to X [x] Y [y] at speed [n]** (called Seek in older versions) — moves the object toward a target at up to the given speed, stopping on arrival.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_seek_arrived.png?v=1" width="425" alt="Player 0 arrived at its seek target">

**[object] arrived at its seek target** — true from arrival until a new target is given.

---

#### Platform

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer.png?v=1" width="1285" alt="Platform Player 0 jump speed 4 gravity 1 max fall speed 4">

**Platform [sprite] jump speed [n] gravity [n] max fall speed [n] allow [ ] multi-jump up to [n] jumps [ ] stop at walls left and right** — gives a sprite a platformer jump with gravity, landing on lit playfield pixels; put it in an if block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer_state.png?v=1" width="303" alt="Is Player 0 jumping">

**Is [sprite] jumping / falling / on the ground / moving?** — true while a Platform sprite is in that state.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_platformer_jumps.png?v=1" width="285" alt="Player 0 jumps made">

**[sprite] jumps made** — jumps a Platform sprite has made since it last stood on the ground, 0 to 4.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_scroll_with_playfield_set.png?v=1" width="523" alt="Player 0 set scroll with playfield to true">

**[object] set scroll with playfield to [true/false]** — makes the object's Y follow Up/Down background scrolling.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_scroll_with_playfield_get.png?v=1" width="443" alt="Is Player 0 scrolling with playfield?">

**Is [object] scrolling with playfield?** — true while scroll following is on.

---

### Pooling

A sprite pool is a group of players 2 to 9 handed out as needed, for shots, enemies or pickups.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_define.png?v=1" width="391" alt="Sprite pool ID 1: players 2 to 9">

**Sprite pool ID [n]: players [first] to [last]** — defines a pool of those players under an ID; place it once, such as in System start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_spawn.png?v=1" width="433" alt="Sprite pool ID 1 spawn in a free sprite">

**Sprite pool ID [n] spawn in a free sprite** — shows a free pool sprite and runs the blocks inside with it; **if no sprite is free** runs otherwise.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_each.png?v=1" width="388" alt="For each active sprite in pool ID 1">

**For each active sprite in pool ID [n]** — runs the blocks inside once per shown sprite of the pool.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release.png?v=1" width="437" alt="Release the pool sprite, set x and y to 0">

**Release the pool sprite, set x and y to 0 [ ]** — hides the pool sprite, freeing it; only inside a Sprite pool block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release_player.png?v=1" width="546" alt="Release player 2 of pool ID 1, set x and y to 0">

**Release player [n] of pool ID [n], set x and y to 0 [ ]** — frees one sprite of the pool from anywhere.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_release_all.png?v=1" width="553" alt="Release all sprites in pool ID 1, set x and y to 0">

**Release all sprites in pool ID [n], set x and y to 0 [ ]** — hides and frees every sprite of the pool.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_full.png?v=1" width="309" alt="Sprite pool ID 1 is full">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_pool_free.png?v=1" width="397" alt="Sprite pool ID 1 has a free sprite">

**Sprite pool ID [n] is full** / **Sprite pool ID [n] has a free sprite** — true while every sprite is in use, or while at least one is free.


---

### VFX

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rom_noise.png?v=1" width="606" alt="Player 0 display ROM noise, offset 0 height 8 rows">

**Player 0/1 display ROM noise, offset [n] height [n] rows** — shows raw ROM bytes as the graphic.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rom_noise_stop.png?v=1" width="312" alt="Player 0 stop ROM noise">

**Player 0/1 stop ROM noise** — undoes ROM noise.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rainbow_colors.png?v=1" width="398" alt="Player 1 rainbow colors, offset 0">

**Player 0/1 rainbow colors, offset [n]** — gives the player a different color per row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_rainbow_colors_stop.png?v=1" width="327" alt="Player 1 stop rainbow colors">

**Player 0/1 stop rainbow colors** — stops rainbow colors.

## Input

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_console_switch_get.png?v=1" width="304" alt="Switch Reset is on">

<a id="console-switch"></a>**Switch [Reset/Select/Color/Black-White]** — reads a console switch; "was just switched on" is true for one frame per press.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/color_get.png?v=1" width="168" alt="Color">

**Color [swatch]** — picks a color from the NTSC palette.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_get.png?v=1" width="172" alt="Random 1 .. 255">

**Random 1..255** — a random number between 1 and 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_range_get.png?v=1" width="173" alt="Random 0 to 1">

**Random [range]** — a random number within a preset range.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_between_get.png?v=4" width="263" alt="Random from 1 to 6">

**Random from [min] to [max]** — a random number from min to max, both included (up to 255).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/random_seed_set.png?v=1" width="228" alt="Set random seed to 0">

<a id="set-random-seed"></a>**Set random seed to [n]** — reseeds the random generator (clamped 0-255), so runs don't repeat the same sequence.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bit_get.png?v=2" width="283" alt="bit 0 of player0size">

**bit [0-7] of [variable]** — true if the bit of the variable is set.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bit_set.png?v=2" width="417" alt="set bit 0 of player0size to true">

**set bit [0-7] of [variable] to [value]** — sets one bit of a variable.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/nibble_get.png?v=2" width="345" alt="first 4 bits of player0size">

**[first / last] 4 bits of [variable]** — a number 0 to 15 from bits 0-3 (first) or bits 4-7 (last).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/nibble_set.png?v=2" width="437" alt="set first 4 bits of player0size to 0">

**set [first / last] 4 bits of [variable] to [number]** — sets one half of a variable to 0-15, leaving the other half alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/system_variable_get.png?v=2" width="184" alt="player0size">

**[built-in variable]** — reads a built-in batari Basic variable, or one made by the project's blocks.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_set.png?v=2" width="372" alt="Display RAM area 1 byte 0 set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_change.png?v=2" width="399" alt="Display RAM area 1 byte 0 change by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_get.png?v=2" width="281" alt="Display RAM area 1 byte 0">

**Display RAM area [1-6] byte [0-127] set to [n]** / **change by [n]** / **Display RAM area [1-6] byte [0-127]** — DPC+ only: six 128-byte display memory areas used as extra variables; unavailable with over 127 playfield rows or a scrolling background.

---

### Collision

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_get.png?v=3" width="629" alt="Collided Player 0 and Player 0 false use box whole sprite">

**Collided [object] and [object] [ ] use box [whole sprite / 8x8 / 8x4 / 8x2]** — true if two objects collided; use box tests the sprite's whole box, or only its lowest 8, 4 or 2 lines. DPC+ adds Players 2 to 9.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_overlap_event.png?v=1" width="533" alt="Sprite Player 0 and Player 1 overlap starts">

<a id="sprite-overlap"></a>**Sprite [object] and [object] overlap [starts / stops]** — true for one frame when two sprites begin (starts) or stop (stops) overlapping; DPC+ adds Players 2 to 9.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_check_position.png?v=3" width="1027" alt="Undo last move for Player 0 if it collided with Playfield, going back 1 frame using the whole sprite">

<a id="undo-last-move"></a>**Undo last move for [Player] if it collided with Playfield, going back [1 frame / 2 frames] using the [whole sprite / 8x8 / 8x4 / 8x2]** — puts the player back where it was 1 or 2 frames ago if it hit the playfield; place before the move.

---

### Joystick

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_get.png?v=1" width="241" alt="Joystick 0 Up">

**Joystick 0/1 [Up/Up-Right/Right/Down-Right/Down/Down-Left/Left/Up-Left/Fire/Difficulty A/Difficulty B]** — reads a joystick direction, the fire button or a difficulty switch; a diagonal is true when both directions are pushed.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_direction8.png?v=1" width="330" alt="Joystick 0 direction (8-way)">

**Joystick 0/1 direction (8-way)** — the current 8-way direction (0=Up, clockwise), or 255 if centered/contradictory.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_joystick_fire_pattern.png?v=2" width="300" alt="Joystick 0 Fire tapped 20 frames">

<a id="joystick-fire-pattern"></a>**Joystick 0/1 Fire [pattern] [n] frames** — reads the Fire pattern: tapped (one frame on press), held (true after n frames held), released (one frame on release), double-tapped (two releases within n frames).


---

### Keypad

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_get.png?v=1" width="328" alt="Keypad 0 key 1 is pressed">

**Keypad 0/1 key [1-9,*,0,#] is pressed** — whether a specific key is currently held.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_any_pressed.png?v=1" width="351" alt="Any key is pressed on Keypad 0">

**Any key is pressed on Keypad 0/1** — whether any key is currently held.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/input_keypad_id_get.png?v=1" width="316" alt="Key ID pressed on Keypad 0">

**Key ID pressed on Keypad 0/1** — the ID of whichever key is held (1-9, then *=10, 0=11, #=12), or 0 if none.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_x_get.png?v=1" width="516" alt="↔ Distance X between Player 0 and Player 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_y_get.png?v=1" width="516" alt="↕ Distance Y between Player 0 and Player 0">

<a id="distance-between-objects"></a>**Distance X/Y between [object] and [object]** — the always-positive X or Y distance between two objects.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_x_to_point_get.png?v=1" width="435" alt="↔ Distance X between Player 0 and 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/distance_y_to_point_get.png?v=1" width="435" alt="↕ Distance Y between Player 0 and 0">

**Distance X/Y between [object] and [n]** — same, against an arbitrary X or Y value instead of a second object.

## Title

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

### Sprites

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/titlescreen_player_frame_set.png?v=1" width="593" alt="Set title screen player 0 sprite frame to 0 then loop">

**Set title screen player [0/1] sprite frame to [n] then [loop / play once]** — sets which frame of a Player sprites card shows; position it with the Player X/Y blocks.

## Playfield

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_select.png?v=3" width="263" alt="Playfield Title-Screen">

**Playfield [name]** (statement form) — sets the displayed background directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area_centered.png?v=1" width="1000" alt="Playfield Set area centered at X 16 Y 10 width 6 height 4 padding 0">

Parts of the rectangle outside the playfield are ignored. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)">

**Playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_dpc_plus_row_height.png?v=1" width="433" alt="Set playfield row height to 2 scanlines">

**Set playfield row height to [n] scanlines** — DPC+ only: sets how many scanlines tall each playfield row is; run it once at the start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=2" width="290" alt="Playfield clear all pixels">

**Playfield clear all pixels** — turns off every playfield pixel at once.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/draw_screen.png?v=1" width="129" alt="Draw screen">

<a id="draw-screen"></a>**Draw screen** — batari Basic's "drawscreen."

---

### Behaviors

---

#### Fade

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_rows_from.png?v=2" width="892" alt="Fade Playfield rows from color ( Color ) up/down to row colors over 30 frames">

**Fade [Playfield/Background] rows from [color] up/down to row colors over [n] frames** — fades each row from the chosen color to its row color over about n frames; needs per-row colors enabled.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_to.png?v=2" width="646" alt="Fade Background color to ( Color ) over 30 frames">

**Fade [Background/Playfield] color to [color] over [n] frames** — fades that color toward a target over about n frames; trigger once.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_finished.png?v=2" width="470" alt="When Background color has finished fading ?">

**When [Background/Playfield] color has finished fading** — runs once when a matching fade reaches its target.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fade_active.png?v=2" width="399" alt="Is Background color fade active?">

**Is [Background/Playfield] color fade active?** — true while a fade is in progress.

---

#### Offset

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_offset.png?v=2" width="660" alt="Playfield offset alternate rows left and right true whole playfield">

**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / all up / all down] [whole playfield]** — shifts playfield pixels one pixel per run in the chosen direction, wrapping around; untick whole playfield to limit it to an area. Standard kernel and DPC+.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up">

**Playfield transition to [background] scrolling [Up/Down]** — starts scrolling another background in over the current one; Playfield scroll blocks moving the same way bring it in row by row. Standard kernel only.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll.png?v=2" width="1011" alt="Playfield scroll ↑ Up false stop at top/bottom edge false scroll playfield colors false scroll background colors">

**Playfield scroll [direction]** — scrolls the background left, right, up, down, or up/down by 2 pixels; up/down can stop at the edge or wrap.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_colors.png?v=2" width="950" alt="Playfield scroll colors ↑ Up false stop at top/bottom edge true playfield colors true background colors">

**Playfield scroll colors [direction]** — scrolls only the playfield row colors, leaving the pixels in place; needs per-row playfield colors.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_position.png?v=2" width="289" alt="Playfield scroll position">

**Playfield scroll position** — how many rows Up/Down scrolling has moved the shown background from its top row (0 = top).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_set_row.png?v=2" width="344" alt="Set playfield scroll to row 0">

**Set playfield scroll to row [n]** — starts or jumps the scroll at row n of a background taller than the screen (0 = top, clamped to the last scrollable row).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_reset.png?v=3" width="255" alt="Reset playfield scroll">

**Reset playfield scroll** — moves the scroll back to the top row, the same as Set playfield scroll to row 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_scroll_edge_reached.png?v=2" width="431" alt="When playfield scroll reaches the Bottom ?">

**When playfield scroll reaches the [Top/Bottom]** — runs its blocks once each time Up/Down scrolling lands on the top or bottom row.

---

### Collision

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_direction.png?v=2" width="719" alt="Find playfield pixel Missile 0 collided with moving in direction 2">

**Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — finds which playfield pixel a sprite just hit; use it right after a collision check, then read the column (0-31) and row blocks.

The direction is 0-7 clockwise from Up (0 Up, 2 Right, 4 Down, 6 Left); 255 means no direction.

It checks the cells the sprite touches, then the neighboring ones, and keeps the first lit pixel.

Combine it with **Playfield [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row">

**Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear">

**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle is off; slow for big areas, and can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set.png?v=3" width="453" alt="Playfield set to ( Playfield Title-Screen)">

**Playfield set to [selection]** — updates the currently displayed background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_select.png?v=3" width="255" alt="Playfield Title-Screen">

**Playfield [name]** — looks up a background by name and reports its number, for "Background set to."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20">

**Playfield set [Background/Playfield] color to [color]** — sets the background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color">

**Get [Background/Playfield] color** — reads the current background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1">

**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=3" width="607" alt="Convert playfield X 0 to single-wide sprite">

**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate; the optional column socket (0-31) picks the column for DPC+ Y conversions.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=3" width="605" alt="Convert single-wide sprite X 0 to playfield">

**Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_priority_set.png?v=1" width="510" alt="Sprite priority Sprites above playfield (default)">

**Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.

---

#### Draw

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_circle.png?v=3" width="875" alt="Playfield Set circle at X 16 Y 5 radius 4 padding the same on all sides 0 left 0 right 0 top 0 bottom 0">

**Playfield [Set / Clear / Flip] circle at X [x] Y [y] radius [r] padding [the same on all sides / separate for each side]** — sets, clears or flips playfield pixels within the radius (up to 15) of the center; padding leaves edge columns and rows alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area.png?v=4" width="603" alt="Playfield Set area from X 0 Y 0 to X 3 Y 3">

**Playfield [Set / Clear / Flip] area [from / centered at] ...** — sets, clears or flips every playfield pixel in a rectangle, given in one of two ways:

- **from** X [x1] Y [y1] **to** X [x2] Y [y2] — the rectangle between two corners.
- **centered at** X [x] Y [y] **width** [w] **height** [h] — a rectangle of that size around the point; **padding** leaves edge columns and rows alone.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_pixel.png?v=2" width="457" alt="Playfield Set pixel at X 0 and Y 1">

**Playfield [Set/Clear/Flip] pixel at X [x] and Y [y]** — changes a single playfield pixel.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_line.png?v=2" width="584" alt="Playfield Set line from X 0 Y 0 to X 4 Y 4">

**Playfield [Set/Clear/Flip] line from X [x1] Y [y1] to X [x2] Y [y2]** — draws a straight line at any angle between two points.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_hv_line.png?v=2" width="653" alt="Playfield Horizontally Set 4 pixels at X 0 and Y 1">

**Playfield [Set/Clear/Flip] [Horizontally/Vertically] [n] pixels at X [x] and Y [y]** — draws a horizontal or vertical line of pixels.

---

#### Tile

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_tile_set.png?v=1" width="550" alt="Set playfield tile at column 0 row 0 to tile 0">

**Set playfield tile at column [n] row [n] to tile [n]** — puts a tile in the playfield (column 0 to 3); needs **Keep backgrounds as tiles** on.

---

### VFX

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/screen_shake.png?v=1" width="319" alt="Shake screen for 20 frames">

**Shake screen for [n] frames** — shakes the screen up and down by one scanline for n frames (at most 127); trigger once.


<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors.png?v=3" width="649" alt="Playfield rainbow colors, offset 0">

**Playfield rainbow colors, offset [n]** — gives every playfield row a different color; needs **Playfield row colors** on in Options.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_rainbow_colors_stop.png?v=2" width="317" alt="Stop playfield rainbow colors">

**Stop playfield rainbow colors** — stops the rainbow and restores the background's row colors.

## Scene

Scenes are made on the [Scene tab](Scene); these two blocks put one on the screen.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set.png?v=1" width="299" alt="Set scene">

**Set scene [scene]** — shows the chosen scene: its playfield and sprites.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set_by_id.png?v=1" width="230" alt="Set scene by ID 1">

**Set scene by ID [n]** — same, for the scene with ID n (listed on its card on the [Data](Data) tab).

Use them where a stage or menu starts.

## Score

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_get.png?v=1" width="113" alt="Score">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_set.png?v=1" width="204" alt="Score set to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_change.png?v=1" width="230" alt="Score change by 1">

**Score** / **Score set to [n]** / **Score change by [n]** — reads, sets, or adds to the six-digit score.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_get.png?v=1" width="195" alt="Score color">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_set.png?v=1" width="404" alt="Score set color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_change.png?v=1" width="312" alt="Score change color by 1">

**Score color** / **Score set color to [color]** / **Score change color by [n]** — reads, sets, or changes the score's color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_line_hue_set.png?v=1" width="501" alt="Score line colors: set hue to">

**Score line colors: set hue to [color]** — DPC+ only: changes the hue of the score lines while keeping their brightness.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bk_color_set.png?v=1" width="501" alt="Score set background color to ( Color )">

**Score set background color to [color]** — sets the score row background color (Text Minikernel only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_get.png?v=1" width="202" alt="Score digit 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_set.png?v=1" width="293" alt="Score digit 1 set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_change.png?v=1" width="320" alt="Score digit 1 change by 1">

**Score digit [1-6]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes one digit (0-9), left to right.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_font_set.png?v=1" width="299" alt="Score set font to primary">

**Score set font to [primary/secondary]** — switches the score digits to the primary or secondary font; does nothing without a secondary font.


---

### Behaviors

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_to.png?v=1" width="583" alt="Fade Score color to ( Color ) over 30 frames">

**Fade Score color to [color] over [n] frames** — fades the score color to the target over about n frames.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_flash.png?v=1" width="780" alt="Flash Score digits color to every 8 frames, 4 times">

**Flash Score [digits / bars / digits and bars] color to [color] every [n] frames, [n] times** — flashes the score in the given color, then restores its original color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_finished.png?v=1" width="407" alt="When Score color has finished fading ?">

**When Score color has finished fading** — runs once when a score fade reaches its target.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_get.png?v=1" width="184" alt="Score Bar 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set.png?v=1" width="293" alt="Score Bar 1 set to 255">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change.png?v=1" width="302" alt="Score Bar 1 change by 1">

**Score Bar [1/2]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes a playfield score bar's binary pattern (`%00000000`-`%11111111`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_units.png?v=1" width="238" alt="Score Bar 1 units">

**Score Bar [1/2] units** — the number of bits set in the bar pattern (0 to 8).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_health.png?v=1" width="364" alt="Score Bar 1 change health by 1">

**Score Bar [1/2] change health by [n]** — grows/shrinks a health-style bar.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_lives.png?v=1" width="355" alt="Score Bar 1 change lives by 1">

**Score Bar [1/2] change lives by [n]** — adds/removes dots from a lives-style bar.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_color_set.png?v=1" width="457" alt="Score bars: set color to">

**Score bars: set color to [color]** — gives the score bars one flat color instead of the score color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_health.png?v=1" width="399" alt="Score Bar 1 set health to 8 (0-8)">

**Score Bar [1/2] set health to [0-8]** — fills a bar with a solid block of the given width.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_lives.png?v=1" width="391" alt="Score Bar 1 set lives to 3 (0-4)">

**Score Bar [1/2] set lives to [0-4]** — fills a bar with evenly spaced dots.

## Data

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element.png?v=2" width="416" alt="Data table BG1 at index 0">

**Data table [name] at index [n]** — reads a value from a Data tab table.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element_by_id.png?v=1" width="354" alt="Data table ID 1 at index 0">

**Data table ID [n] at index [n]** — same lookup, by table ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit.png?v=2" width="517" alt="Data table BG1 bit 0 at index 0">

**Data table [name] bit [0-7] at index [n]** — checks one bit of a table value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit_by_id.png?v=1" width="455" alt="Data table ID 1 bit 0 at index 0">

**Data table ID [n] bit [0-7] at index [n]** — same bit check, by table ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size.png?v=2" width="369" alt="Size of data table BG1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size_by_id.png?v=1" width="299" alt="Size of data table ID 1">

**Size of data table [name]** / **Size of data table ID [n]** — number of values in the table.

## Text

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named.png?v=2" width="299" alt="Show text Default">

**Show text [name]** — displays a Text tab message in place of the score, scrolling if too long.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id.png?v=1" width="204" alt="Show text ID 1">

**Show text ID [n]** — same, with the message chosen by its position on the Text tab (1 = first).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show.png?v=1" width="256" alt="Show text HELLO WORLD!">

**Show text [free-typed text]** — same, with text typed directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_row.png?v=1" width="337" alt="Show text row 1 HELLO WORLD!">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_row.png?v=2" width="380" alt="Show text row 1 Default">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_row.png?v=1" width="276" alt="Show text row 1 ID 1">

**Show text row [1/2] [name]** / **...ID [n]** / **...[free-typed text]** — writes only one row, using the first line of the message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear.png?v=1" width="149" alt="Clear text">

**Clear text** — clears the currently displayed message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear_after.png?v=1" width="319" alt="Clear text after 60 frames">

**Clear text after [n] frames** — clears the shown text after n frames (1 to 255).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_blink.png?v=1" width="534" alt="Blink text forever, or 3 times, then clear text">

**Blink text [ ] forever, or [n] times, then clear text [ ]** — blinks the text forever or n times (1 to 16), optionally clearing it at the end.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_scroll.png?v=1" width="771" alt="Scroll text HELLO WORLD! every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_scroll.png?v=2" width="815" alt="Scroll text Default every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_scroll.png?v=1" width="727" alt="Scroll text ID 1 every 20 frames, wait 30 at limits false start at end">

**Scroll text [name]** / **...ID [n]** / **...[free-typed text]** — like Show, with fields for scroll speed and pause at the ends.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_control.png?v=1" width="229" alt="Text scroll Start">

**Text scroll [Start/Pause/Unpause/Stop/Restart]** — controls the scrolling of the message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_at.png?v=1" width="300" alt="Is text scroll at Left ?">

**Is text scroll at [Left/Right]?** — true while the scroll is paused at that end.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_line_scroll_up.png?v=1" width="317" alt="Scroll text lines up 1 line">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_line_scroll_down.png?v=1" width="335" alt="Scroll text lines down 1 line">

**Scroll text lines up/down [1 line/2 lines]** — shows an earlier or later line of a message with more than 2 lines.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_end_icon_visible.png?v=1" width="175" alt="End of text?">

**End of text?** — true while the end-of-message icon is showing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_cursor_visible.png?v=1" width="282" alt="Text scroll cursor show">

**Text scroll cursor [show/hide]** — shows or hides the scroll cursor at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_color.png?v=1" width="439" alt="Text set row 1 color to ( Color )">

**Text set [row 1/row 2/both] color to [color]** — sets the message color for the chosen row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_cursor_color.png?v=1" width="490" alt="Text set scroll cursor color to ( Color )">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_end_icon_color.png?v=1" width="446" alt="Text set end icon color to ( Color )">

**Text set scroll cursor color to [color]** / **Text set end icon color to [color]** — sets the color of that indicator.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_set_background.png?v=1" width="463" alt="Text set background color to">

**Text set background color to [color]** — sets the background color of the text rows while the game runs.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_fade_to.png?v=1" width="574" alt="Fade Text color to ( Color ) over 30 frames">

**Fade Text color to [color] over [n] frames** — fades the message color toward a target.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_fade_finished.png?v=1" width="398" alt="When Text color has finished fading ?">

**When Text color has finished fading** — runs once when a text fade reaches its target.

## Sound

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_play.png?v=2" width="565" alt="Play sound effect Kick on Ch0">

**Play sound effect [name] on [channel] [loop]** — plays a Sound tab preset on channel 0 or 1, repeating if loop is ticked.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/simple_sound_set.png?v=2" width="656" alt="Play sound 0/11 No sound (silent). with frequency 31 , volume 15 and duration 20 on Ch0">

**Play sound [type] with frequency [n], volume [n] and duration [n] on [channel] [loop]** — plays a one-off sound with the given settings.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_stop.png?v=1" width="299" alt="Stop sound on channel 0">

**Stop sound on [channel]** — silences the sound playing on the channel.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_max_volume.png?v=1" width="317" alt="Set max sound volume to 15">

**Set max sound volume to [0-15]** — sets the loudest volume any sound or note can use (15 = no limit).

### AtariVox speech

The [AtariVox](https://store.atariage.com/products/atarivox-speech-synthesizer) is a speech chip in the Player 2 controller port; the Player 2 joystick cannot be used with it.

Each saying block can speak **now** or **after the current phrase** (a queue of two); a project can have at most 254 phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_text.png?v=3" width="666" alt="AtariVox say text Example message now">

**AtariVox say text [message]** — speaks a message from the [Text](Text) tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_card.png?v=3" width="400" alt="AtariVox say text card ID 1 now">

**AtariVox say text card ID [number]** — speaks the Text card with that ID, chosen at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_number.png?v=3" width="330" alt="AtariVox say number 10 now">

**AtariVox say number [value]** — speaks a number from 0 to 255 as words.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say.png?v=3" width="667" alt="AtariVox say phonemes HE EH LE OWWW now">

**AtariVox say phonemes [words]** — speaks a phrase of sounds separated by spaces. The words are:

| Kind | Words | What they do |
| --- | --- | --- |
| Allophones | IY, IH, EH, AY, UW, OWWW, MM, SO, HE and so on | The sounds of speech. HE EH LE OWWW is "hello". |
| Sound effects | R0 to R9, A0 to A9, B0 to B9, C0 to C9, D0 to D11, M0, M1, M2 | R robot, A alarm, B beeps, C biological, D tones, M0 sonar ping, M1 pistol shot, M2 "wow". |
| Pauses | PAUSE30, PAUSE60, PAUSE90, PAUSE200, PAUSE700, PAUSE1000 | A silence of that many milliseconds. |
| Speech changes | FAST, SLOW, STRESS, RELAX | Change how the words after them are spoken. |
| Settings | VOLUME n, SPEED n, PITCH n, BEND n, DELAY n | A number from 0 to 254 after the word. |
| Any byte | #n | The byte n (0 to 254) as it is. |

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_voice.png?v=3" width="367" alt="AtariVox set volume (0-127) to 90">

**AtariVox set [volume / speed / pitch / bend] to [number]** — changes the voice for later phrases (volume 0-127, speed 0-127, pitch 0-255, bend 0-15).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice.png?v=1" width="303" alt="AtariVox use voice">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice_id.png?v=1" width="285" alt="AtariVox use voice ID 1">

**AtariVox use voice [voice]** / **AtariVox use voice ID [n]** — switches to a voice from the [Vox](Vox) tab for later phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_stop.png?v=3" width="302" alt="AtariVox stop sending speech">

**AtariVox stop sending speech** — stops sending the rest of the current phrase.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_busy.png?v=3" width="389" alt="AtariVox is still being sent a phrase">

**AtariVox is still being sent a phrase** — true while a phrase is still being sent to the chip.

#### AtariVox memory

An AtariVox also holds a 32 KB memory chip for data kept between plays.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_save.png?v=3" width="562" alt="AtariVox memory: save 0 in slot 0">

**AtariVox memory: save [value] in slot [number]** — saves a byte (0-255) in a slot from 0 to 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_load.png?v=3" width="597" alt="AtariVox memory: load slot 0 into item">

**AtariVox memory: load slot [number] into [variable]** — reads a slot into a variable; a slot never saved holds 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_check.png?v=1" width="461" alt="AtariVox memory: is there a memory? set item">

**AtariVox memory: is there a memory? set [variable]** — sets the variable to 1 if a memory is plugged in, else 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_add.png?v=1" width="585" alt="AtariVox high scores: add the score, set item to its place">

**AtariVox high scores: add the score, set [variable] to its place** — adds the score to the top-10 table and sets the variable to its place (1-10), or 0 if not placed.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_get.png?v=1" width="603" alt="AtariVox high scores: put place 1 of the table in the score">

**AtariVox high scores: put place [n] of the table in the score** — puts the score at that place (1 = best) into the score.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_clear.png?v=1" width="381" alt="AtariVox high scores: clear the table">

**AtariVox high scores: clear the table** — sets all 10 places to 0.

In the editor the memory lasts until the page is closed.

## Music

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song.png?v=2" width="280" alt="Play song Title Screen Loop true">

**Play song [name]** — starts a Music tab song; plays once if Loop is off.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song_by_id.png?v=1" width="246" alt="Play song 1 Loop true">

**Play song [id]** — same, with the song chosen by ID at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing.png?v=2" width="282" alt="Song Title Screen is playing">

**Song [name] is playing** — true while that song is current, including paused.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing_by_number.png?v=1" width="274" alt="Song ID 1 is playing">

**Song ID [n] is playing** — same, with the song chosen by ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_stop_song.png?v=1" width="178" alt="⏹ Stop music">

**Stop music** — stops playback; Play song restarts from the beginning.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_pause_song.png?v=1" width="158" alt="Pause music">

**Pause music** — freezes playback until Unpause music.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_unpause_song.png?v=1" width="176" alt="Unpause music">

**Unpause music** — resumes paused playback.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped.png?v=1" width="345" alt="⏹ When song has stopped playing ?">

**When song has stopped playing** — runs once when a non-looping song ends.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_id.png?v=2" width="425" alt="⏹ When song has stopped playing Title Screen ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_number.png?v=1" width="390" alt="⏹ When song has stopped playing 1 ?">

**When song has stopped playing [name]** / **...[id]** — same, only for the given song.

---

### Note

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played.png?v=2" width="502" alt="When a note is played by instrument Kick ?">

**When a note is played by instrument [name]** — runs when any channel starts a note with this instrument.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played_by_id.png?v=1" width="414" alt="When a note is played by instrument ID 1 ?">

**When a note is played by instrument ID [n]** — same, with the instrument chosen by ID.

---

### Sequence

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished.png?v=1" width="440" alt="When any sequence chip has finished playing ?">

**When a sequence chip has finished playing** — runs once when any Sequence chip finishes its repeats.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_by_id.png?v=2" width="532" alt="When sequence chip Title Screen ID 1 has finished playing ?">

**When sequence chip ID [n] has finished playing** — same, for that chip position in the named song.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_current_song.png?v=1" width="583" alt="When sequence chip ID 1 has finished playing (current song) ?">

**When sequence chip ID [n] has finished playing (current song)** — same, for the song currently playing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_by_id.png?v=2" width="408" alt="Sequence chip Title Screen ID 1 is playing">

**Sequence chip [song] ID [n] is playing** — true while that song plays and its position is at that chip.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_current_song.png?v=1" width="459" alt="Sequence chip ID 1 is playing (current song)">

**Sequence chip ID [n] is playing (current song)** — true while the current song is at that chip position.

## Event

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_frame_even_odd.png?v=2" width="156" alt="On even frames ? On odd frames ?">

<a id="even-odd-frames"></a>**On even frames** / **On odd frames** — runs different blocks depending on the current frame's parity.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_frame_every_n.png?v=1" width="246" alt="Every 2 frames, plus 0 ?">

<a id="every-n-frames"></a>**Every [n] frames, plus [n]** — runs the connected blocks on a power-of-2 interval, with an optional offset.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_run_once.png?v=1" width="132" alt="▶ Run once ?">

<a id="run-once"></a>**Run once** — runs the connected blocks only the first time reached; skipped every time after.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_comment.png?v=1" width="159" alt="Add Comment">

**[Comment text]** — inserts a comment into the generated code; no effect on the game.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_comment_wrapper.png?v=1" width="159" alt="Add Comment ?">

**[Comment text]** (wrapper) — groups connected blocks under a comment label; everything inside still runs normally.

---

### Function

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_define.png?v=1" width="201" alt="Function myFunction ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_param_get.png?v=1" width="226" alt="Function argument 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_return.png?v=1" width="122" alt="Return 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_call_statement.png?v=1" width="532" alt="Call function No functions defined 0 ? ? ? ? ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/function_call.png?v=1" width="540" alt="Call function No functions defined 0 ? ? ? ? ?">

<a id="define-function"></a>**Define function** / **function parameter** / **return [value]** / **call function (statement)** / **call function (value)** — defines and calls a reusable block that accepts arguments and can return a value.

---

### Label

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/label_define.png?v=1" width="148" alt="Label myLabel ?">

**Label [name]** — a named place that a "Go to label" block can jump to, in the same event, subroutine or function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/label_goto.png?v=3" width="306" alt="Go to label No labels defined">

**Go to label [name]** — jumps to a Label block in the same event, subroutine or function.


---

### State

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_block.png?v=1" width="240" alt="On ▶ System start ?">

**On [System start / Title screen start / Title screen update / Gameplay start / Gameplay update / Gameover start / Gameover update]** — runs the connected blocks when the given event happens.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_change_state.png?v=1" width="291" alt="Change state to Gameover">

<a id="change-state"></a>**Change state to [Title screen / Gameplay / Gameover]** — changes the game's current state.

---

### Subroutine

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_define.png?v=1" width="236" alt="Subroutine mySubroutine ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_call.png?v=1" width="288" alt="Call No subroutines defined">

**Define subroutine** / **Call subroutine** — defines and calls a reusable, parameterless block of code.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_return.png?v=3" width="226" alt="Return from subroutine">

**Return from subroutine** — ends the subroutine early and goes back to its Call block.

## Prefabs

Ready-made example blocks to learn from or build on.
