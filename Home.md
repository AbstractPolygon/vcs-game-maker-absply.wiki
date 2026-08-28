# VCS Game Maker Documentation

VCS Game Maker is a no-code environment for building Atari 2600 games. Build your game's logic with [Blockly](https://developers.google.com/blockly) blocks, and behind the scenes the app generates [batari Basic](https://www.randomterrain.com/atari-2600-memories-batari-basic-commands.html) source code (along with a bit of assembly), compiles it into a real Atari 2600 ROM and runs that ROM in a built-in [Javatari](https://javatari.org/) emulator preview.

<img alt="Desktop 2026-08-27 8-34-27 PM-35" src="https://github.com/user-attachments/assets/2a32e13c-efa1-4429-b853-b45a97521397" />


This wiki documents what each tab in the app does.
## Tabs

- **[Actions](Actions)** — every Blockly block available for building your game's logic, organized by toolbox category.
- **[Player](Player)** — Player 0/Player 1 sprite animations.
- **[Background](Background)** — playfield graphics your game can display.
- **[Sound](Sound)** — sound effect presets your game can play, or use as Music tab instruments.
- **[Music](Music)** — songs, patterns, and instrument tracks your game can play.
- **[Score](Score)** — the six-digit score display's font and background color.
- **[Text](Text)** — named text messages your game can display in place of the score, using the Text Minikernel.
- **[Data](Data)** — fixed, read-only lookup tables your game logic can read from at runtime.
- **[Generated](Generated)** — the actual batari Basic source code the app has built from your project.
- **[Options](Options)** — project-wide settings: ROM size, kernel features, compiler tuning, and app preferences.
- **[Project](Project)** — saving, loading, and starting projects, plus the project's own title/version/description metadata.

More tabs will be documented here as pages are added.

## Other pages

- **[Emulator](Emulator)** — the collapsible emulator preview pane: playback controls and ROM capacity info.
- **[Console](Console)** — the compile log/console pane along the bottom: build progress and error messages.
- **[Contributors](Contributors)** — who builds VCS Game Maker.
