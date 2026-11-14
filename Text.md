The Text tab defines named **text messages** your game can show in place of the score, using the [Text minikernel](https://forums.atariage.com/topic/287652-text-minikernel/) — a five-line, 12-character-wide message display.

With the score hidden on the standard kernel, text sits closer to the playfield. The standard kernel can also show text on [Title](Title) screen pages; DPC+ has no title screen kernel.

<img alt="Desktop 2026-08-27 11-03-18 PM-630" src="images/7e217289-cff0-4f81-bb98-ff79ba8ae214.png" width="800" />

A-Z, 0-9, and basic punctuation only. Unsupported characters and shorter text are padded with spaces.

## Project-wide settings

- **Text background color** — the Text Minikernel's background color, one setting for the whole project.
- **Max characters to display at once** — how many of the 12 character slots static (non-scrolling) messages use. The "Scroll text" blocks always use all 12.
- **Columns** — lays message cards out in several columns when there's room.
- <a id="scroll-cursor-setting"></a>**Show a scroll cursor** — draws blinking up/down arrows and an end-of-message icon beside messages of more than 2 lines. Sets the blink speed, or Never for a steady cursor.

## Messages
<img width="564" height="185" alt="image" src="images/a1a5730e-f4eb-4866-a758-054fea94795e.png" />

Click the **+** button in the bottom-right corner to add a new message. Each card has:

- **Name** — shown in the "Show text"/"Scroll text" dropdowns wherever you display it in your blocks.
- **ID** (the badge in the card's top-left) — the message's number, its position in the list (1 = first), used by the "Show text ID"/"Scroll text ID" blocks. Reordering, deleting or copying renumbers messages and references follow.
- <a id="message-text"></a>**Text** — the message, up to 240 characters; Enter starts a new line. Use the "Scroll text" blocks to scroll a message longer than the display.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-left.svg?v=3" width="24" height="34" align="top" alt="format align left icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-center.svg?v=3" width="24" height="34" align="top" alt="format align center icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-right.svg?v=3" width="24" height="34" align="top" alt="format align right icon">  
**Justify** — left, center, or right. Only affects static text, not scrolling.

- **Multiline** — word-wraps a static message onto a second line.

Click the chevron in the top-left corner to collapse a card; drag the strip at the top to reorder messages.

## Showing a message from your blocks

On the Actions tab, the Text category has:

- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_named.png?v=2" width="299" alt="Show text Default"><br>**Show text [name]** — displays a message from this tab, picked by name.
- <a id="show-text-id"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_show_by_id.png?v=1" width="204" alt="Show text ID 1"><br>**Show text ID [n]** — displays the message at position n (1 = first), so the message can be chosen at runtime.
- **Show text [text]** — displays typed text without needing a text card.
- **Show text row [1/2] [name/ID/text]** — same, but writes to row 1 or 2 only, using just the message's first line; the other row stays blank.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear.png?v=1" width="149" alt="Clear text"><br>**Clear text** — clears whatever message is currently shown.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_clear_after.png?v=1" width="319" alt="Clear text after 60 frames"><br>**Clear text after [n] frames** — clears the message after n frames (1 to 255; 60 is about a second).

Any of these scrolls back and forth if the message is longer than the display width.

### Text scrolling

"Scroll text [name]", "Scroll text ID [n]" and "Scroll text [text]" add two fields:

- **every [n] frames** — how often the message steps.
- **wait [n] at limits** — the pause at each end before scrolling back.

These fields are ignored for a message that fits.

### Controlling a scrolling text message

- **Text scroll [action]** — Start/Pause/Unpause/Stop/Restart the shown scrolling message. Stop resets it to the beginning and freezes it; Restart resets it and keeps scrolling.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_at.png?v=1" width="300" alt="Is text scroll at Left ?"><br>**Is text scroll at [Left/Right]?** — true while the shown message is paused at that end. Always true for Left on a message that doesn't scroll.

### Vertical (multi-line) scrolling

For a message with more than 2 lines (see "Multiline" above and the 240-character text field):

- **Scroll text lines up [1 line/2 lines]** / **Scroll text lines down [1 line/2 lines]** — moves the shown message one or two lines, stopping at the first/last line.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_end_icon_visible.png?v=1" width="175" alt="End of text?"><br>**End of text?** — true when nothing is left below to scroll to.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/text_minikernel_scroll_cursor_visible.png?v=1" width="282" alt="Text scroll cursor show"><br>**Text scroll cursor [show/hide]** — shows or hides the scroll cursor at runtime; needs the "Show a scroll cursor" switch on.

## Color and fading

- **Text set [row 1/row 2/both] color to [color]** — sets the message color. Row 2 is the second wrapped line and follows row 1 until set.
- **Text set scroll cursor color to [color]** — sets the color of the blinking scroll cursor.
- **Text set end icon color to [color]** — sets the color of the "end of message" icon.
- **Fade Text color to [color] over [n] frames** — fades the message color toward the target; trigger it once and it runs until done.
- **When Text color has finished fading** — runs the connected blocks once when a matching fade reaches its target.

## Using text from your blocks

See the [Actions tab's Text category](Actions#text) for every Text block.

<a id="speech"></a>
## Speech (AtariVox)

The AtariVox blocks in the Sound category ([Actions](Actions#atarivox-speech)) can speak a message. Each Text card has a **play button** in its top-right corner, to the right of the delete icon, that speaks the message in the editor.

- **Spoken as** — the speech sounds the message becomes. **Edit the generated words** lets you type the sounds yourself, as in the "AtariVox say phonemes" block.
- **Pronunciations** (below the cards) — a project-wide list of `WORD = sounds` lines that override the rules for every message with that word.
