# Quality and security

## Verification

- The automated suite passed 183 tests across 12 files. Coverage areas include interval spelling, harmonization, alternate tunings, audio scheduling, localized presentation and preference restoration.
- Cloudflare Pages builds automatically from the main branch. The pipeline checks TypeScript and ESLint, runs the automated tests, and publishes the static build after the checks pass.
- Browser validation covered 33 production routes in English and Brazilian Portuguese. Checks at desktop and mobile widths exercised keyboard interaction, responsive layouts, audio and browser-saved preferences. Automated axe checks on representative views reported no violations in the configured ruleset.

## Public delivery

The hosted application is static. Preference storage and audio synthesis run in the browser. The release omits source maps. The dependency audit reported zero known vulnerabilities at verification time. The Showcase contains project documentation, the logo and screenshots. The application source and its Git history remain in a separate private repository.

[Open the production app](https://learn-guitar-for-free.pages.dev/) · [Architecture overview](ARCHITECTURE.md)
