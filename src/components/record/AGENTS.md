# React Recording Components Agent Guide

## Scope
Applies to `webappref/src/components/record/`.

## Purpose
Recording-flow widgets such as verse progress tracking and waveform visualization.

## Rules
- Keep recording UI distraction-free and verse-by-verse.
- Clean up media streams, animation loops, timers, and audio contexts when components unmount.
- Keep visualizers resilient when no stream is available.
- Do not store recordings here; use the page flow plus `fileStorage.jsx`.