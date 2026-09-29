# VCS Game Maker Documentation

<sub>Version 0.51.5</sub>

VCS Game Maker is a no-code environment for building Atari 2600 games. Build your game's logic with [Blockly](https://www.blockly.com/) blocks, and behind the scenes VCSGM generates [batari Basic](https://github.com/batari-Basic/batari-Basic) source code (along with a bit of assembly), compiles it into a real Atari 2600 ROM and runs that ROM in a built-in [gopher2600](https://github.com/jetsetilly/gopher2600) emulator preview.

<img alt="Desktop 2026-08-27 8-34-27 PM-35" src="images/2a32e13c-efa1-4429-b853-b45a97521397.png" />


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

## Other pages

- **[Graphic Editor Toolbar](Graphic-Editor-Toolbar)** — the Move/Pencil/Eraser/Fill/Line/Rectangle/Oval/marquee-select/Undo/Redo/Flip/Export/Import/Set height tool row shared by the Sprites, Background, Title, and Score tabs' pixel editors.
- **[Emulator](Emulator)** — a collapsible emulator preview pane: playback controls and ROM capacity info.
- **[Console](Console)** — the compile log/console pane along the bottom: build progress and error messages.
- **[Contributors](Contributors)** — who develops VCS Game Maker.
