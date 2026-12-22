The Options tab holds every project-wide setting — things that affect the whole ROM rather than one specific block. Settings are grouped into four collapsible sections: **ROM Options**, **Kernel Options**, **Compiler Options**, and **VCSGM Options**.

<img width="703" height="219" alt="image" src="images/5f556554-6c22-4b33-b4c1-47e5e8200251.png" />

Most of these settings are saved as part of your project file, so they travel with your `.vcsgm` save. The exceptions are called out below under [VCSGM Options](#vcsgm-options) — those are standing preferences for the app itself, not something that resets when you start a new project.

Click **Reset to Defaults** to put every setting back to its default value in one click. (ROM size and Playfield resolution aren't touched by this)

## ROM Options
<img width="545" height="221" alt="image" src="images/66eec211-d191-4ecc-883f-6cf364e6a9e9.png" />

**TV standard** — **NTSC**, **PAL** or **PAL60**. PAL runs at 50 Hz, so frame-based timing lasts 20% longer; PAL60 keeps 60 Hz timing but swaps colors for the closest PAL colors.

<a id="rom-size"></a>**ROM size** — How large the finished cartridge is, from 2k up to 64k. Superchip RAM only offers sizes of 8k and larger.

**Show score at bottom of screen** — Turns the score display on or off. Off skips the score-drawing code and frees ROM space.

<a id="mute-in-game-audio"></a>**Mute in-game audio** — Silences every sound effect and music channel, whatever your Sound/Music blocks do. Handy for testing.

**Enable Superchip RAM for higher-resolution playfields** — Adds Superchip RAM and allows more than 11 playfield rows. Needs an 8k or larger ROM; horizontal playfield scrolling isn't supported with it.

**Playfield vertical resolution** — How many rows tall your playfield is, up to 32. Values that don't divide 96 evenly may leave a small gap at the bottom.

## DPC+ kernel

Setting the kernel to **DPC+** (an ARM coprocessor cartridge, run in the 6502.ts emulator) changes what the Options tab offers and how a project compiles:

- **Superchip, per-row Player colors and the other standard-kernel playfield tricks are hidden.** The Superchip toggle keeps its setting but is ignored while DPC+ is on.
- **Playfield resolution** is a separate setting from the standard kernel's, with a preset dropdown. The default matches the standard kernel without Superchip.
- **Variables:** DPC+ has 9 extra variables (var0 to var8), plus the memory of unused sprites. The Variable and Math categories get **Push**, **Pull** and **Stack position** blocks.
- **Players 2 to 9:** the Player blocks offer Player 2 to 9 on DPC+. Each one used costs 4 variables.
- **Variables in the stack:** variables that don't fit in memory go in the stack, then in unused display memory. Nothing has to be set for it.
- **Shared animation code:** players 2 to 9 that play the same animations share one copy of the animation code and tables.
- **Sound and music play on the DPC+ sound chip.** Channel 0 becomes three voices and channel 1 stays a TIA channel; see [Sound](Sound#dpc-sound) and [Music](Music#dpc-music). **Set random seed** seeds the chip's 32-bit generator.
- **Text Minikernel:** works on DPC+, shortening the main screen by the lines the text takes.
- **Title Screen Kernel:** works on DPC+, but leaves fewer freed sprite bytes to use as variables.
- **Keep backgrounds as tiles (tilemap, beta 0.5)** — keeps each different background tile once, and the coprocessor builds the background from them. Used only when it takes fewer bytes than the rows; see [Tiles](Background#tiles).
- **Keep backgrounds as runs** — keeps each playfield column as runs of rows. Used only when it takes fewer bytes than the rows (or the tiles); not with the Set playfield tile block.
- **Not available:** custom score fonts are skipped on DPC+. Player rainbow colors and ROM noise only work on Player 0.

## PXE kernel

**Kernel** → **PXE (alpha 0.1)** runs the game on the ARM coprocessor: up to 17 players and wider playfields, but not every block works on it yet. It is saved as DPC+ with PXE on; its ROM size is fixed, and the ROM panel counts its room from the PXE code space. Leaving PXE puts the playfield back to 32 columns; Reset to Defaults goes back to Standard. PXE has no DPC+ sound chip: sounds and songs play on the TIA's channels 0 and 1, so turning PXE on converts the sounds to TIA sounds (see [Sound](Sound#dpc-sound)) and the channel lists offer only 0 and 1.

## Kernel Options

**Use 16-bit random number generator** — Lengthens the random sequence before it repeats. Costs one extra variable.

**Fill blank lines between background rows with missile0** — Off by default. Packs playfield rows tighter but missile0 can no longer be used as a sprite; forced off when Player 0 sprite colors is on.

**Enable per-row Player 0 sprite colors** — Lets Player 0 show a different color on every row. Costs missile0 and paddle input, and turns on Player 1 sprite colors too.

**Enable per-row Player 1 sprite colors** — Lets Player 1 show a different color on every row. Costs missile1 only.

**Enable per-row playfield colors** — Lets backgrounds show a different color on every playfield row. Row colors set while it is off are kept but not compiled.

<a id="spread-music-pattern-changes"></a>**Spread music pattern changes over frames** — On by default (turn it off to save its cycles and bytes), every kernel. When music channels go to their next pattern in the same frame (about 600 cycles each), the later ones wait a frame, so no frame has more than one; their next note is a frame shorter to keep time. Costs 8 cycles a frame, about 45 bytes for each channel after the first and a flag bit a channel.

## Compiler Options

**Inline random number calls** — Places random number calls inline instead of in a shared subroutine, trading code size for speed. Needs a bankswitched ROM (8k or larger).

**Optimize for speed** — Writes each multiply or divide by a number out in place (shifts and adds, 7 to 61 cycles) instead of calling the shared multiply and divide routines: faster, at the cost of a larger compiled size. Works on the standard kernel, DPC+ and PXE.

**Harmony cart fix (DPC+)** — On by default. Adds `temp1=temp1` after each bank declaration so bank switching works on a Harmony cartridge. Only shown on DPC+.

<a id="show-cpu-cycles"></a>**Show remaining CPU cycles as the score** — A debugging aid showing the cycles left in the frame (about ±64 accuracy) as the score: white is positive, red is over budget. Has no effect while a [Title](Title) screen is shown.

## VCSGM Options

These are standing preferences for the app itself — unlike everything above, they are **not** part of your project file, so they don't change when you switch projects, and they don't get affected by "Reset to Defaults" the same way (some are, see below).

<a id="undo-steps"></a>**Undo steps** — How many steps back Undo can go, across all tabs. From 1 to 999, default 99.

<a id="load-last-project"></a>**Load last open project on startup** — When off, the app starts from an empty project instead of restoring your last one.

<a id="notify-new-versions"></a>**Notify me of new versions** — On by default, desktop app only. Shows a popup with release notes and a download link when a newer version is out.

**Show Tips at startup** — On by default. Shows a tip about using the app each time it starts; **Don't show again** turns it off.

**Mute Blockly sounds** — Silences the click, delete and disconnect sounds while editing blocks. Doesn't affect your game's audio.

**Show detailed comments in generated code** — Off by default. Adds a short comment to each reserved variable and data table on the Generated tab.

<a id="dark-mode"></a>**Dark Mode** — Dark theme, which combines with Subdued Palette below. Pixel editors, color swatches and the emulator screen keep their true colors.

**Dark Mode UI**
<img alt="The Options tab in Dark Mode" src="images/ui-options-dark.png" width="800" />

**Dark Mode & Subdued Palette UI**
<img alt="The Options tab in Dark Mode with Subdued Palette" src="images/ui-options-dark-subdued.png" width="800" />

**Subdued Palette** — Mutes colors for a calmer, less colorful look.

**Subdued Palette UI**
<img alt="The Options tab with Subdued Palette" src="images/ui-options-subdued.png" width="800" />

<a id="high-contrast"></a><a id="greyscale"></a><a id="colorblind-mode"></a>**High Contrast** — Makes the toolbar icons and names black (white in Dark Mode) instead of a different color for each.

**Hide top toolbar** — Always hides the top app toolbar so the left toolbar and emulator start at the top of the window. Not available while the left toolbar is hidden.

**Hide left toolbar** — Always hides the left toolbar to give the rest of the app more space. Not available while the top toolbar is hidden.

<a id="expert-mode"></a>**Expert mode** — Hides the hint text under fields and the toolbar names for a more compact layout. The left toolbar shows just icons.

**Stella installation location** *(desktop app only)* — Tells the app where your [Stella](https://stella-emu.github.io/) emulator is installed so "Test in Stella" can launch it. Click **Browse...** to pick the executable.
