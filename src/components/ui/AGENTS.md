# React UI Primitives Agent Guide

## Scope
Applies to `webappref/src/components/ui/`.

## Purpose
shadcn/Radix-style reusable UI primitives (`button`, `dialog`, `sheet`, `toast`, forms, menus, charts, etc.).

## Rules
- Keep primitives domain-agnostic; no Quran/player business logic here.
- Preserve `React.forwardRef`, `className` merging via `cn`, and variant APIs when editing existing components.
- Prefer composition and props over hardcoded app-specific behavior.
- If changing a primitive API, update all consumers in the same change.

## Validation
- `cd webappref && npm run lint && npm run build`