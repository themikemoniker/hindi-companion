# Hindi Companion

A one-page study companion for the **Pimsleur Hindi** course (Levels 1–2) and for free Hindi resources.

**Open it:** https://themikemoniker.github.io/hindi-companion/

## What is in it

- **Course tracker.** Level 1 and Level 2, each with 30 audio units and 20 reading lessons. Tick a unit when you finish it, and add your own notes for each unit. The page shows your next unit. Progress stays in your browser (`localStorage`). Use **Export** and **Import** to move it to another device.
- **Unit notes.** Every unit has a short summary, a table of its new words (Devanagari, romanized, English), grammar notes and a self-test. If you can answer the self-test, skip the unit. Use this to pick the course up again after a break. Tap a Hindi word to hear it.
- **Reading notes.** Each of the 40 reading lessons has notes: the new letters and marks, a few example words, and tips.
- **Dialogues (private).** **Load dialogues** reads a dialogues file from your device and shows each unit's opening and closing conversation, romanized, with the meaning hidden until you tap. The file stays in your browser; it is not part of this repo.
- **Devanagari script.** Vowels, matras and consonants with romanization. Tap a letter to hear it with an example word, if your browser has a Hindi voice.
- **Free resources.** Script, listening and reading, reference, and courses (FSI Hindi, StoryWeaver, the McGregor dictionary, and more). Each link has a note that says when to use it.

## Bring your own course

This repo holds **no** Pimsleur audio, booklets, transcripts or dialogues. The unit notes are my own study notes: summaries in my own words and the words each unit teaches. Get the course itself by buying it or borrowing it (many public libraries lend it through Libby or Hoopla).

## Run it locally

Serve the folder, for example with `python3 -m http.server`, and open it. Opening `index.html` as a file also works, but then the unit notes (`notes.json`) do not load. There is no build step and there are no dependencies.

## License

MIT
