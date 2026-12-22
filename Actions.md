The Actions tab is where you build your game's logic with [Blockly](https://developers.google.com/blockly) blocks, organized into categories down the left side (the "toolbox").

<img alt="The Actions tab of a new project, the game running in the emulator" src="images/ui-actions.png" width="800" />

## Drawers

Some categories have drawers inside them that group their blocks. A category with drawers shows an arrow: click the arrow to open or close the drawers with one click, or double-click the category's name. Clicking the name once only shows the blocks that sit directly in the category, so moving between a category and its drawers never folds one by accident. The drawers inside a drawer (such as Sprites > Behaviors > Fire) work the same way. The drawers are in alphabetical order.

- **Input**
  - **Collision** — the Collided, When collision, Sprite overlap and Undo last move blocks.
  - **Joystick** — the Joystick button, direction and fire pattern blocks.
  - **Keypad** — the Keypad key, any key and key ID blocks.
  - **Utility** — the Distance blocks.
- **Title**
  - **Animation** — Animate title screen graphic and its animation finished block.
  - **Behaviors** — **Fade** (the card color fade) and **Scroll** (scroll set, scroll by, scroll reaches the top or bottom and the window height).
  - **Sprites** — the title screen player sprite frame block.
- **Sprites**
  - **Animation** — set animation (by name and ID), animation ID, select, playback and animation finished.
  - **Behaviors** — **Bounce**, **Fade** (the Player color fade), **Fire** (Fire, Stop fired, Fired off screen, Set fired speed, Fire angle), **Gravity** (Accelerate, Decelerate, Gravity, Start / Stop gravity), **Lock** (Lock and Unlock), **Move** (Move to X Y and its arrived block), **Platform** (Platform, the jumping/falling/on the ground/moving check and jumps made) and **Scroll** (scroll with the playfield).
  - **Pooling** — the Sprite pool blocks (DPC+ kernel).
  - **VFX** — display ROM noise and the Player rainbow colors blocks.
- **Playfield**
  - **Behaviors** — **Fade**, **Offset** (Offset and the Playfield gravity blocks) and **Scroll** (Playfield scroll and its colors, position, set row, reset and edge blocks, and the transition).
  - **Collision** — the Playfield collision pixel, column and row blocks.
  - **Draw** — circle, area, pixel, line, fill and terrain, the draw speed, Stop playfield fill and the done blocks.
  - **Utility** — area is clear, get pixel, pixel and sprite conversions and Set sprite priority.
  - **Tile** — Set playfield tile, shown only when the backgrounds are kept as tiles.
  - **VFX** — Shake screen, the Playfield rainbow colors blocks and Change row colors (DPC+).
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

<a id="name-or-id"></a>**name / ID** — the blocks that pick a card (a data table, song, instrument, scene, trigger, animation, voice or Text message) have a **name / ID** dropdown after their label. **name** picks the card from a list; **ID** takes its ID number instead, which can be a number, a variable or a calculation. Projects saved with the older "by ID" blocks open with them turned into these blocks, set to ID.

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

<a id="wait-frames"></a>**wait [n] frames** — pauses for n video frames (about 60 per second). The game keeps running meanwhile: each frame of the wait also runs the When ... collide blocks, and gravity Start and Run once blocks stay as they were.

## Math

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_number.png?v=1" width="67" alt="123">

**[number]** — a number, in decimal, hex (`$1F`) or binary (`%1010`).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_arithmetic.png?v=1" width="156" alt="0 + 0">

**[a] [+ − × ÷ ^ & | ⊕ %] [b]** — arithmetic and bitwise operators: add, subtract, multiply, divide, power, AND, OR, XOR, modulo.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/math_abs_set.png?v=1" width="288" alt="Set i to Absolute value of ?">

**Set [variable] to Absolute value of [n]** — sets a variable to the positive value of a number.

## Variables

Get, set and change blocks for your named variables, made with the "Create variable" button; the count is limited by RAM.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/carry_add.png?v=1" width="238" alt="add 1 to speed, if it wraps past 255">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/carry_subtract.png?v=1" width="293" alt="subtract 1 from speed, if it wraps below 0">

<a id="carry"></a>**add [n] to [variable], if it wraps past 255** / **subtract [n] from [variable], if it wraps below 0** — adds or subtracts 0 to 255, and runs the blocks inside when the variable wraps around (250 + 10 is 4, 3 - 5 is 254): the 6502's carry. For counters, timers and coins that count on in another variable.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/overflow_add.png?v=1" width="231" alt="add 1 to speed, if it goes past 127">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/overflow_subtract.png?v=1" width="293" alt="subtract 1 from speed, if it goes below -128">

<a id="overflow"></a>**add [n] to [variable], if it goes past 127** / **subtract [n] from [variable], if it goes below -128** — the same for a variable read as -128 to 127 (128 to 255 are -128 to -1), for speeds and offsets that go either way: adds or subtracts 0 to 127 and runs the blocks inside when it overflows (120 + 10 comes out -126): the 6502's overflow flag. A number from another block is read as -128 to 127 too, so adding a negative one runs the blocks when it goes below -128.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/variable_negative.png?v=1" width="238" alt="speed is negative">

<a id="negative"></a>**[variable] is negative** — true when the variable, read as -128 to 127, is below 0 (128 to 255): its bit 7, the 6502's negative flag.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/decimal_set.png?v=1" width="363" alt="set decimal counter counter to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/decimal_add.png?v=1" width="363" alt="add 1 to decimal counter counter, if it goes past 99">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/decimal_subtract.png?v=1" width="425" alt="subtract 1 from decimal counter counter, if it goes below 00">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/decimal_get.png?v=1" width="397" alt="decimal counter counter as a number">

<a id="decimal-counter"></a>**Decimal counter** blocks — a variable that counts 00 to 99 in two digits, as the score does (42 is kept as the digits 4 and 2), so it can be shown in two score digits with [Score digits show decimal counter](Score#score-digits-decimal). **set decimal counter [variable] to [0-99]**; **add [0-99] to decimal counter [variable], if it goes past 99** and **subtract ... if it goes below 00** wrap around (95 + 10 is 05, 03 - 5 is 98) and run the blocks inside when they do; **decimal counter [variable] as a number** gives it as an ordinary number 0 to 99, to compare or do math with.

These blocks are in the Variables category after **change by**, set to the variable it shows. They work on every kernel and use no extra variables.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/list_define.png?v=1" width="240" alt="List enemies with 8 items">

<a id="lists"></a>**List [name] with [n] items** — a block that sits loose on the canvas (not inside an event) and makes a list of 1 to 128 numbers (0 to 255), all 0 at the start. Its items are numbered from 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/list_set.png?v=1" width="310" alt="set enemies item 0 to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/list_change.png?v=1" width="336" alt="change enemies item 0 by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/list_get.png?v=1" width="209" alt="enemies item 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/list_length.png?v=1" width="208" alt="length of enemies">

**set [list] item [index] to [value]** / **change [list] item [index] by [value]** / **[list] item [index]** / **length of [list]** — read and change one item, picked by an index that can be a number, a variable or a calculation, and the number of items. The list is picked from a dropdown of the List blocks on the canvas. The index is not checked: an index past the end reads or changes the byte after the list.

On DPC+ (127 playfield rows or fewer, no scrolling background) and PXE the items are in Display RAM; on the standard kernel, and on DPC+ otherwise, they take variable letters next to each other (a list of 8 takes 8 letters), and the build says when there is no room for a list.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation.png?v=3" width="782" alt="Player 0 set animation to name Example1 true restart at frame 1 true loop">

**Player 0/1 set animation to [name / ID] [animation]** — switches the player to an animation, picked by name or (set to ID) by its 0-based list position, which can be a variable; "restart" starts it from **at frame [n]**, and "loop" repeats it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_player_set_animation_id.png?v=2" width="613" alt="Player 0 set animation to ID 0 true restart at frame 1 true loop">

**Player 0/1 set animation to [ID] [n]** — the same block set to ID, with "restart" and "loop" options.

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

The **angle** runs clockwise from Up; an out-of-range value uses the **default** direction. **16 directions** doubles the angle resolution, and **any direction** takes an angle of 0-255 for a full turn (0 up, 64 right, 128 down, 192 left; no default, and every angle moves at the same speed).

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

#### Gravity

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_accelerate.png?v=1" width="1013" alt="Start Accelerate Player 0 toward direction 0 by 1 , max speed 10 false 16 directions false Fine">

**Accelerate [object] toward direction [dir] by [rate], max speed [n] [8 directions / 16 directions / any direction]** — accelerates the object toward a direction each frame, up to max speed. With **any direction** the direction is 0-255, a full turn (0 up, 64 right, 128 down, 192 left).

**Stop accelerating [object]** — stops accelerating; existing velocity keeps moving the object.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_inertia_decelerate.png?v=1" width="499" alt="Start Decelerate Player 0 by 1 false Fine">

**Decelerate [object] by [rate]: [Start/Stop]** — Start applies friction toward 0 each frame until Stop.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_gravity.png?v=2" width="1395" alt="Start Player 0 gravity 3 max fall speed 4 bounce keeps 100% pull toward direction 128 stop at playfield use pixel width">

**[Start/Stop] [object] gravity [n] max fall speed [n] bounce keeps [%] pull toward direction [n] stop at playfield [ ] use pixel width [ ]** — pulls the object, its fall speed growing by n eighths of a pixel each frame up to the maximum (pixels a frame). Pull toward direction turns the pull (a full turn is 256, 128 is down). Stop at playfield (pulling down only) lands the object flush on lit playfield pixels; use pixel width makes its box as wide as the sprite's drawn columns.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/object_gravity_control.png?v=1" width="321" alt="Start gravity Player 0">

**[Start / Stop] gravity [object]** — turns the gravity a Gravity block gave the object on again (from a fall speed of 0) or off. Inside a When collision block it can take the **Colliding sprite**.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bitpair_get.png?v=1" width="310" alt="bits 0-1 of player0size">

**bits [0-1 / 2-3 / 4-5 / 6-7] of [variable]** — a number 0 to 3 from two bits side by side.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/bitpair_set.png?v=1" width="402" alt="set bits 0-1 of player0size to 0">

**set bits [0-1 / 2-3 / 4-5 / 6-7] of [variable] to [number]** — sets two bits of a variable to 0-3, leaving the other bits alone. Two 0s and 1s (like 10) are read as the bits; above 3 is 3.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/system_variable_get.png?v=2" width="184" alt="player0size">

**[built-in variable]** — reads a built-in batari Basic variable, or one made by the project's blocks.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_set.png?v=2" width="372" alt="Display RAM area 1 byte 0 set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_change.png?v=2" width="399" alt="Display RAM area 1 byte 0 change by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/display_ram_get.png?v=2" width="281" alt="Display RAM area 1 byte 0">

**Display RAM area [1-6] byte [0-127] set to [n]** / **change by [n]** / **Display RAM area [1-6] byte [0-127]** — DPC+ only: six 128-byte display memory areas used as extra variables; unavailable with over 127 playfield rows or a scrolling background.

---

### Collision

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_get.png?v=3" width="629" alt="Collided Player 0 and Player 0 false use box whole sprite">

**Collided [object] and [object] [ ] use box [whole sprite / 8x8 / 8x4 / 8x2]** — true if two objects collided; use box tests the sprite's whole box, or only its lowest 8, 4 or 2 lines. DPC+ adds Players 2 to 9. The first dropdown also has **Any sprite** and **Player sprites** (the players only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/collision_when.png?v=1" width="647" alt="When Player 0 and Player 1 collide use box whole sprite">

<a id="when-collision"></a>**When [object] and [object] collide [ ] use box [...]** — runs the blocks inside once, in the frame the two objects start to collide, and again only after they were apart. **Any sprite** in the first dropdown takes any sprite, and **Player sprites** only the players (Player 0 and Player 1, on DPC+ also Players 2 to 9). With several sprites the blocks inside run once for each sprite that collided. The blocks inside can name the **Colliding sprite** in place of a sprite: Player get, set and change, size, mask, animation playback, ROM noise and rainbow colors; Missile get, set, change and size; Seek to, Gravity, Start / Stop gravity, Bounce, Stop fire, Accelerate, Decelerate and Scroll with playfield. Put it in code that runs every frame.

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

## Playfield

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_select.png?v=3" width="263" alt="Playfield Title-Screen">

**Playfield [name]** (statement form) — sets the displayed background directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set.png?v=3" width="453" alt="Playfield set to ( Playfield Title-Screen)">

**Playfield set to [selection]** — updates the currently displayed background.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_select.png?v=3" width="255" alt="Playfield Title-Screen">

**Playfield [name]** — looks up a background by name and reports its number, for "Background set to."

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_color.png?v=2" width="445" alt="Playfield set Background color to 20">

**Playfield set [Background/Playfield] color to [color]** — sets the background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_color.png?v=2" width="294" alt="Get Background color">

**Get [Background/Playfield] color** — reads the current background or playfield color.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_area_centered.png?v=1" width="1000" alt="Playfield Set area centered at X 16 Y 10 width 6 height 4 padding 0">

Parts of the rectangle outside the playfield are ignored. It can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_resolution.png?v=2" width="272" alt="Playfield height (rows)">

**Playfield height (rows)** — the playfield's row count (Superchip pfres if enabled, otherwise 11).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_set_dpc_plus_row_height.png?v=1" width="433" alt="Set playfield row height to 2 scanlines">

**Set playfield row height to [n] scanlines** — DPC+ only: sets how many scanlines tall each playfield row is; run it once at the start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_clear.png?v=3" width="193" alt="Playfield clear">

**Playfield clear** — turns off every playfield pixel at once.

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

**Playfield offset [alternate rows left and right / alternate rows right and left / all left / all right / wrap left / wrap right / alternate columns up and down / alternate columns down and up / all up / all down / wrap up / wrap down] [whole playfield]** — shifts playfield pixels one pixel per run in the chosen direction. All left / all right carry a pixel leaving a row on into the next row; wrap left / wrap right bring it back at the other end of the same row; up and down bring the row leaving one edge back in at the other; untick whole playfield to limit it to an area. Standard kernel and DPC+.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_gravity.png?v=1" width="644" alt="Playfield gravity whole playfield fall one row every 2 frames">

<a id="playfield-gravity"></a>**Playfield gravity [ ] whole playfield fall one row every [n] frames** — makes floating playfield pixels fall until they land on a lit pixel or the bottom row, on the whole playfield or (unticked) in an area. 0 frames drops them all at once; otherwise they move down one row every n frames. On DPC+ the coprocessor does it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_gravity_done.png?v=1" width="263" alt="Playfield gravity done">

**Playfield gravity done** — true when no playfield gravity is running or waiting (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_when_gravity_done.png?v=1" width="325" alt="When playfield gravity is done">

**When playfield gravity is done** — runs the blocks inside once, in the frame after the pixels have landed. Put it in code that runs every frame.

---

#### Scroll

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_transition.png?v=1" width="512" alt="Playfield transition to background scrolling Up">

**Playfield transition to [background] scrolling [Up/Down]** — starts scrolling another background in over the current one; Playfield scroll blocks moving the same way bring it in row by row. Works on the standard kernel, DPC+ and PXE.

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

**Find playfield pixel [Player 0/1, Missile 0/1, Ball] collided with, moving in direction [n]** — finds which playfield pixel a sprite just hit; use it right after a collision check, then read the column (0-31; 0-39, 0-63 or 0-119 with a wider PXE playfield) and row blocks.

The column and row read 255 when nothing new was hit: when the sprite has a **Bounce** block, from the second frame of the same collision on, so a hit counts once. Leave 255 out of a check such as "column > 20" (column > 20 and column < 255).

The direction is 0-7 clockwise from Up (0 Up, 2 Right, 4 Down, 6 Left); 255 means no direction.

It checks the cells the sprite touches, then the neighboring ones, and keeps the first lit pixel.

Combine it with **Playfield [Set/Clear/Flip] pixel** to, for example, shoot holes in a wall.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_column.png?v=2" width="298" alt="Playfield collision column">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_collision_pixel_row.png?v=2" width="272" alt="Playfield collision row">

**Playfield collision column** / **Playfield collision row** — the pixel found by the last "Find playfield pixel" block that ran. Only meaningful right after it runs in the same frame.

---

### Draw

The Draw blocks share one drawing engine: their work waits in a queue and is drawn at the end of the frame while there is time left, so a big shape is spread over several frames and the screen does not roll. On DPC+ the coprocessor draws circles and terrain.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_fill_circle.png?v=4" width="1329" alt="Playfield Set circle at X 16 Y 5 radius 4 padding the same on all sides 0 over several frames keep it round on short rows">

**Playfield [Set / Clear / Flip] circle at X [x] Y [y] radius [r] padding [the same on all sides / separate for each side] [ ] over several frames [ ] keep it round on short rows** — sets, clears or flips playfield pixels within the radius (up to 15) of the center; padding leaves edge columns and rows alone (top and bottom up to 255 rows, left and right up to 15). Keep it round adds rows on playfields with short rows so the circle looks round.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill.png?v=1" width="404" alt="Playfield Fill from X 0 Y 0">

**Playfield [Fill / Erase] from X [x] Y [y]** — Fill sets every off pixel joined to that pixel (up, down, left or right) up to the lit pixels; Erase clears every lit pixel joined to it.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill_stop.png?v=1" width="229" alt="Stop playfield fill">

**Stop playfield fill** — stops the fill being drawn and drops the fills waiting in the queue.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_flood_fill_done.png?v=1" width="237" alt="Playfield fill done">

**Playfield fill done** — true when no fill is being drawn or waiting (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_generate_terrain.png?v=1" width="1047" alt="Playfield generate terrain on bottom height min 3 max 6 roughness 2 overhangs 0 caves 0 tile">

**Playfield generate terrain on [bottom / top / left / right] height min [n] max [n] roughness [0-8] overhangs [0-4] caves [0-4] [ ] tile** — random ground along an edge, between the two heights. Overhangs are ledges with a gap below; tile makes the end of the edge come back to the height of its start.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_generate_terrain_done.png?v=1" width="317" alt="Playfield all terrain done">

**Playfield [side] terrain done** — true for one frame, the one after the terrain of that side is finished (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_when_terrain_done.png?v=1" width="380" alt="When playfield all terrain is done">

**When playfield [side] terrain is done** — runs the blocks inside once, in the frame after that terrain is finished. Put it in code that runs every frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_draw_speed.png?v=1" width="486" alt="Set playfield draw speed to 0 steps per frame">

**Set playfield draw speed to [n] steps per frame** — how many steps (a pixel or a row) of drawing each frame may take, 1 to 15; 0 draws as fast as the frame allows. Lower is slower, so the picture builds up over more frames.

---

### Utility

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_area_clear.png?v=2" width="596" alt="Playfield area from X 0 Y 0 to X 3 Y 3 is clear">

**Playfield area from X [x1] Y [y1] to X [x2] Y [y2] is clear** — true when every playfield pixel in the rectangle is off; slow for big areas, and can't be used inside a custom function.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_get_pixel.png?v=2" width="424" alt="Playfield get pixel at X 0 and Y 1">

**Playfield get pixel at X [x] and Y [y]** — reads a single playfield pixel (if-statement only).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_pixel_to_sprite.png?v=4" width="299" alt="Convert playfield X 0 to single-wide sprite">

**Convert playfield [X/Y] [n] to [single-wide sprite/double/quad-wide sprite]** — converts a playfield column/row to the matching sprite coordinate; the optional column socket (0-31) picks the column for DPC+ Y conversions.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_sprite_to_pixel.png?v=4" width="398" alt="Convert single-wide sprite X 0 to playfield">

**Convert [single-wide sprite/double/quad-wide sprite] [X/Y] [n] to playfield** — converts a sprite coordinate to the matching playfield column/row.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/sprite_priority_set.png?v=1" width="510" alt="Sprite priority Sprites above playfield (default)">

**Sprite priority [Sprites above playfield / Playfield above sprites]** — whether the playfield/ball draw in front of or behind sprites.

---

### Tile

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/background_change_row_colors.png?v=1" width="427" alt="Change Playfield row colors by 16">

<a id="change-row-colors"></a>**Change [Playfield / Background] row colors by [n]** — DPC+ only: adds a number to the color of every row. 16 is the next hue at the same brightness, so inside an Every x frames block the rows cycle through the hues (palette cycling). Needs per-row colors on in the Options tab.

## Scene

Scenes are made on the [Scene tab](Scene); these two blocks put one on the screen.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set.png?v=2" width="371" alt="Set scene name">

**Set scene [name / ID] [scene]** — shows the chosen scene: its playfield and sprites.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set_by_id.png?v=2" width="230" alt="Set scene ID 1">

**Set scene [ID] [n]** — the same block set to ID: the scene with ID n (listed on its card on the [Data](Data) tab).

Use them where a stage or menu starts.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_point_move.png?v=1" width="398" alt="Move Player 0 to scene point Spawn">

**Move [sprite] to scene point [name]** — puts the sprite at that point of the showing scene (see Points on the [Scene](Scene) page).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_point_get.png?v=1" width="283" alt="Scene point Spawn X">

**Scene point [name] [X / Y]** — the X or Y of that point of the showing scene; 0 when no scene has the point.

## Score

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_get.png?v=1" width="113" alt="Score">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_set.png?v=1" width="204" alt="Score set to 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_change.png?v=1" width="230" alt="Score change by 1">

**Score** / **Score set to [n]** / **Score change by [n]** — reads, sets, or adds to the six-digit score.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_layout_set.png?v=1" width="335" alt="Set score layout to 3 + 3">

<a id="score-layout"></a>**Set score layout to [one score / 3 + 3 / 4 + 2 / 5 + 1]** — switches how the score shows while the game runs: one six-digit score or two scores. The Score tab's layout shows first. Standard and DPC+ kernels.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_left_get.png?v=1" width="157" alt="Score left">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_left_set.png?v=1" width="248" alt="Score left set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_left_change.png?v=1" width="274" alt="Score left change by 1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_right_get.png?v=1" width="166" alt="Score right">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_right_set.png?v=1" width="257" alt="Score right set to 0">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_right_change.png?v=1" width="283" alt="Score right change by 1">

**Score left** / **Score right** and their **set to [n]** / **change by [n]** — read, set or add to one side of a two-score layout, 0 to 255 (a larger side reads 255). They follow the layout showing, and a change never carries into the other side.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digits_decimal_set.png?v=1" width="530" alt="Score digits 1 and 2 show decimal counter counter">

<a id="score-digits-decimal"></a>**Score digits [1 and 2 / 3 and 4 / 5 and 6] show decimal counter [variable]** — shows a [decimal counter](#decimal-counter) (00 to 99) in two score digits.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element.png?v=3" width="408" alt="Data table name BG1 at index 0">

**Data table [name / ID] [table] at index [n]** — reads a value from a Data tab table, picked by name or (set to ID) by its ID number, which can be a variable or a calculation.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element_by_id.png?v=2" width="372" alt="Data table ID 1 at index 0">

**Data table [ID] [n] at index [n]** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit.png?v=3" width="509" alt="Data table name BG1 bit 0 at index 0">

**Data table [name / ID] [table] bit [0-7] at index [n]** — checks one bit of a table value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit_by_id.png?v=2" width="473" alt="Data table ID 1 bit 0 at index 0">

**Data table [ID] [n] bit [0-7] at index [n]** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size.png?v=3" width="353" alt="Size of data table name BG1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size_by_id.png?v=2" width="317" alt="Size of data table ID 1">

**Size of data table [name / ID] [table]** — number of values in the table (set to name, then to ID).

## Text

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named.png?v=3" width="371" alt="Show text name Example message">

**Show text [name / ID] [message]** — displays a Text tab message in place of the score, scrolling if too long.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id.png?v=2" width="230" alt="Show text ID 1">

**Show text [ID] [n]** — the same block set to ID, with the message chosen by its position on the Text tab (1 = first).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show.png?v=1" width="256" alt="Show text HELLO WORLD!">

**Show text [free-typed text]** — same, with text typed directly.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_row.png?v=1" width="337" alt="Show text row 1 HELLO WORLD!">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_row.png?v=3" width="452" alt="Show text row 1 name Example message">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_row.png?v=2" width="311" alt="Show text row 1 ID 1">

**Show text row [1/2] [name / ID] [message]** / **...[free-typed text]** — writes only one row, using the first line of the message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear.png?v=1" width="149" alt="Clear text">

**Clear text** — clears the currently displayed message.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear_after.png?v=1" width="319" alt="Clear text after 60 frames">

**Clear text after [n] frames** — clears the shown text after n frames (1 to 255).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_blink.png?v=1" width="534" alt="Blink text forever, or 3 times, then clear text">

**Blink text [ ] forever, or [n] times, then clear text [ ]** — blinks the text forever or n times (1 to 16), optionally clearing it at the end.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_blink_done.png?v=1" width="290" alt="When text blinking is done">

**When text blinking is done** — runs the blocks inside once, in the frame after a Blink text block with a number of times has finished. Put it in code that runs every frame.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_scroll.png?v=1" width="771" alt="Scroll text HELLO WORLD! every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named_scroll.png?v=3" width="887" alt="Scroll text name Example message every 20 frames, wait 30 at limits false start at end">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id_scroll.png?v=2" width="745" alt="Scroll text ID 1 every 20 frames, wait 30 at limits false start at end">

**Scroll text [name / ID] [message]** / **...[free-typed text]** — like Show, with fields for scroll speed and pause at the ends.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_change_color.png?v=1" width="355" alt="Text change row 1 color by 16">

**Text change [row 1 / row 2] color by [n]** — adds a number to the text color; 16 is the next hue, so inside an Every x frames block it cycles the color.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_text.png?v=4" width="738" alt="AtariVox say text name Example message now">

**AtariVox say text [name / ID] [message]** — speaks a message from the [Text](Text) tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_card.png?v=4" width="374" alt="AtariVox say text ID 1 now">

**AtariVox say text [ID] [number]** — the same block set to ID: speaks the Text card with that ID, chosen at runtime.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice.png?v=2" width="375" alt="AtariVox use voice name Default">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice_id.png?v=2" width="304" alt="AtariVox use voice ID 1">

**AtariVox use voice [name / ID] [voice]** — switches to a voice from the [Vox](Vox) tab for later phrases.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song.png?v=3" width="405" alt="Play song name Title Screen Loop true">

**Play song [name / ID] [song]** — starts a Music tab song; plays once if Loop is off.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song_by_id.png?v=2" width="290" alt="Play song ID 1 Loop true">

**Play song [ID] [n]** — the same block set to ID, with the song chosen by ID at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing.png?v=3" width="407" alt="Song name Title Screen is playing">

**Song [name / ID] [song] is playing** — true while that song is current, including paused.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing_by_number.png?v=2" width="292" alt="Song ID 1 is playing">

**Song [ID] [n] is playing** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_stop_song.png?v=1" width="178" alt="⏹ Stop music">

**Stop music** — stops playback; Play song restarts from the beginning.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_pause_song.png?v=1" width="158" alt="Pause music">

**Pause music** — freezes playback until Unpause music.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_unpause_song.png?v=1" width="176" alt="Unpause music">

**Unpause music** — resumes paused playback.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped.png?v=1" width="345" alt="⏹ When song has stopped playing ?">

**When song has stopped playing** — runs once when a non-looping song ends.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_id.png?v=3" width="550" alt="⏹ When song has stopped playing name Title Screen ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_number.png?v=2" width="435" alt="⏹ When song has stopped playing ID 1 ?">

**When song has stopped playing [name / ID] [song]** — same, only for the given song (set to name, then to ID).

---

### Note

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played.png?v=3" width="574" alt="When a note is played by instrument name Kick ?">

**When a note is played by instrument [name / ID] [instrument]** — runs when any channel starts a note with this instrument.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played_by_id.png?v=2" width="443" alt="When a note is played by instrument ID 1 ?">

**When a note is played by instrument [ID] [n]** — the same block set to ID.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_frame_every_x.png?v=1" width="184" alt="Every 8 frames">

<a id="every-x-frames"></a>**Every [x] frames** — runs the blocks inside the first time it is reached and then every x times (x frames in code that runs every frame), x from 1 to 255. A power of two uses the frame counter; any other x takes a byte.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_run_once.png?v=1" width="132" alt="▶ Run once ?">

<a id="run-once"></a>**Run once** — runs the connected blocks only the first time reached; skipped every time after. It can hold **wait [n] frames** blocks, and a project can have several of them.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/event_restart.png?v=1" width="164" alt="Restart console">

<a id="restart-console"></a>**Restart console** — starts the game again as if the console was just switched on: the variables are cleared and the frame count starts over. No block goes after it.

---

### Subroutine

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_define.png?v=1" width="236" alt="Subroutine mySubroutine ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_call.png?v=1" width="288" alt="Call No subroutines defined">

**Define subroutine** / **Call subroutine** — defines and calls a reusable, parameterless block of code.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/subroutine_return.png?v=3" width="226" alt="Return from subroutine">

**Return from subroutine** — ends the subroutine early and goes back to its Call block.

## Prefabs

Ready-made example blocks to learn from or build on.
