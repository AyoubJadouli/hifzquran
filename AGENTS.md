# React Web Reference Agent Guide

## Scope
Applies to `webappref/`.

## Module purpose
Reference React/Vite implementation for the Quran memorization product. Use it as UX/design/product reference for the Flutter app, not as the primary production app.

## Stack
- React 18 + Vite SPA
- Routing: `react-router-dom`
- Styling: Tailwind CSS, custom CSS, shadcn/Radix UI primitives
- Motion/icons/charts: Framer Motion, Lucide, Recharts
- Data: browser `localStorage` and IndexedDB; no active backend dependency

## Structure
- `src/`: React shell, routes, pages, components, hooks, and browser-local data helpers.
- `entities/`: thin entity wrappers for local app records.
- `public/`: static assets and Quran JSON served by Vite.
- `docs/`: web-reference notes and migration/design docs.
- `scripts/`: deployment and Quran-asset download scripts.

## Commands
- `cd webappref && npm run dev`
- `cd webappref && npm run lint`
- `cd webappref && npm run build`
- `cd webappref && npm run preview`
- `cd webappref && npm run typecheck`

## Rules
- Do not edit `node_modules/` or build output.
- Do not run deploy/download/network scripts without user approval.
- Preserve local-first behavior unless a task explicitly wires a backend.
- Keep route compatibility redirects in `src/App.jsx` when renaming pages.
- There is no test script currently; use lint/build as the main validation.