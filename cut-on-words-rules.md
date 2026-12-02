# Rules for cutting talking videos on words

Two standing rules for an AI assistant that edits video by running tools on your computer (written for Claude Code; any assistant that can run commands can follow them).

## How to use this file

Give it to your assistant once and say: **"Add these rules to your standing instructions and follow them on every edit."** In Claude Code that means the `CLAUDE.md` file in your project folder, which it reads every time it starts. After that you only ask for the edit.

Everything below is written to the assistant.

**Assistant: save these rules where your standing instructions live. If you are working in a cloud session on a repository, commit that change, or the rules are gone next session.**

## Rule 1. Get the word times from the sound, before any cut

- **Transcribe the footage with WhisperX and run its alignment step.** WhisperX is free, open source and runs on this computer. Alignment lines each word up against the audio itself and gives every word a start and an end time.
- **Never place a cut on the times of a plain transcript.** A transcript made without alignment gets the words right and the times loose, worst around pauses.
- **Install WhisperX in its own Python environment,** not on top of the system's packages. Mixed versions are the usual cause of a failed install.
- **Read the frame rate from the file.** Never assume it. Every cut sits on a whole frame.
- **Check the word count after every run.** A run that finishes with no words has failed, whatever it reports.
- **Distrust words over music, hum or near silence.** Speech models invent stock phrases there, such as "Thanks for watching" or "Thank you". If a stretch has no voice in it, its words are not real.

### The aligned times are close, not exact

Treat every aligned time as a first guess and confirm it against the audio before you cut.

- **Where a kept piece ends:** a word's end time often comes out early, most of all on numbers. Measure the loudness of the audio in short steps after the last word you are keeping, find where it falls to the level of the room's background, and cut one frame after that point. Never cut inside the word.
- **Where a kept piece starts:** a word's start time usually marks its vowel, not its first sound, so it can be about a quarter of a second late. Measure where the sound really begins and start just before it.
- **A single word listed as longer than about half a second is a warning.** More speech may be hiding inside it. Transcribe that short stretch again from the source before you trust the boundary.
- **When the text and the sound disagree, the sound wins.**

## Rule 2. Check the finished video yourself, before you call it done

Do this on every edit without being asked. The person you work for should not have to read or compare anything.

1. **Transcribe the finished video** with the same tool.
2. **For each piece you kept, compare the words you hear with the words you planned to keep.** Flag any of these:
   - words heard before the first planned word (the piece starts in earlier speech);
   - opening words missing (it starts late, inside the line);
   - closing words missing (it ends early);
   - words heard after the last planned word (it runs into later speech).
3. **Ignore fillers such as "uh" and "um" at the edges.**
4. **Scan the whole file for stretches of dead silence** that the plan did not ask for.
5. **Check that nothing but silence follows the last piece.**
6. **If anything is flagged, fix the cut, export again and check again.** Hand the video over only when the check is clean.

### How to report

- Say what you checked and what you found, in a line or two.
- **A check that did not run is reported as "not run", never as passed.** A piece you could not hear clearly is a failure, not a pass.
- Two transcripts from the same model are not two witnesses: they can drop the same words. When they disagree, or both look wrong, measure the audio.

## What these rules do not cover

They deal with one thing: cuts that clip a word or let part of a removed word through. Framing, captions, music and choosing what to keep are separate jobs.
