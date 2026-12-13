# Fitted narration, episode 01

One JSON file per part, `part01.json` to `part30.json`. These are the lines as they are actually spoken. `../parts/NN.txt` stays as the raw translation reference and is not modified.

## What each file holds

- `target_seconds`: the part's length from `../timing.csv`.
- `words`: total words in the part.
- `planned_pause_seconds` and `planned_silence_seconds`: the two kinds of silence in the plan, see below.
- `blocks`: the recording units. Each block is a breath group of roughly 15 to 30 words, with `text`, its `words` count, `pause_after` and `silence_after`.

## The two kinds of silence

`pause_after` is a short breath at a natural beat, usually 0.3 to 0.5 seconds, placed where the speaker would take one anyway.

`silence_after` is time held while the screen does the talking: a dropdown being opened, tokens appearing, a pair merging into a new symbol, the network diagram being walked through. Parts 10, 12, 13, 14, 17, 22, 24 and 25 carry it. It is deliberate, and it should not be filled with narration.

## What changed from the raw translation

- **Word-level tightening.** The episode is 3437 words against the raw 3614. The cut is concentrated in parts that circled the same idea twice; parts 19, 21 and 27 gained words where the raw ran short of its slot.
- **Spoken Egyptian register.** MSA connectives are gone, and lines are written the way a teacher says them out loud rather than the way a translation reads.
- **Light tashkeel** only on words the voice mispronounces: نُنَزّل, تِتْخَيّل, بِنسَمّيها.
- **English terms** stay in Latin script and are pronounced in English, except the ones that have a normal life in Egyptian speech (pipeline, enter, malware, spam, domain, crawlers), which stay in Arabic letters.
- **Introductions stay English.** A concept is named in English the first time, then carried by its Egyptian form.

## Recording

One recording per block, concatenated in order with the pauses and silences above. Aim for the part total within about a second of `target_seconds`; a small deviation is fine and is corrected on the timeline. Keep one voice and one loudness across every part so the joins do not jump.
