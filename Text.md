The Text tab defines named **text messages** your game can show in place of the score, using the [Text minikernel](https://forums.atariage.com/topic/287652-text-minikernel/) — a five-line, 12-character-wide message display.

With the score hidden on the standard kernel, text sits closer to the playfield. The standard kernel can also show text on [Title](Title) screen pages; DPC+ has no title screen kernel.

<img alt="The Text tab" src="images/ui-text.png" width="800" />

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
- **ID** (the badge in the card's top-left) — the message's number, its position in the list (1 = first), used by the "Show text"/"Scroll text" blocks set to ID. Reordering, deleting or copying renumbers messages and references follow. Beside it, the message's size in ROM: "≈N bytes", about what it takes in the text table (a row of 12 characters for each line, and its characters again for the scrolling blocks when it is longer than the text shows), or the bytes the last build measured, until you change the message again.
- <a id="message-text"></a>**Text** — the message, up to 240 characters; Enter starts a new line. Use the "Scroll text" blocks to scroll a message longer than the display.

A project's messages together can be more than 256 characters: the game then keeps them in pages of 256 bytes, 15 one-line messages a page, up to 12 pages (about 180 one-line messages). No variable is added and every page draws in the same time. A message never crosses a page, so with the text in pages a scrolling message can be up to 181 characters. A project past 12 pages stops the build with a message saying so.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-left.svg?v=3" width="24" height="34" align="top" alt="format align left icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-center.svg?v=3" width="24" height="34" align="top" alt="format align center icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-align-right.svg?v=3" width="24" height="34" align="top" alt="format align right icon">  
**Justify** — left, center, or right. Only affects static text, not scrolling.

- **Multiline** — word-wraps a static message onto a second line.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-duplicate.svg?v=3" width="24" height="34" align="top" alt="content duplicate icon">  
**Duplicate this message** — adds a copy of the message after it.

Click the chevron in the top-left corner to collapse a card; drag the strip at the top to reorder messages.

## Using text from your blocks

On the Actions tab, the **Text** category has these blocks:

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

<a id="speech"></a>

## Speech (AtariVox)

The AtariVox blocks in the Sound category ([Actions](Actions#atarivox-speech)) can speak a message. Each Text card has a **play button** in its top-right corner, to the right of the delete icon, that speaks the message in the editor.

- **Spoken as** — the speech sounds the message becomes. **Edit the generated words** lets you type the sounds yourself, as in the "AtariVox say phonemes" block.
- **Pronunciations** (below the cards) — a project-wide list of `WORD = sounds` lines that override the rules for every message with that word.
