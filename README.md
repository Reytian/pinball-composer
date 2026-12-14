# Pinball Composer

A pinball game that writes music while you play. Every bumper, target and ramp you hit plays a note and records it into a two-bar loop. Your flipper taps set the tempo. The music gets tense when the ball is in danger.

There are two versions:

- **Browser prototype**: the files in the repo root.
- **M5Stack Cardputer firmware**: the `cardputer/` folder. Download `pinball-composer-cardputer.bin` from the [latest release](https://github.com/Reytian/pinball-composer/releases/latest), or see [cardputer/README.md](cardputer/README.md) for building, flashing and controls.

Play it in your browser: https://reytian.github.io/pinball-composer/

Project page: https://formelocale.studio/PinballComposer/

## Run the browser version

Serve the folder with any static web server and open it in a browser:

```bash
python3 -m http.server 8771
```

Then go to http://localhost:8771.

## How the music works

- Hits write notes into a two-bar loop. Notes you don't lock in fade out after four passes.
- Ramps lock the current notes in place.
- Orbits change the chord progression.
- A drain clears the notes you haven't locked.
- Completing a mission saves the loop as a section of your song and moves the key up.
- When the game ends, you can play back the whole song.

## Browser controls

- `Z` / `/` or `←` / `→`: flippers
- `Space`, `↓` or `Enter`: plunger (hold to charge)
- `P` or `Esc`: pause
- `R`: record
- `M`: mute
- `↑` or `N`: nudge

## Licence

MIT. Made by [Forme Locale Studio](https://formelocale.studio).
