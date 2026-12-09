# Nightcrossing

## Monthly puzzle generation

The scheduled GitHub Actions workflow enriches the theme pools, generates three
new puzzles for every scheduled theme (including hidden successors), audits the
dataset, commits the result only after generation and audits succeed, and then
deploys the latest `main` build directly to the web host.
Preflight requires enough usable words for the current batch plus one complete
future batch; enrichment replenishes that rolling reserve on every run.

The first puzzle in each incremental theme batch gets a dedicated search for
Hard or Expert layouts with longer answers or more entries. The challenge search
uses the same content and crossing checks. If it misses the target, the regular
search supplies that slot so the theme can still get its full batch.

The app checks the small puzzle metadata file whenever it returns to the
foreground, reconnects, and every twelve hours while visible. It downloads the
full catalog only when the metadata version changes. Android builds set
`VITE_PUZZLE_DATA_URL` to the deployed `/data/` directory, so installed apps
receive newly generated puzzle batches without requiring another APK. The
bundled dataset remains available as an offline fallback.

Catalog refreshes wait until the player returns to the menu so an open puzzle
keeps its grid and saved cells together. Cached puzzle files include the catalog
version in their URLs, keeping the list and play screen on the same data.
The list honors saved completion records as well as solved cells. Editorial
updates use immutable puzzle editions: untouched puzzles receive the latest
edition, while started and completed puzzles retain their original grid and
saved hint state. Catalog and layout changes never clear player data.

The menu shows at most five active themes, including themes waiting for their
next batch. When a finished, exhausted theme unlocks a successor, that successor
inherits its parent's position in the list. Finished exhausted themes move to
Completed Themes; themes with in-progress puzzles remain prioritized.

Runtime controls:

- `NC_NEW_PUZZLES_PER_THEME` sets the batch size. The monthly workflow pins it
  to `3`.
- `NC_LAYOUT_ATTEMPT_SCALE` scales each layout search budget. The workflow uses
  `0.2` to keep the batch bounded.
- `NC_MAX_LAYOUT_QUALITY_RETRIES` caps independent layout retries per puzzle.
  The workflow uses `5`.
- `NC_PRIMARY_CORE_POOL_LIMIT` controls the high-relevance search window. The
  workflow uses `120` so later volumes retain enough crossing combinations.
- `NC_ENRICH_REQUEST_TIMEOUT_MS` bounds each external enrichment request. The
  workflow uses `12000` milliseconds and skips unavailable sources.

Run `npm run preflight:generation` before generation, `npm run
generate:monthly` for the full local enrichment-and-generation flow, and `npm
run test:generation-smoke` to exercise the three historically difficult themes
with the workflow search budget.

Every generated clue now requires a hint and must pass the quality gates;
the generator fails rather than publishing a candidate below those gates.
Unreviewed answers need a Zipf frequency of at least 2.5, with no more than half
the puzzle below 3.1. Frequencies are computed for all theme pools before
generation, including newly enriched words and successors. Reviewed vocabulary,
clues, and same-sense hints live in `scripts/editorialWords.js`. Dictionary
alternate meanings are no longer used as hints; imported entries receive
verifiable first-and-last-letter guidance instead. The full quality audit checks
changed puzzles; the content-safety audit checks the entire catalog.
Old unreviewed dictionary clue/hint pairs are excluded until rebuilt from a
safe spelling guidance or replaced by reviewed entries.

To replace particular grids, use `npm run regenerate:selected --
ocean---marine-life-vol15` (or pass several puzzle IDs). This uses reviewed
vocabulary, excludes answers in other volumes of the same theme, validates every
replacement before writing any, and preserves IDs, titles, wave labels, and
catalog size. Replacements are published under `public/data/puzzles/editions/`
with a pointer in the original puzzle file. Keep the original file and every
published edition: saved games may still reference them. The edition-aware
loader preserves completion credit, letters, hints, theme unlocks, and ranks.

Run `npm run repair:historical -- --staging-dir /tmp/nightcrossing-repair` to
audit and stage a complete catalog cleanup. Add `--write` to publish validated
editions locally and refresh the index. Generation excludes answers already
used by another current puzzle in the same theme. Staging is resumable.
`npm run audit:catalog` checks the complete current catalog; CI now runs the
complete quality and relevance audits rather than checking only changed files.

## Web analytics

Web builds include Google Tag Manager container `GTM-K2RBF57H` in the HTML head.
The Vite build plugin excludes it from the development server and Android builds
(`NC_BUILD_TARGET=android`). The container configuration in Google controls the
Analytics destination; installing the container alone does not verify collection.

After deploying a web build, use **Test installation** in Google and visit
`https://jamesonmacarthur.com/nightcrossing/`. Confirm the container's published
configuration sends to the Nightcrossing web stream, then check Analytics
Realtime for the visit. If no Analytics destination is configured, add the web
stream's Measurement ID in Tag Manager and publish that configuration. Avoid
adding a second standalone Analytics snippet for the same stream, which could
duplicate page views.

The app now emits puzzle starts, resumes, completions, and server-confirmed
account creation/sign-in events into the data layer. A GA4 Event tag in the
container must forward them to Analytics. Follow the exact configuration and
verification steps in [Web analytics setup](docs/analytics.md). Your own visits
remain included; no internal-traffic filter is configured by the app.

## Development

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Monetization and Android release

Optional rewarded hints are implemented for Android and web, disabled by default.
For the separate AdSense site-content review, see the
[review findings and prepared changes](docs/adsense-review.md).
See [launch setup and validation](docs/monetization-launch.md),
[store listing draft](docs/store-listing.md), and `.env.example`.
The game is positioned for adult crossword players, with no age screen or optional
minor-access restriction. Publisher approval, privacy setup, signing credentials,
and physical-device testing are required before monetized Play distribution.

## Optional accounts and cloud saves

The web app can offer Google sign-in and account saves using PHP 8.4 and the
existing cPanel MySQL database. Guest play and existing browser progress remain
available. Accounts stay disabled until the private PHP backend, database, and
Google OAuth client are configured. Firebase is no longer used.
See [setup, deployment, and verification](docs/cloud-saves.md).
Native Android accounts remain disabled pending native Google sign-in integration.
