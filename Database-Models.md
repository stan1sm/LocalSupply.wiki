# Database Models

PostgreSQL via Prisma 7. Prisma client is generated to `backend/src/generated/prisma`. Always use `getPrismaClient()` from `src/lib/prisma.ts` — never instantiate `PrismaClient` directly.

Migrations live in `backend/prisma/migrations/`. Run `npx prisma migrate deploy` locally when deploying schema changes.

---

## User

Buyer accounts.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `email` | String | unique |
| `name` | String | |
| `password` | String | bcrypt hash |
| `accountType` | `AccountType` | `INDIVIDUAL` or `BUSINESS` |
| `orgNumber` | String? | For business accounts |
| `emailVerified` | Boolean | Must be `true` to log in |
| `emailVerifyToken` | String? | Single-use verification token |
| `resetToken` | String? | Single-use password reset token |
| `resetTokenExpiry` | DateTime? | |
| `vippsId` | String? | Vipps user ID (OAuth login) |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Relations: `addresses`, `paymentMethods`, `orders`, `conversations`

---

## UserAddress

Multiple saved addresses per buyer.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `userId` | String | FK → User |
| `label` | String | e.g. "Home", "Work" |
| `street` | String | |
| `city` | String | |
| `postalCode` | String | |
| `phone` | String? | |
| `deliveryInstructions` | String? | |
| `isDefault` | Boolean | |
| `createdAt` | DateTime | |

---

## UserPaymentMethod

Multiple saved payment methods per buyer.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `userId` | String | FK → User |
| `type` | String | `vipps` or `invoice` |
| `phone` | String? | For Vipps |
| `isDefault` | Boolean | |
| `createdAt` | DateTime | |

---

## Supplier

Supplier accounts with store profile.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `email` | String | unique |
| `name` | String | Business name |
| `password` | String | bcrypt hash |
| `orgNumber` | String | unique; Brreg-verified |
| `status` | `SupplierStatus` | `UNVERIFIED`, `PENDING`, `VERIFIED`, `REJECTED` |
| `rejectionReason` | String? | Set by admin on rejection |
| `logoUrl` | String? | |
| `heroImageUrl` | String? | Banner image |
| `tagline` | String? | Short marketing line |
| `description` | String? | Full description |
| `storeType` | String? | e.g. "Farm", "Bakery" |
| `badgeText` | String? | e.g. "Organic certified" |
| `brandColor` | String? | Hex color for UI theming |
| `serviceRadiusKm` | Int? | |
| `serviceAreas` | String? | Free-text delivery areas |
| `openingHours` | Json? | Structured hours object |
| `openingHoursNote` | String? | e.g. "Closed public holidays" |
| `websiteUrl` | String? | |
| `instagramUrl` | String? | |
| `facebookUrl` | String? | |
| `preferredContactMethod` | String? | |
| `orderNotesHint` | String? | Hint shown to buyers at checkout |
| `showInMarketplace` | Boolean | Default `true`; set `false` to hide |
| `acceptDirectOrders` | Boolean | Default `true` |
| `minimumOrderAmount` | Decimal? | Minimum order value in NOK |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Relations: `products`, `orders`, `conversations`

---

## Product

Supplier-owned orderable products. These are distinct from catalog products (Kassal data).

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `supplierId` | String | FK → Supplier |
| `name` | String | |
| `description` | String? | |
| `price` | Decimal | |
| `unit` | String? | e.g. "kg", "stk", "liter" |
| `category` | String? | |
| `imageUrl` | String? | |
| `stock` | Int | Default 0 |
| `isActive` | Boolean | Default `true` |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Indexes on `isActive`, `createdAt`.

---

## CatalogProduct

Products synced from the Kassal grocery API. One row per unique product (deduplicated by GTIN when available, otherwise by name+brand+unit+category composite key).

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `catalogKey` | String | unique; `gtin:<val>` or `fallback:<composite>` |
| `externalId` | String? | Kassal product ID |
| `gtin` | String? | EAN barcode |
| `name` | String | |
| `brand` | String? | |
| `category` | String? | Deepest Kassal category name |
| `unit` | String? | e.g. "500 g", "1 l" |
| `imageUrl` | String? | |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Indexes on `externalId`, `gtin`, `name`, `brand`, `category`.

---

## CatalogProductPrice

Per-store pricing for a `CatalogProduct`. One row per `(catalogProductId, storeCode)`.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `catalogProductId` | String | FK → CatalogProduct (cascade delete) |
| `externalId` | String | Kassal listing ID for this store |
| `storeCode` | String | e.g. `MENY_NO`, `KIWI_NO`, `COOP_NO` |
| `storeName` | String | Display name |
| `currentPrice` | Decimal? | |
| `currentUnitPrice` | Decimal? | Per-unit price |
| `currentUnitPriceUnit` | String? | |
| `productUrl` | String? | Link to product on store website |
| `lastCheckedAt` | DateTime? | Last Kassal sync time |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Unique constraint on `(catalogProductId, storeCode)`. Indexes on `externalId`, `storeCode`, `(storeCode, currentPrice)`, `storeName`, `currentPrice`.

---

## ProductEmbedding

OpenAI embedding vectors for catalog products. Used by cart matching and substitution logic.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `productId` | String | FK → CatalogProduct |
| `modelName` | String | e.g. `text-embedding-3-small` |
| `vectorJson` | Json | Float array (1536 dimensions) |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Unique constraint on `(productId, modelName)`.

---

## Order

Buyer order. An order belongs to one supplier (or the virtual "Marketplace Store" supplier for catalog purchases).

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `buyerId` | String | FK → User |
| `supplierId` | String | FK → Supplier |
| `status` | `OrderStatus` | See lifecycle below |
| `totalPrice` | Decimal | Server-validated at creation |
| `deliveryAddressId` | String? | FK → UserAddress |
| `paymentMethod` | String? | `vipps` or `invoice` |
| `woltTrackingUrl` | String? | Live Wolt/delivery tracking URL |
| `notes` | String? | Buyer notes |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | |

Indexes on `status`, `createdAt`.

Status enum: `PENDING`, `CONFIRMED`, `IN_TRANSIT`, `DELIVERED`, `CANCELLED`

---

## OrderItem

Line items for an order. Each item references a `Product` record.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `orderId` | String | FK → Order (cascade delete) |
| `productId` | String | FK → Product |
| `quantity` | Int | |
| `unitPrice` | Decimal | Snapshot of price at order time |
| `totalPrice` | Decimal | `quantity × unitPrice` |

---

## Conversation

One conversation per buyer–supplier pair (unique constraint on `[buyerId, supplierId]`).

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `buyerId` | String | FK → User |
| `supplierId` | String | FK → Supplier |
| `createdAt` | DateTime | |
| `updatedAt` | DateTime | Updated on every new message (used for inbox sorting) |

---

## Message

Individual chat messages within a conversation.

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `conversationId` | String | FK → Conversation |
| `senderType` | String | `buyer` or `supplier` |
| `senderId` | String | ID of the sending user/supplier |
| `content` | String | Max 4000 chars (silently truncated on write) |
| `createdAt` | DateTime | |

---

## Admin

Admin accounts. Created only via `POST /api/admin/seed` (bootstrap endpoint).

| Field | Type | Notes |
|---|---|---|
| `id` | String (cuid) | PK |
| `email` | String | unique |
| `password` | String | bcrypt hash |
| `createdAt` | DateTime | |

---

## Enums

```prisma
enum AccountType {
  INDIVIDUAL
  BUSINESS
}

enum SupplierStatus {
  UNVERIFIED
  PENDING
  VERIFIED
  REJECTED
}

enum OrderStatus {
  PENDING
  CONFIRMED
  IN_TRANSIT
  DELIVERED
  CANCELLED
}
```
