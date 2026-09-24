The collapsible panel on the right side of the app runs your compiled ROM live in a built-in [gopher2600](https://github.com/jetsetilly/gopher2600) emulator (compiled to WebAssembly), and shows how much of the ROM's capacity your project is using. Unlike some browser-based Atari 2600 emulators, gopher2600 supports real DPC+/CDF ARM-coprocessor bankswitching, so advanced ROM sizes/formats play correctly in the preview.

<img width="317" height="392" alt="image" src="images/3a2529bd-6709-4149-a201-a98eaf66b65e.png" />

- **Show/Hide** (the chevron tab on its edge) — collapses the whole pane to free up more space for the block editor, or brings it back.
- Drag the pane's left edge to resize it.

## Refresh emulator / Keyboard mapping

Two buttons sit in a row above the game screen:

- **Refresh emulator** reloads the whole app page - a fix for the rare case where the emulator preview itself disappears or gets stuck. You'll need to click **Update ROM** again afterward, since reloading the page clears the emulator's currently loaded ROM.
- The **keyboard icon** opens the keyboard mapping dialog, where you can rebind which keys drive each player's joystick directions/fire button and Keypad Controller digits. Click a control, then press the new key on your keyboard to bind it - Escape cancels. Rebinding a key clears it from wherever it was bound before, since two controls of the same type can't share one key. **Reset to defaults** restores the built-in bindings. Bindings are remembered across sessions. Keypad bindings only take effect while a player's port is actually in Keypad mode (switched automatically when your project uses Keypad blocks); joystick bindings are used the rest of the time.

## The game screen
<img width="436" height="455" alt="image" src="images/48d40639-3b53-4977-8042-f9b1a3b30d28.png" />

The live emulator display itself, scaled to fit the pane's current width. Below the screen, the app draws its own front-panel switch buttons (gopher2600 doesn't draw a console graphic itself) matching the physical Atari 2600 console, in this order: **Power**, **Color/B&W**, **P1 Difficulty**, **P2 Difficulty**, **Select**, **Reset**.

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
- **User defined** — your named variables (Variables category on the Actions tab).
- A per-bank breakdown (for multi-bank ROMs) showing how much free space each bank has left, and what's using the rest.
