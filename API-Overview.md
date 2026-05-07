# API Overview

All routes are mounted under `/api`. The backend runs on port 3001 locally and is deployed to Vercel.

Authentication uses `Authorization: Bearer <token>`. Buyer token from `/api/auth/login`, supplier token from `/api/suppliers/login`, admin token from `/api/admin/login`.

---

## Health

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/` | — | Returns `{ status: "ok" }` |

---

## Auth (`/api/auth`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | — | Register buyer. Body: `{ email, password, name, accountType }` |
| POST | `/login` | — | Login. Returns `{ token, user }` |
| GET | `/verify-email?token=` | — | Verify email address |
| POST | `/resend-verification` | — | Resend verification email |
| POST | `/forgot-password` | — | Send password reset email |
| POST | `/reset-password` | — | Reset password with token |
| GET | `/me` | buyer | Get current buyer profile |
| PATCH | `/profile` | buyer | Update name, phone, address |
| PATCH | `/password` | buyer | Change password |
| DELETE | `/account` | buyer | Delete buyer account |
| GET | `/vipps` | — | Redirect to Vipps OAuth login |
| GET | `/vipps/callback` | — | OAuth callback — exchanges code for Vipps user info, creates/logs in buyer |
| GET | `/addresses` | buyer | List saved addresses |
| POST | `/addresses` | buyer | Add address |
| PATCH | `/addresses/:id` | buyer | Update address |
| DELETE | `/addresses/:id` | buyer | Delete address |
| GET | `/payment-methods` | buyer | List saved payment methods |
| POST | `/payment-methods` | buyer | Add payment method |
| PATCH | `/payment-methods/:id` | buyer | Update payment method |
| DELETE | `/payment-methods/:id` | buyer | Delete payment method |

---

## Suppliers (`/api/suppliers`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | — | Register supplier. Triggers Brreg verification. |
| POST | `/login` | — | Supplier login. Returns `{ token, supplier }` |
| GET | `/verify/:orgnr` | — | Check org number against Brreg |
| GET | `/` | — | List verified suppliers (public marketplace) |
| GET | `/:id` | — | Get supplier public profile |
| GET | `/:id/products` | — | Get supplier's active products |
| PUT | `/:id/profile` | supplier | Update store profile (all fields — see [[Supplier Guide]]) |
| POST | `/:id/logo` | supplier | Upload supplier logo (`multipart/form-data`) |
| POST | `/:id/banner` | supplier | Upload supplier hero/banner image |
| POST | `/:id/products` | supplier | Create product |
| PATCH | `/:id/products/:productId` | supplier | Update product |
| DELETE | `/:id/products/:productId` | supplier | Delete product |
| POST | `/:id/products/:productId/image` | supplier | Upload product image |
| DELETE | `/account` | supplier | Delete supplier account |

---

## Products (`/api/products`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/` | — | Paginated catalog search. Query params: `q`, `category`, `store`, `sort`, `page`, `pageSize` |
| GET | `/stores` | — | List all store codes and names in the catalog |
| GET | `/:id/substitutions` | — | Up to 5 embedding-based cheaper alternatives for a `CatalogProductPrice.id` |
| POST | `/sync` | header secret | Trigger Kassal catalog sync. Requires `x-catalog-sync-secret` header. |

### Product search notes

- `category=local-suppliers` is a special value that returns supplier-owned products only (not Kassal catalog)
- Sort options: `price-asc`, `price-desc`, `name-asc`, `name-desc`
- Products with placeholder/broken images are filtered from all results
- Relevance scoring for text search: exact word boundary match (+50), prefix (+30), substring (+5), brand match (+15), category match (+10), has image (+20), has price (+10)

---

## Cart (`/api/cart`)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/match` | Match `[{ priceId, quantity }]` against all stores. Returns ranked store list with substitutions. |
| POST | `/intent` | AI meal planner. Body: `{ text, language }`. Returns cart items + store recommendation. |

---

## Delivery (`/api/delivery`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/store-locator?lat=X&lon=Y&radius=15000` | — | Find nearest branch of each grocery chain. Returns distance, fee estimate, and ETA per chain. |

---

## Wolt (`/api/wolt`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/estimate` | — | Get delivery fee and ETA from Wolt Drive (or delivery service) |
| POST | `/webhook` | HMAC-SHA256 | Inbound delivery status update from Wolt. Verified via `WOLT_WEBHOOK_SECRET`. Raw body required for signature check. |

---

## Orders (`/api/orders`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/` | buyer | Create order. Items can reference `productId` (supplier product) or `catalogProductId + storeCode` (catalog item). |
| GET | `/buyer/:buyerId` | buyer | Get buyer's order history |
| GET | `/supplier/:supplierId` | supplier | Get orders for a supplier |
| PATCH | `/:id/status` | supplier | Advance order status |

### Order status lifecycle

```
PENDING → CONFIRMED → IN_TRANSIT → DELIVERED
                    ↘ CANCELLED
```

### Catalog orders

When `catalogProductId + storeCode` is provided in an order item (marketplace purchase), a thin `Product` record is automatically upserted for the matching supplier. If no `supplierId` is provided, a virtual "Marketplace Store" supplier is upserted and assigned.

---

## Chat (`/api/chat`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/conversations` | buyer/supplier | Create or retrieve a conversation between a buyer and supplier |
| GET | `/conversations` | buyer/supplier | List conversations for the authenticated user |
| GET | `/conversations/:id` | buyer/supplier | Get conversation details |
| POST | `/conversations/:id/messages` | buyer/supplier | Send a message (max 4000 chars, silently truncated) |
| GET | `/conversations/:id/messages?after=<ISO8601>` | buyer/supplier | Get messages. Optional `after` param for long-polling — returns only messages newer than the timestamp. |

One `Conversation` per buyer–supplier pair (enforced by unique constraint). Sending a message updates `conversation.updatedAt` for inbox sorting.

---

## Admin (`/api/admin`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/seed` | — | Bootstrap first admin account. Fails if any admin exists. Body: `{ email, password }` |
| POST | `/login` | — | Admin login. Returns `{ token }` |
| GET | `/suppliers` | admin | List all suppliers with verification status |
| PATCH | `/suppliers/:id` | admin | Update supplier status (`PENDING` → `VERIFIED` / `REJECTED`). Sends email notification. |
| DELETE | `/suppliers/:id` | admin | Delete supplier account |
| GET | `/users` | admin | List all buyers with order count |
| DELETE | `/users/:id` | admin | Delete buyer account |
| GET | `/orders` | admin | List all orders across all suppliers |

---

## Addresses (`/api/addresses`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/sok?sok=<query>&limit=5` | — | Proxy to GeoNorge/Kartverket address autocomplete API. Avoids browser CORS issues. Always uses `sokemodus=AND`. |

---

## Delivery Service

The delivery service exposes its own API. The backend communicates with it via `WOLT_DELIVERY_SERVICE_URL`.

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/merchants/:merchantId/delivery-fee` | Bearer `WOLT_API_KEY` | Estimate delivery fee and ETA |
| POST | `/merchants/:merchantId/delivery-order` | Bearer `WOLT_API_KEY` | Create delivery and start simulation |
| GET | `/track/:deliveryId` | — | Public tracking page (HTML or JSON via `Accept` header) |
| GET | `/api/cron/advance-deliveries` | Bearer `CRON_SECRET` | Advance delivery simulation. Called every minute by cron-job.org. |
