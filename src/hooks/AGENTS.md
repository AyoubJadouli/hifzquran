# React Hooks Agent Guide

## Scope
Applies to `webappref/src/hooks/`.

## Purpose
Small shared hooks such as mobile breakpoint detection.

## Rules
- Hooks must be deterministic, cleanup event listeners, and tolerate server/static rendering checks where practical.
- Keep app-specific storage hooks in `components/useSettings.jsx` or a clearly named module if they grow.