# Architecture

```
┌──────────────────┐         ┌──────────────────┐
│  Next.js Frontend │──API──▶│  Express Backend  │
│  (App Router)     │◀───────│  (TypeScript)     │
└──────────────────┘         └────────┬──────────┘
                                       │
                           ┌───────────▼──────────┐
                           │  PostgreSQL (Prisma)  │
                           └──────────────────────┘
```

External integrations: Kassal API (grocery catalog), Wolt Drive (delivery), Brreg (supplier verification), OpenAI (embeddings + meal planner), Vipps (OAuth), Resend (email).

---

## Backend (`/backend/src/`)

### Routes

| File | Covers |
|---|---|
| `auth.ts` | Buyer register, login, email verification, password reset, addresses, payment methods, Vipps OAuth |
| `suppliers.ts` | Supplier register, login, profile, product upload, image upload, Brreg verification |
| `products.ts` | Catalog search, pagination, embedding similarity, store listing |
| `cart.ts` | Multi-store cart matching, AI meal planner |
| `orders.ts` | Order creation and status management |
| `chat.ts` | Buyer-supplier conversations and messages |
| `admin.ts` | Supplier approval, user management, order overview |

### Key lib modules

| Module | Purpose |
|---|---|
| `aiClient.ts` | OpenAI-compatible HTTP wrapper. Exposes `getEmbedding()` and `completeJson<T>()` |
| `embeddings.ts` | Generates and stores product embeddings; cosine similarity search over `ProductEmbedding.vectorJson` |
| `intentCartPlanner.ts` | LLM meal planner — free-text input returns structured ingredient slots for cart matching |
| `catalogSync.ts` | Paginated Kassal API importer with GTIN deduplication |
| `email.ts` | Resend email service. Set `EMAIL_VERIFICATION_ALLOW_FALLBACK=true` in dev to skip sending |

### Database models

| Model | Description |
|---|---|
| `User` | Buyer accounts |
| `Supplier` | Supplier accounts with store profile |
| `Product` | Supplier-owned orderable products |
| `CatalogProduct` / `CatalogProductPrice` | Kassal grocery data; prices are per `storeCode` |
| `ProductEmbedding` | Embedding vectors stored as JSON, keyed by `(productId, modelName)` |
| `Order` / `OrderItem` | Buyer to supplier orders; only `Product` rows appear in items |
| `Conversation` / `Message` | Buyer-supplier chat |

---

## Frontend (`/frontend/src/`)

### Routing

Pages in `app/` are thin wrappers. All logic, state, and fetch calls live in `features/pages/<area>/`.

### Auth

Two separate auth flows with no shared context:

| Flow | Token key | Dashboard |
|---|---|---|
| Buyer | `localsupply-token` | `/marketplace/dashboard` |
| Supplier | `localsupply-supplier-token` | `/supplier/dashboard` |

### API calls

All fetches use `buildApiUrl(path)` from `src/lib/api.ts`, which prepends `NEXT_PUBLIC_API_BASE_URL`.
