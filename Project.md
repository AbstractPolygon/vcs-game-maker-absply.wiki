The Project tab is where you save, load, and start projects, browse example projects, and fill in your game's title, version, and description.

<img alt="Desktop 2026-09-26 9-23-05 PM-169" src="https://github.com/user-attachments/assets/698e2375-aa38-4be9-9623-cede71fc553b" />

## Actions

Six icon buttons sit in a toolbar at the top of the tab, with thin dividers after Example Projects and before Project Settings. The toolbar stays pinned to the top of the window as the tab scrolls:

<img width="143" height="28" alt="image" src="https://github.com/user-attachments/assets/8d185957-ad28-4a65-b367-686559211498" />

**Example Projects** (Atari joystick icon, first in the toolbar) — Shows the available [Example Projects](#example-projects).

**Save** (floppy disk icon) — Writes your project back to whatever file it was last saved to or opened from, with no prompt. Each saved project also includes a screenshot of the emulator (the same picture the camera button saves), taken while a ROM is running; it's how the project appears on an example card. The very first time you click Save in a session (or if the browser you're using can't remember a file at all — see below), there's nothing to write back to yet, so it falls through to the same picker **Save As...** uses. Every save after that goes straight back to the same file silently.

**Save As...** (floppy disk with pencil icon) — Always prompts you for a location, even if Save already has a file to write to. Whatever you pick here becomes the new file Save writes back to afterward.

**Open Project** (folder icon) — Opens an existing `.vcsgm` project file.

**Create New Project** (blank page icon) — Clears everything and starts fresh, after a confirmation dialog.

**Project Settings** (gear icon) — Shows the [Project Settings](#project-settings) section.

> **Note on saving:** In Chrome, Edge, or another Chromium-based browser, Save and Save As... can write straight back to file on your computer. In Firefox, Safari, every save downloads a new file instead, a limitations of those browsers. The same download/file-input fallback also kicks in on a Chromium browser if VCSGM is embedded in a cross-origin iframe (e.g. on a site that embeds the app).

## Project Settings

Fill in the details about you and your game. These are saved as part of the project file, and any fields you fill in also get written as a comment at the top of the generated batari Basic source code.

<img width="916" height="440" alt="image" src="https://github.com/user-attachments/assets/98e63cef-032d-4d24-bfec-7bc8b3482e45" />

- **Project Title** — Your game's name. Also used to build the suggested filename when you save (e.g. `My_Cool_Game_2026-08-27.vcsgm`).
- **Developer** — Your name or studio name.
- **Version** — Your game's version number (e.g. `1.0.0`).
- **Increment on Save** — When on, bumps the Version field's last segment automatically every time you save (`1.2.3` → `1.2.4`). This is a standing app preference, not part of the project file, so it stays set across different projects.
- **Website** — A link for your game, if you have one.
- **Email** — A contact address for your game, if you'd like one attached.
- **Project Description** — Free-form notes about your game.

## Example Projects

The **Example Projects** button in the toolbar shows a grid of example projects: each card has a screenshot, the project's title, version and developer.

Click an example card to open view details about the example project. **Open example** loads it, **Close** dismisses the popup.

The examples come from the `examples` folder of VCS Game Maker's GitHub repository (there are none published at the moment, so the list is empty). Once each time the app starts, it checks that repo: new or changed `.vcsgm` files are downloaded and stored in your browser. The list works offline from the stored copies; the first start needs an internet connection.
