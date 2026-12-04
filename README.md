# Vocal Warmup

A static web app that plays piano accompaniment for vocal warmups. No build step, no backend.

## Run

```sh
python3 -m http.server 8000       # or: uv run --no-project python -m http.server 8000
```

Then open <http://localhost:8000>. Audio starts on the first click (browser autoplay policy),
which is also when the piano samples are loaded.

It must be served over HTTP — opening `index.html` from disk fails, because ES modules and
`fetch()` of the samples are blocked on `file://`.

## Deploying to GitHub Pages

`.github/workflows/pages.yml` publishes the repository as-is on every push to `main` (there is no
build step). To turn it on: push the repo to GitHub, then **Settings → Pages → Build and
deployment → Source: GitHub Actions**. The workflow can also be run by hand from the Actions tab.

The site ends up at `https://<user>.github.io/<repo>/`. Asset paths are resolved relative to the
page and to `js/audio.js`, so the sub-path does not need configuring. `.nojekyll` stops GitHub
running the files through Jekyll.

## Installing as an app

The app is an installable PWA (`manifest.json` + `service-worker.js`): on Android/Chrome, use the
browser menu's "Add to Home Screen" / "Install app" prompt. The service worker precaches the app
shell and the piano samples on first load, so it keeps working offline afterwards. Regenerate the
icons in `icons/` with `python3 scripts/make_icons.py` (requires Pillow) if the app's accent
colour changes.

## Controls

- **Progress bar** — position within the current sequence (chords + pattern + rest).
- **◀◀ / ▶ / ▶▶** — previous sequence, play/pause, next sequence. Space and ← / → do the same.
  ↑ / ↓ toggle the direction arrows.
- **Key** — the key of the exercise. Sequences walk up (or down) that key's scale, so from C4 the
  roots go C D E F G A B C. Also saved as the starting key for every exercise. Close the picker by
  choosing a key, pressing Escape, or clicking anywhere outside it.
- **Tempo** — 40–120 BPM, remembered per exercise. Each exercise starts at its own default
  (`defaultBpm` in `js/exercises.js`) until you move the slider; *a tempo* snaps back to the
  default. Changes apply within ~150 ms, mid-note if need be.
- **↑ / ↓** — two toggles: ↑ transposes a scale degree up after each sequence, ↓ transposes down,
  and with neither pressed the exercise stays in the current key. They are mutually exclusive, so
  pressing one releases the other. Default ↑. The skip buttons still step a degree at a time while
  neither is pressed. Switching direction mid-playback finishes the in-progress sequence before
  applying the new direction to the next one. The ⟲ button next to the arrows resets: it stops
  playback, rewinds the current exercise to its first sequence, and sets direction back to ↑,
  keeping the selected exercise, key, and tempo.

- **Theme button** (top right) — switches between light and dark, and shows the palette it will
  switch to. Until it is used the page follows the device's `prefers-color-scheme`, tracking it
  live; once used, the choice is pinned with `data-theme` on `<html>` and remembered.
- **Language button** (top right) — switches between English and Dutch, and shows the language it
  will switch to. Until it is used the page follows the browser's language (Dutch if any of
  `navigator.languages` is a Dutch tag, English otherwise); once used, the choice is remembered.

Settings persist in `localStorage`.

## Exercises

| Exercise | Pattern (from the root) | Default tempo | Length at default tempo |
| --- | --- | --- | --- |
| Five-Note Scale | 1 2 3 4 5 4 3 2 1, eighth notes | 80 BPM | 6.0 s |
| Octave Arpeggio | 1 3 5 8 5 3 1, eighth notes | 70 BPM | 5.1 s |
| Sustained Fifth | root, fifth, root — one beat each | 80 BPM | 4.5 s |
| Octave Siren (lip trill) | scale run up an octave and back, sixteenths | 80 BPM | 5.4 s |
| Slow Octave Leap | root for 2 beats, octave above for 4 beats | 60 BPM | 9.0 s |

Durations are in beats, so the tempo slider is the pulse you count: pattern notes are eighths
(two per beat), and each sequence is framed by a chord on its root — `chordStart` before the
pattern and `chordEnd` after it. Both are optional.

Every sequence moves one degree up (or down) the key's scale, except Five-Note Scale, which steps
chromatically.

## Adding an exercise

Append one object to `EXERCISES` in `js/exercises.js`; nothing else changes.

```js
{
  id: 'octave-arpeggio',
  name: 'Octave Arpeggio',
  chordStart: { intervals: [0, 4, 7], beats: 1 }, // played before the pattern; omit for none
  chordEnd: { intervals: [0, 4, 7], beats: 1 },   // played after it; also optional
  notes: [                                    // interval = semitones from the root
    { interval: 0, beats: 1 },
    { interval: 4, beats: 1 },
    { interval: 7, beats: 1 },
    { interval: 12, beats: 2 },
  ],
  scale: 'major',                     // scale the sequences walk through (SCALES in the same file)
  step: { mode: 'scale', amount: 1 }, // one scale degree per sequence
                                      // or { mode: 'chromatic', amount: 1 } for fixed semitones
  restBeats: 1,                       // silence before the next sequence
  defaultBpm: 80,                     // starting tempo, until the slider is moved
}
```

Roots are clamped so the whole pattern stays between C3 and C6 (`MIN_MIDI` / `MAX_MIDI` in
`js/scheduler.js`); playback stops with a message when the exercise runs out of range.

## Layout

| File | Purpose |
| --- | --- |
| `index.html`, `styles.css` | markup and styling |
| `js/exercises.js` | exercise definitions |
| `js/audio.js` | sample playback (loads `samples/piano`, resamples for in-between notes) |
| `samples/piano/` | Salamander Grand Piano notes every 3 semitones, CC-BY (see `CREDITS.md`) |
| `js/scheduler.js` | lookahead scheduler and transport state |
| `js/app.js` | DOM wiring and `localStorage` settings |
| `manifest.json`, `service-worker.js`, `icons/` | PWA install + offline support |
