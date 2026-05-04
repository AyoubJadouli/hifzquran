# React Components Agent Guide

## Scope
Applies to `webappref/src/components/`.

## Purpose
Shared UI components plus browser-local app infrastructure used by the React reference app.

## Important files
- `AppLayout.jsx`: app shell/navigation for `/app/*` routes.
- `ThemeContext.jsx` and `useThemeColors.jsx`: theme state and semantic color tokens.
- `appI18n.js`: app copy/localization helpers.
- `quranData.jsx`: Quran asset loading, riwaya/translation/transliteration maps, caches, and chunk generation.
- `localData.jsx`: browser-local entity CRUD and storage utilities.
- `fileStorage.jsx`: IndexedDB audio blob storage and `local-audio://` URL resolution.

## Rules
- Keep components reusable and avoid page-specific persistence unless the file is explicitly a data helper.
- Keep Quran asset maps synchronized with `webappref/public/quran/`.
- Preserve the `local-audio://` reference scheme when changing audio storage.
- Keep theme and i18n helpers centralized; avoid hardcoded duplicate palettes/copy in many pages.