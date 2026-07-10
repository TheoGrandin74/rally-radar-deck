# AGENTS.md — Rally Radar Deck

## Project Overview

Tennis match dashboard built with **Vite + React + TypeScript + shadcn/ui + Tailwind CSS**. Originally scaffolded via [Lovable](https://lovable.dev). Displays live, completed, and upcoming tennis matches with detailed player statistics.

## Commands

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server (port **8080**, host `::`) |
| `npm run build` | Production build (`vite build`) |
| `npm run build:dev` | Development-mode build (`vite build --mode development`) |
| `npm run lint` | ESLint (`eslint .`) |
| `npm run preview` | Preview production build locally (`vite preview`) |

**Package manager:** `bun.lockb` is present alongside `package-lock.json`. The Dockerfile uses `npm ci`. Prefer `npm` for consistency with CI.

## Architecture

### Routing

- **react-router-dom** (`BrowserRouter`)
- Single page at `/` (`src/pages/Index.tsx`)
- Catch-all `*` renders `NotFound` (`src/pages/NotFound.tsx`)
- New routes should be added **above** the catch-all in `src/App.tsx`

### State & Data

- **@tanstack/react-query** — `QueryClient` configured in `App.tsx` (no custom defaults)
- **react-hook-form + zod** — available for form validation (not currently used in pages)
- **Mock data only** — all match data comes from `src/data/mockMatches.ts`. No backend/API integration yet.
  - TODO: Replace mock data with live API integration when available.

### UI Layer

- **shadcn/ui** components in `src/components/ui/` (installed via `components.json` config)
- **Custom app components:**
  - `src/components/TennisMatchCard.tsx` — match card with score display
  - `src/components/MatchDetailModal.tsx` — detailed match stats dialog with tabs (Overview / Stats / Momentum)
- **Toasts:** both `Toaster` (shadcn) and `Sonner` are mounted in `App.tsx`
- **Icons:** `lucide-react`

### Styling

- **Tailwind CSS** with CSS variables (`src/index.css`)
- Dark mode: class-based (`darkMode: ["class"]`)
- Custom color tokens: `success`, `warning`, `info`, `sidebar` (defined in `tailwind.config.ts`)
- `tailwindcss-animate` plugin for animations
- `@tailwindcss/typography` plugin available
- Path alias: `@/` → `./src/*` (configured in both `vite.config.ts` and `tsconfig.json`)

### Custom Hooks

- `useIsMobile()` — `src/hooks/use-mobile.tsx` — breakpoint at 768px
- `useToast()` — `src/hooks/use-toast.ts` — shadcn toast state

## Build & Deploy

- **Docker** (`Dockerfile`): multi-stage build
  - Stage 1: `node:18-alpine` → `npm ci` + `npm run build`
  - Stage 2: `nginx:alpine` → serves from `/usr/share/nginx/html`
  - SPA fallback configured (`try_files $uri $uri/ /index.html`)
  - Security headers set (X-Frame-Options, CSP, etc.)
  - Exposes port **80**

## TypeScript Configuration

- **Non-strict mode:** `strict: false`, `noImplicitAny: false`, `strictNullChecks: false`
- `noUnusedLocals` and `noUnusedParameters` are **off**
- Split configs: `tsconfig.app.json` (app source) / `tsconfig.node.json` (Vite config)

## Linting

- ESLint 9 flat config (`eslint.config.js`)
- Plugins: `react-hooks`, `react-refresh`
- `@typescript-eslint/no-unused-vars` is **off**
- `react-refresh/only-export-components` warns but allows `allowConstantExport`

## Key Workflows

### Adding a new shadcn/ui component

```sh
npx shadcn@latest add <component-name>
```

Components are placed in `src/components/ui/` per `components.json`.

### Adding a new page

1. Create component in `src/pages/`
2. Add `<Route>` in `src/App.tsx` **above** the `*` catch-all route
3. Import and use the page component

### Adding new mock match data

Edit `src/data/mockMatches.ts`. Each match follows the `TennisMatch` interface defined inline in `Index.tsx` and `TennisMatchCard.tsx`.

- TODO: Extract shared `TennisMatch` / `MatchStats` / `Player` interfaces to a types file to avoid duplication across components.

### Modifying Tailwind theme

Edit `tailwind.config.ts` → `theme.extend`. Custom color tokens use CSS variables (e.g., `hsl(var(--success))`).

## Known Issues / TODOs

- **Duplicate type definitions:** `TennisMatch`, `Player`, `MatchStats` interfaces are duplicated across `Index.tsx`, `TennisMatchCard.tsx`, and `MatchDetailModal.tsx`. Should be extracted to a shared types file.
- **Momentum tab placeholder:** The "Momentum" tab in `MatchDetailModal` renders a placeholder. Implementation pending.
- **Mock-only data:** No real API integration; all data is static.
- **Status typo:** `Index.tsx` defines status as `"liver"` instead of `"live"` in the `TennisMatch` interface — this appears to be unused (the mock data and components use `"live"`), but the type should be corrected for consistency.
