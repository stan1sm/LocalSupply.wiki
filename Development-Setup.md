# Development Setup

## Prerequisites

- Node.js 20+
- A running PostgreSQL instance (Docker recommended for local dev)
- `.env` files in `/backend` and `/delivery-service` (see below)

## Quick start

```bash
# 1. Start Postgres
docker-compose up -d

# 2. Backend
cd backend
npm install
npm run prisma generate
npm run prisma migrate dev -- --name init
npm run dev      # :3001

# 3. Frontend (new terminal)
cd frontend
npm install
npm run dev      # :3000

# 4. Delivery service (new terminal, optional)
cd delivery-service
npm install
npm run dev      # :3002
```

## First-time admin account

The admin account must be bootstrapped via a one-time endpoint. With the backend running:

```bash
curl -X POST http://localhost:3001/api/admin/seed \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"yourpassword"}'
```

This fails if an admin already exists.

## Seeding catalog data

```bash
cd backend
npm run catalog:sync         # pull products from Kassal API (~50k products, takes several minutes)
npm run catalog:seed         # seed a small sample dataset for dev
npm run embeddings:generate  # generate OpenAI embeddings for AI features
```

Run `catalog:sync` first, then `embeddings:generate`. Re-run `embeddings:generate` after each sync to cover new products.

## Running tests

```bash
# backend (275 tests)
cd backend && npm run test

# frontend
cd frontend && npm run test

# single file
cd backend && npx vitest run test/products.test.ts
cd frontend && npx vitest run src/test/pages/auth/LoginPage.test.tsx

# e2e (from repo root)
npm run test:e2e
npm run test:e2e:ui
```

Always run `npm run test` before pushing.

## Migrations

Migrations are **not** run automatically on deploy. Run them manually from your local machine:

```bash
cd backend
npx prisma migrate deploy
```

After changing `prisma/schema.prisma`:

```bash
npx prisma migrate dev --name describe_your_change
npx prisma generate
```

---

## Backend environment variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | yes | PostgreSQL connection string |
| `JWT_SECRET` | yes | Signs buyer JWTs |
| `SUPPLIER_JWT_SECRET` | yes | Signs supplier JWTs |
| `ADMIN_JWT_SECRET` | yes | Signs admin JWTs |
| `AI_API_KEY` | yes | OpenAI (or compatible) API key |
| `AI_BASE_URL` | no | AI provider base URL (default: OpenAI) |
| `AI_LLM_MODEL` | no | Chat model (default: `gpt-4.1-mini`) |
| `AI_EMBEDDING_MODEL` | no | Embedding model (default: `text-embedding-3-small`) |
| `KASSAL_API_KEY` | yes | Kassal grocery API key |
| `CATALOG_SYNC_SECRET` | yes | Header secret for `POST /api/products/sync` |
| `RESEND_API_KEY` | yes (prod) | Resend email API key |
| `EMAIL_FROM` | no | From address for emails |
| `EMAIL_VERIFICATION_ALLOW_FALLBACK` | no | Set `true` in dev to skip sending (token returned in API response) |
| `FRONTEND_BASE_URL` | yes | Used to build links in emails |
| `WOLT_API_KEY` | no | Wolt Drive or delivery service bearer token |
| `WOLT_MERCHANT_ID` | no | Wolt merchant ID |
| `WOLT_DELIVERY_SERVICE_URL` | no | URL of the delivery service (default: `http://localhost:3002`) |
| `WOLT_WEBHOOK_SECRET` | no | HMAC-SHA256 secret for inbound Wolt webhooks |
| `VIPPS_CLIENT_ID` | no | Vipps OAuth client ID |
| `VIPPS_CLIENT_SECRET` | no | Vipps OAuth client secret |
| `VIPPS_REDIRECT_URI` | no | Must be registered in Vipps portal |
| `VIPPS_SUBSCRIPTION_KEY` | no | Vipps API subscription key |
| `CORS_ORIGINS` | no | Comma-separated list of allowed origins |
| `CORS_ALLOW_VERCEL_PREVIEWS` | no | Set `true` to allow all `*.vercel.app` origins |

## Frontend environment variables

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | no | Backend URL (defaults to `http://localhost:3001`) |

## Delivery service environment variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | yes | PostgreSQL connection string |
| `WOLT_API_KEY` | yes | Bearer token required for merchant endpoints |
| `CRON_SECRET` | yes | Bearer token for the cron advance-deliveries endpoint |
| `LOCALSUPPLY_APP_URL` | no | App URL used in tracking page links |
| `ALLOWED_ORIGINS` | no | CORS allowed origins |

---

## Generating docs

```bash
# backend (outputs to /backend/docs)
cd backend && npm run docs

# frontend (outputs to /frontend/docs)
cd frontend && npm run docs
```
