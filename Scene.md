The Scene tab (alpha) sets up a stage, a level or a menu: choose a playfield, then place the project's sprites on it and give each a color (optional), width and animation. A scene is put on the screen with one block.

Each scene is kept as a card on the [Data](Data) tab. A "Set scene" block builds into ordinary playfield and sprite blocks, so it costs the same ROM.

## The scene cards

- **Scene name** and **Playfield** — the name shown in the "Set scene" list, and the [Playfield](Background) card the scene shows.
- **ID** — the card's number on the Data tab, used by "Set scene" set to ID. Beside it, the scene table's size in ROM: "≈N bytes", about what its values and the jump over them take in one bank that reads it (each bank that reads it has a copy), the bytes the last build measured until you change the table again, or "not in ROM" when no block uses it.
- **Collapse**, **Duplicate this scene**, **Delete** — a deleted scene can be brought back with Undo, like a card on any other tab.
- **Test this scene in the emulator** (the play button) — loads a preview ROM of the scene without touching the project's ROM.
- Drag the left handle to reorder cards; the Columns toggle shows one or several columns. The toolbar has zoom, the pixel grid with XY coordinates, Undo and Redo.
- The **+** button at the bottom adds a scene.

## Placing sprites

Under the card's name fields is the scene view with the sprites on it, and a panel of settings beside it.

- **Add sprite** (the icon buttons above the scene view: add sprite, add trigger, add offset area, add point) — lists the sprites the scene can still take: Player 0, Missile 0, Missile 1 and the Ball, plus enabled virtual players on DPC+. Each sprite appears once.
- Click a sprite's name chip or the sprite to select it, then drag it or use the arrow keys; the **X** and **Y** fields can be typed in.
- **Height** — for a missile or the ball, how many lines tall it is.
- **Color** — a color for the sprite, or clear it to use the picture's colors.
- **Animation** (players) — the [Sprites](Sprites) tab animation shown; **Leave as it is** keeps the current one.
- **Width** — **Leave as it is**, 1, 2, 4 or 8 pixels for a missile or the ball, or a width and copies choice for a player.
- **Facing left** (players) and **Hidden** — flip the picture, or keep the sprite off the screen.
- **Shown only when a variable passes a test** — pick a **Variable**, the whole variable or one **Bit** of it, and the **Test** (=, not =, <, <=, >, >=) and **Value**, or whether the bit **Is** 1 or 0. It is tested when the scene is set: when the variable fails, the sprite is hidden and moved off the picture.
- **Remove sprite** takes the selected sprite out; the Delete key also removes a selected sprite, trigger or area.

## Triggers

**Add trigger** puts a draggable, resizable rectangle on the scene. Give it a **name** and tick the sprites under **Triggered by**; it fires when one comes in, and not again until it leaves.

**When a sprite touches it** — **Nothing by itself** (the On trigger blocks act), or **Set up a scene**: pick the **Scene to set up**, and with **Put a sprite at a point** put sprites at points of that scene (**Put sprite** / **At point**) instead of where the scene puts them.

**Trigger function/subroutine** — tick it to pick a Subroutine or Function to call when the trigger fires; a Function shows a field per argument.

## Offset areas

**Add offset area** marks a playfield rectangle whose pixels move, like the Playfield offset block (see [Actions](Actions)). Choose the direction, size, **How often** and **+ frames**; **Remove offset area** deletes it.

## Points

**Add point** puts a named place on the scene, dragged like a sprite. Give it a **Point name** (the Scene point blocks pick it by name, so scenes can reuse names), set its **X** and **Y**, and pick a sprite under **Move to it when the scene is set** to put that sprite there. **Remove point** deletes it.

A scene only sets what it holds: a sprite that is not in the scene is left as it was.

## Blocks

On the Actions tab, the **Scene** category has these blocks:

Scenes are made on the [Scene tab](Scene); the first two blocks put one on the screen.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set.png?v=2" width="371" alt="Set scene name">

**Set scene [name / ID] [scene]** — shows the chosen scene: its playfield and sprites.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set_by_id.png?v=2" width="230" alt="Set scene ID 1">

**Set scene [ID] [n]** — the same block set to ID: the scene with ID n (listed on its card on the [Data](Data) tab).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on.png?v=5" width="496" alt="On trigger name any trigger by any sprite"><br>**On trigger [name / ID] [trigger]** — runs the blocks inside once when a sprite touches that trigger of the showing scene ("any trigger" runs for each).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on_by_number.png?v=4" width="390" alt="On trigger ID 1 of scene ID 0"><br>**On trigger [ID] [n] of scene ID [id]** — the same block set to ID: by trigger number (from 1) and scene ID, which can be variables; scene ID 0 means the showing scene.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_fired.png?v=4" width="460" alt="Trigger any trigger fired"><br>**Trigger [name] fired** — true for one frame when a sprite entered the trigger.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_point_move.png?v=1" width="398" alt="Move Player 0 to scene point Spawn"><br>**Move [sprite] to scene point [name]** — puts the sprite at that point of the showing scene (its X and Y set to the point's). Points are picked by name, so each scene can have the point in a different place.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_point_get.png?v=1" width="283" alt="Scene point Spawn X"><br>**Scene point [name] [X / Y]** — the X or Y of that point of the showing scene, in the numbers the X and Y blocks take; 0 when no scene has the point.

Use the scene blocks where a stage or menu starts.

## Notes

- The tab is an alpha: the preview matches the emulator, but wide pictures and other pfres on DPC+ are not measured yet.
- The scene's data is a Data card saved with the project; change it on the Scene tab, not by editing its numbers.
