The Project tab is where you save, load, and start projects, browse example projects, and fill in your game's title, version, and description.

<img alt="Desktop 2026-09-26 9-23-05 PM-169" src="https://github.com/user-attachments/assets/698e2375-aa38-4be9-9623-cede71fc553b" width="800" />

## Actions

Seven icon buttons sit in a toolbar pinned to the top of the tab, with dividers after Sound Banks and before Project Settings:

<img width="143" height="28" alt="image" src="https://github.com/user-attachments/assets/8d185957-ad28-4a65-b367-686559211498" />

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/joystick.svg?v=3" width="24" height="34" align="top" alt="joystick icon">  
**Example Projects** (Atari joystick icon, first in the toolbar) — Shows the available [Example Projects](#example-projects).

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/waveform.svg?v=3" width="24" height="34" align="top" alt="waveform icon">  
**Sound Banks** (waveform icon, right of Example Projects) — Shows the available [Sound Banks](#sound-banks).

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/file-plus-outline.svg?v=3" width="24" height="34" align="top" alt="file plus outline icon">  
**Create New Project** (blank page icon) — Clears everything and starts fresh, after a confirmation dialog.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/folder-open.svg?v=3" width="24" height="34" align="top" alt="folder open icon">  
**Open Project** (folder icon) — Opens an existing `.vcsgm` project file.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-save.svg?v=3" width="24" height="34" align="top" alt="content save icon">  
<a id="save-project"></a>**Save** (floppy disk icon) — Writes the project to its last file without a prompt; the first save of a session acts like **Save As...**. It also stores a screenshot for the example card and the variables chosen for the [Emulator](Emulator) debug info.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-save-edit.svg?v=3" width="24" height="34" align="top" alt="content save edit icon">  
**Save As...** (floppy disk with pencil icon) — Always prompts for a location, which then becomes the file Save writes to.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/cog-outline.svg?v=3" width="24" height="34" align="top" alt="cog outline icon">  
**Project Settings** (gear icon) — Shows the [Project Settings](#project-settings) section.

> **Note on saving:** Chromium browsers (Chrome, Edge) can write straight back to a file; Firefox and Safari download a new file on every save.

## Project Settings

Details about you and your game, saved in the project and written as a comment at the top of the generated batari Basic source.

<img width="916" height="440" alt="image" src="https://github.com/user-attachments/assets/98e63cef-032d-4d24-bfec-7bc8b3482e45" />

- **Project Title** — Your game's name, also used in the suggested save filename.
- **Developer** — Your name or studio name.
- **Version** — Your game's version number (e.g. `1.0.0`).
- <a id="increment-on-save"></a>**Increment on Save** — When on, each save bumps the Version's last segment (`1.2.3` → `1.2.4`) and writes a new file instead of overwriting. It is an app preference, not saved in the project.
- **Website** — A link for your game, if you have one.
- **Email** — A contact address for your game, if you'd like one attached.
- **Project Description** — Free-form notes about your game.

## Sound Banks

The **Sound Banks** button shows sounds and banks you can download from GitHub into the open project. Each card shows its name, type and, for a bank, its sounds.

<img width="890" height="598" alt="image" src="https://github.com/user-attachments/assets/7bc63087-3f37-4139-bb90-f83e9bdad3d3" />

- The **Search** field narrows the cards; every word must appear in a card's name, developer, kernel or sound names.
- The **play button** previews a sound or each sound of a bank; click again to stop. Previews use the DIM volume when the Sound tab's DIM option is on.
- Click a card to open the **Import Sound Bank** popup: pick sounds to import and tick **Replace existing** to overwrite same-named ones.

Sounds and banks exported by a newer app version are not listed.

The sounds come from the `soundbanks` folder of the [vcs-game-maker-content](https://github.com/AbstractPolygon/vcs-game-maker-content) repository: `.vcssnd` files are sounds, `.vcsbnk` files are banks. They are checked at each app start and stored in your browser for offline use.

## Example Projects

The **Example Projects** button in the toolbar shows a grid of example projects: each card has a screenshot, the project's title, version and developer.

The **Search** field narrows the cards by name, title, developer, version, kernel or description.

Click an example card to open view details about the example project. **Open example** loads it, **Close** dismisses the popup.

Examples saved by a newer version of the app than the one you are running are not listed.

The examples come from the `examples` folder of the [vcs-game-maker-content](https://github.com/AbstractPolygon/vcs-game-maker-content) repository; new or changed `.vcsgm` files are downloaded at each app start and stored in your browser. The first start needs an internet connection.
