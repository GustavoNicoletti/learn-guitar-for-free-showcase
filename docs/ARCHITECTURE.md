# Architecture overview

LGF is a browser-based React and TypeScript application for learning music theory on the guitar. The music theory engine calculates pitch, spelling, intervals, scales and chords independently of the presentation. Routes and reusable controls turn those results into interactive lessons and fretboard views. The same fretboard presents scales, comparisons and harmonic fields.

The typed engine keeps musical spelling separate from pitch class. This lets the application compare equivalent pitches while showing the spelling appropriate to a scale. The interface overlays instrument settings such as tuning and handedness without changing the underlying musical structure.

Zustand holds user preferences and restores them from browser storage. Typed English and Brazilian Portuguese catalogs localize the interface and lessons. Web Audio plays notes and chords in the browser and clears playback when the learner stops it or leaves the activity. The production build is a static site on Cloudflare Pages.

The [README](../README.md#technology-and-architecture) shows the data-flow diagram. The [quality notes](QUALITY.md) describe validation for the published experience.
