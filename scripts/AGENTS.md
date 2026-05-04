# React Web Scripts Agent Guide

## Scope
Applies to `webappref/scripts/`.

## Purpose
Deployment and asset-management scripts for the React reference app.

## Rules
- Scripts may require network access, credentials, or environment variables; do not run them without explicit user approval.
- Keep scripts runnable from `webappref/` or document the expected working directory.
- Avoid hardcoded absolute paths and destructive behavior.
- Print clear summaries of changed/downloaded/deployed files.

## Validation
- Shell syntax where practical: `cd webappref && bash -n scripts/*.sh`