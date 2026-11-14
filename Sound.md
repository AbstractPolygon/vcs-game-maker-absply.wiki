The Sound tab defines named **sound effect presets** — reusable AUDC/AUDF/AUDV/duration combinations your game can trigger with the "Play sound effect" block, or use as instruments on the Music tab.

<img alt="Desktop 2026-08-27 11-46-16 PM-372" src="images/49fa1047-75d4-4f9b-8bc6-5045450392e0.png" width="800" />

## Sound bank

Two icons sit under the "Sound" title, same spot as the Project tab's Save/Open icons:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-export.svg?v=3" width="24" height="34" align="top" alt="database export icon">  
<a id="export-sound-bank"></a>**Export bank** — saves every sound on this tab into one `.vcsbnk` sound bank file.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-import.svg?v=3" width="24" height="34" align="top" alt="database import icon">  
**Import bank** — loads a sound bank and lets you pick which sounds to bring in. **Replace existing** overwrites sounds with a matching name; the rest become new cards. Also used by the Project tab's [Sound Banks](Project#sound-banks) screen.

**Import audio files** (DPC+) — turns recordings (WAV, OGG, MP3...) into custom DPC+ waveforms. Set each file's **Sound name**, **Sound is**, **Fit as**, **Bars** (24 or 32) and **Fit quality**.

## DIM

Sits in the toolbar to the right of the Stop/Play buttons.

- **DIM** (switch) / **percentage slider** — when on, every sound and music note plays at this percentage of its volume, including in the emulator. A browser-wide preference, not saved with the project.

## List controls

**Show** and **Columns** also sit in the toolbar, after DIM.
<img width="281" height="135" alt="image" src="images/3a03b065-f9e0-409a-8fd5-91642bd4a09c.png" />

- **Show** — filters the list to All, Instruments or Sounds (see the instrument tag below).
- **Columns** — lays cards out in several columns.

## Sound cards
<img width="299" height="260" alt="image" src="images/b3a52e29-56e6-4c3a-8512-b7269b0c2754.png" />

Click the **+** button in the bottom-right corner to add a new sound. Each card has:

- **Note color swatch** — sets the note color in the Music tab's piano roll; one is assigned by default.
- **Sound name** — shown in the "Play sound effect" dropdown and the Music tab's instrument picker.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/piano.svg?v=3" width="24" height="34" align="top" alt="piano icon">  
<a id="instrument-tag"></a>**Instrument tag** (piano icon) — a tag for the Show filter above; changes nothing else.

- **ID** (the badge in the card's top-left) — the sound's position in the list (1 = first). Blocks and tracks that use a sound follow it when the list is reordered; IDs held in variables are not followed.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/play.svg?v=3" width="24" height="34" align="top" alt="play icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/stop.svg?v=3" width="24" height="34" align="top" alt="stop icon">  
<a id="sound-preview"></a>**Play** (**Space**) / **Stop** — preview the selected sound in the browser. **Loop** repeats it until you press Stop.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=3" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=3" width="24" height="34" align="top" alt="import icon">  
**Export** (**Shift+E**) / **Import** (**Shift+I**) — save or load one sound as a `.vcssnd` file.

The chevron collapses a card; drag the strip at the top of a card to reorder.

### Parameters

- **Sound type** — one of the Atari's 11 distinct AUDC waveforms.
- **Frequency** — the AUDF value, 0-31; in-tune sound types offer only clean-pitch values.
- **Volume** — the AUDV value, 0-15.
- **Duration** — how many frames the sound plays; locked to the envelope's length when **Envelope** is on.

### Arpeggio
<img width="317" height="43" alt="image" src="images/581239a6-dd25-4579-b147-c2291cfe00e3.png" />

Rapidly flips between the note's pitch and a second pitch to fake a chord, in blocks and on the Music tab.

- **Speed** — how often the pitch flips, as a fraction of the tempo.
- **Interval** — the pitch jump between the two pitches.
- **Range** — 1 OCT cycles between the note and note + interval; 2 OCT repeats it one octave up as well.

### Envelope
<img width="854" height="170" alt="image" src="images/bfdd0d67-7fa4-4003-9920-346d8ffa8e21.png" />

Shapes the volume over time (Attack/Decay/Sustain/Release) instead of a fixed volume, in blocks and on the Music tab.

- **Attack** — frames to ramp up to full volume (up to 64).
- **Decay** — frames to ramp down to the Sustain level (up to 64).
- **Sustain length** — frames the Sustain is held before Release (up to 64).
- **Sustain Volume** — the volume held after Decay, in percent of full volume.
- **Release** — frames to ramp down to silence (up to 64).
- **Staircase** — plays the envelope in steps. **Step** sets the volume increment and **Hold** the frames per level.
- A project can have up to 254 different volume shapes; the four stages total at most 255 frames.
- Drag the points on the envelope graph to edit it.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/restore.svg?v=3" width="24" height="34" align="top" alt="restore icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/undo.svg?v=3" width="24" height="34" align="top" alt="undo icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/redo.svg?v=3" width="24" height="34" align="top" alt="redo icon">  
**Reset envelope to default** / **Undo** (**Ctrl+Z**) / **Redo** (**Ctrl+Y**) — reset the envelope, or step through its edit history.

### Frequency sweep

Moves the pitch while the sound plays:

- **End frequency** — the frequency (0 to 31) the sweep ends on; a higher number is a lower pitch.
- **Step** — how far the frequency moves per step (1 to 8).
- **Every** — frames between steps (1, 2, 3, 4, 6 or 8).
- **Wrap** — on, the sweep goes the long way round past 31 back to 0.
- **Repeat** — on, the sweep restarts from the card's frequency at the end.

A sound with a changing pitch can be up to 255 frames long.

### Frequency envelope

Shapes the pitch over time like the volume Envelope. Set the **Amount** (-31 to 31; positive is a lower pitch) and the same stages as the volume envelope.

## AtariVox cards

With the AtariVox on (Options tab), a card can be **AtariVox**: **Plays** picks one of 43 SpeakJet sounds or a **Voice** of the [Vox](Vox) tab, usable as a [Music tab](Music#voices-as-instruments) instrument.

## DPC+ sounds {#dpc-sound}

With the DPC+ kernel a sound card plays on the DPC+ sound chip instead of the TIA:

- **Waveform editor** — pick a waveform type and drag the bars to draw it. The **bars** dropdown sets 4, 8, 12, 16, 24 or 32 bars.
- **Frequency** — a piano-key selector instead of the TIA divider.
- **Instrument, sound or percussion** — each card is one of the three kinds; percussion goes in the Hit row.
- **Channels** — three chip voices play at once; **Channel 1 (TIA)** keeps the TIA sound types.
- **TIA / ARM** — switches a card between TIA sound (channel 1) and DPC+ chip sound (channels 0, 2 and 3).
- **Preview** — plays the sound as the chip does, at 4-bit quality.
- **Sweep, frequency envelope and arpeggio** — work in semitones here; the sweep goes from the card's **Note** to an **End note**, with no Wrap.
- **Converting** — switching kernels converts sounds as closely as possible, with a message when one cannot be converted.

## Using sounds from your blocks

On the Actions tab, the Sound category has:

- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_play.png?v=2" width="565" alt="Play sound effect Kick on Ch0"><br>**Play sound effect [name] on [channel] [loop]** — plays a preset on channel 0 or 1; **loop** repeats it until stopped.
- <a id="play-sound-type"></a><img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/simple_sound_set.png?v=2" width="656" alt="Play sound 0/11 No sound (silent). with frequency 31 , volume 15 and duration 20 on Ch0"><br>**Play sound [type] with frequency [n], volume [n] and duration [n] on [channel] [loop]** — plays a one-off sound without a preset.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_stop.png?v=1" width="299" alt="Stop sound on channel 0"><br>**Stop sound on [channel]** — silences the channel's sound, a loop included.
- <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_max_volume.png?v=1" width="317" alt="Set max sound volume to 15"><br>**Set max sound volume to [0-15]** — the loudest volume any sound or note can play at (15 is no limit).

See the [Actions tab's Sound category](Actions#sound) for every Sound block.
