<p align="center"><img src="assets/lgf.svg" width="76" height="76" alt="LGF logo"></p>

# LGF — Learn Guitar for Free

*Explore the fretboard. Understand music theory. Create your own music.*

[![Node.js build runtime](https://img.shields.io/badge/Node.js-22.12%2B%20%7C%2024%2B-393939)](#technology-and-architecture)
[![Available languages](https://img.shields.io/badge/Languages-EN%20%7C%20PT--BR-393939)](docs/INTERNATIONALIZATION.md)
[![Vitest test suite](https://img.shields.io/badge/Tests-Vitest-393939)](#testing-and-quality)

[Português brasileiro](README.pt-BR.md)

[Features](#key-features) · [Screenshots](#screenshots) · [Architecture](#technology-and-architecture) · [Try LGF](#try-lgf) · [Testing](#testing-and-quality) · [Roadmap](#roadmap) · [Feedback](#feedback) · [License](#license)

**[Open LGF for free](https://learn-guitar-for-free.pages.dev/)** · live on Cloudflare Pages.

## About the project

LGF is a free, interactive workspace for learning music theory and applying it to the guitar. The idea grew from Gustavo Nicoletti’s experience as a guitarist and his computer science studies. The project brings together parts of practice that are often taught separately. A player can understand an interval, locate it on the instrument, hear its effect, and use it in a riff, melody, or progression.

### Key features

| Area | What you can do |
| --- | --- |
| Interactive fretboard | Locate notes and intervals by string and fret. Adjust the fret count and choose preset or custom tunings, including seven- and eight-string setups and a left-handed orientation. |
| Scales, modes, and lessons | Search for scales by name, family, or application. Study Greek modes in parallel and relative settings. Practice with transposable exercises, writing ideas, and audio examples. |
| Comparison and mood | Compare scales by pitch class and spelling. Inspect differences on a chromatic map and the fretboard, and hear them in matched phrases. Use subjective moods to find scales worth trying. |
| Chords and harmony | Check a chord’s tones against the scale catalog. Generate harmonic fields, select triads or seventh chords by Roman numeral, and visualize every chord role. The theory center covers tonal functions, modal harmony, the three minor collections, and exercises with revealable answers. |
| Listening and creation | Hear notes, intervals, scales, arpeggios, block chords, harmonic fields, and educational progressions. Use tempo, volume, and stop controls to practice listening and develop phrases, riffs, and melodies. |
| Preferences | Switch between English and Brazilian Portuguese, choose international, Latin, or combined note names, and return to browser-saved settings and custom tunings. |

### LGF by the numbers

| Catalog | Count |
| --- | ---: |
| Registered scales and individual scale lessons | 18 each |
| Preset tunings · Greek modes | 16 · 7 |
| Named chord qualities · collections with harmonic fields | 14 · 11 |
| Scale exercises · harmony exercises · educational progressions | 19 · 10 · 9 |
| Routes verified in production, including parameterized lessons · supported languages | 33 · 2 |
| Passing automated tests | 183 |

The 33 routes include seven lessons also available through mode-specific navigation. Exercise counts use catalog IDs. The scale lesson count uses the 18 distinct entries.

## Screenshots

![Desktop fretboard with a D selected in Drop D](docs/screenshots/fretboard.webp)

*Drop D fretboard in D Aeolian. The readout shows the selected note’s degree, octave, string, and fret.*

<details>
<summary>Show more application screens</summary>

| Screenshot | What to look for |
| --- | --- |
| [Scale Explorer](docs/screenshots/scale-explorer.webp) | Search, filters, and formulas in the scale catalog. |
| [Greek Modes Learning Center](docs/screenshots/greek-modes.webp) | Modal relationships and guidance for establishing a tonic. |
| [Scale Comparison](docs/screenshots/scale-comparison.webp) · [fretboard overlay](docs/screenshots/scale-overlay.webp) | Shared and exclusive notes, the map, and marker shapes on the neck. |
| [Mood Explorer](docs/screenshots/mood-explorer.webp) | Suggestions filtered by the Dark mood. |
| [Chord-Tone Discovery](docs/screenshots/chord-context.webp) | Analysis of A7 around D. |
| [Harmonic minor lesson](docs/screenshots/scale-lesson.webp) · [guitar exercises](docs/screenshots/guitar-exercises.webp) | Explanations, formulas, and practical tasks. |
| [Harmonic Explorer](docs/screenshots/harmonic-explorer.webp) · [chord-tone fretboard](docs/screenshots/chord-tone-board.webp) | B♭ in D Aeolian. D is the scale tonic and the chord’s major third. |
| [Chord Theory](docs/screenshots/chord-theory.webp) | Construction, tonal functions, and listening practice. |
| [Mobile](docs/screenshots/mobile.webp) | The D Dorian harmonic field in Portuguese. |

</details>

See the [gallery index](docs/screenshots/README.md) for the state and dimensions of each capture.

## Technology and architecture

| Layer | Implementation |
| --- | --- |
| Frontend and routes | React and React Router with hash navigation. |
| Language and build | Strict TypeScript, Vite, and Rolldown. |
| State | Zustand validates preference updates and restores them from local storage. |
| Music theory | LGF’s scale, chord, tuning, and fretboard engine uses Tonal for spelled transposition. |
| Audio | Web Audio API, synthesized oscillators, and audio-clock scheduling. |
| UI | Tailwind CSS, Radix-based controls, Lucide icons, interactive SVG, and Fontsource fonts. |
| Tests | Vitest, Testing Library, jsdom, and ESLint. |
| Localization | Typed catalogs and independently formatted note names. |
| Deployment | Static build with relative asset paths. Cloudflare Pages builds from the private GitHub repository. |

~~~mermaid
flowchart LR
  UI["Routes and controls"] --> Music["Music theory engine"]
  UI <--> State["Zustand preferences"]
  State <--> Storage["Browser local storage"]
  Music --> SVG["Shared SVG fretboard"]
  Music --> Steps["Music steps and transposable lessons"]
  Steps --> Audio["Web Audio transport"]
  Audio --> UI
  Locale["EN and PT-BR catalogs"] --> UI
  Locale --> SVG
~~~

The engine stores a note’s letter and accidental, pitch class, and octave separately. Intervals keep both degree and semitone distance. Scales and chords reuse these structures. Fret positions come from each string’s tuning and fret number. Lessons pass pitches to the transport, which schedules simultaneous notes and clears playback on stop or navigation. See the [architecture overview](docs/ARCHITECTURE.md).

## Try LGF

The app opens in your browser. Select a note on the [fretboard](https://learn-guitar-for-free.pages.dev/) to see its degree and interval. Open [Scale Comparison](https://learn-guitar-for-free.pages.dev/#/compare) to compare two scales note by note. In [Harmonic Explorer](https://learn-guitar-for-free.pages.dev/#/harmony), select a chord to hear it and see where its notes fall.

## Testing and quality

The current suite passed **183 tests across 12 files**. Tests cover enharmonic spelling, intervals, transposition, tunings, fretboard selection, comparison, harmony, audio, localization, and preference recovery. Cloudflare Pages provides continuous integration by running type checks, lint, and tests before building and deploying from the main branch. Production verification covered **33 routes** in both languages, on desktop and mobile. [Quality and security](docs/QUALITY.md)

### Accessibility and usability

Operate the fretboard with Tab, arrows, Enter, and Space. Controls have labels and visible focus, selection changes are announced, and overlay roles use shape or text alongside color. On narrow screens the fretboard scrolls inside its own panel. Playback shows what is sounding and can be stopped. Language, note notation, and handedness can be set independently.

## Roadmap

| Status | Scope |
| --- | --- |
| Implemented | Fretboard, tunings, scales, modes, lessons, mood, comparison, chord tones, harmonic fields, chord theory, and educational audio. |
| Published | The static demo runs on Cloudflare Pages Free. The source repository stays private. |
| Next phase | Chord Explorer, Triads, Inversions and CAGED, focused on playable fingerings. |
| Planned | Expanded lessons and ear training, arpeggios, melody harmonization, editable progressions, composition, Artist Study, Tone Lab, and ongoing accessibility, responsive, and language work. |

The harmonic fretboard shows available positions. Coverage analysis examines one chord at a time, and the current progressions are transposable educational examples. See the [full roadmap](docs/ROADMAP.md).

## Feedback

Use the [Showcase issues](https://github.com/GustavoNicoletti/learn-guitar-for-free-showcase/issues) to report an experience issue, suggest a music theory correction, or share product feedback. Include the relevant route, language, instrument setting, and tonic when helpful.

## Author

Developed by **Gustavo Nicoletti**, a computer science student and guitarist. [GitHub](https://github.com/GustavoNicoletti) · [LinkedIn](https://www.linkedin.com/in/gustavo-nicoletti/)

## License

The app is free to use. LGF’s source code is currently private and may be made available in the future. The project has no open-source license. [Third-party notices](https://learn-guitar-for-free.pages.dev/third-party/bundled-dependencies.md)

**Music knowledge should be free.**
