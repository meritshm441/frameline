# Frameline

**A cinematic atlas: wander film history by mood, place, time, colour and connection.**

**Live:** [frameline-eta.vercel.app](https://frameline-eta.vercel.app/)

Frameline is a movie discovery platform that deliberately isn't a streaming catalogue. There are no rows of posters and no autoplay hero. Instead it feels like a film archive, a museum exhibit and a travel journal, built on top of the TMDB API.

## The five wings

| Wing | Route | What it does |
|---|---|---|
| **Compass** | `/` | "What kind of night is it?" Drag a point across a 2D mood dial (Light ↔ Heavy, Calm ↔ Intense), pick your runtime and company, and get exactly three films for tonight's programme. The state lives in the URL, so programmes are shareable and render on the server. |
| **Atlas** | `/atlas` | An Equal Earth world map (D3 + Natural Earth TopoJSON). Choose a country to see its acclaimed films, filter by decade, and collect passport stamps. Includes historical countries (USSR, Czechoslovakia, Yugoslavia) linked to their successor states. |
| **Time Machine** | `/time-machine` | Scrub a timeline from 1920 to today to see what was playing and the year's best-rated films. The whole page restyles by decade: colour grade, grain, film stock and lettering. |
| **Spectrum** | `/spectrum` | Browse films by the dominant colour of their poster on an OKLCH colour wheel. Colours are extracted client-side with canvas and cached. |
| **Journal** | `/journal` | A personal watch log with no account needed. Each film becomes a ticket stub. Includes stats (countries, decades, favourite mood quadrant) and JSON export/import. |

Each film also gets a **Dossier** page (`/movie/[id]`): an archival case file with official trailers, cast, a *Double Feature* pairing, a D3 force-directed *Constellation* of connected films, and official "where to watch" providers.

## Tech stack

- **Nuxt 4** (app/ directory), **TypeScript**, **Vue 3**
- **Nuxt UI** + **Tailwind CSS v4**, restyled into a custom dark editorial theme
- **D3** (force simulation, map projection and zoom), with Vue rendering the SVG so nodes are real, keyboard-focusable links
- **@nuxt/image** with TMDB as the image source
- **TMDB API**, called only through Nuxt server routes (`server/api/*`) and cached with `defineCachedEventHandler`. The token is never exposed to the client.

## Engineering notes

- **Accessible by design:** keyboard routes for every drag interaction (hidden native range inputs), visible focus states, `prefers-reduced-motion` respected, and a toggle for the film grain and vignette.
- **SSR-safe:** URL-driven state, deterministic country names (no `Intl.DisplayNames`), and rounded SVG coordinates to avoid hydration mismatches.
- **No backend database:** the journal and passport live in `localStorage`, and every storage call is wrapped in try/catch with validated imports.
- **No paid services:** the map uses D3 + `world-atlas` instead of Mapbox.

The full build brief and decision log are in [`docs/BRIEF.md`](docs/BRIEF.md).

## Running locally

Requires Node and **pnpm**.

```bash
pnpm install
cp .env.example .env   # add your TMDB v4 read access token as NUXT_TMDB_TOKEN
pnpm dev               # http://localhost:3000
```

Other scripts: `pnpm build`, `pnpm preview`, `pnpm lint`, `pnpm typecheck`.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB. Watch-provider data is from JustWatch via TMDB.

## License

[MIT](LICENSE)

Built by [Meron Teshome Tadesse](https://meron-dev-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/meron-teshome-74bbb2215/)
