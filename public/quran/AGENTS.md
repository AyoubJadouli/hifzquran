# React Quran Public Assets Agent Guide

## Scope
Applies to `webappref/public/quran/`.

## Purpose
Quran JSON assets loaded by `webappref/src/components/quranData.jsx` at runtime.

## Rules
- Preserve `data.surahs[]` shape and ayah alignment across Arabic, translations, and transliterations.
- Keep filenames synchronized with the edition maps in `quranData.jsx`.
- Do not edit Quran text manually unless the task includes verified source correction.
- Do not split, merge, or reorder ayahs.