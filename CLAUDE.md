# Sound It Out (phonics app)

A tap-and-listen phonics app for my son, who is 2.5. It runs in Chrome on his Android tablet.
Everything is in one file: index.html (HTML, CSS and JavaScript, no build step).

## What it does
- Sounds: swipe through a to z. Each letter has a picture and says its sound, then the word.
- Join: consonant + vowel blends (ma, me, mi...). Hidden in the "2 to 3" age mode.
- Words: pick a letter (a to z chips), get five words for it (130 unique words in WL in the script).
  Vowels and x use words with the sound inside where five starting words do not exist (pot, bug, fox...).
  Taps sound each grapheme out (qu, ck and double letters are one tile and one sound), then say the word once.
- Play: "Find the cat!" picture game (or letters). Stars and confetti for right answers.
  The picture pool is every word marked 1 in WL (103 words). No two cards in a round share a picture.
  Every item comes up as the target once before any repeats, and the wrong choices are the least-shown items.
- Grown-up settings: press and hold the cog for 1.3 seconds. Age mode (2 to 3 / 3 to 5),
  number of choices (2 or 3), voice speed, voice picker (UK voices first), My voice recorder, show capitals, reset stars.
- Settings and stars are saved in localStorage under the key "sio".
- Recordings are saved in IndexedDB (database "sio-audio", store "rec") as trimmed 16-bit mono PCM.
  Keys: "s:<letter>" for letter sounds, "w:<word>" for words. A recording always beats text-to-speech.
- audio/voice.js holds a built-in UK voice (HeyGen voice "Joanna"): one MP3 clip per word plus the prompts
  ("Find the", "Yes!", "Well done!"...). Order of preference for a word: grown-up recording, then voice.js, then text-to-speech.
  Letter sounds (keys s_a..s_z) are cut out of the UK words, not generated alone: HeyGen and text-to-speech
  both add "uh" to a lone t, b, d, g. Sources: vowels from at/egg/it/ox/up, t from "at", p from "up", c/k from "ink",
  x from "fox", s from "yes", f from "off", z from "buzz", m from "gum", n from "fin", l from "ball", h from "hat",
  v from "van", w from "web", y from "yum", r from "run", q (/kw/, k plus the w glide) from "quick"; b/d/g/j are the start of bat/dig/gas/jam
  clipped just into the vowel. Continuants (f, s, z, v, m, n, l, r) are stretched so a child can hear them.
  voice.js is the UK pronunciation model; grown-up recordings are an optional override.

## Design rules
- Vowels are red (#e63946), consonants dark ink. Matches the printed workbook.
- Font: Andika (made for early readers). Buttons: Fredoka.
- Big tap targets, no text the child must read, no fail state. Wrong answers wobble and the voice asks again.
- UK English. Use short vowel sounds.

## Voice
Text-to-speech (speechSynthesis) cannot say pure phonics sounds: "t" comes out as "tuh", and "ah"/"aw" sound like
"ar"/"or" in a UK voice. It is only the fallback now. The fix is the recorder: a grown-up records each sound once
(Grown-ups > Record sounds). Recordings are trimmed of silence and played through Web Audio, so there is no lag.
The fallback hint spellings are in the HINT object in the script.

## Next steps
1. Listen to all 26 built-in sounds on the tablet; replace any weak one (re-cut from another word).
2. Host it so it opens without a login (GitHub Pages from this repo) and can be added to the home screen.
   The microphone needs https (or a local file), so hosting also matters for recording.
3. Later: one app with maths, shapes and colours alongside this. Wrap it as an Android app.

## Testing
Open index.html in Chrome. Check it at tablet landscape (1280x800) and phone width (400px).
