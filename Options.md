The Options tab holds every project-wide setting — things that affect the whole ROM rather than one specific block. Settings are grouped into four collapsible sections: **ROM Options**, **Kernel Options**, **Compiler Options**, and **VCSGM Options**.

<img width="703" height="219" alt="image" src="images/5f556554-6c22-4b33-b4c1-47e5e8200251.png" />

Most of these settings are saved as part of your project file, so they travel with your `.vcsgm` save. The exceptions are called out below under [VCSGM Options](#vcsgm-options) — those are standing preferences for the app itself, not something that resets when you start a new project.

Click **Reset to Defaults** to put every setting back to its default value in one click. (ROM size and Playfield resolution aren't touched by this)

## ROM Options
<img width="545" height="221" alt="image" src="images/66eec211-d191-4ecc-883f-6cf364e6a9e9.png" />

**ROM size** — How large the finished cartridge is, from 2k up to 64k. Bigger sizes give you more room for code, graphics, and sound. If you turn on Superchip RAM (below), only ROM sizes of 8k and larger are offered, since Superchip requires a bankswitched ROM.

**Show score at bottom of screen** — Turns the score display on or off. Turning it off skips the score-drawing code entirely, freeing up ROM space if you don't need a score.

**Mute in-game audio** — Silences every sound effect and music channel, no matter what your Sound/Music blocks do. Handy for testing without having to temporarily remove sound blocks.

**Enable Superchip RAM for higher-resolution playfields** — Adds Superchip RAM to the ROM and lets your playfield use more than the normal 11 rows. A few things come with this:
- Requires an 8k or larger ROM (the app bumps this automatically if needed).
- Horizontal playfield scrolling (left/right) isn't supported once this is on.
- Per-row playfield colors don't render correctly with Superchip yet, so they're left out of the compiled game while this is on — you can still set row colors on the Background tab, ready for whenever that's fixed.
- It also moves the app's internal bookkeeping variables off of letters (a–z) and into extra Superchip RAM, which frees up every letter for your variables.

**Playfield vertical resolution** — How many rows tall your playfield is, up to 32. Values that don't evenly divide 96 (3, 4, 6, 8, 12, 16, 24, 32) may leave a small gap at the bottom of the screen.

## Kernel Options

**Use 16-bit random number generator** — Widens how long the random number sequence runs before it starts visibly repeating. Every Random block still reads the same underlying random value either way; this only affects how long it takes before that sequence starts to repeat. Costs one extra variable.

**Fill blank lines between background rows with missile0** — Normally off. Turning it on packs playfield rows tighter together, but does so by reusing missile0's graphics circuitry, so missile0 can no longer be used as a sprite anywhere in the project. This gets forced off automatically (and the toggle disabled) if Player 0 sprite colors is active, since batari Basic doesn't allow that combination.

**Fill blank lines with the ball instead of missile0** — An alternative to the toggle above: removes the same gaps between playfield rows, but using the ball's graphics circuitry instead of missile0's, so missile0 stays free to use as a normal sprite. Works automatically, no Ball blocks needed. Only available with per-row playfield colors (below) turned off, and forced off (and disabled) under the same Player 0 sprite colors condition as the toggle above.

**Enable per-row Player 0 sprite colors** — Lets Player 0 show a different color on every row it draws, the same way backgrounds can. Works fine with Superchip RAM on. This costs **missile0** (it can't be used as a sprite anywhere in the project once this is on) and **paddle input**. batari Basic requires per-row Player 1 sprite colors to also be on whenever this is on, so turning this on automatically turns on (and locks on) the Player 1 toggle below too — meaning enabling this one costs both missiles.

**Enable per-row Player 1 sprite colors** — Lets Player 1 show a different color on every row it draws. Works fine with Superchip RAM on. Costs **missile1** only (it can't be used as a sprite anywhere in the project once this is on) — unlike Player 0 sprite colors, this one works fine with no other cost, and doesn't require the Player 0 toggle.

**Enable per-row playfield colors** — Lets backgrounds show a different color on every playfield row. You can still set row colors on the Background tab while this is off; they just won't be included in the compiled game until you turn this on. Disabled while Superchip RAM is on (per-row playfield colors don't render correctly together with Superchip yet — see above).

## Compiler Options

**Inline random number calls** — Places calls to the random number generator directly inline with your code instead of routing through a shared subroutine. Trades a small increase in code size for speed — most useful on a bankswitched ROM, where a shared routine call would otherwise have to switch banks. Requires a bankswitched ROM size (8k or larger).

**Optimize for speed** — May increase speed, particularly of multiplication and division, at the cost of a larger compiled size.

**Show remaining CPU cycles as the score** — A debugging aid: displays an estimate (accurate to roughly ±64 cycles) of how many machine cycles are left in the current frame, shown using the score digits. White means positive (cycles to spare); red means negative (over budget). Only measures up to about ±2000 cycles — a bigger deficit may show garbage or crash. Has no effect while a [Title](Title) screen is being shown - it only overlays the standard game kernel's score drawing, which a title screen never calls.

## VCSGM Options

These are standing preferences for the app itself — unlike everything above, they are **not** part of your project file, so they don't change when you switch projects, and they don't get affected by "Reset to Defaults" the same way (some are, see below).

**Load last open project on startup** — When off, the app always starts from an empty project instead of restoring whatever you had open last.

**Mute Blockly sounds** — Silences the click/delete/disconnect sounds you hear while editing blocks on the Actions tab. This doesn't affect your actual game's audio — see "Mute in-game audio" above for that.

**Show detailed comments in generated code** — Adds a short explanatory comment next to each reserved variable and data table on the Generated tab, describing what it's for.

**Dark Mode** — Inverts the whole app's colors for a dark theme. Real TIA-color content (the emulator preview, pixel editor canvases, color swatches) is excluded so it keeps showing true colors; the logo isn't excluded, but is dimmed slightly so it doesn't read as too glaring against the rest of the dark UI. Combines with Subdued Palette below.

**Subdued Palette** — Mutes block colors, and every colored button/tab icon throughout the app, to half their normal saturation and a bit darker, for a calmer, less colorful look. Also swaps the app's white backgrounds (cards, panels, the console, popups) for a set of darker grey tiers instead of plain white.

**Expert mode** — Hides the small explanatory hint text under fields and switches throughout the app, for a more compact layout once you already know what everything does.

**Never show the left sidebar** — Keeps the left navigation sidebar closed at all times, giving the rest of the app that extra space. Only available with Expert mode on above (and turns back off automatically if you turn Expert mode back off).

**Stella installation location** *(desktop app only)* — Points the app at your local install of the [Stella](https://stella-emu.github.io/) emulator, so the emulator preview's "Test in Stella" button can launch it directly with your compiled ROM. You need to install Stella yourself first; this setting only tells the app where to find it. Click **Browse...** to pick the executable. Not available in the browser version.
