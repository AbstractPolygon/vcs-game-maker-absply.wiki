# VCS Game Maker Documentation

<sub>Version 0.51.5</sub>

VCS Game Maker is a visual environment for building Atari 2600 games. Build your game's logic with [Blockly](https://www.blockly.com/) blocks, and behind the scenes VCSGM generates [batari Basic](https://github.com/batari-Basic/batari-Basic) source code (along with a bit of assembly), compiles it into an Atari 2600 ROM, and runs that ROM in a built-in emulator preview, using either [6502.ts](https://github.com/6502ts/6502.ts) or [gopher2600](https://github.com/jetsetilly/gopher2600).

<img alt="Desktop 2026-10-03 5-07-51 PM-164" src="https://github.com/user-attachments/assets/7014cc3f-7b3e-4f12-892f-9b66f63b439a" />

This wiki documents what each tab in the app does.
## Tabs

- **[Actions](Actions)** — every Blockly block available for building your game's logic, organized by toolbox category.
- **[Title](Title)** — full-screen bitmap title screen pages, drawn with the Titlescreen Kernel.
- **[Sprites](Sprites)** — the shared pool of Player 0/Player 1 sprite animations.
- **[Background](Background)** — playfield graphics your game can display.
- **[Sound](Sound)** — sound effect presets your game can play, or use as Music tab instruments.
- **[Music](Music)** — songs, patterns, and instrument tracks your game can play.
- **[Score](Score)** — the six-digit score display's font and background color.
- **[Text](Text)** — text messages your game can display in place of the score, using the Text Minikernel.
- **[Data](Data)** — fixed, read-only lookup tables your game logic can read from at runtime.
- **[Generated](Generated)** — the batari Basic source code the app has generated from your project.
- **[Options](Options)** — project-wide settings: ROM size, kernel features, compiler tuning, and app preferences.
- **[Project](Project)** — saving, loading, and starting projects, plus the project's title/version/description metadata.
- **[About](About)** — what VCS Game Maker is, who develops it, the kernels it uses, and its emulators ([6502.ts](https://github.com/6502ts/6502.ts) and [gopher2600](https://github.com/jetsetilly/gopher2600)).

## Other pages

- **[Graphic Editor Toolbar](Graphic-Editor-Toolbar)** — the drawing tools shared by every pixel grid.
- **[Emulator](Emulator)** — a collapsible emulator preview pane: playback controls and ROM capacity info.
- **[Console](Console)** — the compile log/console pane along the bottom: build progress and error messages.
