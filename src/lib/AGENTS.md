# React Lib Agent Guide

## Scope
Applies to `webappref/src/lib/`.

## Purpose
Small library helpers and fallback components for the React app.

## Important files
- `utils.js`: utility helpers such as Tailwind class merging.
- `PageNotFound.jsx`: fallback route component.
- `query-client.js`: React Query client setup; currently not central to `App.jsx`.

## Rules
- Keep helpers generic and side-effect-light.
- Do not introduce global providers here without wiring them explicitly in `App.jsx`.
- Keep `PageNotFound` route-safe and independent of unavailable app state.