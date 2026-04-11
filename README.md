# Todo List (React)

A focused **pet project**: a todo application built with **plain JavaScript and React** (no TypeScript), demonstrating structured UI architecture, client-side routing without a router library, predictable state updates with **`useReducer`**, and REST-style persistence via **JSON Server**.

---

## Highlights for reviewers

| Area | What this repo shows |
|------|----------------------|
| **Stack** | React 19, Vite 7, SCSS modules |
| **Routing** | **Custom router** (`popstate`, path matching, dynamic `/tasks/:id`) — no React Router |
| **State** | Task list and UI concerns driven by **`useReducer`** + React Context — **no Redux** |
| **Data layer** | Abstracted API module with **`fetch`** against JSON Server; optional **static build** path using `localStorage` to mimic async I/O |
| **UX / animations** | Delete and add flows keep **optimistic-style timing**: UI waits for the server response, then runs **exit / enter CSS transitions** before or after reducer updates so animations stay in sync with network calls |
| **Architecture** | **Feature-Sliced Design (FSD)**–style layout: `app`, `pages`, `widgets`, `features`, `entities`, `shared` |

---

## Features

- Add, complete, delete, and bulk-delete tasks  
- Search with case-insensitive highlighting (escaped HTML for safe `dangerouslySetInnerHTML` usage)  
- Deep link to a **task detail** page (`/tasks/:id`)  
- Scroll to the first incomplete task  
- Production build configured for **GitHub Pages** (`base: /todo-react/`)

---

## Getting started

### Prerequisites

- Node.js (LTS recommended)  
- npm

### Install

```bash
git clone <your-repo-url>
cd todo-react
npm install
```

### Run with JSON Server (default API)

Terminal 1 — REST API on port `3001`:

```bash
npm run server
```

Terminal 2 — Vite dev server:

```bash
npm run dev
```

Tasks are served from `db.json5`. The client calls `http://localhost:3001/tasks`.

### Run without a backend (static demo)

Set a Vite env variable so the app uses the in-browser **`localStorage`** adapter (still async with a small delay to resemble network latency):

```bash
# e.g. .env.local
VITE_STATIC_BACKEND=true
```

Then start only the dev server:

```bash
npm run dev
```

---

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server |
| `npm run server` | Start JSON Server (`db.json5`, port `3001`) |
| `npm run build` | Production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | ESLint |
| `npm run deploy` | Build + GitHub Pages deploy (see `package.json`) |

---

## Project structure (FSD-style)

```
src/
  app/           # Shell, custom router, global styles
  pages/         # Route-level screens (list, task detail)
  widgets/       # Page compositions (e.g. main todo screen)
  features/      # User flows (add task, search, stats)
  entities/todo  # Todo domain: context, hooks, list & item UI
  shared/        # API clients, UI primitives, utils
```

---

## Tech choices (short)

- **No TypeScript** — intentional for a small, readable JS codebase.  
- **No global state library** — `useReducer` keeps updates explicit and traceable.  
- **JSON Server** — quick, realistic CRUD endpoints for portfolio demos.  
- **Custom routing** — shows understanding of the History API and URL-driven UI without framework magic.

---

## License

This is a personal portfolio / learning project. Add a license file if you open-source it formally.
