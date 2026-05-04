# React Source Agent Guide

## Scope
Applies to `webappref/src/`.

## App shell
- `main.jsx` mounts the SPA.
- `App.jsx` wraps routes in `ThemeProvider` and `BrowserRouter`.
- Marketing routes live at `/`, `/:lang`, `/:lang/landing`, `/:lang/features`, `/:lang/about`.
- App routes live under `/app/*` with `AppLayout` and include Home, Reader, Surahs, SurahDetail, Progress, AppSettings, Record, and Recite.

## Data/state conventions
- Most app state is local React state, custom hooks, `localStorage`, or IndexedDB helpers.
- `components/quranData.jsx` loads Quran assets from `public/quran` and performs chunk generation.
- `components/localData.jsx` emulates entity CRUD with browser storage.
- `components/fileStorage.jsx` stores audio blobs in IndexedDB using `local-audio://` references.

## Rules
- Keep route names and backwards-compatible redirects in sync when moving pages.
- Avoid adding server assumptions in source modules unless the task explicitly changes architecture.
- Preserve Arabic RTL handling and Quran typography choices.
- Prefer shared components/data helpers over duplicating Quran-loading or storage logic in pages.

## Validation
- `cd webappref && npm run lint && npm run build`