The Options tab holds every project-wide setting — things that affect the whole ROM rather than one specific block. Settings are grouped into four collapsible sections: **ROM Options**, **Kernel Options**, **Compiler Options**, and **VCSGM Options**.

<img width="703" height="219" alt="image" src="images/5f556554-6c22-4b33-b4c1-47e5e8200251.png" />

Most of these settings are saved as part of your project file, so they travel with your `.vcsgm` save. The exceptions are called out below under [VCSGM Options](#vcsgm-options) — those are standing preferences for the app itself, not something that resets when you start a new project.

Click **Reset to Defaults** to put every setting back to its default value in one click. (ROM size and Playfield resolution aren't touched by this)

## ROM Options
<img width="545" height="221" alt="image" src="images/66eec211-d191-4ecc-883f-6cf364e6a9e9.png" />

**TV standard** — **NTSC**, **PAL** or **PAL60**. **PAL** is the 50 Hz standard: the ROM is built with `set tv pal` and the emulator runs at 50 frames a second. A frame is 312 lines, but the picture is still drawn in the top 192 lines, with black below it. A song keeps its tempo in real time, but anything counted in frames, such as a pause or an animation duration, lasts 20% longer. The Aseprite import counts frames at 50 a second in a PAL project, and the audio import and the DPC+ sound preview use the PAL frame length. The rest of this entry is about **PAL60**. This sets the ROM's TV type, and the emulator preview follows it. PAL60 is a PAL console's color signal at the same 60 Hz timing as NTSC, so frame-based timing (durations, tempo) is identical either way. What changes is color and sound: the same color value is a different color on PAL, so a PAL60 build swaps each color you picked for the PAL color that looks closest to it (the pickers keep showing the NTSC palette, and your stored colors don't change). Colors a game computes while running, such as fades and rainbow colors, step through the PAL palette's hues instead. The Sound/Music previews use the slightly lower PAL audio clock (about 12 cents flat).

<a id="rom-size"></a>**ROM size** — How large the finished cartridge is, from 2k up to 64k. Bigger sizes give you more room for code, graphics, and sound. If you turn on Superchip RAM (below), only ROM sizes of 8k and larger are offered, since Superchip requires a bankswitched ROM.

**Show score at bottom of screen** — Turns the score display on or off. Turning it off skips the score-drawing code entirely, freeing up ROM space if you don't need a score.

<a id="mute-in-game-audio"></a>**Mute in-game audio** — Silences every sound effect and music channel, no matter what your Sound/Music blocks do. Handy for testing without having to temporarily remove sound blocks.

**Enable Superchip RAM for higher-resolution playfields** — Adds Superchip RAM to the ROM and lets your playfield use more than the normal 11 rows. A few things come with this:
- Requires an 8k or larger ROM (the app bumps this automatically if needed).
- Horizontal playfield scrolling (left/right) isn't supported once this is on.
- It also moves the app's internal bookkeeping variables off of letters (a–z) and into extra Superchip RAM, which frees up every letter for your variables.

**Playfield vertical resolution** — How many rows tall your playfield is, up to 32. Values that don't evenly divide 96 (3, 4, 6, 8, 12, 16, 24, 32) may leave a small gap at the bottom of the screen.

## DPC+ kernel

Setting the kernel to **DPC+** (an ARM coprocessor cartridge, run in the 6502.ts emulator) changes what the Options tab offers and how a project compiles:

- **Superchip, per-row Player colors and the other standard-kernel playfield tricks are hidden.** The Superchip toggle keeps its setting (it comes back if you return to the standard kernel) but is ignored while DPC+ is on.
- **Playfield resolution** is a separate setting from the standard kernel's, with a preset dropdown above it. DPC+ can draw many different row counts; the default matches the standard kernel without Superchip.
- **Variables:** DPC+ has 9 extra variables (var0 to var8), and the memory of the sprites a project does not use is handed out as variables too. The Variable and Math categories get **Push**, **Pull** and **Stack position** blocks for DPC+'s 256-byte variable stack.
- **Players 2 to 9:** the Player blocks (position, animation, size, color, Fire, Seek, Inertia, Bounce, Collided and Undo last move) offer Player 2 to 9 while DPC+ is on. Each one used costs 4 variables, and the highest one used decides how many of the other sprites' variables stay free.
- **Variables in the stack:** variables that do not fit in memory go in the 256 bytes of the stack first (a part at its bottom is left free for the Push and Keep safe blocks; none when the project has a Stack position block), then in the display memory the playfield does not use. A project with more than 127 rows or a scrolling background gets about 224 bytes more this way. Nothing has to be set for it.
- **Shared animation code:** players 2 to 9 that play the same animations share one copy of the animation code, its tables and the color tables, as a Sprite pool does.
- **Sound and music play on the DPC+ sound chip.** Channel 0 becomes three voices (Ch0 voice 1, 2 and 3, which the sound blocks list as channels 0, 2 and 3), and channel 1 stays a TIA channel. See [Sound](Sound#dpc-sound) and [Music](Music#dpc-music). The Use 16-bit random number generator setting is ignored (the chip's 32-bit generator is always used), and **Set random seed** seeds that generator. The sound routine hands the rebuilding of each voice's waveform to the ARM coprocessor.
- **Text Minikernel:** works on DPC+, including the wrapped second row, the scroll cursor and custom text fonts. The main screen is shortened by the lines the text takes, and the hidden score is drawn in black.
- **Title Screen Kernel:** works on DPC+. It uses the memory of the virtual sprites above player 1 as working space, so a project with a title screen has fewer freed sprite bytes to hand out as variables.
- **Keep backgrounds as tiles (tilemap, beta 0.5)** — the build cuts every background into tiles, keeps each different tile once, and the coprocessor builds a background from its tiles when it is shown. Used only when the tiles and their part of the coprocessor's program (about 430 bytes) take fewer bytes than the rows, which takes backgrounds that repeat parts, or when a Set playfield tile block places them. Collision, the offset block, the pixel blocks and scrolling work as before. The standard kernel has the same option (the 6502 builds the background, and a load takes about twice the time of a plain one). See [Tiles](Background#tiles).
- **Keep backgrounds as runs** — the build keeps each playfield column as runs of rows (a byte and how many rows it is for), and the coprocessor writes the rows from them when a background is shown. Used only when the runs and their part of the coprocessor's program (about 180 bytes) take fewer bytes than the rows, and than the tiles when those are on: tall backgrounds with flat stretches gain the most. Not with the Set playfield tile block, which needs tiles. Collision, the offset block, the pixel blocks and scrolling work as before.
- **Not available:** custom score fonts are skipped on DPC+. Player rainbow colors and ROM noise only work on Player 0.

## Kernel Options

**Use 16-bit random number generator** — Widens how long the random number sequence runs before it starts visibly repeating. Every Random block still reads the same underlying random value either way; this only affects how long it takes before that sequence starts to repeat. Costs one extra variable.

**Fill blank lines between background rows with missile0** — Normally off. Turning it on packs playfield rows tighter together, but does so by reusing missile0's graphics circuitry, so missile0 can no longer be used as a sprite anywhere in the project. This gets forced off automatically (and the toggle disabled) if Player 0 sprite colors is active, since batari Basic doesn't allow that combination.

**Enable per-row Player 0 sprite colors** — Lets Player 0 show a different color on every row it draws, the same way backgrounds can. Works fine with Superchip RAM on. This costs **missile0** (it can't be used as a sprite anywhere in the project once this is on) and **paddle input**. batari Basic requires per-row Player 1 sprite colors to also be on whenever this is on, so turning this on automatically turns on (and locks on) the Player 1 toggle below too — meaning enabling this one costs both missiles.

**Enable per-row Player 1 sprite colors** — Lets Player 1 show a different color on every row it draws. Works fine with Superchip RAM on. Costs **missile1** only (it can't be used as a sprite anywhere in the project once this is on) — unlike Player 0 sprite colors, this one works fine with no other cost, and doesn't require the Player 0 toggle.

**Enable per-row playfield colors** — Lets backgrounds show a different color on every playfield row. You can still set row colors on the Background tab while this is off; they just won't be included in the compiled game until you turn this on.

## Compiler Options

**Inline random number calls** — Places calls to the random number generator directly inline with your code instead of routing through a shared subroutine. Trades a small increase in code size for speed — most useful on a bankswitched ROM, where a shared routine call would otherwise have to switch banks. Requires a bankswitched ROM size (8k or larger).

**Optimize for speed** — May increase speed, particularly of multiplication and division, at the cost of a larger compiled size.

**Harmony cart fix (DPC+)** — On by default. Puts `temp1=temp1` right after each bank declaration of a DPC+ program, as the batari Basic documentation asks: without it the Harmony cartridge's bank switch detection can misfire on real hardware. It costs a few bytes in each bank, so it can be turned off for a game that is not played on a Harmony cartridge. Only shown while the kernel is DPC+.

<a id="show-cpu-cycles"></a>**Show remaining CPU cycles as the score** — A debugging aid: displays an estimate (accurate to roughly ±64 cycles) of how many machine cycles are left in the current frame, shown using the score digits. White means positive (cycles to spare); red means negative (over budget). Only measures up to about ±2000 cycles — a bigger deficit may show garbage or crash. Has no effect while a [Title](Title) screen is being shown - it only overlays the standard game kernel's score drawing, which a title screen never calls.

## VCSGM Options

These are standing preferences for the app itself — unlike everything above, they are **not** part of your project file, so they don't change when you switch projects, and they don't get affected by "Reset to Defaults" the same way (some are, see below).

<a id="undo-steps"></a>**Undo steps** — How many steps back Undo can go, across all tabs. From 1 to 999, default 99. Each Undo takes one off the count of steps that can still be undone, and each Redo adds one back.

<a id="load-last-project"></a>**Load last open project on startup** — When off, the app always starts from an empty project instead of restoring whatever you had open last.

<a id="notify-new-versions"></a>**Notify me of new versions** — On by default, and only in the desktop app (the web version is always the newest). When the app starts it looks at the releases page, and when a newer version is out it shows a popup with that version's release notes and a link that downloads the file made for your system (Windows, macOS or Linux, Intel/AMD or ARM). **Skip this version** keeps it from asking about that version again. Turn the switch off to stop the check.

**Show Tips at startup** — On by default. Each time the app starts, a tip about using it pops up, with a link to the wiki page and entry it is about (the 100 tips are listed in the app's `src/data/tips.json`). The arrows at the bottom of the popup step through the other tips, and the **Don't show again** checkbox turns this switch off, then shows a notice with a link that takes you back here to turn it on again.

**Mute Blockly sounds** — Silences the click/delete/disconnect sounds you hear while editing blocks on the Actions tab. This doesn't affect your actual game's audio — see "Mute in-game audio" above for that.

**Show detailed comments in generated code** — Off by default. Adds a short explanatory comment next to each reserved variable and data table on the Generated tab, describing what it's for.

<a id="dark-mode"></a>**Dark Mode** — Dark theme. Combines with Subdued Palette below. Pixel editors, color swatches and the emulator screen always keep their true colors. The block search field in the Actions toolbox types in a light gray.

**Dark Mode UI**
<img alt="Desktop 2026-10-03 6-20-25 PM-254" src="https://github.com/user-attachments/assets/aaeb7de5-c2b3-4909-84e8-4d39c77f3e60" width="800" />

**Dark Mode & Subdued Palette UI**
<img alt="Desktop 2026-10-03 6-20-33 PM-536" src="https://github.com/user-attachments/assets/835450e5-a37d-4a9b-b319-0ef7dfe05e69" width="800" />

**Subdued Palette** — Mutes colors for a calmer, less colorful look. With Dark Mode on as well, the text in the Actions toolbox is a softer gray instead of bright white.

**Subdued Palette UI**
<img alt="Desktop 2026-10-03 6-20-30 PM-26" src="https://github.com/user-attachments/assets/72d27125-b335-4989-9654-6cca84decf52" width="800" />

<a id="high-contrast"></a><a id="greyscale"></a><a id="colorblind-mode"></a>**High Contrast** — Makes the icons (and their names) in the left and top toolbars black instead of a different color for each, or white in Dark Mode (a softer gray when Subdued Palette is on too). The sidebar's colored side bars stay as they are.

**Hide top toolbar** — Always hides the top app toolbar and the logo corner above the left toolbar, so the left toolbar and the emulator pane start at the top of the window. The logo and the version move to the top of the left toolbar: the round logo when the toolbar is narrow, the full logo when it is wide. Works with Expert mode on or off. It is not available while the left toolbar is hidden: only one of the two toolbars can be hidden at a time.

**Hide left toolbar** — Always hides the left toolbar, giving the rest of the app that extra space. Works with Expert mode on or off, and is not available while the top toolbar is hidden. The left toolbar is otherwise always shown, whatever the width of the window.

<a id="expert-mode"></a>**Expert mode** — Hides the small explanatory hint text under fields and switches throughout the app, for a more compact layout once you already know what everything does, and takes the names away from the top toolbar and the left toolbar, along with the color bars beside the left toolbar's icons. The left toolbar then shows just the icons (it goes to its icon-only width).

**Stella installation location** *(desktop app only)* — Points the app at your local install of the [Stella](https://stella-emu.github.io/) emulator, so the emulator preview's "Test in Stella" button can launch it directly with your compiled ROM. You need to install Stella yourself first; this setting only tells the app where to find it. Click **Browse...** to pick the executable. Not available in the browser version.
