# Vox

The Vox tab is shown while **AtariVox in the Player 2 port** is on (Options tab, ROM Options). It holds the voices the AtariVox speaks with, and the dictionary that turns text into speech sounds.

## Voices

A **voice** is a card with the chip's volume, speed, pitch and bend. Select, reorder and import/export them with the toolbar; a voice can be used by a [Text card](Text#speech-atarivox) and as an instrument on the [Music tab](Music#voices-as-instruments).

## Save files

The AtariVox memory (32 KB) is shared with other games. **Save files from ... to ...** sets the 256-byte files (0 to 127) this game uses; the fields turn red when they overlap files other games reserve.

## Dictionary

Text is spoken by looking each word up in these layers, the first that has the word winning:

1. the pronunciations of the project,
2. the dictionary of the project,
3. the built-in PhraseALator dictionary (about 1,400 words),
4. the CMU dictionary (about 120,000 words), an optional download.

A word in none of them is spoken by the English rules. Text buttons above the search field insert speech commands.

## Using the AtariVox from your blocks

On the Actions tab, the Sound category has these AtariVox blocks:

The [AtariVox](https://store.atariage.com/products/atarivox-speech-synthesizer) is a speech chip in the Player 2 controller port; the Player 2 joystick cannot be used with it.

Each saying block can speak **now** or **after the current phrase** (a queue of two); a project can have at most 254 phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_text.png?v=4" width="738" alt="AtariVox say text name Example message now">

**AtariVox say text [name / ID] [message]** — speaks a message from the [Text](Text) tab.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_say_card.png?v=4" width="374" alt="AtariVox say text ID 1 now">

**AtariVox say text [ID] [number]** — the same block set to ID: speaks the Text card with that ID, chosen at runtime.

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

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice.png?v=2" width="375" alt="AtariVox use voice name Default">
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_use_voice_id.png?v=2" width="304" alt="AtariVox use voice ID 1">

**AtariVox use voice [name / ID] [voice]** — switches to a voice from the [Vox](Vox) tab for later phrases.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_stop.png?v=3" width="302" alt="AtariVox stop sending speech">

**AtariVox stop sending speech** — stops sending the rest of the current phrase.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/speech_busy.png?v=3" width="389" alt="AtariVox is still being sent a phrase">

**AtariVox is still being sent a phrase** — true while a phrase is still being sent to the chip.

### AtariVox memory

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

Portions of this program are provided by and copyrighted by Magnevation LLC.
