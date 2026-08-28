The Text tab defines named **text messages** that your game can display in place of the score, using the Text Minikernel — a five-line, 12-character-wide message display drawn with the same hardware area the score digits normally use.

<img alt="Desktop 2026-08-27 11-03-18 PM-630" src="https://github.com/user-attachments/assets/7e217289-cff0-4f81-bb98-ff79ba8ae214" />

A-Z, 0-9, and basic punctuation only. Unsupported characters and shorter text are padded with spaces.

## Project-wide settings

- **Text background color** — the Text Minikernel's own message background color. This is a single project-wide setting rather than a per-message one.
- **Max characters to display at once** — how many of the 12 available character slots to actually use, for *static* (non-scrolling) messages only. Only the first this-many slots are ever used; the rest always stay blank, regardless of a message's own length or justify setting. The "Scroll text" blocks ignore this and always scroll through the full message using all 12 slots.
- **Columns** — lays message cards out in multiple columns when there's room, instead of one full-width column. Purely a display preference for this tab.

## Messages
<img width="564" height="185" alt="image" src="https://github.com/user-attachments/assets/a1a5730e-f4eb-4866-a758-054fea94795e" />

Click the **+** button in the bottom-right corner to add a new message. Each card has:

- **Name** — shown in the "Show text"/"Scroll text" dropdowns wherever you display it in your blocks.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the message's name or its position in the list. Used with the "Show text ID"/"Scroll text ID" blocks (see below) when you want to choose which message to show at runtime instead of picking a fixed one at edit time. This number counts positions in ID order (the order messages were created), not the display order shown on this tab, so reordering cards below never changes what a stored ID number means.
- **Text** — the message itself, up to 12 characters for a static message. A message longer than the tab's own max display width automatically scrolls, however it's shown, so there's no length limit here for a message you plan to scroll.
- **Justify** — left, center, or right. Only affects static display; a scrolled message always scrolls through the full text regardless of justify.

Click the chevron in the top-left corner to collapse a message down to just its name row. Drag the strip at the top of a card to reorder messages in the list — this only changes display order here, never the permanent ID.

## Showing a message from your blocks

On the Actions tab, the Text category has:

- **Show text [name]** — displays a message defined on this tab, picked by name from a dropdown.
- **Show text ID [n]** — same, but the message is chosen by a number expression (the message's position on this tab, 1 = the first message by ID, 2 = the second, and so on) instead of a fixed name — useful when the number is a variable or computed value, so the message shown can be picked at runtime.
- **Show text [text]** — displays free-typed text directly, without needing an entry on this tab at all.
- **Clear text** — clears whatever message is currently shown.

Any of these automatically scrolls back and forth if the message is longer than this tab's own max display width.

### Scrolling with a tuned speed

"Scroll text [name]", "Scroll text ID [n]", and "Scroll text [text]" are scroll-tunable versions of the three blocks above, each with two extra fields:

- **every [n] frames** — how often the message steps while scrolling.
- **wait [n] at limits** — how long it pauses once it reaches either end before scrolling back the other way.

These fields only take effect if the message actually needs to scroll (i.e. it's longer than the max display width) — they're ignored for a message that fits statically.

### Controlling a scrolling message

- **Text scroll [action]** — Start/Pause/Unpause/Stop/Restart the currently shown scrolling message. Start and Unpause both resume it from wherever it currently is (they're the same action, just worded for whichever reads better at the call site). Pause freezes it in place. Stop resets it back to its own beginning and freezes it there. Restart resets it back to its own beginning too, but keeps it scrolling. Has no visible effect on a message that never needed to scroll.
- **Is text scroll at [Left/Right]?** — true while the currently shown message is paused at that end of its scroll range. Always true for "Left" on a message that never needed to scroll.

## Color and fading

- **Text set color to [color]** — sets the color of Text Minikernel messages.
- **Fade Text color to [color] over [n] frames** — starts fading the message color toward the given color. Only needs to be triggered once — the fade keeps running by itself every frame afterward, even from inside an "if" block that only briefly becomes true, until it reaches the target and stops.
- **When Text color has finished fading** — runs the connected blocks once, the moment a matching fade reaches its own target color. Does nothing if no matching fade ever runs anywhere in the project.

## Using text from your blocks

See the [Actions tab's Text category](Actions#text) for every Text block: showing a message by name, ID, or free-typed text, with or without a tunable scroll speed/pause, controlling an in-progress scroll, and setting/fading the Text Minikernel's own color.
