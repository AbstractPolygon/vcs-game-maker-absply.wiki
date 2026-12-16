# About

**Official:** [haroldo-ok.itch.io/vcs-game-maker](https://haroldo-ok.itch.io/vcs-game-maker)  
**Experimental:** [abstractpolygon.com/vcs-game-maker](https://abstractpolygon.com/vcs-game-maker)

VCS Game Maker is a visual environment for building Atari 2600 games. Build your game's logic with [Blockly](https://www.blockly.com/) blocks, and behind the scenes VCSGM generates [batari Basic](https://github.com/batari-Basic/batari-Basic) source code (along with a bit of assembly), compiles it into an Atari 2600 ROM, and runs that ROM in a built-in emulator preview, using either [6502.ts](https://github.com/6502ts/6502.ts) or [Gopher2600](https://github.com/jetsetilly/gopher2600).

## Contributors

- **Haroldo de Oliveira Pinheiro** — Creator of VCS Game Maker  
  [github.com/haroldo-ok](https://github.com/haroldo-ok)
- **Nick R. / AbstractPolygon** — Lead Designer/Developer
[abstractpolygon.com](https://abstractpolygon.com)

## Supported Kernels/Minikernels

- **Standard Kernel** — batari Basic's built-in playfield/sprite kernel  
  [github.com/batari-Basic/batari-Basic](https://github.com/batari-Basic/batari-Basic)
- **DPC+ Kernel (Experimental)** — batari Basic's DPC+ kernel, for the Harmony/Melody cartridge format  
  [github.com/batari-Basic/batari-Basic](https://github.com/batari-Basic/batari-Basic)
- **PXE Kernel (Alpha)** — Adapted from ZackAttack's PXE kernel (Phantom Logic), part of batari Basic 1.9  
  [forums.atariage.com](https://forums.atariage.com/topic/381582-pxe-pronounced-pixie-new-elf-based-bb-kernel/)
- **Titlescreen Kernel** — Adapted from RevEng's Titlescreen Kernel  
  [forums.atariage.com](https://forums.atariage.com/topic/169819-the-titlescreen-kernel/)
- **Text Minikernel** — Adapted from Karl G's Text Minikernel  
  [forums.atariage.com](https://forums.atariage.com/topic/287652-text-minikernel/)

## Desktop app

The same app also runs as a desktop program, built with Electron for Windows, macOS and Linux. The installers are attached to each release on the [Releases page](https://github.com/AbstractPolygon/vcs-game-maker-absply/releases):

- **Windows** — a Setup `.exe` (a wizard: for all users or just you, the folder, the shortcuts) and a Setup `.msi` (Windows Installer), for Intel/AMD and ARM computers; both install the 64-bit app. If the `.msi` stops with error 2502 or 2503, use the `.exe`.
- **macOS** — a `.dmg` or a `.zip`, each for Apple Silicon (`arm64`) and Intel (`x64`) Macs.
- **Linux** — an AppImage for 64-bit Intel/AMD (`x64`) and for ARM (`arm64`) computers, in a `.tar.gz` (unpack it, then run the file; it needs no install and works on most distributions); a **Flatpak** (`.flatpak`) and a **snap** (`.snap`) for the same two kinds of computer, to install with `flatpak install` or `snap install --dangerous`; and a **VCS portable** folder for the Atari VCS (2021), whose system is based on Debian 10.
- **Web** — `VCS-Game-Maker-web-<version>.zip`, the whole site to put on any web server.

The installers are not signed, so Windows and macOS show a security warning the first time you open them. The desktop app has no menu bar on Windows and Linux. It adds the **Test in Stella** button and the **Stella installation location** option (see [Emulator](Emulator) and [Options](Options)); it is otherwise the same app.

Dependency updates are kept current automatically by [Dependabot](https://github.com/dependabot).
