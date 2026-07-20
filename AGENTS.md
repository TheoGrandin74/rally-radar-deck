# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project overview

Tennis statistics dashboard ("rally-radar-deck"). A single-page React app that
displays live / completed / upcoming tennis matches with player statistics in a
tabbed view and a per-match detail modal. Data is currently mocked
(`src/data/mockMatches.ts`); there is no backend.

## Tech stack

- Vite + React 18 + TypeScript (non-strict)
- shadcn-ui (Radix primitives) + Tailwind CSS
- react-router-dom for routing, @tanstack/react-query for data fetching
- ESLint (flat config)
- Package manager: **npm**. Note: both `bun.lockb` and `package-lock.json` are
  committed, but the `Dockerfile` and `README.md` use npm (`npm ci` / `npm i`).
  Prefer npm to stay consistent with the CI/Docker workflow.

## Commands

```sh
npm ci            # install dependencies (use npm i for a fresh install)
npm run dev       # start Vite dev server on http://localhost:8080
npm run build     # production build -> dist/
npm run build:dev # build in development mode
npm run preview   # preview the production build
npm run lint      # ESLint (flat config, eslint.config.js)
```

> Dev note: in development mode Vite enables the `lovable-tagger`
> `componentTagger` plugin (see `vite.config.ts`), which injects
> source-to-component tagging used by the Lovable editor. It is disabled in
> `build`/`preview`, so production output is unaffected.

Type checking: there is **no dedicated `typecheck` script**. Run:

```sh
npx tsc --noEmit -p tsconfig.app.json
```

> NOTE: as of this writing `npm run lint` and the `tsc` command above both exit
> non-zero due to **pre-existing** issues (see "Known issues" below). `npm run
> build` still succeeds because Vite/esbuild strips types without type-checking.
> Do not assume a lint/tsc failure is caused by your change — compare against the
> baseline first.

Testing: there is currently **no test framework or test files** in the repo.

### Docker

The `Dockerfile` is a multi-stage build (Node 18 build -> nginx:alpine serve).

```sh
docker build -t rally-radar-deck .
docker run -p 80:80 rally-radar-deck   # served on http://localhost:80
```

## Project structure

```
src/
  main.tsx                # entry point, mounts <App/>
  App.tsx                 # providers (react-query, router, toaster) + routes
  index.css               # Tailwind base + CSS variables (theme tokens)
  pages/
    Index.tsx             # main dashboard (tabs: live / completed / upcoming)
    NotFound.tsx          # catch-all 404 route
  components/
    TennisMatchCard.tsx   # match list card
    MatchDetailModal.tsx  # per-match stats modal
    ui/                   # shadcn-ui primitives (do not hand-edit casually)
  data/
    mockMatches.ts        # mock match + player stats data
  hooks/                  # use-mobile, use-toast
  lib/
    utils.ts              # cn() class-name merge helper (clsx + tailwind-merge)
```

## Conventions

- **Path alias:** `@` -> `./src` (configured in `vite.config.ts`,
  `tsconfig.json`, and `tsconfig.app.json`). Always import via `@/...`.
- **shadcn-ui:** components live in `src/components/ui/` and are configured via
  `components.json` (style: default, baseColor: slate, cssVariables: true). Add
  new primitives with `npx shadcn@latest add <component>`.
- **Theme:** colors are HSL CSS variables defined in `src/index.css` and consumed
  via `tailwind.config.ts`. In addition to the standard shadcn tokens there are
  custom `success`, `warning`, and `info` color tokens.
- **Routing:** routes are defined in `src/App.tsx`. Add custom routes above the
  catch-all `"*"` -> `NotFound` route (see the comment in `App.tsx`).
- **TypeScript:** intentionally non-strict (`strict: false`,
  `noImplicitAny: false`, `strictNullChecks: false`,
  `noUnusedLocals/Parameters: false`). Match the existing style.
- **Lint:** ESLint flat config (`eslint.config.js`); `dist/` is ignored.

## Known issues

- `src/pages/Index.tsx` declares the match `status` union as
  `"liver" | "completed" | "upcoming"`, while `TennisMatchCard.tsx` and
  `MatchDetailModal.tsx` use `"live" | "completed" | "upcoming"`. The `"liver"`
  value is a typo for `"live"`. This mismatch causes `tsc --noEmit` to fail
  (TS2719: two unrelated `TennisMatch` types) and contributes to the lint
  errors. Fix by aligning the `status` union (and the shared `TennisMatch`
  shape) across the three files.
- TODO: consider extracting a single shared `TennisMatch` / `Player` /
  `MatchStats` type into `src/types/` (or `src/lib/types.ts`) instead of
  re-declaring it independently in `Index.tsx`, `TennisMatchCard.tsx`, and
  `MatchDetailModal.tsx`.
