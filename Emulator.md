The collapsible panel on the right side of the app runs your compiled ROM live in a built-in [Javatari](https://javatari.org/) emulator, and shows how much of the ROM's capacity your project is using.

<img width="317" height="392" alt="image" src="https://github.com/user-attachments/assets/3a2529bd-6709-4149-a201-a98eaf66b65e" />

- **Show/Hide** (the chevron tab on its edge) — collapses the whole pane to free up more space for the block editor, or brings it back.
- Drag the pane's own left edge to resize it.

## Refresh emulator

Reloads the whole app page - a fix for the rare case where the emulator preview itself disappears or gets stuck. You'll need to click **Update ROM** again afterward, since reloading the page clears the emulator's currently loaded ROM.

## The game screen
<img width="436" height="455" alt="image" src="https://github.com/user-attachments/assets/48d40639-3b53-4977-8042-f9b1a3b30d28" />

The live emulator display itself, scaled to fit the pane's current width. Below the screen, Javatari draws its own built-in console panel graphic - the power, reset, select, and color/black-white switches - matching the physical Atari 2600 console.

## ROM buttons

- **Update ROM** / **ROM up to date** — compiles your current project into a ROM and loads it into the emulator. Shows "Update ROM" (highlighted) whenever your blocks have changed since the last build; "ROM up to date" once it's current.
- **Test in Stella** — (desktop app only) launches your last-compiled ROM directly in the [Stella](https://stella-emu.github.io/) emulator, using a Stella install path configured elsewhere in the app. Disabled until a ROM has been compiled at least once.
- **Save ROM** — downloads the last-compiled `.bin` ROM file. Disabled until a ROM has been compiled at least once.

## ROM capacity

A live summary of how much of the compiled ROM's space your project is using, updated every time you build:

- A capacity line and progress bar showing overall space used, turning a warning color as it gets close to full.
- **Total Variables** — how many of the ROM's limited RAM variable slots are in use.
- **System reserved** — variable slots reserved by the app itself (e.g. for features like text scrolling or fades), each with the feature that claimed it.
- **Required by blocks** — variable slots reserved because specific blocks in your project need them.
- **User defined** — your own named variables (Variables category on the Actions tab).
- A per-bank breakdown (for multi-bank ROMs) showing how much free space each bank has left, and what's using the rest.
