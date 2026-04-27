# ConfigForge — Architecture & Implementation Guide

## Repository Structure

```
configforge/
├── apps/
│   ├── web/                        # Next.js 14 frontend
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/page.tsx
│   │   │   │   └── register/page.tsx
│   │   │   ├── (app)/
│   │   │   │   ├── config/page.tsx         # Config editor
│   │   │   │   ├── apps/[appId]/
│   │   │   │   │   └── [...path]/page.tsx  # Dynamic app runtime
│   │   │   │   └── layout.tsx
│   │   │   ├── api/
│   │   │   │   └── proxy/[...path]/route.ts
│   │   │   └── layout.tsx
│   │   ├── components/
│   │   │   ├── dynamic/
│   │   │   │   ├── DynamicPage.tsx
│   │   │   │   ├── DynamicForm.tsx
│   │   │   │   ├── DynamicTable.tsx
│   │   │   │   ├── DynamicChart.tsx
│   │   │   │   ├── StatCard.tsx
│   │   │   │   ├── UnknownComponent.tsx    # Fallback
│   │   │   │   └── registry.ts             # Component registry
│   │   │   ├── ui/                         # shadcn/ui components
│   │   │   ├── layout/
│   │   │   │   ├── Navbar.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   └── NotificationBell.tsx
│   │   │   └── config/
│   │   │       ├── ConfigEditor.tsx
│   │   │       └── ConfigValidator.tsx
│   │   ├── hooks/
│   │   │   ├── useConfig.ts
│   │   │   ├── useTranslation.ts
│   │   │   └── useNotifications.ts
│   │   ├── providers/
│   │   │   ├── LocaleProvider.tsx
│   │   │   ├── AuthProvider.tsx
│   │   │   └── ConfigProvider.tsx
│   │   └── lib/
│   │       ├── api.ts
│   │       └── websocket.ts
│   │
│   └── api/                        # Node.js + TypeScript backend
│       ├── src/
│       │   ├── index.ts             # Express app entry
│       │   ├── config/
│       │   │   ├── parser.ts        # Config validation & parsing
│       │   │   ├── store.ts         # Config persistence
│       │   │   └── migrator.ts      # DB schema migrator
│       │   ├── engine/
│       │   │   ├── RouteGenerator.ts
│       │   │   ├── CRUDEngine.ts
│       │   │   ├── ValidationEngine.ts
│       │   │   └── actions/
│       │   │       ├── list.ts
│       │   │       ├── get.ts
│       │   │       ├── create.ts
│       │   │       ├── update.ts
│       │   │       └── delete.ts
│       │   ├── antigravity/         # AI middleware layer
│       │   │   ├── index.ts
│       │   │   ├── claude.ts        # Anthropic Claude client
│       │   │   ├── gemini.ts        # Google Gemini client
│       │   │   └── providers/
│       │   │       └── registry.ts
│       │   ├── features/
│       │   │   ├── csv-import/
│       │   │   ├── notifications/
│       │   │   └── i18n/
│       │   ├── auth/
│       │   │   ├── middleware.ts
│       │   │   ├── jwt.ts
│       │   │   └── google.ts
│       │   ├── db/
│       │   │   ├── pool.ts
│       │   │   ├── query.ts
│       │   │   └── migrations/
│       │   ├── middleware/
│       │   │   ├── errorHandler.ts
│       │   │   ├── logger.ts
│       │   │   └── rateLimit.ts
│       │   └── routes/
│       │       ├── system.ts        # /api/system/*
│       │       ├── auth.ts          # /api/auth/*
│       │       ├── ai.ts            # /api/ai/*
│       │       └── apps.ts          # /api/apps/:appId/*
│       └── tests/
│           ├── config-mutation/     # Config stress tests
│           ├── api/
│           └── engine/
│
├── packages/
│   ├── config-schema/              # Shared Zod schema for config
│   │   └── src/index.ts
│   └── types/                      # Shared TypeScript types
│       └── src/index.ts
│
├── docker-compose.yml
├── turbo.json
└── package.json
```

---

## Key Implementation Files

### 1. Component Registry (`registry.ts`)

```typescript
import type { ComponentType } from 'react'
import { DynamicForm } from './DynamicForm'
import { DynamicTable } from './DynamicTable'
import { DynamicChart } from './DynamicChart'
import { StatCard } from './StatCard'
import { InfoCard } from './InfoCard'
import { UnknownComponent } from './UnknownComponent'

type ComponentConfig = {
  component: ComponentType<any>
  requiredProps: string[]
}

const REGISTRY: Record<string, ComponentConfig> = {
  Form:      { component: DynamicForm,   requiredProps: ['fields', 'endpoint'] },
  Table:     { component: DynamicTable,  requiredProps: ['columns', 'endpoint'] },
  Chart:     { component: DynamicChart,  requiredProps: ['type', 'dataKey'] },
  Stat:      { component: StatCard,      requiredProps: ['label', 'value'] },
  Card:      { component: InfoCard,      requiredProps: ['title'] },
}

export function resolveComponent(type: string) {
  return REGISTRY[type] ?? { component: UnknownComponent, requiredProps: [] }
}

// ✅ Extending: add one line here — no core changes needed
export function registerComponent(type: string, config: ComponentConfig) {
  REGISTRY[type] = config
}
```

---

### 2. Config Parser (`parser.ts`)

```typescript
import { z } from 'zod'
import { antigravity } from '../antigravity'

const FieldSchema = z.object({
  name: z.string(),
  type: z.enum(['string', 'number', 'boolean', 'date', 'enum', 'relation']),
  required: z.boolean().default(false),
  default: z.unknown().optional(),
  enum: z.array(z.string()).optional(),
  relation: z.string().optional(),
})

const ConfigSchema = z.object({
  app: z.object({
    id: z.string(),
    name: z.string(),
    version: z.string().default('1.0.0'),
    locale: z.string().default('en'),
    auth: z.object({
      enabled: z.boolean().default(true),
      methods: z.array(z.enum(['email', 'google'])).default(['email']),
      ui: z.record(z.unknown()).optional(),
    }).optional(),
  }),
  database: z.object({
    tables: z.array(z.object({
      name: z.string(),
      fields: z.array(FieldSchema),
    })),
  }).optional(),
  api: z.object({
    endpoints: z.array(z.object({
      path: z.string(),
      method: z.enum(['GET', 'POST', 'PUT', 'DELETE', 'PATCH']),
      table: z.string().optional(),
      action: z.enum(['list', 'get', 'create', 'update', 'delete', 'custom']),
      auth: z.boolean().default(true),
      filters: z.array(z.unknown()).default([]),
      validation: z.record(z.unknown()).optional(),
    })),
  }).optional(),
  ui: z.object({
    pages: z.array(z.unknown()),
    navigation: z.array(z.unknown()).default([]),
    theme: z.record(z.unknown()).optional(),
  }).optional(),
  features: z.array(z.string()).default([]),
  i18n: z.object({
    locales: z.array(z.string()).default(['en']),
    strings: z.record(z.record(z.string())).default({}),
  }).optional(),
})

export type AppConfig = z.infer<typeof ConfigSchema>

export async function parseConfig(raw: unknown): Promise<{
  config?: AppConfig
  errors: string[]
  repaired: boolean
}> {
  const result = ConfigSchema.safeParse(raw)

  if (result.success) {
    return { config: result.data, errors: [], repaired: false }
  }

  // Attempt AI-assisted repair
  const errors = result.error.errors.map(e => `${e.path.join('.')}: ${e.message}`)

  try {
    const repaired = await antigravity.claude.repairConfig(raw, errors)
    const retryResult = ConfigSchema.safeParse(repaired)
    if (retryResult.success) {
      return { config: retryResult.data, errors, repaired: true }
    }
  } catch {
    // AI repair failed, return errors
  }

  return { errors, repaired: false }
}
```

---

### 3. Schema Migrator (`migrator.ts`)

```typescript
import { pool } from '../db/pool'
import type { AppConfig } from './parser'

const PG_TYPE_MAP: Record<string, string> = {
  string:   'TEXT',
  number:   'NUMERIC',
  boolean:  'BOOLEAN',
  date:     'TIMESTAMPTZ',
  enum:     'TEXT',
  relation: 'UUID',
}

export async function migrateSchema(config: AppConfig) {
  const tables = config.database?.tables ?? []

  for (const table of tables) {
    const tableName = `app_${config.app.id}_${table.name}`
    await ensureTable(tableName)

    for (const field of table.fields) {
      await ensureColumn(tableName, field.name, PG_TYPE_MAP[field.type] ?? 'TEXT')
    }
  }
}

async function ensureTable(name: string) {
  await pool.query(`
    CREATE TABLE IF NOT EXISTS "${name}" (
      id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      user_id UUID NOT NULL,
      created_at TIMESTAMPTZ DEFAULT NOW(),
      updated_at TIMESTAMPTZ DEFAULT NOW()
    )
  `)
}

async function ensureColumn(table: string, column: string, type: string) {
  const { rows } = await pool.query(`
    SELECT column_name FROM information_schema.columns
    WHERE table_name = $1 AND column_name = $2
  `, [table, column])

  if (rows.length === 0) {
    // Column doesn't exist — add it (never drop)
    await pool.query(`ALTER TABLE "${table}" ADD COLUMN IF NOT EXISTS "${column}" ${type}`)
  }
}
```

---

### 4. Route Generator (`RouteGenerator.ts`)

```typescript
import { Router } from 'express'
import { authMiddleware } from '../auth/middleware'
import { CRUDEngine } from './CRUDEngine'
import { ValidationEngine } from './ValidationEngine'
import type { AppConfig } from '../config/parser'

export function generateRoutes(config: AppConfig): Router {
  const router = Router()
  const crud = new CRUDEngine(config.app.id)
  const validator = new ValidationEngine(config)

  for (const endpoint of config.api?.endpoints ?? []) {
    const middlewares = []

    if (endpoint.auth) middlewares.push(authMiddleware)
    middlewares.push(validator.forEndpoint(endpoint))

    router[endpoint.method.toLowerCase() as 'get'](
      endpoint.path,
      ...middlewares,
      async (req, res, next) => {
        try {
          const userId = req.user?.id
          const result = await crud.execute(endpoint.action, {
            table: endpoint.table!,
            data: { ...req.body, ...req.query, ...req.params },
            userId,
            filters: endpoint.filters,
          })
          res.json({ data: result, ok: true })
        } catch (err) {
          next(err)
        }
      }
    )
  }

  return router
}
```

---

### 5. Antigravity Layer (`antigravity/claude.ts`)

```typescript
import Anthropic from '@anthropic-ai/sdk'

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY })

export const claude = {
  async repairConfig(brokenConfig: unknown, errors: string[]): Promise<unknown> {
    const response = await client.messages.create({
      model: 'claude-opus-4-6',
      max_tokens: 4096,
      system: `You are a config repair engine. The user provides a broken JSON config and a list of validation errors. 
      Return ONLY the repaired JSON object, no explanation, no markdown fences.`,
      messages: [{
        role: 'user',
        content: `Config: ${JSON.stringify(brokenConfig, null, 2)}\n\nErrors:\n${errors.join('\n')}`
      }]
    })

    const text = response.content[0].type === 'text' ? response.content[0].text : ''
    return JSON.parse(text)
  },

  async inferSchema(partialConfig: unknown): Promise<unknown> {
    const response = await client.messages.create({
      model: 'claude-opus-4-6',
      max_tokens: 4096,
      system: `You are a config completion engine. Fill in missing sections of a ConfigForge JSON config with sensible defaults. 
      Return ONLY the completed JSON object.`,
      messages: [{
        role: 'user',
        content: `Partial config: ${JSON.stringify(partialConfig, null, 2)}`
      }]
    })

    const text = response.content[0].type === 'text' ? response.content[0].text : ''
    return JSON.parse(text)
  },

  async nlQuery(userMessage: string, appContext: unknown): Promise<string> {
    const response = await client.messages.create({
      model: 'claude-opus-4-6',
      max_tokens: 1024,
      system: `You convert natural language queries into SQL WHERE clauses for a PostgreSQL database. 
      Return only the WHERE clause (without the WHERE keyword), or empty string for no filter.`,
      messages: [{
        role: 'user',
        content: `App context: ${JSON.stringify(appContext)}\n\nQuery: ${userMessage}`
      }]
    })

    return response.content[0].type === 'text' ? response.content[0].text : ''
  },

  async mapCsvHeaders(csvHeaders: string[], tableFields: string[]): Promise<Record<string, string>> {
    const response = await client.messages.create({
      model: 'claude-opus-4-6',
      max_tokens: 512,
      system: `Map CSV headers to database field names. Return only a JSON object mapping CSV header → field name. Unmappable headers map to null.`,
      messages: [{
        role: 'user',
        content: `CSV headers: ${JSON.stringify(csvHeaders)}\nTable fields: ${JSON.stringify(tableFields)}`
      }]
    })

    const text = response.content[0].type === 'text' ? response.content[0].text : '{}'
    return JSON.parse(text)
  }
}
```

---

### 6. Antigravity Layer (`antigravity/gemini.ts`)

```typescript
import { GoogleGenerativeAI } from '@google/generative-ai'

const genAI = new GoogleGenerativeAI(process.env.GOOGLE_AI_API_KEY!)
const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash' })

export const gemini = {
  async translateStrings(
    strings: Record<string, string>,
    targetLocale: string
  ): Promise<Record<string, string>> {
    const prompt = `Translate these UI strings to ${targetLocale}. 
    Return ONLY a JSON object with the same keys, translated values.
    Strings: ${JSON.stringify(strings)}`

    const result = await model.generateContent(prompt)
    const text = result.response.text().replace(/```json|```/g, '').trim()
    return JSON.parse(text)
  },

  async suggestComponents(pageIntent: string, availableComponents: string[]): Promise<any[]> {
    const prompt = `Suggest UI components for a page described as: "${pageIntent}".
    Available components: ${availableComponents.join(', ')}.
    Return ONLY a JSON array of component configs matching the ConfigForge schema.`

    const result = await model.generateContent(prompt)
    const text = result.response.text().replace(/```json|```/g, '').trim()
    return JSON.parse(text)
  }
}
```

---

### 7. Dynamic Form (`DynamicForm.tsx`)

```tsx
'use client'
import { useState } from 'react'
import { useTranslation } from '@/hooks/useTranslation'

type Field = {
  name: string
  type: string
  required?: boolean
  label?: string
  enum?: string[]
  placeholder?: string
}

type Props = {
  fields: Field[]
  endpoint: string
  method?: 'POST' | 'PUT'
  onSuccess?: (data: unknown) => void
  title?: string
}

const INPUT_TYPE_MAP: Record<string, string> = {
  string: 'text',
  number: 'number',
  boolean: 'checkbox',
  date: 'datetime-local',
}

export function DynamicForm({ fields, endpoint, method = 'POST', onSuccess, title }: Props) {
  const { t } = useTranslation()
  const [values, setValues] = useState<Record<string, unknown>>({})
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)
  const [fieldErrors, setFieldErrors] = useState<Record<string, string>>({})

  const handleSubmit = async () => {
    setLoading(true)
    setError(null)
    try {
      const res = await fetch(endpoint, {
        method,
        headers: { 'Content-Type': 'application/json' },
        credentials: 'include',
        body: JSON.stringify(values),
      })
      const data = await res.json()
      if (!res.ok) {
        if (data.fieldErrors) setFieldErrors(data.fieldErrors)
        else setError(data.message ?? 'An error occurred')
      } else {
        onSuccess?.(data)
      }
    } catch {
      setError('Network error')
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="dynamic-form">
      {title && <h2>{t(title)}</h2>}
      {error && <div className="error-banner">{error}</div>}

      {fields.map((field) => (
        <div key={field.name} className="field-group">
          <label htmlFor={field.name}>
            {t(field.label ?? field.name)}
            {field.required && <span className="required">*</span>}
          </label>

          {field.type === 'enum' && field.enum ? (
            <select
              id={field.name}
              onChange={e => setValues(v => ({ ...v, [field.name]: e.target.value }))}
            >
              <option value="">{t('select_option')}</option>
              {field.enum.map(opt => <option key={opt} value={opt}>{opt}</option>)}
            </select>
          ) : field.type === 'boolean' ? (
            <input
              type="checkbox"
              id={field.name}
              onChange={e => setValues(v => ({ ...v, [field.name]: e.target.checked }))}
            />
          ) : (
            <input
              type={INPUT_TYPE_MAP[field.type] ?? 'text'}
              id={field.name}
              placeholder={field.placeholder}
              required={field.required}
              onChange={e => setValues(v => ({ ...v, [field.name]: e.target.value }))}
            />
          )}

          {fieldErrors[field.name] && (
            <span className="field-error">{fieldErrors[field.name]}</span>
          )}
        </div>
      ))}

      <button onClick={handleSubmit} disabled={loading}>
        {loading ? t('submitting') : t('submit')}
      </button>
    </div>
  )
}
```

---

## Environment Setup

```bash
# Clone & install
git clone https://github.com/your-org/configforge
cd configforge
npm install

# Environment
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local

# Database
docker-compose up -d postgres
npm run db:migrate

# Development
npm run dev  # Starts both web and api via Turborepo
```

---

## Config Mutation Test Suite

```typescript
// tests/config-mutation/resilience.test.ts
describe('Config Resilience', () => {
  it('handles missing ui section', async () => {
    const config = validConfig()
    delete config.ui
    const res = await loadConfig(config)
    expect(res.status).not.toBe(500)
  })

  it('handles unknown component type', async () => {
    const config = validConfig()
    config.ui.pages[0].components.push({ type: 'MysteryWidget', config: {} })
    const res = await renderPage(config, '/')
    expect(res).toContain('UnknownComponent')
    expect(res).not.toThrow()
  })

  it('handles missing required DB field', async () => {
    const config = validConfig()
    config.database.tables[0].fields.push({ name: 'new_field', type: 'string' })
    await loadConfig(config)
    const schema = await getTableSchema('app_test_users')
    expect(schema.columns).toContain('new_field')
  })

  it('handles entirely empty config', async () => {
    const res = await loadConfig({})
    expect(res.errors.length).toBeGreaterThan(0)
    expect(res.status).toBe(422)  // validation error, not 500
  })
})
```

---

## Deployment Checklist

- [ ] `DATABASE_URL` set and PostgreSQL reachable
- [ ] `JWT_SECRET` minimum 32 chars
- [ ] `ANTHROPIC_API_KEY` valid
- [ ] `GOOGLE_AI_API_KEY` valid
- [ ] `GOOGLE_CLIENT_ID` + `GOOGLE_CLIENT_SECRET` for OAuth
- [ ] SMTP credentials for email notifications
- [ ] `NEXT_PUBLIC_API_URL` pointing to deployed backend
- [ ] CORS configured for production domain
- [ ] Rate limiting enabled on `/api/ai/*` routes
- [ ] Health check endpoint `/api/health` returns 200
