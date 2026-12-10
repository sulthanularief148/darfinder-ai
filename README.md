# DarFinder AI

**Live:** [darfinder-ai.vercel.app](https://darfinder-ai.vercel.app)

> AI-powered property assistant for the Dubai real estate market

A full-stack portfolio project demonstrating **natural language search**, **AI content generation**, **hybrid vector ranking**, and a **luxury dark-first UI** — built with Next.js, Supabase, Google Gemini, and pgvector.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_pgvector-3FCF8E?logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-33_tests-6E9F18?logo=vitest&logoColor=white)

## Table of contents

- [Architecture](#architecture)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Security Design](#security-design)
- [Local Setup](#local-setup)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Deploy](#deploy)

## Architecture

```mermaid
graph TB
    subgraph Client
        A[Next.js App Router] --> B[Tailwind + Framer Motion]
        A --> C[Leaflet Maps]
    end

    subgraph Server
        A --> D[API Routes]
        D --> E[Zod Validation]
        E --> F{AI Provider}
        F --> G[Google Gemini]
        E --> H[Supabase Client]
    end

    subgraph Database
        H --> I[(PostgreSQL)]
        I --> J[pgvector]
        I --> K[RLS Policies]
    end

    style F fill:#D4A574,color:#000
    style J fill:#06B6D4,color:#000
```

## Key Features

### Public Users
- **Natural language search** — "2BR near metro in JVC under 90k" parsed by Gemini into structured filters
- **Hybrid ranking** — traditional filters + pgvector semantic similarity re-ranking
- **Property comparison** — side-by-side table with AI-generated pros/cons summary
- **Enquiry system** — contact agents directly from property pages
- **Map view** — Leaflet/OSM with price markers across 10 Dubai areas
- **Bilingual** — English + Arabic descriptions with RTL support

### Agents (Authenticated)
- **AI listing writer** — generates title, EN/AR descriptions, and highlights from property details
- **Lead management** — pipeline tracking (new → contacted → viewing → closed)
- **AI follow-up drafts** — WhatsApp-style messages generated from lead context
- **Dashboard** — animated stats, lead pipeline, search analytics, zero-result opportunities

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS v4, Framer Motion |
| Components | shadcn/ui (base-nova style) |
| Database | Supabase (PostgreSQL + pgvector + Auth + RLS) |
| AI | Google Gemini (text + embeddings) |
| Validation | Zod (inputs + AI outputs) |
| Maps | Leaflet + OpenStreetMap |
| Testing | Vitest (33 tests) |

## Security Design

### AI Never Writes SQL

The AI returns a **JSON filter object only**. The server validates it with Zod, then builds database queries using Supabase's query builder (`.eq()`, `.gte()`, `.in()`, etc.). No raw SQL from AI ever reaches the database.

```
User query → Gemini (JSON output) → Zod validation → Query builder → Supabase
```

If Gemini returns invalid JSON:
1. Retry once with the Zod error appended to the prompt
2. Fall back to keyword search (text match on title + description + area)

### Row Level Security

- Public users can **read** only `status = 'active'` properties
- Agents can **edit** only their own properties
- Agents can **see** only their own leads
- Service client (server-side) bypasses RLS for cross-cutting operations (enquiry → lead creation)

### Rate Limiting

- In-memory sliding window: **30 searches per IP per hour**
- IP hashed with SHA-256 (no personal data stored)
- Search logs capture filters only, never personal data

## Local Setup

### Prerequisites

- Node.js 18+
- Supabase project (free tier works)
- Google AI Studio API key (Gemini)

### 1. Clone and install

```bash
git clone https://github.com/sulthanularief148/darfinder-ai.git
cd darfinder-ai
npm install
```

### 2. Environment variables

```bash
cp .env.example .env.local
```

Fill in the values (all names below are read by the code; never commit real keys):

| Variable | Required | Where to get it / purpose |
|----------|----------|---------------------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase → Project Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase → Project Settings → API (public anon key) |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase → Project Settings → API. Server-only; used for enquiry → lead creation and seeding |
| `GEMINI_API_KEY` | Yes | [Google AI Studio](https://aistudio.google.com/apikey) |
| `GEMINI_MODEL` | No | Text model, defaults to `gemini-2.0-flash` in `.env.example` |
| `GEMINI_EMBEDDING_MODEL` | No | Embedding model, defaults to `gemini-embedding-001` in `.env.example` |
| `RATE_LIMIT_SALT` | Recommended | Any random string (`openssl rand -hex 32`), used as the salt when hashing IPs |
| `DEMO_AGENT_EMAIL` / `DEMO_AGENT_PASSWORD` | No | Demo agent account created by `npm run seed` |
| `NEXT_PUBLIC_DEMO_AGENT_EMAIL` / `NEXT_PUBLIC_DEMO_AGENT_PASSWORD` | No | Lets the login page offer a one-click demo sign-in |

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
GEMINI_API_KEY=your-gemini-api-key
RATE_LIMIT_SALT=change-me-to-a-random-string
```

### 3. Run migrations

Apply all SQL migrations in order from `supabase/migrations/` in your Supabase SQL editor.

### 4. Seed data

```bash
npm run seed
```

Creates 80 fictional properties across 10 Dubai areas + a demo agent account.

### 5. Generate embeddings

```bash
npm run embeddings
```

Generates 768-dimension vectors for all properties using Gemini's embedding model.

### 6. Start dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Agent pages live under `/agent` and require sign-in (`/auth/login`).

## Available Scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run seed` | Seed 80 fictional properties and the demo agent (`tsx scripts/seed.ts`) |
| `npm run embeddings` | Generate pgvector embeddings for all properties (`tsx scripts/generate-embeddings.ts`) |
| `npm test` | Run the Vitest suite in watch mode |

## Project Structure

```
src/
├── app/                    # Next.js App Router pages + API routes
│   ├── api/
│   │   ├── search/         # AI-powered search endpoint
│   │   ├── compare/        # AI property comparison
│   │   ├── properties/     # CRUD with Zod validation
│   │   ├── enquiry/        # Public enquiry → lead creation
│   │   ├── leads/          # Agent lead management (RLS)
│   │   ├── ai/             # AI listing writer + follow-up
│   │   └── agent/          # Dashboard aggregation
│   ├── properties/         # Public browsing pages
│   ├── compare/            # Side-by-side comparison
│   ├── agent/              # Authenticated agent pages
│   └── auth/               # Login + callback
├── components/
│   ├── ui/                 # shadcn primitives
│   ├── layout/             # Header, Footer, MobileNav
│   ├── search/             # SearchBar, FilterChips, Results
│   ├── property/           # Card, Gallery, Details, Map, Enquiry
│   ├── compare/            # Selector, Table
│   ├── agent/              # ListingForm, AIWriter, Leads, Dashboard
│   └── map/                # Leaflet multi-property map
├── lib/
│   ├── ai/                 # Provider interface, Gemini, prompts, schemas
│   ├── supabase/           # Client, server, middleware, types
│   ├── validators/         # Zod schemas for all inputs
│   ├── queries/            # Query builders
│   ├── rate-limit.ts       # Sliding window rate limiter
│   └── utils.ts            # Format helpers
├── hooks/                  # React hooks (property compare selection)
├── types/                  # Shared TypeScript types
└── __tests__/              # Vitest test suite
```

## Testing

```bash
npx vitest run
```

**33 tests** across 5 files:
- AI filter parser schema validation (8 tests)
- Query builder filter → Supabase mapping (5 tests)
- Rate limiter sliding window behavior (4 tests)
- Property creation validator (10 tests)
- Enquiry form validator (6 tests)

## Build Phases

| Phase | Description | Commit |
|-------|-------------|--------|
| 1 | Foundation — scaffold, DB, auth, seed, luxury theme | ✅ |
| 2 | Property browsing — list, detail, map, filters | ✅ |
| 3 | AI search — Gemini + pgvector hybrid ranking | ✅ |
| 4 | Compare, enquiry, leads management | ✅ |
| 5 | AI listing writer with multi-step form | ✅ |
| 6 | Dashboard, search analytics, expanded tests | ✅ |
| 7 | Documentation + deploy config | ✅ |

## Deploy

Optimized for **Vercel**:

```bash
vercel deploy
```

Set the environment variables above in the Vercel project settings. Apply the Supabase migrations and run the seed and embeddings scripts against your production database before the first deploy.

## Further reading

`LEARNING.md` walks through the codebase file by file and covers the main design decisions in question-and-answer form.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
