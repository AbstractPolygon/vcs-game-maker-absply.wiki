The Sprites tab defines a shared pool of **animations**: named sequences of drawn frames that your game switches between at runtime. Either player can play any animation.

## Toolbar

- See the [Graphic Editor Toolbar](Graphic-Editor-Toolbar) page for a description of graphic editing tool functionality.

&#8203;<img src="https://raw.githubusercontent.com/wiki/AbstractPolygon/vcs-game-maker-absply/images/icon-set/xy-labels.svg?v=3" width="24" height="34" align="top" alt="X,Y labels icon">  
**XY toggle** (**Shift+'**) — shows or hides X,Y coordinate labels on the grid overlay. Only available while the pixel grid is on.

- **Quick color palette** — shown only when per-row sprite colors are on (Options tab): pick a color to paint a frame's row-color strip. Shared with the Background tab.

## Animations

<a id="add-animation"></a>Click the **+** button in the bottom-right corner to add a new animation. Each card has:

- **Animation name** — shown in the "Animation" dropdown wherever you select it in your blocks.
- **ID** — a permanent number, separate from the name or list position. Beside it, the graphic's size in ROM: "≈N bytes" worked out from the picture while you draw, the bytes the last build used until you change it again, or "not in ROM" when the build left it out.
- **Preview scale (1x/2x/4x)** — stretches the frame previews on this tab to show a wider player. Display only; the game is unchanged.
- <a id="single-height"></a>**1 LINE / 2 LINE** — DPC+ and PXE: with 1 LINE each row of the animation is one scanline tall, so it has twice the rows in the same height (the grid shows each row half as tall). 2 LINE is the standard kernel's height.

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

<a id="select-frames"></a>To select several frames, **Ctrl+click** (**Cmd+click** on a Mac) frames outside their pixels to add or remove them, or **Shift+click** to select a run of frames; a plain click selects one. The delete button of a selected frame then deletes them all (one frame is always kept). This works on the Title tab too.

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

On the Actions tab, the **Sprites** category has these blocks:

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

**restart** (checkbox on the two one-step "set animation" blocks) — on (default) starts the animation at its first frame; off continues from the current position.

<a id="animation-loop"></a>**loop** (checkbox on every way of setting an animation) — on (default) replays the animation; off plays it once and stays on the last frame.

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
