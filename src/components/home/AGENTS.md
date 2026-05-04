# React Home Components Agent Guide

## Scope
Applies to `webappref/src/components/home/`.

## Purpose
Player/home experience components: chunk header, verse stack/scroller, playback controls/status, control bars, options sheet, and surah selector.

## Rules
- Keep these mostly presentational; page-level orchestration belongs in `src/pages/Home.jsx`.
- Preserve active-verse emphasis, repetition/playback controls, and luxury Islamic visual language.
- Keep Arabic verse rendering RTL-aware and avoid truncating Quran text.
- Maintain prop contracts when swapping standard and luxury component variants.