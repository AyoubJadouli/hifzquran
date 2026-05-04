# React API Agent Guide

## Scope
Applies to `webappref/src/api/`.

## Purpose
Reserved location for API clients. It is currently empty because the reference app is browser-local.

## Rules
- Do not introduce backend calls, auth flows, or tokens silently.
- If API clients are added, centralize base URLs, error handling, and DTO mapping here.
- Keep browser-local fallback behavior explicit if it remains supported.