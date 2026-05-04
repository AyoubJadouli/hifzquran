# React Public Assets Agent Guide

## Scope
Applies to `webappref/public/`.

## Purpose
Static files served directly by Vite: CNAME, robots/sitemap, images/assets, and Quran JSON.

## Rules
- Keep public asset paths stable because code references them with absolute URLs such as `/quran/...` and `/assets/...`.
- Update `src/components/quranData.jsx` when adding/removing Quran assets.
- Do not place secrets or environment-specific tokens in public files.
- Optimize large images and preserve SEO files when changing marketing deployment.