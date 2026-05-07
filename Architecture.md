# Architecture

```
┌──────────────────┐         ┌──────────────────┐         ┌──────────────────────┐
│  Next.js Frontend │──API──▶│  Express Backend  │──────▶  │  Delivery Service    │
│  (App Router)     │◀───────│  (TypeScript/ESM) │         │  (Express/ESM)       │
└──────────────────┘         └────────┬──────────┘         └──────────────────────┘
                                       │
                           ┌───────────▼──────────┐
                           │  PostgreSQL (Neon)    │
                           │  Prisma 7 ORM         │
                           └──────────────────────┘
```

External integrations: Kassal API (grocery catalog), Wolt Drive (delivery fallback), Brreg (supplier verification), OpenAI (embeddings + meal planner), Vipps (OAuth login), Resend (transactional email), OpenStreetMap Overpass (store locator), GeoNorge/Kartverket (address autocomplete).

---

## Backend (`/backend/src/`)

### Entry points

| File | Purpose |
|---|---|
| `src/app.ts` | Wires all routers, configures CORS, rate limiting, body parsers. Mount order matters: raw body parser for `/api/wolt/webhook` must come before `express.json()`. |
| `src/index.ts` | Starts the HTTP server on `PORT` (default 3001). Also fires a 24-hour `setInterval` for catalog sync — **this timer only runs in a persistent process; it does not fire on Vercel serverless**. |

### Routes

| File | Prefix | Covers |
|---|---|---|
| `auth.ts` | `/api/auth` | Buyer register/login/verify, password reset, profile, addresses, payment methods, Vipps OAuth |
| `suppliers.ts` | `/api/suppliers` | Supplier register/login, profile update, product/image upload, Brreg verify |
| `products.ts` | `/api/products` | Catalog search, store listing, embedding substitutions, catalog sync trigger |
| `cart.ts` | `/api/cart` | Multi-store cart matching, AI meal planner |
| `orders.ts` | `/api/orders` | Order creation and status lifecycle |
| `chat.ts` | `/api/chat` | Buyer-supplier conversations and messages |
| `admin.ts` | `/api/admin` | Supplier approval, user management, orders overview, bootstrap seed |
| `delivery.ts` | `/api/delivery` | Store locator (Overpass API) |
| `wolt.ts` | `/api/wolt` | Wolt Drive delivery estimate + inbound status webhooks |
| `addresses.ts` | `/api/addresses` | GeoNorge address autocomplete proxy |

### Middleware

| File | Applied to |
|---|---|
| `middleware/requireBuyerAuth.ts` | Routes that require a logged-in buyer. Reads `Authorization: Bearer <token>`, verifies with `JWT_SECRET`. |
| `middleware/requireSupplierAuth.ts` | Routes that require a logged-in supplier. Verifies with `SUPPLIER_JWT_SECRET`. |
| `middleware/requireAdminAuth.ts` | Admin routes. Verifies with `ADMIN_JWT_SECRET`. |

### Rate limiting (`src/app.ts`)

| Scope | Limit |
|---|---|
| Auth endpoints | 20 requests / 15 min |
| Product search | 120 requests / 15 min |
| Orders | 30 requests / 15 min |
| Supplier image uploads | 40 requests / 15 min |

### Key lib modules

| Module | Purpose |
|---|---|
| `aiClient.ts` | OpenAI-compatible HTTP wrapper. Reads `AI_API_KEY` / `AI_BASE_URL` / `AI_LLM_MODEL` / `AI_EMBEDDING_MODEL`. Exposes `getEmbedding()` and `completeJson<T>()`. |
| `embeddings.ts` | Generates and stores product embeddings; cosine similarity search over `ProductEmbedding.vectorJson`. |
| `intentCartPlanner.ts` | LLM meal planner — free-text → structured ingredient slots → store selection. |
| `catalogSync.ts` | Paginated Kassal API importer with GTIN deduplication. Batch writes: 3–4 DB queries per page instead of 2× per product. |
| `storeLocator.ts` | Queries OpenStreetMap Overpass API for nearest branch of each Norwegian grocery chain. Uses `nwr` + `out center` for polygon stores. |
| `woltDrive.ts` | Wolt Drive API client (delivery estimates, order creation, status parsing). Largely superseded by the delivery service but still wired for fallback. |
| `email.ts` | Resend SDK wrapper. Falls back to logging the verification URL if `EMAIL_VERIFICATION_ALLOW_FALLBACK=true`. |
| `vippsLogin.ts` | Vipps OAuth2 flow: `buildAuthorizationUrl()`, `exchangeCode()`, `getUserInfo()`. |
| `verification.ts` | Email verification and password-reset token generation and validation. |
| `jwt.ts` | Signs and verifies JWTs for all three role types (buyer / supplier / admin). |
| `validation.ts` | Request payload validation helpers shared across routes. |
| `password.ts` | bcrypt password hashing and comparison. |
| `prisma.ts` | Prisma client singleton — always import via `getPrismaClient()`, never instantiate directly. |
| `uploadProductImage.ts` | Multer middleware for supplier product image uploads. |
| `uploadSupplierImage.ts` | Multer middleware for supplier logo and hero/banner image uploads. |

### CORS

Configured in `src/app.ts`. Allowed origins are:
- Explicit list via `CORS_ORIGINS` env var (comma-separated URLs)
- All `*.vercel.app` preview deployments when `CORS_ALLOW_VERCEL_PREVIEWS=true`
- Non-browser clients (curl, server-to-server) are always allowed

---

## Frontend (`/frontend/src/`)

### Routing

Pages under `app/` are thin wrappers that import from `features/pages/<area>/`. All logic, state, and fetch calls live in `features/`.

### Pages

| Route | Feature page | Description |
|---|---|---|
| `/` | `home/HomePage` | Marketing homepage, auth-aware nav |
| `/marketplace/dashboard` | `marketplace/MarketplaceDashboardPage` | Product grid, search, filters |
| `/cart` | `cart/MyCartPage` | Cart with multi-store match and substitutions |
| `/checkout` | `checkout/CheckoutPage` | Address, store map, payment, AI recommendation |
| `/orders` | `orders/OrdersPage` | Buyer order history with reorder |
| `/settings` | `settings/SettingsPage` | Profile, addresses, payment methods, password |
| `/chat` | `chat/ChatPage` | Buyer chat inbox and conversation view |
| `/suppliers` | `suppliers/SuppliersPage` | Public supplier directory |
| `/supplier/dashboard` | `supplier/SupplierDashboardPage` | Order management |
| `/supplier/marketplace` | `supplier/SupplierMarketplacePage` | Product management |
| `/supplier/settings` | `supplier/SupplierSettingsPage` | Store profile, images, hours |
| `/admin` | `admin/AdminPage` | Supplier verification, user management |
| `/login`, `/register` | auth pages | Buyer auth |
| `/supplier/login`, `/supplier/register` | auth pages | Supplier auth |

### Key components

| Component | Purpose |
|---|---|
| `DeliveryMap.tsx` | Leaflet map (lazy-loaded) showing store branches and route lines. Props: `dropoffLat`, `dropoffLon`, `stores: StoreMarker[]`. |
| `BuyerSidebar.tsx` | Navigation sidebar for authenticated buyers. |
| `SupplierSidebar.tsx` | Navigation sidebar for authenticated suppliers. |
| `Toast.tsx` + `useToast.ts` | Toast notification system used across buyer and supplier flows. |

### Auth state

| Role | Token localStorage key | Profile key |
|---|---|---|
| Buyer | `localsupply-token` | `localsupply-user` |
| Supplier | `localsupply-supplier-token` | `localsupply-supplier` |

Unauthenticated users are redirected to `/login?redirect=<path>`.

### Frontend lib

| Module | Purpose |
|---|---|
| `api.ts` — `buildApiUrl(path)` | Prepends `NEXT_PUBLIC_API_BASE_URL` (defaults to `http://localhost:3001`). All API calls use this. |
| `geonorgeAdresser.ts` | Norwegian address autocomplete via Kartverket. Proxies through `/api/addresses/sok` when `API_BASE_URL` is set, to avoid CORS. |

---

## Delivery service (`/delivery-service/src/`)

Drop-in replacement for Wolt Drive. The backend points to it via `WOLT_DELIVERY_SERVICE_URL`.

### Routes

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/` | — | Health check |
| GET | `/merchants/:merchantId/delivery-fee` | Bearer `WOLT_API_KEY` | Distance-based fee estimate |
| POST | `/merchants/:merchantId/delivery-order` | Bearer `WOLT_API_KEY` | Create delivery record and start simulation |
| GET | `/track/:deliveryId` | — | Public tracking page (HTML or JSON) |
| GET | `/api/cron/advance-deliveries` | Bearer `CRON_SECRET` | Advance delivery simulation lifecycle |

See [[Checkout and Delivery]] for simulation lifecycle details.

---

## CI/CD

See [[CI CD]] for the full pipeline documentation.
