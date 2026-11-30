# Learnear Frontend

[![CI](https://github.com/amirsaeed671/learnear-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/amirsaeed671/learnear-frontend/actions/workflows/ci.yml)

The web client for **Learnear**, a place for developers to browse project ideas, follow trending technologies, and keep a profile of what they've built.

> **Status: early development.** The app shell, routing, design primitives and test setup are done. The individual pages are still placeholders.

## Tech stack

| Area          | Choice                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| Build tool    | [Vite](https://vitejs.dev/) 4                                          |
| UI            | React 18 (strict mode)                                                 |
| Language      | TypeScript (`strict`, `noImplicitAny`)                                 |
| Routing       | React Router 6 (nested routes + `<Outlet />`)                          |
| Data fetching | React Query 3 (installed, ready for the API layer)                      |
| Styling       | Tailwind CSS 3 + [`class-variance-authority`](https://cva.style/) variants |
| Testing       | Vitest + jsdom + React Testing Library + jest-dom matchers             |
| Quality       | ESLint (type-aware `typescript-eslint` rules) + Prettier               |

## Getting started

Requirements: Node.js 18+ and Yarn 1.

```bash
yarn install
yarn dev
```

Vite serves the app at [http://localhost:5173](http://localhost:5173).

### Scripts

| Command         | What it does                                            |
| --------------- | ------------------------------------------------------- |
| `yarn dev`      | Start the Vite dev server with HMR                      |
| `yarn build`    | Type-check with `tsc`, then build to `dist/`            |
| `yarn preview`  | Serve the production build locally                      |
| `yarn test`     | Run Vitest in watch mode (`yarn test --run` runs once)  |
| `yarn lint`     | Lint `src/` with ESLint                                 |
| `yarn format`   | Format `src/` with Prettier                             |

## Routes

All pages render inside `AppLayout`, which provides the navbar and a centered container.

| Path             | View           |
| ---------------- | -------------- |
| `/`              | Projects       |
| `/ideas`         | Ideas          |
| `/trending-tech` | Trending Tech  |
| `/profile`       | Profile        |
| `*`              | 404 Not Found  |

## Project structure

```
src/
├── views/        # One folder per route-level page, re-exported from views/index.ts
├── features/     # App-level building blocks with layout or logic (layouts/AppLayout, Navbar)
├── shared/       # Presentational primitives: Button, Input, Typography
├── utils/        # Test setup and a custom render() that wraps components in the router
├── styles/       # Tailwind entry point (globals.css)
└── __tests__/    # Vitest specs
```

Path aliases (`@views`, `@features`, `@shared`, `@utils`, `@styles`, `@assets`) are declared in both `vite.config.ts` and `tsconfig.json`, so imports stay short and don't break when files move.

## Key decisions

- **Vite over Create React App.** Near-instant dev-server start and HMR, a smaller config surface, and Vitest shares the same transform pipeline, so tests and app resolve modules the same way.
- **Layered folders (`views` → `features` → `shared`).** Dependencies only point downward: pages compose features, and features compose primitives. That keeps `shared/` free of app logic and reusable anywhere.
- **Variants with `class-variance-authority`.** Components declare their visual variants (`intent`, `size`) as typed config instead of building class strings by hand. TypeScript then rejects an invalid variant at compile time, and Tailwind classes stay greppable.
- **Theme tokens in Tailwind config.** Brand colors (`primary`, `background`), the navbar height and the navbar grid templates live in `tailwind.config.cjs`, so the palette changes in one place.
- **Nested routes with a layout route.** `AppLayout` is mounted once and renders `<Outlet />`, so the navbar doesn't re-mount between pages and new pages need just one `<Route>` line.
- **React Query for server state.** It was picked up front so API data (caching, refetching, loading and error states) stays out of component state once the backend is wired in.
- **Strict TypeScript and type-aware linting.** `strict` mode and `recommended-requiring-type-checking` catch unsafe `any` use and floating promises early, when they're cheap to fix.
- **A custom test `render()`.** `src/utils/test-utils.tsx` wraps components in `BrowserRouter`, so tests can render anything that uses `NavLink` or `useNavigate` without extra boilerplate.

## Continuous integration

GitHub Actions (`.github/workflows/ci.yml`) runs on every push to `main` and on every pull request: install with a frozen lockfile, lint, run the tests once, and run the type-checked production build.

## License

[MIT](LICENSE)
