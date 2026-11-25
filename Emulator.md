The collapsible right-hand panel runs your ROM in a built-in emulator and shows ROM capacity. The two emulators are [6502.ts](https://github.com/6502ts/6502.ts) (default; fast, with screen effects and debug info) and [gopher2600](https://github.com/jetsetilly/gopher2600) (cycle-exact), chosen in **Emulator Settings**.

<img width="317" height="392" alt="image" src="images/3a2529bd-6709-4149-a201-a98eaf66b65e.png" />

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/chevron-right.svg?v=3" width="24" height="34" align="top" alt="chevron right icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/chevron-left.svg?v=3" width="24" height="34" align="top" alt="chevron left icon">  
<a id="resize-emulator-pane"></a>**Show/Hide** (the chevron tab on its edge) — collapses or restores the pane.

- Drag the pane's left edge to resize it.
- When the pane is narrow, the tool icons move to a line below **Refresh emulator**.

## Refresh emulator / Full screen / Screenshot

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/refresh.svg?v=3" width="24" height="34" align="top" alt="refresh icon">  
**Refresh emulator** reloads the app page to fix a stuck emulator preview; click **Update ROM** again afterward.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/fullscreen.svg?v=3" width="24" height="34" align="top" alt="fullscreen icon">  
The **full screen icon** (left of the camera icon) shows the emulator picture full screen. Press Esc to leave.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/camera-outline.svg?v=3" width="24" height="34" align="top" alt="camera outline icon">  
<a id="screenshot-button"></a>The **camera icon** saves the emulator picture as a PNG named `screenshot-<date>-<time>.png`.

## Keyboard mapping

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/keyboard-outline.svg?v=3" width="24" height="34" align="top" alt="keyboard outline icon">  
The **keyboard mapping icon** opens a dialog to rebind each player's joystick and Keypad keys; defaults are on the [Hotkeys](Hotkeys#controller-keys) page.

- Click a control, then press the new key on your keyboard to bind it - Escape cancels.
- Rebinding a key clears it from its old control.
- **Reset to defaults** restores the built-in bindings. Bindings are remembered across sessions.
- Keypad bindings apply only while a port is in Keypad mode (switched automatically when your project uses Keypad blocks).
- Mapped keys are captured only while you interact with the emulator.

## Emulator settings

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/cog-outline.svg?v=3" width="24" height="34" align="top" alt="cog outline icon">  
The **gear icon** (right of the keyboard mapping icon) opens **Emulator Settings**, kept as an app setting (not in the project file):

- **Emulator** — 6502.ts or gopher2600. Both support Keypad Controllers on either port.
- **AtariVox (speech) in the Player 2 port** — for ROMs that speak through an AtariVox; replaces the Player 2 joystick. Switched on automatically for projects using the [AtariVox speech blocks](Actions#atarivox-speech).
- **TV signal** — Off (raw pixels), Composite or S-Video.
- **Phosphor glow**, **Scanlines** and **Gamma** — effect sliders; they cost nothing when all are off.
- **Scaling** — Sharp pixels, Smooth, or Quasi-integer (sharp, even pixels).
- **Full screen resolution** — the tallest full screen picture (Native, or 2160p down to 720p). **Full screen scaling** — same as the window, or Sharp, Smooth or Quasi-integer.
- **CPU accuracy** — Cycle exact, or Instruction (about 15% faster); changing it restarts the ROM.
- The TV signal, effects, scaling, full screen and CPU accuracy settings apply to 6502.ts only; **Reset to defaults** puts every setting back.

## Debug info (6502.ts emulator)

With the 6502.ts emulator selected, two more icons sit left of the keyboard mapping icon:

<img width="612" height="445" alt="image" src="https://github.com/user-attachments/assets/574de8bd-717d-4bf8-b64c-7d9e1fcdd0ac" />

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/bug-outline.svg?v=3" width="24" height="34" align="top" alt="bug outline icon">  
<a id="debug-overlay"></a>**Bug icon** — toggles the debug overlay (blue while on) at the top left of the screen: registers, scanline, frame number and CPU cycles used per frame. The cycle count is exact only with **Cycle exact**.

<img width="424" height="242" alt="image" src="https://github.com/user-attachments/assets/33df015e-a46b-4742-a36f-0f1344c6bed5" />

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/format-list-checks.svg?v=3" width="24" height="34" align="top" alt="format list checks icon">  
**List icon (Debug Info)** — opens a popup to choose which variables the overlay shows, with their values. The list comes from the last build, so click **Update ROM** first.

The chosen variables are saved in the project file.

While a ROM compiles, the emulator and its sound stop until the build finishes.

## The game screen
<img width="436" height="455" alt="image" src="images/48d40639-3b53-4977-8042-f9b1a3b30d28.png" />

The live emulator display, shown 4:3. Below it are buttons for the 2600's switches: **Power** (green while on), **Color/B&W**, **P1/P2 difficulty**, and **Select**/**Reset**.

## ROM buttons

- **Update ROM** / **ROM up to date** — compiles the project into a ROM and loads it; highlighted when blocks changed since the last build.
- **Restart ROM** — the circular arrow beside the power button: restarts the ROM without building.
- **Test in Stella** — (desktop app only) launches the last-compiled ROM in [Stella](https://stella-emu.github.io/); disabled until a ROM is compiled.
- <a id="save-rom"></a>**Save ROM** — saves the last-compiled ROM as `.bin` or `.a26` (the same image), named from the Project tab's Title and Version. Disabled until a ROM is compiled.
- <a id="write-rom"></a>**Write ROM** — shows right of Save ROM once a Harmony Cart is connected over USB: writes the last-compiled ROM into the cart (see Harmony Cart below). Not for PXE.

## Harmony Cart

<a id="harmony-cart"></a>The **Harmony** icon on the emulator toolbar opens the Harmony Cart popup. It has three modes:

- **Developer Mode** — writes the ROM straight into a Harmony Cart connected over USB: DPC+, and standard 2K, 4K, F8, F6 and F4 with or without Superchip. The bankswitch file each kind needs is fetched from the HarmonyCart repository on GitHub the first time and kept. Options: read each part back after writing it, tries per block, connection attempts and a pause after each write.
- **SD card** — saves the ROM onto the cart's SD card. **Multicart** saves it with the extension the cart menu needs (CU for DPC+, EF/EFS for 64K on the Harmony Encore) and lists the ROMs already on the card; **Single game (Atari 2600+ / 7800+)** saves it as autorom.bin. The desktop app and Chrome or Edge save straight onto the card.
- **BIOS** — writes the cart's loader over USB, or saves the menu as hbios.bin.

A notice shows when a cart connects, with its chip, flash, RAM and USB chip. In the browser, USB needs Chrome or Edge (Web Serial).

## ROM capacity

A live summary of how much of the compiled ROM's space your project is using, updated every time you build:

- A capacity line and progress bar of overall space used, turning a warning color near full.
- **Total Variables** — how many of the ROM's limited RAM variable slots are in use.
- **System reserved** — variable slots reserved by the app, each with its feature.
- **Required by blocks** — slots reserved because blocks in your project need them.
- **User defined** — your named variables (Variables category on the Actions tab).
- A per-bank breakdown for multi-bank ROMs: free space and what uses the rest.
