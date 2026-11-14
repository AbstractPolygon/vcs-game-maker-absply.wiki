The Scene tab (alpha) sets up a stage, a level or a menu: choose a playfield, then place the project's sprites on it and give each a color (optional), width and animation. A scene is put on the screen with one block.

Each scene is kept as a card on the [Data](Data) tab. A "Set scene" block builds into ordinary playfield and sprite blocks, so it costs the same ROM.

## The scene cards

- **Scene name** and **Playfield** — the name shown in the "Set scene" list, and the [Playfield](Background) card the scene shows.
- **ID** — the card's number on the Data tab, used by "Set scene by ID".
- **Collapse**, **Duplicate this scene**, **Delete** — a deleted scene can be brought back with Undo, like a card on any other tab.
- **Test this scene in the emulator** (the play button) — loads a preview ROM of the scene without touching the project's ROM.
- Drag the left handle to reorder cards; the Columns toggle shows one or several columns. The toolbar has zoom, the pixel grid with XY coordinates, Undo and Redo.
- The **+** button at the bottom adds a scene.

## Placing sprites

Under the card's name fields is the scene view with the sprites on it, and a panel of settings beside it.

- **Add sprite** — lists the sprites the scene can still take: Player 0, Missile 0, Missile 1 and the Ball, plus enabled virtual players on DPC+. Each sprite appears once.
- Click a sprite's name chip or the sprite to select it, then drag it or use the arrow keys; the **X** and **Y** fields can be typed in.
- **Height** — for a missile or the ball, how many lines tall it is.
- **Color** — a color for the sprite, or clear it to use the picture's colors.
- **Animation** (players) — the [Sprites](Sprites) tab animation shown; **Leave as it is** keeps the current one.
- **Width** — **Leave as it is**, 1, 2, 4 or 8 pixels for a missile or the ball, or a width and copies choice for a player.
- **Facing left** (players) and **Hidden** — flip the picture, or keep the sprite off the screen.
- **Remove sprite** takes the selected sprite out; the Delete key also removes a selected sprite, trigger or area.

## Triggers

**Add trigger** puts a draggable, resizable rectangle on the scene. Give it a **name** and tick the sprites under **Triggered by**; it fires when one comes in, and not again until it leaves.

**Trigger function/subroutine** — tick it to pick a Subroutine or Function to call when the trigger fires; a Function shows a field per argument.

## Offset areas

**Add offset area** marks a playfield rectangle whose pixels move, like the Playfield offset block (see [Actions](Actions)). Choose the direction, size, **How often** and **+ frames**; **Remove offset area** deletes it.

A scene only sets what it holds: a sprite that is not in the scene is left as it was.

## Blocks

On the Actions tab, the **Scene** category has these blocks:

Scenes are made on the [Scene tab](Scene); these two blocks put one on the screen.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set.png?v=1" width="299" alt="Set scene">

**Set scene [scene]** — shows the chosen scene: its playfield and sprites.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/scene_set_by_id.png?v=1" width="230" alt="Set scene by ID 1">

**Set scene by ID [n]** — same, for the scene with ID n (listed on its card on the [Data](Data) tab).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on.png?v=4" width="424" alt="On trigger any trigger"><br>**On trigger [name]** — runs the blocks inside once when a sprite touches that trigger of the showing scene ("any trigger" runs for each).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on_by_number.png?v=3" width="407" alt="On trigger number 1 of scene ID 0"><br>**On trigger number [n] of scene ID [id]** — the same by trigger number (from 1) and scene ID, which can be variables; scene ID 0 means the showing scene.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_fired.png?v=4" width="460" alt="Trigger any trigger fired"><br>**Trigger [name] fired** — true for one frame when a sprite entered the trigger.

Use the scene blocks where a stage or menu starts.

## Notes

- The tab is an alpha: the preview matches the emulator, but wide pictures and other pfres on DPC+ are not measured yet.
- The scene's data is a Data card saved with the project; change it on the Scene tab, not by editing its numbers.
