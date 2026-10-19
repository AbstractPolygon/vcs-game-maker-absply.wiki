The Project tab is where you save, load, and start projects, browse example projects, and fill in your game's title, version, and description.

<img alt="Desktop 2026-09-26 9-23-05 PM-169" src="https://github.com/user-attachments/assets/698e2375-aa38-4be9-9623-cede71fc553b" width="800" />

## Actions

Seven icon buttons sit in a toolbar at the top of the tab, with thin dividers after Sound Banks and before Project Settings. The toolbar stays pinned to the top of the window as the tab scrolls:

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
<a id="save-project"></a>**Save** (floppy disk icon) — Writes your project back to whatever file it was last saved to or opened from, with no prompt. Each saved project also keeps the variables chosen for the emulator's debug info (see [Emulator](Emulator)) and includes a screenshot of the emulator (the same picture the camera button saves), taken after every successful build (if there is none yet, Save builds the project first, which takes a moment); it's how the project appears on an example card. The very first time you click Save in a session (or if the browser you're using can't remember a file at all — see below), there's nothing to write back to yet, so it falls through to the same picker **Save As...** uses. Every save after that goes straight back to the same file silently.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-save-edit.svg?v=3" width="24" height="34" align="top" alt="content save edit icon">  
**Save As...** (floppy disk with pencil icon) — Always prompts you for a location, even if Save already has a file to write to. Whatever you pick here becomes the new file Save writes back to afterward.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/cog-outline.svg?v=3" width="24" height="34" align="top" alt="cog outline icon">  
**Project Settings** (gear icon) — Shows the [Project Settings](#project-settings) section.

> **Note on saving:** In Chrome, Edge, or another Chromium-based browser, Save and Save As... can write straight back to file on your computer. In Firefox, Safari, every save downloads a new file instead, a limitations of those browsers. The same download/file-input fallback also kicks in on a Chromium browser if VCSGM is embedded in a cross-origin iframe (e.g. on a site that embeds the app).

## Project Settings

Fill in the details about you and your game. These are saved as part of the project file, and any fields you fill in also get written as a comment at the top of the generated batari Basic source code.

<img width="916" height="440" alt="image" src="https://github.com/user-attachments/assets/98e63cef-032d-4d24-bfec-7bc8b3482e45" />

- **Project Title** — Your game's name. Also used to build the suggested filename when you save (e.g. `My_Cool_Game_2026-08-27.vcsgm`).
- **Developer** — Your name or studio name.
- **Version** — Your game's version number (e.g. `1.0.0`).
- <a id="increment-on-save"></a>**Increment on Save** — When on, bumps the Version field's last segment automatically every time you save (`1.2.3` → `1.2.4`), and each save writes a new file with that version in its name instead of overwriting the last one, even with Save (not only Save As). The browser asks which folder to use once per session, and after that new files go there without prompting. This is a standing app preference, not part of the project file, so it stays set across different projects.
- **Website** — A link for your game, if you have one.
- **Email** — A contact address for your game, if you'd like one attached.
- **Project Description** — Free-form notes about your game.

## Sound Banks

The **Sound Banks** button in the toolbar shows sounds and sound banks you can download from GitHub and bring into the open project. Each card shows the sound's name (for a single sound, the name saved in its file) or the bank's file name, whether it is a sound or a bank, and for a bank how many sounds it holds and their names.

<img width="890" height="598" alt="image" src="https://github.com/user-attachments/assets/7bc63087-3f37-4139-bb90-f83e9bdad3d3" />

- The **Search** field above the cards (next to the **Show** dropdown) narrows them down as you type: every word you enter has to appear in a card's name, developer, kernel or sound names.
- The **play button** on a card previews the sound, or every sound in a bank one after another (a sound with a DPC+ waveform is played the way the DPC+ chip plays it, so every waveform of a bank sounds like itself). Click it again (it becomes a stop button) to stop. With the Sound tab's DIM option on, previews play at the DIM volume.
- Click a card to open the **Import Sound Bank** popup for the open project: pick which sounds to import and, when some share a name with sounds already in the project, tick **Replace existing** to replace those (leave it off to add them as new sound effects). A single sound has no checkboxes, only Replace existing when its name is already taken.

Sounds and banks that were exported by a newer version of the app than the one you are running are not listed. (Every exported file records the version of the app that made it: sounds, banks, songs, song banks, patterns, title screens and projects.)

The sounds come from the `soundbanks` folder of the [vcs-game-maker-content](https://github.com/AbstractPolygon/vcs-game-maker-content) repository (and the folders inside it): `.vcssnd` files are single sounds, `.vcsbnk` files are banks. Like the examples, they are checked once each time the app starts, stored in your browser, and listed offline from the stored copies. The screen you were on is kept when you refresh the page.

## Example Projects

The **Example Projects** button in the toolbar shows a grid of example projects: each card has a screenshot, the project's title, version and developer.

The **Search** field above the cards narrows them down as you type: every word you enter has to appear in a card's name, title, developer, version, kernel or description.

Click an example card to open view details about the example project. **Open example** loads it, **Close** dismisses the popup.

Examples saved by a newer version of the app than the one you are running are not listed.

The examples come from the `examples` folder of the [vcs-game-maker-content](https://github.com/AbstractPolygon/vcs-game-maker-content) repository. Once each time the app starts, it checks that repo (the address is shown while it downloads): new or changed `.vcsgm` files are downloaded and stored in your browser. The list works offline from the stored copies; the first start needs an internet connection.
