# Architecture

## Overview

```
┌─────────────────┐         ┌──────────────────┐
│  Next.js Frontend│ ──API──▶│  Express Backend  │
│  (App Router)    │◀────────│  (TypeScript)     │
└─────────────────┘         └────────┬─────────┘
                                      │
                          ┌───────────▼──────────┐
                          │   PostgreSQL (Prisma) │
                          └──────────────────────┘
```

External integrations: **Kassal API** (grocery catalog), **Wolt Drive** (delivery), **Brreg** (supplier verification), **OpenAI** (embeddings + meal planner), **Vipps** (OAuth).

---

## Backend (`/backend/src/`)

### Routes

| Route file | Covers |
|---|---|
| `auth.ts` | Register, login, email verification, Vipps OAuth |
| `products.ts` | Catalog search, pagination, embedding similarity, store categorization |
| `cart.ts` | Multi-store cart matching + LLM meal planner |
| `orders.ts` | Order creation and status management |
| `suppliers.ts` | Supplier CRUD, product upload, profile management |
| `addresses.ts` | Address utilities |

### Key library modules

| Module | Purpose |
|---|---|
| `aiClient.ts` | Thin OpenAI-compatible HTTP wrapper. Exposes `getEmbedding()` and `completeJson<T>()`. Works with any compatible endpoint. |
| `embeddings.ts` | Generates and stores product embeddings; cosine similarity search over `ProductEmbedding.vectorJson` (JSON column, not a vector DB) |
| `intentCartPlanner.ts` | LLM free-text meal planner — returns structured JSON ingredient slots for cart matching |
| `catalogSync.ts` | Paginated Kassal API importer with GTIN deduplication |
| `email.ts` | Nodemailer. Set `EMAIL_VERIFICATION_ALLOW_FALLBACK=true` in dev to skip real SMTP |

### Database models (Prisma)

| Model | Description |
|---|---|
| `User` | Buyer accounts (email/password + optional Vipps OAuth via `vippsSub`) |
| `Supplier` | Seller accounts with store profile fields |
| `Product` | Supplier-owned products (orderable) |
| `CatalogProduct` + `CatalogProductPrice` | Kassal grocery data; prices are per `storeCode` |
| `ProductEmbedding` | Embedding vectors stored as `Json`, keyed by `(productId, modelName)` |
| `Order` / `OrderItem` | Link a `User` buyer to a `Supplier`; only `Product` (not `CatalogProduct`) appears in order items |

---

## Frontend (`/frontend/src/`)

### Routing pattern

Pages in `app/` are thin wrappers. All logic, state, and fetch calls live in `features/pages/<area>/`.

### Auth

Two completely separate auth flows — no shared context or provider:

| Flow | Token key | Dashboard route |
|---|---|---|
| Buyer | `token` in localStorage | `/marketplace/dashboard` |
| Supplier | `supplierToken` in localStorage | `/supplier/dashboard` |

### API calls

All fetches use `buildApiUrl(path)` from `src/lib/api.ts`, which prepends `NEXT_PUBLIC_API_BASE_URL`.

---

## Delivery — Wolt Drive

Orders use Wolt Drive for delivery pricing and tracking. The backend creates delivery quotes and orders via the Wolt Drive API. Webhook callbacks update order status in real time.

## Supplier verification — Brreg

New suppliers are verified against the Brønnøysund Register Centre (Brreg) by org number. An admin dashboard handles approval/rejection.
