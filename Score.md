The Score tab controls the standard six-digit score display: which font it uses and its background color. Drawing custom digits also happens here, when a custom font is selected.

<img alt="Desktop 2026-08-27 11-05-04 PM-785" src="images/ff844b5e-e927-4249-96f1-45f6739b3664.png" width="800" />

## Score font

- **Primary score font** — a dropdown of built-in presets (Default and the named fonts 21stcentury, alarmclock, handwritten, interrupted, retroputer, whimsey and tiny), plus:
  - **Default** — the built-in font.
  - **Squish (compact - shrinks the score row)** — a built-in compact font that shrinks the score row to make room for Text Minikernel lines.
  - **Custom (drawn below)** / **Squish Custom (compact - drawn below)** — draw custom digits in the grids below; Squish Custom uses a shorter 5-row grid.

Every font can be redrawn below; edits are kept per font (marked "(edited)") and the reset button restores the original.

- <a id="secondary-score-font"></a>**Secondary score font** — a second font the **Score set font to [primary/secondary]** block can switch to at runtime. **None** is the default.
  - The secondary font has the ten digits only and costs very little ROM.
  - With one chosen, **Edit primary / Edit secondary** buttons pick which font you draw, and **Use extra glyphs (10-15)** is turned off.
  - Not available with the Squish fonts (the dropdown is disabled).

- **Score background color** — the score row's background color; "Use background color" makes it track the live background. On the standard kernel it only takes effect when the Text Minikernel is in use; on DPC+ it always does.
- **Add score padding** (Custom/Squish Custom only) — 0, 1 or 2 extra scanlines of background color after the digits.
- <a id="five-score-digits"></a>**5 score digits** — shows five digits instead of six (scores up to 99999), centered. Applies to the standard kernel, DPC+ and the Text Minikernel.
- <a id="score-layout"></a>**Score layout** — one score, or two scores side by side: 3 + 3, 4 + 2 or 5 + 1 digits (batari Basic's score minikernels on the standard kernel, drawn the same way by the DPC+ kernel; not on PXE). It is still one number, so 123456 shows as 123 456 with 3 + 3. The **Set score layout** block switches layouts while the game runs, and **Score left** / **Score right** read and change one side. Only the layouts the project uses go in the ROM.
- <a id="score-bars-line"></a>**Score bars line** — with a two score layout, the score bars and lives (the Score bar blocks) are drawn on a separate line below the scores, after a blank line: 2, 4 or 8 scanlines tall (4 by default). The lines come out of the game's time each frame. Not used with the one score layout, whose bars are beside the digits.

## Drawing custom digits

The digit editors (Custom and Squish Custom show them at once; the other fonts show them too, to redraw):

<img alt="image" src="images/646384f2-c775-4fbf-93d4-4884b44dd521.png" width="800" />

- <a id="extra-glyphs"></a>**Use extra glyphs (10-15)** — adds 6 drawable glyph slots beyond the ten digits, costing 48 bytes of ROM (none while all six are blank). A score digit set to 10 to 15 with the **Score digit set to** block shows glyph 10 to 15: symbols such as a heart, an arrow or a colon. The blocks that set or change the whole score make only digits 0 to 9, and adding to a score that has a digit of 10 to 15 gives wrong digits, so keep glyphs in digits the score does not count in. With **5 score digits** the leftmost digit is not drawn.
- Each digit has an 8-pixel-wide pixel grid; the tools are described on the [Graphic Editor Toolbar](https://github.com/NickR-Git/vcs-game-maker-absply/wiki/Graphic-Editor-Toolbar) page.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/restore.svg?v=3" width="24" height="34" align="top" alt="restore icon">  
**Reset to default digits** — replaces all digits with the default font's shapes.

## Using the score from your blocks

On the Actions tab, the **Score** category has these blocks:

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

**Score digit [1-6]** / **...set to [n]** / **...change by [n]** — reads, sets, or changes one digit (0-9), left to right. 10 to 15 show the [extra glyphs](#extra-glyphs) of the score font; change by does not carry into the next digit.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digits_decimal_set.png?v=1" width="530" alt="Score digits 1 and 2 show decimal counter counter">

<a id="score-digits-decimal"></a>**Score digits [1 and 2 / 3 and 4 / 5 and 6] show decimal counter [variable]** — shows a [decimal counter](Actions#decimal-counter) (00 to 99) in two score digits.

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
