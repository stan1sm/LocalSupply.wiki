# Development Setup

## Prerequisites

- Node.js 18+
- Docker (for PostgreSQL)
- A `.env` file in `/backend` (see below)

## Quick start

```bash
# 1. Start Postgres
docker-compose up -d

# 2. Backend
cd backend
npm install
npm run prisma generate
npm run prisma migrate dev -- --name init
npm run dev

# 3. Frontend (new terminal)
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:3000`, backend on `http://localhost:3001`.

## Backend environment variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (port 5433 locally) |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `AI_API_KEY` / `OPENAI_API_KEY` | Required for embeddings and meal planner |
| `AI_BASE_URL` | AI provider base URL (default: OpenAI) |
| `AI_LLM_MODEL` | Chat model (default: `gpt-4.1-mini`) |
| `AI_EMBEDDING_MODEL` | Embedding model (default: `text-embedding-3-small`) |
| `KASSAL_API_KEY` | Kassal grocery API key |
| `RESEND_API_KEY` | Resend email API key |
| `EMAIL_VERIFICATION_ALLOW_FALLBACK` | Set `true` in dev to skip sending (token returned in API response) |
| `WOLT_API_KEY` | Wolt Drive bearer token |
| `WOLT_MERCHANT_ID` | Wolt merchant ID |
| `FRONTEND_BASE_URL` | Used in email links |

## Frontend environment variables

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Backend URL (defaults to `http://localhost:3001` in dev) |

## Seeding data

```bash
cd backend
npm run catalog:sync         # pull products from Kassal API
npm run catalog:seed         # seed dev data
npm run embeddings:generate  # generate embeddings for catalog products
```

## Running tests

```bash
# backend
cd backend && npm run test

# frontend
cd frontend && npm run test

# single file
npx vitest run src/path/to/file.test.ts
```

## Generating docs

```bash
# backend (outputs to /backend/docs)
cd backend && npm run docs

# frontend (outputs to /frontend/docs)
cd frontend && npm run docs
```
