The Sound tab defines named **sound effect presets** — reusable AUDC/AUDF/AUDV/duration combinations your game can trigger with the "Play sound effect" block, or use as instruments on the Music tab.

<img alt="The Sound tab" src="images/ui-sound.png" width="800" />

## Sound bank

Two icons sit under the "Sound" title, same spot as the Project tab's Save/Open icons:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-export.svg?v=3" width="24" height="34" align="top" alt="database export icon">  
<a id="export-sound-bank"></a>**Export bank** — saves every sound on this tab into one `.vcsbnk` sound bank file.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-import.svg?v=3" width="24" height="34" align="top" alt="database import icon">  
**Import bank** — loads a sound bank and lets you pick which sounds to bring in. **Replace existing** overwrites sounds with a matching name; the rest become new cards. Also used by the Project tab's [Sound Banks](Project#sound-banks) screen.

**Import audio files** — turns recordings (WAV, OGG, MP3...) into sounds, keeping their length. On DPC+ each is fitted to the DPC+ chip (a custom waveform), the TIA (one of its sound types with a divider) or both; on the standard kernel and PXE to the TIA only. Set each file's **Sound name**, **Sound is**, **Fit as**, **Bars** (24 or 32) and **Fit quality**.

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

- **ID** (the badge in the card's top-left) — the sound's position in the list (1 = first). Blocks and tracks that use a sound follow it when the list is reordered; IDs held in variables are not followed. Beside it, the sound's size in ROM: "≈N bytes", about what the code of one **Play sound effect** block takes for this sound (each block that plays it has its code), or the bytes the last build measured for every block that plays it, until you change the sound again.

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

PXE has no DPC+ sound chip and plays every sound on the TIA, so with PXE on the cards are TIA cards (a **Sound type**, no waveform and no TIA / ARM switch), and previews play the TIA. Turning PXE on converts the sounds as switching to the standard kernel does; turning it off makes them DPC+ sounds again from their TIA settings.

## Using sounds from your blocks

On the Actions tab, the **Sound** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_play.png?v=2" width="565" alt="Play sound effect Kick on Ch0">

**Play sound effect [name] on [channel] [loop]** — plays a Sound tab preset on channel 0 or 1, repeating if loop is ticked.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/simple_sound_set.png?v=2" width="656" alt="Play sound 0/11 No sound (silent). with frequency 31 , volume 15 and duration 20 on Ch0">

**Play sound [type] with frequency [n], volume [n] and duration [n] on [channel] [loop]** — plays a one-off sound with the given settings.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_stop.png?v=1" width="299" alt="Stop sound on channel 0">

**Stop sound on [channel]** — silences the sound playing on the channel.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/soundfx_max_volume.png?v=1" width="317" alt="Set max sound volume to 15">

**Set max sound volume to [0-15]** — sets the loudest volume any sound or note can use (15 = no limit).

### AtariVox speech

The [AtariVox](https://store.atariage.com/products/atarivox-speech-synthesizer) is a speech chip in the Player 2 controller port; the Player 2 joystick cannot be used with it.

Each saying block can speak **now** or **after the current phrase** (a queue of two); a project can have at most 254 phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_text.png?v=3" width="666" alt="AtariVox say text Example message now">

**AtariVox say text [message]** — speaks a message from the [Text](Text) tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_card.png?v=3" width="400" alt="AtariVox say text card ID 1 now">

**AtariVox say text card ID [number]** — speaks the Text card with that ID, chosen at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_number.png?v=3" width="330" alt="AtariVox say number 10 now">

**AtariVox say number [value]** — speaks a number from 0 to 255 as words.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say.png?v=3" width="667" alt="AtariVox say phonemes HE EH LE OWWW now">

**AtariVox say phonemes [words]** — speaks a phrase of sounds separated by spaces. The words are:

| Kind | Words | What they do |
| --- | --- | --- |
| Allophones | IY, IH, EH, AY, UW, OWWW, MM, SO, HE and so on | The sounds of speech. HE EH LE OWWW is "hello". |
| Sound effects | R0 to R9, A0 to A9, B0 to B9, C0 to C9, D0 to D11, M0, M1, M2 | R robot, A alarm, B beeps, C biological, D tones, M0 sonar ping, M1 pistol shot, M2 "wow". |
| Pauses | PAUSE30, PAUSE60, PAUSE90, PAUSE200, PAUSE700, PAUSE1000 | A silence of that many milliseconds. |
| Speech changes | FAST, SLOW, STRESS, RELAX | Change how the words after them are spoken. |
| Settings | VOLUME n, SPEED n, PITCH n, BEND n, DELAY n | A number from 0 to 254 after the word. |
| Any byte | #n | The byte n (0 to 254) as it is. |

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_voice.png?v=3" width="367" alt="AtariVox set volume (0-127) to 90">

**AtariVox set [volume / speed / pitch / bend] to [number]** — changes the voice for later phrases (volume 0-127, speed 0-127, pitch 0-255, bend 0-15).

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice.png?v=1" width="303" alt="AtariVox use voice">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice_id.png?v=1" width="285" alt="AtariVox use voice ID 1">

**AtariVox use voice [voice]** / **AtariVox use voice ID [n]** — switches to a voice from the [Vox](Vox) tab for later phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_stop.png?v=3" width="302" alt="AtariVox stop sending speech">

**AtariVox stop sending speech** — stops sending the rest of the current phrase.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_busy.png?v=3" width="389" alt="AtariVox is still being sent a phrase">

**AtariVox is still being sent a phrase** — true while a phrase is still being sent to the chip.

#### AtariVox memory

An AtariVox also holds a 32 KB memory chip for data kept between plays.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_save.png?v=3" width="562" alt="AtariVox memory: save 0 in slot 0">

**AtariVox memory: save [value] in slot [number]** — saves a byte (0-255) in a slot from 0 to 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_load.png?v=3" width="597" alt="AtariVox memory: load slot 0 into item">

**AtariVox memory: load slot [number] into [variable]** — reads a slot into a variable; a slot never saved holds 255.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_memory_check.png?v=1" width="461" alt="AtariVox memory: is there a memory? set item">

**AtariVox memory: is there a memory? set [variable]** — sets the variable to 1 if a memory is plugged in, else 0.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_add.png?v=1" width="585" alt="AtariVox high scores: add the score, set item to its place">

**AtariVox high scores: add the score, set [variable] to its place** — adds the score to the top-10 table and sets the variable to its place (1-10), or 0 if not placed.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_get.png?v=1" width="603" alt="AtariVox high scores: put place 1 of the table in the score">

**AtariVox high scores: put place [n] of the table in the score** — puts the score at that place (1 = best) into the score.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/avox_highscore_clear.png?v=1" width="381" alt="AtariVox high scores: clear the table">

**AtariVox high scores: clear the table** — sets all 10 places to 0.

In the editor the memory lasts until the page is closed.
