# ChordFinder

[ChordFinder](https://chordfinder.io) is a free chord finder that runs in your browser. No account, no upload limits, and audio files never leave your device.

## What it does

- **Name a chord from the notes you play.** Tap keys on a piano or frets on a guitar and get the chord name, its notes, its formula, up to three guitar shapes and a piano diagram. [Chord finder](https://chordfinder.io), [piano chord finder](https://chordfinder.io/piano-chord-finder), [guitar chord finder](https://chordfinder.io/guitar-chord-finder).
- **Find the chords of a song file.** Open an MP3, WAV, M4A, FLAC or OGG file (up to 20 minutes) and get every chord on a timeline that follows the music, with an estimated key, a transpose button and chord shapes. [Song to chords](https://chordfinder.io/song-to-chords).

## How the song recognition works

The recognizer is the published [BTC-ISMIR19](https://github.com/jayg996/BTC-ISMIR19-chord-recognition) chord model (MIT license), converted to run in the browser with ONNX Runtime Web. The audio is decoded and analyzed on your own device and is never sent to a server.

## Measured accuracy

We scored the recognizer ourselves before launch, using the standard chord-evaluation measures from music research (right major or minor chord, share of playing time):

| Test set | Result |
|---|---|
| Clean synthetic test songs | about 96% |
| Real guitar accompaniment recordings (public GuitarSet collection) | about 77% |

Full band mixes have not been measured. Treat the result as a first draft and check it by ear. Details on the [about page](https://chordfinder.io/about).

## Compared with other tools

See the [Chordify alternative](https://chordfinder.io/chordify-alternative) page for how this free tool differs from Chordify and others.
