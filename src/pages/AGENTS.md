# React Pages Agent Guide

## Scope
Applies to `webappref/src/pages/`.

## Purpose
Route-level screens for the React reference app: Home/player, Reader, Surahs, SurahDetail, Record, Recite, Progress, AppSettings, and marketing pages.

## Rules
- Route pages may orchestrate data loading, local persistence, navigation, and page-specific state.
- Reuse `quranData.jsx`, `localData.jsx`, `fileStorage.jsx`, `useSettings.jsx`, and shared components rather than duplicating storage/fetch code.
- Keep Hifz invariants: complete ayahs, per-verse recording, nested repetition, and RTL Arabic.
- When changing routes, update `src/App.jsx` and any links/navigation in `AppLayout.jsx`.

## Validation
- `cd webappref && npm run lint && npm run build`