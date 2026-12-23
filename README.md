# Cremona

A physically modelled solo violin in one HTML file. It uses no samples, no libraries and no build step.

**Play it: https://georgi.github.io/violin/** (desktop Chrome)

- Four strings as digital waveguides with stick-slip bow friction, in an AudioWorklet
- Bow noise that follows the bow: the string reads the rosin at the speed of the hair, and two strings under one bow disturb each other
- A player who moves in a small room, so each partial of a note rises and falls on its own (Reverb knob, 0 % is dry, 30 % is a hall)
- Each bow stroke depends on the string: a string at rest needs a bite, a string that swings takes the new bow almost without one
- A body that radiates a different pattern to each side, so the room fills the holes that one microphone direction has
- A modal violin body, a WebGL 2 view of the instrument, WAV export and video recording
- A violin built as geometry: open f-holes with the sound post, the bass bar and a label behind them, a carved bridge, a fluted scroll, wound strings, a chinrest, and varnish that is worn, dull or polished where hands, chin and rosin touch it
- Paganini's Caprice No. 24 as a tour of ten techniques: spiccato, ricochet, legato, martelé, double stops, triple stops, left-hand pizzicato, flautando, arpeggios and trill. The page names each one, and the automatic camera follows
- One, two or three violins in unison (keys 1, 2 and 3). Every player is a complete model with its own body, timing, intonation and vibrato
- Play with the computer keys, a MIDI keyboard, the on-screen piano, or bow by hand with the mouse

To run it locally, serve the folder and open it: `python3 -m http.server`

## Credits

- The performance gestures (finger position, bow speed, contact point, bow force) were measured from a solo violin track of the [URMP data set](https://labsites.rochester.edu/air/projects/URMP.html), University of Rochester. The page contains control curves and no recorded audio.
- The performance data of the Caprice (time, bow contact and bow level of each note, pitch curves of the long notes) were measured from take 10 of [Paganini, 24th Caprice](https://archive.org/details/Paganini_Caprice24), recorded in the Performance Lab, Queen Mary University of London, in 2014, and marked as public domain by the uploader. The page contains no audio of it. The notes were aligned to the score with GPT-6.3-Astra in Codex.
- The notes of the Bach, Paganini and Vivaldi pieces were checked against editions of the [Mutopia Project](https://www.mutopiaproject.org/).

## License

Licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE).
