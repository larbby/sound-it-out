# Sound It Out (phonics app)

A tap-and-listen phonics app for my son, who is 2.5. It runs in Chrome on his Android tablet.
Everything is in one file: index.html (HTML, CSS and JavaScript, no build step).

## What it does
- Sounds: swipe through a to z. Each letter has a picture and says its sound, then the word.
- Join: consonant + vowel blends (ma, me, mi...). Hidden in the "2 to 3" age mode.
- Words: 20 short words (cat, dog, pig...). Taps sound each letter out, then say the word.
- Play: "Find the cat!" picture game (or letters). Stars and confetti for right answers.
- Grown-up settings: press and hold the cog for 1.3 seconds. Age mode (2 to 3 / 3 to 5),
  number of choices (2 or 3), voice speed, show capitals, reset stars.
- Settings and stars are saved in localStorage under the key "sio".

## Design rules
- Vowels are red (#e63946), consonants dark ink. Matches the printed workbook.
- Font: Andika (made for early readers). Buttons: Fredoka.
- Big tap targets, no text the child must read, no fail state. Wrong answers wobble and the voice asks again.
- UK English. Use short vowel sounds.

## Known problem
The voice is the tablet's text-to-speech (speechSynthesis). It is fine for whole words but poor at single
phonics sounds. "t" comes out as "tuh", which adds an extra sound children shouldn't learn.
The sound hints are in the HINT object in the script.

## Next steps
1. Let a parent record their own voice for each letter sound and use the recording instead of text-to-speech.
   Store recordings in IndexedDB on the tablet.
2. Host it so it opens without a login (GitHub Pages from this repo) and can be added to the home screen.
3. Maybe later: wrap it as a real Android app.

## Testing
Open index.html in Chrome. Check it at tablet landscape (1280x800) and phone width (400px).
