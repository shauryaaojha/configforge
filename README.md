# ConfigForge

A JSON-driven app generator — a runtime that reads a structured app config and renders a working web app (UI, API routes, database schema) on the fly, with an AI layer to fill gaps in incomplete configs.

**Planned stack:** Next.js 14 · Node.js (TypeScript) · PostgreSQL · Claude + Gemini middleware

## Status

Design phase. This repo currently holds:

- [`PRD.md`](PRD.md) — product requirements
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — system design
- [`sample-config.json`](sample-config.json) — example app config
- `stitch_screens/` — UI mockups

## Core idea

```
app-config.json  →  config parser  →  dynamic React UI
                                   →  dynamic Express routes
                                   →  auto-migrated Postgres schema
```

New component types and API actions plug in without core changes.
