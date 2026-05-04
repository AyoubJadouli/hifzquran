# React Entities Agent Guide

## Scope
Applies to `webappref/entities/`.

## Purpose
Entity wrappers for app records such as chunks, recordings, recitation attempts, and user settings.

## Rules
- Keep entity schemas aligned with storage helpers in `src/components/localData.jsx` and page expectations.
- Preserve stable field names for existing browser-local data unless a migration/cleanup path is provided.
- Avoid adding network persistence here; use `src/api/` for real API clients if needed.