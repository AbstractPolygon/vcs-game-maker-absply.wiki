The Scene tab (alpha) sets up a stage, a level or a menu: choose a playfield, then place the project's sprites on it and give each a color (optional), width and animation. A scene is put on the screen with one block.

Each scene is kept as a card on the [Data](Data) tab, in a layout that works for any kind of game, so the same kind of data holds a stage, a level or a menu. When the project is built, a "Set scene" block is replaced by the ordinary blocks that set the playfield and the sprites, so a scene costs the same ROM as the same blocks written by hand.

## The scene cards

- **Scene name** and **Playfield** — the name shown in the "Set scene" list, and the playfield (a card of the [Playfield](Background) tab) the scene shows. The picture on the card is that playfield with its colors and its aspect ratio.
- **ID** — the badge at the top of the card is the number of the scene's card on the Data tab, the number the "Set scene by ID" block uses.
- **Collapse**, **Duplicate this scene**, **Delete** — a deleted scene can be brought back with Undo, like a card on any other tab.
- **Test this scene in the emulator** (the play button) — builds a small preview ROM that shows the scene and loads it into the emulator, without touching the project's ROM.
- Cards can be dragged by the handle on the left to change their order, and the Columns toggle in the toolbar shows the cards in one column or several. The toolbar has the zoom, the pixel grid with its XY coordinates, and Undo and Redo.
- The **+** button at the bottom adds a scene.

## Placing sprites

Under the card's name fields is the scene view with the sprites on it, and a panel of settings beside it.

- **Add sprite** — a list of the sprites the scene can still take. On the standard kernel these are Player 0, Missile 0, Missile 1 and the Ball; with the DPC+ kernel also the virtual players that the Options tab has turned on (Player 1 up to the highest one that is on). Each sprite can be in a scene once.
- Click a sprite's name (the chips above the settings) or the sprite in the view to select it. **Drag** it in the view to place it, or move it with the arrow keys; the **X** and **Y** fields show where it is and can be typed in.
- **Height** — for a missile or the ball, how many lines tall it is.
- **Color** — a color for the sprite, or clear it to use the colors of the sprite's picture.
- **Animation** (players) — which animation of the [Sprites](Sprites) tab the player shows. **Leave as it is** keeps whatever the player already shows.
- **Width** — the sprite's width or copies: **Leave as it is**, or for a missile or the ball 1, 2, 4 or 8 pixels, or for a player one of its width and copies choices.
- **Facing left** (players) and **Hidden** — flip the player's picture, or leave the sprite off the screen.
- **Remove sprite** takes the selected sprite out of the scene. A selected sprite, trigger or area can also be removed with the Delete key, and Undo and Redo bring it back.

## Triggers

**Add trigger** puts a rectangle on the scene view, to be dragged and resized like a sprite. A trigger does nothing by itself: the project's blocks act when a sprite comes into it. Give it a **name** (scenes can use the same name, an "Exit" in every scene, for example), and under **Triggered by** tick the sprites that can set it off. A trigger fires in the frame a sprite comes into the rectangle and not again until that sprite has gone out of it. A sprite that is inside a trigger when its scene is set up does not set it off before it has gone out. Triggers are only built into the ROM when a project has a block that uses one.

**Trigger function/subroutine** — tick it to pick a Subroutine or a Function (from the Actions tab) in the list under it, to be called the frame the trigger fires. For a Function, a field for each of its arguments shows under the list.

## Offset areas

**Add offset area** marks a rectangle of the playfield whose pixels move, the same movement as the Playfield offset block (see [Actions](Actions)), for a scene that has a moving belt or a drifting wall. **Pixels move** picks the direction (alternate rows, left, right, up, down and so on), **Whole playfield** moves all of it, and otherwise the rectangle is given by **From X / Y** and **To X / Y**. **How often** is every frame, or every 2, 4, 8 up to 256 frames, and **+ frames** shifts the frame it moves on, so areas that move at the same rate do not all move in the same frame. The area runs only while its scene is showing, and the scene card's picture shows where it is. **Remove offset area** takes it out.

A scene only sets what it holds: a sprite that is not in the scene is left as it was.

## Blocks

On the Actions tab, the **Scene** category has these blocks:

- **Set scene [scene]** — puts the chosen scene on the screen: its playfield and each of its sprites with their positions, colors, widths and animations. The list shows the scenes of the project and updates when a scene is renamed, added or deleted.
- **On trigger [name]** — runs the blocks inside once when a sprite touches a trigger of the scene that is showing ("any trigger" runs for each). The trigger is picked by its name.
- **On trigger number [n] of scene ID [id]** — the same for the trigger whose number (its place in the list on the scene card, from 1) and scene ID are given, which can be variables or calculations. A scene ID of 0 means the scene that is showing.
- **Trigger [name] fired** — true for one frame when a sprite came into the trigger, to play a sound or change the score in an if block.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on.png?v=4" width="424" alt="On trigger any trigger">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_on_by_number.png?v=3" width="407" alt="On trigger number 1 of scene ID 0">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/trigger_fired.png?v=4" width="460" alt="Trigger any trigger fired">
- **Set scene by ID [n]** — the same, for the scene whose Data card has the number n (a number, so it can come from a variable or a calculation).

Use them where a stage or a menu starts, for example in a "Title start" or "Gameplay start" event, or when the game state changes.

## Notes

- The tab is an alpha: the preview in the scene view is made to match where the emulator draws each sprite, and some cases (wide pictures, other pfres on DPC+) have not been measured yet.
- The scene's data is an ordinary Data card, so it is saved with the project and shows on the Data tab; it is better changed on the Scene tab than by editing its numbers.
