# Product Requirements Document
## ConfigForge — JSON-Driven App Generator

**Version:** 1.0  
**Status:** Draft  
**Inspired by:** base44.com  
**Stack:** React (Next.js 14) · Node.js (TypeScript) · PostgreSQL · Antigravity AI Layer (Claude + Gemini)

---

## 1. Executive Summary

ConfigForge is a meta-platform that consumes structured JSON configurations and produces fully functional, deployed web applications — complete with UI, backend APIs, and database schemas — at runtime. It is not a code generator; it is a **dynamic application runtime** that interprets config and renders live systems.

AI models (Claude via Anthropic API, Gemini via Google AI) handle intelligent gap-filling, schema inference, and natural language interactions through an **Antigravity middleware layer**.

---

## 2. Goals & Non-Goals

### Goals
- Parse and execute arbitrary JSON app configs at runtime
- Render dynamic React UIs (forms, tables, dashboards) without hardcoded components
- Spin up dynamic Express API routes from config definitions
- Auto-migrate PostgreSQL schemas from config on boot
- Survive incomplete, inconsistent, or partially incorrect configs
- Be extensible: new component types and API actions should require zero core changes

### Non-Goals
- Visual drag-and-drop builder (out of scope v1)
- Code export / GitHub push (optional feature, not core)
- Multi-tenant billing/payments

---

## 3. User Personas

| Persona | Need |
|---|---|
| **Intern/Developer** | Evaluate the system under test conditions |
| **App Creator** | Paste a JSON config, get a working app |
| **Admin** | Manage deployed apps, users, and configs |

---

## 4. Core Architecture

```
┌─────────────────────────────────────────────────────┐
│                   FRONTEND (Next.js 14)              │
│  Config Editor → App Runtime → Dynamic Renderer      │
│  Components: DynamicForm, DynamicTable, Dashboard    │
└────────────────────┬────────────────────────────────┘
                     │ REST / WebSocket
┌────────────────────▼────────────────────────────────┐
│              BACKEND (Node.js + TypeScript)          │
│  Config Parser → Route Generator → CRUD Engine       │
│  Validation Layer → Auth Middleware                  │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│           ANTIGRAVITY AI LAYER                       │
│  Claude (Anthropic) — Schema inference, NL queries   │
│  Gemini (Google)    — Validation assist, translations│
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│              PostgreSQL Database                      │
│  Dynamic schema migrations on config load            │
│  User-scoped row-level access                        │
└─────────────────────────────────────────────────────┘
```

---

## 5. JSON Config Schema (Canonical)

```jsonc
{
  "app": {
    "id": "string",              // unique slug
    "name": "string",
    "version": "semver",
    "locale": "en",              // default locale
    "auth": {
      "enabled": true,
      "methods": ["email", "google"],
      "ui": { "logo": "url", "primaryColor": "#hex" }
    }
  },
  "database": {
    "tables": [
      {
        "name": "string",
        "fields": [
          {
            "name": "string",
            "type": "string|number|boolean|date|enum|relation",
            "required": false,
            "default": null,
            "enum": [],            // only for type=enum
            "relation": "table"   // only for type=relation
          }
        ]
      }
    ]
  },
  "api": {
    "endpoints": [
      {
        "path": "/resource",
        "method": "GET|POST|PUT|DELETE",
        "table": "string",
        "action": "list|get|create|update|delete|custom",
        "auth": true,
        "filters": [],
        "validation": {}
      }
    ]
  },
  "ui": {
    "pages": [
      {
        "path": "/",
        "title": "string",
        "layout": "dashboard|form|table|blank",
        "components": [
          {
            "type": "Form|Table|Card|Chart|Stat",
            "config": {}
          }
        ]
      }
    ],
    "navigation": [],
    "theme": {}
  },
  "features": [],                // see Feature Flags section
  "i18n": {
    "locales": ["en", "hi"],
    "strings": {}
  }
}
```

---

## 6. Feature Requirements

### 6.1 Dynamic Application Runtime (Core — Mandatory)

**Config Ingestion**
- `POST /api/system/config` — accepts JSON, validates structure, stores, triggers migration
- Config is versioned; old configs are archived

**Schema Migration Engine**
- On config load: diff current DB schema vs config schema
- Auto-create missing tables/columns
- Never drop columns automatically (safe migration only)
- Use `pg` + raw SQL migrations (not ORM-dependent)

**Dynamic Route Generator**
- On config load: register Express routes from `api.endpoints[]`
- Routes are mounted at `/api/apps/:appId/...`
- Each route passes through: Auth → Validation → CRUD Engine → Response

**Dynamic UI Runtime**
- Next.js reads config from API at page load
- Renders `<DynamicPage>` → `<DynamicComponent>` tree
- Unknown component types render `<FallbackComponent>` (never crash)

---

### 6.2 Frontend Requirements

| Requirement | Detail |
|---|---|
| Framework | Next.js 14 (App Router) |
| Config rendering | `useConfig()` hook fetches and caches config |
| Loading state | Skeleton loaders for all dynamic components |
| Error state | Inline error boundaries per component |
| Missing fields | Render placeholder, log warning, continue |
| Unknown components | Render `<UnknownComponent type={type} />` gracefully |
| Responsive | Mobile-first, Tailwind CSS |
| Theme | CSS vars from config `ui.theme` |

**Component Registry Pattern:**
```ts
const COMPONENT_REGISTRY: Record<string, React.FC<any>> = {
  Form: DynamicForm,
  Table: DynamicTable,
  Chart: DynamicChart,
  Stat: StatCard,
  Card: InfoCard,
}
// Adding a new component = one line in this registry
```

---

### 6.3 Backend Requirements

| Requirement | Detail |
|---|---|
| Framework | Express.js + TypeScript |
| Route generation | `generateRoutes(config)` called on config load |
| Validation | Zod schemas generated from config field definitions |
| CRUD Engine | `CRUDEngine.execute(action, table, payload)` |
| Error handling | Global error middleware, typed error classes |
| Auth middleware | JWT-based, user-scoped |
| Logging | Winston, structured JSON logs |

**CRUD Engine Interface:**
```ts
interface CRUDEngine {
  list(table: string, filters: Filter[], userId: string): Promise<Row[]>
  get(table: string, id: string, userId: string): Promise<Row>
  create(table: string, data: unknown, userId: string): Promise<Row>
  update(table: string, id: string, data: unknown, userId: string): Promise<Row>
  delete(table: string, id: string, userId: string): Promise<void>
}
```

---

### 6.4 Antigravity AI Layer

The Antigravity layer wraps Claude (Anthropic) and Gemini (Google AI) as intelligent middleware. It is **not** the core runtime — it enhances it.

**Claude (Anthropic) Responsibilities:**
- `inferSchema(partialConfig)` → fill missing fields with sensible defaults
- `repairConfig(brokenConfig, errors[])` → attempt auto-repair of invalid configs
- `nlQuery(userMessage, appContext)` → natural language to API query translation
- `generateValidation(fieldDef)` → produce Zod validation rules from field description

**Gemini (Google AI) Responsibilities:**
- `translateStrings(strings, targetLocale)` → i18n auto-translation
- `suggestComponents(pageIntent)` → suggest UI components for a described page
- `validateConfigIntent(config, userDescription)` → check if config matches intent

**Antigravity API Surface:**
```
POST /api/ai/infer-schema      — Claude: fill missing config sections
POST /api/ai/repair-config     — Claude: fix broken configs
POST /api/ai/nl-query          — Claude: natural language data query
POST /api/ai/translate         — Gemini: translate UI strings
POST /api/ai/suggest-ui        — Gemini: suggest page components
```

**Failure Handling:** If AI is unavailable, system falls back to rule-based defaults. AI is enhancement, not dependency.

---

### 6.5 Database Requirements

- PostgreSQL (v15+)
- Connection pooling via `pg-pool`
- Dynamic table creation from config
- All user tables include: `id UUID PK`, `created_at`, `updated_at`, `user_id UUID FK`
- Schema mismatch handling: add columns, never delete, log mismatches
- Optional fields default to `NULL`

---

### 6.6 Authentication

- Email/password (bcrypt, JWT)
- Google OAuth (Passport.js)
- JWT stored in httpOnly cookie
- All app data queries filtered by `user_id`
- Config-driven auth UI (logo, colors from config)

---

## 7. Feature Implementations (3 Mandatory)

### Feature A: Multi-language / Localization
- Config defines `i18n.locales` and `i18n.strings`
- Gemini auto-translates missing locale strings
- `<LocaleProvider>` wraps app, `useTranslation()` hook
- Language switcher in nav, persisted in localStorage
- Falls back to `en` for missing keys

### Feature B: CSV Import System
- Upload CSV via `POST /api/apps/:id/import/:table`
- Auto-map CSV headers → table columns (fuzzy match via Claude)
- Preview mapped data before commit
- Validate rows, report errors per-row
- Store valid rows, return import summary

### Feature C: Event-Based Notifications
- Config defines `events[]` with triggers (e.g., `on_create`, `on_update`)
- Notification engine listens to CRUD events
- In-app notification bell (WebSocket push)
- Email notifications (Nodemailer, mock SMTP acceptable)
- Notification log stored in `notifications` table

---

## 8. Extensibility Design

**Adding a new UI component:**
1. Create `components/dynamic/MyComponent.tsx`
2. Add one line to `COMPONENT_REGISTRY`
3. Done — no core changes

**Adding a new API action:**
1. Create `engine/actions/myAction.ts` implementing `Action` interface
2. Register in `ACTION_REGISTRY`
3. Done

**Adding a new AI provider:**
1. Implement `AIProvider` interface
2. Register in `PROVIDER_REGISTRY`
3. Done

All registries use the same pattern — open for extension, closed for modification.

---

## 9. Edge Cases & Resilience

| Scenario | Handling |
|---|---|
| Config missing `ui` section | Render blank page, show config editor |
| Unknown component type | Render `<UnknownComponent>` placeholder |
| DB column in config but not in DB | Auto-create column on next request |
| AI service down | Fall back to rule-based defaults |
| Invalid JSON config | Return structured validation errors, suggest Claude repair |
| Missing required field in API call | Zod validation error, 422 response |
| Circular relations in schema | Detect and break cycle, log warning |
| CSV header mismatch | Fuzzy match, show confidence score, require user confirm |
| Concurrent config updates | Optimistic locking with config version field |

---

## 10. Deployment

| Service | Platform |
|---|---|
| Frontend (Next.js) | Vercel |
| Backend (Node.js) | Railway / Render |
| Database (PostgreSQL) | Railway / Supabase |
| AI Layer | Serverless functions (same backend) |

**Environment Variables:**
```
DATABASE_URL
JWT_SECRET
ANTHROPIC_API_KEY
GOOGLE_AI_API_KEY
GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET
SMTP_HOST / SMTP_PORT / SMTP_USER / SMTP_PASS
NEXT_PUBLIC_API_URL
```

---

## 11. Testing Strategy

| Layer | Tool |
|---|---|
| Unit | Vitest (frontend), Jest (backend) |
| Integration | Supertest (API routes) |
| E2E | Playwright |
| Config mutation | Custom test suite that modifies config and validates system doesn't break |

**Config Mutation Test Suite** (critical):
- Remove random fields from config → assert no crashes
- Add unknown component types → assert fallback renders
- Change field types → assert migration handles gracefully
- Send empty config → assert validation error, not 500

---

## 12. Milestones

| Week | Deliverable |
|---|---|
| 1 | Config parser, schema migration engine, basic CRUD routes |
| 2 | Dynamic frontend renderer, component registry, auth |
| 3 | Antigravity AI layer, 3 features implemented |
| 4 | Deployment, E2E tests, Loom video |
