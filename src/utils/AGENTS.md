# React Utils Agent Guide

## Scope
Applies to `webappref/src/utils/`.

## Purpose
Generic utility exports for the React reference app.

## Rules
- Keep utilities pure and framework-light unless the filename clearly indicates React behavior.
- Prefer reusing `src/lib/utils.js` for class-name merging instead of adding duplicate helpers.
- If TypeScript utilities are expanded, keep `npm run typecheck` passing.