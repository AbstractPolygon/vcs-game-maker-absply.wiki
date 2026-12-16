*This feature is in beta (1.5) - things may change.*

The Music tab builds **songs**: a playlist of reusable **patterns**, each holding one or more **instrument tracks** of notes, played back using Sound tab presets as instruments.

<img width="893" height="629" alt="image" src="https://github.com/user-attachments/assets/5223a1b0-2637-4829-976f-7926acc8d6fd" />

## Toolbar
<img width="364" height="34" alt="image" src="https://github.com/user-attachments/assets/5127d95e-741b-425f-9b4c-bb6a98b00bd7" />

The toolbar above the songs has these tools, left to right:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-export.svg?v=2" width="24" height="34" align="top" alt="database export icon">  
<a id="export-song-bank"></a>**Export song bank** — saves every song in the project, plus the instruments they use, into one `.vcsmus` file.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/database-import.svg?v=2" width="24" height="34" align="top" alt="database import icon">  
**Import song bank** — loads a song bank file. Songs with a matching name are replaced (keeping their ID); the others are added.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=2" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=2" width="24" height="34" align="top" alt="import icon">  
**Export song** / **Import song** — save or load the current song as a single `.vcsmus` file (older `.json` files still import).

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/file-music-outline.svg?v=2" width="24" height="34" align="top" alt="file music outline icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/file-music.svg?v=2" width="24" height="34" align="top" alt="file music icon">  
**Export song to a .MID file** / **Import a .MID file** — save the current song as a standard MIDI file, or make a song from one (see [MIDI files](#midi-files) below). The export has a MIDI track for each channel at the song's tempo; notes in an instrument's Hit row go on the drum channel as a snare, and each note's volume becomes its velocity.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/target.svg?v=2" width="24" height="34" align="top" alt="target icon">  
<a id="auto-switch-pattern"></a>**Auto-switch to whichever pattern is playing** (target icon) — the visible pattern follows playback.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/repeat.svg?v=2" width="24" height="34" align="top" alt="repeat icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/stop.svg?v=2" width="24" height="34" align="top" alt="stop icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/play.svg?v=2" width="24" height="34" align="top" alt="play icon">  
**Loop** / **Stop** (**Space**) / **Play the full pattern sequence** (**Space**) — the preview controls. **Loop** repeats playback until stopped; Space toggles Stop and Play.

## DIM

Sits in the toolbar to the right of the Play button. Same switch and slider as on the [Sound](Sound) tab (shared); when on, every note plays at that percentage of its volume.

## Songs

Click the **+** button in the bottom-right corner to add a new song. Each card has:

- **Song name** / **Tempo (BPM)** — the song's name and default tempo.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the name or list position. Beside it, the size of the song's note data in ROM: "≈N bytes" worked out from its patterns (made into pages for each channel, a pattern played again counted once), the bytes the last build used until you change the song again, or "not in ROM" when the build left it out.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=2" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=2" width="24" height="34" align="top" alt="import icon">  
**Export** / **Import** — save or load a song as a `.vcsmus` file (older `.json` files still import).

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/target.svg?v=2" width="24" height="34" align="top" alt="target icon">  
**Auto-switch to whichever pattern is playing** (target icon) — the visible pattern follows playback.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/repeat.svg?v=2" width="24" height="34" align="top" alt="repeat icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/stop.svg?v=2" width="24" height="34" align="top" alt="stop icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/play.svg?v=2" width="24" height="34" align="top" alt="play icon">  
**Loop** / **Stop** (**Space**) / **Play the song: the clips of every lane** (**Space**) — preview this song in the browser. **Loop** repeats it until stopped; Space toggles Stop and Play.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=2" width="24" height="34" align="top" alt="delete icon">  
**Delete this song** — asks for confirmation; only shown when there is more than one song.

The chevron collapses a song; drag the strip at the top of a card to reorder songs.

## Sequencer

The song's playlist: a **lane** for each music channel of the kernel (2 on the standard kernel and PXE, 4 on DPC+), with **clips** of the song's patterns along it. The clips of every lane play together, each lane on its channel. An instrument row set to **Any (lane)** plays on the channel of the lane its pattern's clip is on.

The Sequencer's toolbar, left to right:

- **Undo** / **Redo** — the playlist's changes.
- **Move** — drag a clip along its lane or to another lane; drag its right edge to repeat it.
- **Clip snap (slices per step)** — where clips and their edges land.
- **Add pattern** and the lane beside it — puts a clip of a pattern at the end of that lane.
- **Fit zoom to this song's clips**, **Zoom out**, the zoom slider and **Zoom in**.
- **Loop** / **Stop** / **Play the song: the clips of every lane** (**Space**).

On the playlist:

- Click a clip to show and edit its pattern below. The pattern's ID and name are in the clip's top left corner.
- Drag a clip's right edge to make it longer (the pattern repeats) or shorter (it is cut on the snap, also shorter than the pattern).
- The **×** on a clip removes it.
- Drag the bar under the lanes to make them taller or shorter: tall lanes show the notes of each clip's pattern. Double-click a lane's label to collapse or expand it.
- A playhead shows where the song is while it plays.
- A "sequence chip" of the Music blocks below is a clip of the playlist.

## Patterns

The active pattern (picked by clicking a clip of the Sequencer, or by the name field below) shows:

- **Pattern name** — a combobox: pick an existing pattern from this song, or type a new name to create one.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/plus.svg?v=2" width="24" height="34" align="top" alt="plus icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-duplicate.svg?v=2" width="24" height="34" align="top" alt="content duplicate icon">  
**Add pattern** / **Duplicate this pattern** — create a new empty pattern, or a copy of the current one.

- **Length (steps)** — how many steps long the pattern is.
- <a id="pattern-tempo"></a>**Use pattern tempo** checkbox + **Tempo (BPM)** — override the song's tempo just for this pattern.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=2" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=2" width="24" height="34" align="top" alt="import icon">  
<a id="play-pattern"></a>**Export** (**Shift+E**) / **Import** (**Shift+I**) (`.vcsmus` file), **Loop**, **Stop** / **Play this pattern** (**Shift+Space**) — save or load this pattern, and preview it.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=2" width="24" height="34" align="top" alt="delete icon">  
**Delete this pattern** — only shown when the song has more than one pattern.

The chevron collapses the pattern editor, which starts collapsed each browser session.

## Instruments

Each pattern holds one or more instrument tracks - one row of notes per track, all drawn together in the piano roll below. Click **Add instrument** to add a track. Each track row has:

- A radio button — selects the track edited in the piano roll.
- A color dot — this instrument's note color, set on its Sound tab card.
- **Instrument** — which Sound tab preset this track plays; only sounds tagged as instruments are listed.
- **Channel** — sound channel 0 or 1; the DPC+ kernel adds channels 2 and 3 (see [DPC+ music](#dpc-music) below). With PXE only 0 and 1 are offered: a row stored on channel 2 or 3 shows **Ch0** and keeps its channel, so the project plays the same again under DPC+.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/eye.svg?v=2" width="24" height="34" align="top" alt="eye icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/eye-off.svg?v=2" width="24" height="34" align="top" alt="eye off icon">  
**Show/Hide in piano roll** (eye icon) — hides this track's notes in the piano roll.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/alpha-m-box.svg?v=2" width="24" height="34" align="top" alt="alpha m box icon">  
<a id="mute-solo"></a>**Mute** — silences this instrument in every pattern of the song.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/alpha-s-box.svg?v=2" width="24" height="34" align="top" alt="alpha s box icon">  
**Solo** — silences every other instrument in the song.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=2" width="24" height="34" align="top" alt="content copy icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=2" width="24" height="34" align="top" alt="content paste icon">  
**Copy this instrument's notes** / **Paste copied notes onto this instrument** — copies a track's notes onto another track.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=2" width="24" height="34" align="top" alt="delete icon">  
**Remove this instrument row** — only shown when the pattern has more than one track.

The chevron collapses the section to instrument chips; click a chip to select that instrument.

## Piano roll

The grid where you place notes: pitch down the rows, one column per step. All visible tracks show, but only the active track can be edited. It opens with C4 (middle C) in the middle of its view.

- <a id="piano-roll-notes"></a>Click a cell to place or remove a note for the active track at that pitch/step.
- Drag a note's right-edge handle to change its duration.
- <a id="volume-row"></a>The **Vol** row has a bar per note; drag it to set that note's volume as a percentage of the instrument's volume.
- Click a step number in the header to move the playhead there.
- <a id="frequency-rows"></a>The **Freq 0** to **Freq 31** rows under **Hit** play any frequency (lowest number is the highest pitch); **Hit** plays the sound's set frequency. The DPC+ chip's channels have no Freq rows.
- The instrument's **Envelope**, **Staircase**, **Frequency sweep**, **Frequency envelope** and **Arpeggio** from its Sound tab card all play here.

### Toolbar

The piano roll's toolbar, left to right:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/undo.svg?v=2" width="24" height="34" align="top" alt="undo icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/redo.svg?v=2" width="24" height="34" align="top" alt="redo icon">  
**Undo** (**Ctrl+Z**) / **Redo** (**Ctrl+Y**) — steps through this pattern's edit history.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/cursor-move.svg?v=2" width="24" height="34" align="top" alt="cursor move icon">  
**Move** (**V**) — drag a note to another pitch or step; a selection moves together.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/pencil.svg?v=2" width="24" height="34" align="top" alt="pencil icon">  
**Draw** (**B**) — click a cell to place a note.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/eraser.svg?v=2" width="24" height="34" align="top" alt="eraser icon">  
**Erase** (**E**) — click a placed note to remove it.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/select-rectangle.svg?v=2" width="24" height="34" align="top" alt="select rectangle icon">  
**Rectangle select** (**M**) — drag a box to select several notes.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/magnet.svg?v=2" width="24" height="34" align="top" alt="magnet icon">  
**Note duration snap** (magnet icon) — toggles snapping of notes to the slice count below.

- **Slices per step** (dropdown) — how many equal slices each step is divided into for snapping.

**MIDI** / **Record** / **Step by step** — a MIDI keyboard plugged in plays the instrument being edited for as long as a key is held (**MIDI**, remembered); a key the instrument cannot play is silent and its row label flashes red, and a drum plays its Hit on every key. **Record** plays the pattern and writes each key's note at the playhead, snapped, as long as it was held. **Step by step** writes each key's note at the cursor and moves it on by the note length; **Left** / **Right** move the cursor a step.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/backup-restore.svg?v=2" width="24" height="34" align="top" alt="backup restore icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/magnify-minus-outline.svg?v=2" width="24" height="34" align="top" alt="magnify minus outline icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/magnify-plus-outline.svg?v=2" width="24" height="34" align="top" alt="magnify plus outline icon">  
**Zoom** — **Fit**, **Zoom out**, a slider (25% to 1600%) and **Zoom in** change the step width.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=2" width="24" height="34" align="top" alt="export icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=2" width="24" height="34" align="top" alt="import icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/repeat.svg?v=2" width="24" height="34" align="top" alt="repeat icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/stop.svg?v=2" width="24" height="34" align="top" alt="stop icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/play.svg?v=2" width="24" height="34" align="top" alt="play icon">  
**Export pattern** (**Shift+E**) / **Import pattern** (**Shift+I**), **Loop**, **Stop** and **Play this pattern** (**Shift+Space**) — the same pattern controls as in the Pattern card.

## Voices as instruments

With the AtariVox on (Options tab), an **AtariVox** Sound card can play a **Vox tab voice** as an instrument. Double-click a note to type its words; only notes C0 to B3 are allowed, and a song holds up to 255 voice notes.

## DPC+ music

With the DPC+ kernel, notes play on the chip's three voices (channels 0, 2 and 3) plus the TIA's channel 1. Percussion goes in the Hit row.

PXE has no DPC+ sound chip: its songs play on the TIA's two channels, as on the standard kernel. The Sequencer shows two lanes (a clip stored on lane 2 or 3 shows on the Ch0 lane and keeps its lane), and the piano roll's notes and previews are the TIA's.

## MIDI files

**Import a .MID file** (on the toolbar) reads a standard MIDI file (format 0 or 1). After the file is picked, a window shows its tempo and a row for each MIDI track and channel with notes (its name, MIDI channel and note count). Choose:

- **New song** or **Replace the current song** — a new song takes the file's name; replacing keeps the song's name and ID and replaces its tempo, patterns and clips.
- **Channel** for each row — **None** leaves it out, or one of the channels the build plays (0 and 1; 0 to 3 on DPC+). The rows with the most notes get the channels first.
- **Instrument** for each row — which Sound tab instrument plays it. A drum track (MIDI channel 10) starts on the first percussion sound.

What happens to the notes:

- A channel plays one note at a time: where notes sound together on a channel, the highest is kept, and a lower note is cut where a higher one starts.
- Notes go on the note duration snap. The song takes the file's tempo; tempo changes later in the file keep the notes' times at the first tempo, so the song sounds the same.
- A note the instrument cannot play is moved up or down by octaves to the nearest one it can play, else to its nearest note; an instrument with no notes (a drum) plays its Hit.
- The song is cut into 64-step patterns placed one after another on the lanes. A part with no notes is left out, and a part that repeats plays its pattern again (a repeat of its clip when it follows itself). The last pattern runs to the end of its bar.

## Using music from your blocks

On the Actions tab, the **Music** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song.png?v=3" width="405" alt="Play song name Title Screen Loop true">

**Play song [name / ID] [song]** — starts a Music tab song; plays once if Loop is off.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_play_song_by_id.png?v=2" width="290" alt="Play song ID 1 Loop true">

**Play song [ID] [n]** — the same block set to ID, with the song chosen by ID at runtime.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing.png?v=3" width="407" alt="Song name Title Screen is playing">

**Song [name / ID] [song] is playing** — true while that song is current, including paused.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_playing_by_number.png?v=2" width="292" alt="Song ID 1 is playing">

**Song [ID] [n] is playing** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_stop_song.png?v=1" width="178" alt="⏹ Stop music">

**Stop music** — stops playback; Play song restarts from the beginning.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_pause_song.png?v=1" width="158" alt="Pause music">

**Pause music** — freezes playback until Unpause music.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_unpause_song.png?v=1" width="176" alt="Unpause music">

**Unpause music** — resumes paused playback.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped.png?v=1" width="345" alt="⏹ When song has stopped playing ?">

**When song has stopped playing** — runs once when a non-looping song ends.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_id.png?v=3" width="550" alt="⏹ When song has stopped playing name Title Screen ?">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_song_stopped_by_number.png?v=2" width="435" alt="⏹ When song has stopped playing ID 1 ?">

**When song has stopped playing [name / ID] [song]** — same, only for the given song (set to name, then to ID).

---

### Note

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played.png?v=3" width="574" alt="When a note is played by instrument name Kick ?">

**When a note is played by instrument [name / ID] [instrument]** — runs when any channel starts a note with this instrument.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_note_played_by_id.png?v=2" width="443" alt="When a note is played by instrument ID 1 ?">

**When a note is played by instrument [ID] [n]** — the same block set to ID.

---

### Sequence

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished.png?v=1" width="440" alt="When any sequence chip has finished playing ?">

**When a sequence chip has finished playing** — runs once when any Sequence chip finishes its repeats.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_by_id.png?v=2" width="532" alt="When sequence chip Title Screen ID 1 has finished playing ?">

**When sequence chip ID [n] has finished playing** — same, for that chip position in the named song.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_finished_current_song.png?v=1" width="583" alt="When sequence chip ID 1 has finished playing (current song) ?">

**When sequence chip ID [n] has finished playing (current song)** — same, for the song currently playing.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_by_id.png?v=2" width="408" alt="Sequence chip Title Screen ID 1 is playing">

**Sequence chip [song] ID [n] is playing** — true while that song plays and its position is at that chip.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/music_sequence_chip_playing_current_song.png?v=1" width="459" alt="Sequence chip ID 1 is playing (current song)">

**Sequence chip ID [n] is playing (current song)** — true while the current song is at that chip position.
