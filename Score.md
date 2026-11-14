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
  - Not available with the Squish fonts or the DPC+ kernel (the dropdown is disabled).

- **Score background color** — the score row's background color; "Use background color" makes it track the live background. On the standard kernel it only takes effect when the Text Minikernel is in use; on DPC+ it always does.
- **Add score padding** (Custom/Squish Custom only) — 0, 1 or 2 extra scanlines of background color after the digits.
- <a id="five-score-digits"></a>**5 score digits** — shows five digits instead of six (scores up to 99999), centered. Applies to the standard kernel, DPC+ and the Text Minikernel.

## Drawing custom digits

The digit editors (Custom and Squish Custom show them at once; the other fonts show them too, to redraw):

<img alt="image" src="images/646384f2-c775-4fbf-93d4-4884b44dd521.png" width="800" />

- <a id="extra-glyphs"></a>**Use extra glyphs (10-15)** — adds 6 drawable glyph slots beyond the ten digits, costing 48 bytes of ROM.
- Each digit has an 8-pixel-wide pixel grid; the tools are described on the [Graphic Editor Toolbar](https://github.com/NickR-Git/vcs-game-maker-absply/wiki/Graphic-Editor-Toolbar) page.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/restore.svg?v=3" width="24" height="34" align="top" alt="restore icon">  
**Reset to default digits** — replaces all digits with the default font's shapes.

## Using the score from your blocks

On the Actions tab, the Score category has blocks for reading and changing the score, its color, and the two optional playfield score bars:

- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_get.png?v=1" width="113" alt="Score"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_set.png?v=1" width="204" alt="Score set to 1"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_change.png?v=1" width="230" alt="Score change by 1"><br>**Score** / **Score set to [n]** / **Score change by [n]** — read, set, or add to the six-digit score.
- <a id="score-digit-blocks"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_digit_get.png?v=1" width="202" alt="Score digit 1"><br>**Score digit [1-6]** / **Score digit [1-6] set to [n]** / **Score digit [1-6] change by [n]** — read, set or change one digit (counting from the left). Values 0-9; no wrap or carry.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_get.png?v=1" width="195" alt="Score color"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_set.png?v=1" width="404" alt="Score set color to ( Color )"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_color_change.png?v=1" width="312" alt="Score change color by 1"><br>**Score color** / **Score set color to [color]** / **Score change color by [n]** — read, set, or change the score's color.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_to.png?v=1" width="583" alt="Fade Score color to ( Color ) over 30 frames"><br>**Fade Score color to [color] over [n] frames** — fades the score color toward the target; trigger it once and it runs until done.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_fade_finished.png?v=1" width="407" alt="When Score color has finished fading ?"><br>**When Score color has finished fading** — runs the connected blocks once when a matching fade reaches its target.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bk_color_set.png?v=1" width="501" alt="Score set background color to ( Color )"><br>**Score set background color to [color]** — changes the score row background at runtime; same restriction as the setting above.

### Score bars

Two independent playfield score bars ("1" and "2"), colored using the score's color:

<img alt="image" src="images/d87e9349-941d-425b-9e0d-c0998fa69082.png" width="721" />

- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_get.png?v=1" width="184" alt="Score Bar 1"><br>**Score Bar [1/2]** / **Score Bar [1/2] set to [n]** / **Score Bar [1/2] change by [n]** — read, set or change a bar's bit pattern (`%00000000` to `%11111111`). Setting or changing a bar enables it.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_health.png?v=1" width="399" alt="Score Bar 1 set health to 8 (0-8)"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_health.png?v=1" width="364" alt="Score Bar 1 change health by 1"><br>**Score Bar [1/2] set health to [0-8]** / **Score Bar [1/2] change health by [n]** — a solid health bar growing outward from the score (0 = empty, 8 = full). Only a literal negative change shrinks it.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_set_lives.png?v=1" width="391" alt="Score Bar 1 set lives to 3 (0-4)"><br><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/score_bar_change_lives.png?v=1" width="355" alt="Score Bar 1 change lives by 1"><br>**Score Bar [1/2] set lives to [0-4]** / **Score Bar [1/2] change lives by [n]** — evenly spaced lives dots growing outward from the score. Shrinks like health.

See the [Actions tab's Score category](Actions#score) for every Score block.
