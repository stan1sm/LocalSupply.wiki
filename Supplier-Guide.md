# Supplier Guide

## Getting started

1. Register at `/supplier/register` — you'll need your Norwegian org number for Brreg verification
2. Your account goes to admin review (`PENDING` status)
3. Once approved (`VERIFIED`), log in at `/supplier/login`

Token is stored in `localStorage` under `localsupply-supplier-token`. Supplier profile is stored under `localsupply-supplier`.

---

## Dashboard

From the dashboard you can:
- View and manage incoming orders
- Update order status (PENDING → CONFIRMED → IN_TRANSIT → DELIVERED)
- Manage your product catalog
- Edit your store profile and branding

---

## Store profile

Update via `PUT /api/suppliers/:id/profile`. All fields are optional except `businessName`.

| Field | Description |
|---|---|
| `businessName` | Business display name |
| `contactName` | Contact person name |
| `tagline` | Short marketing line shown on your storefront |
| `description` | Full store description |
| `storeType` | e.g. "Farm", "Bakery", "Fishmonger" |
| `badgeText` | e.g. "Organic certified", "Local producer" |
| `brandColor` | Hex color for UI theming (e.g. `#2f9f4f`) |
| `serviceRadiusKm` | Delivery radius in km |
| `serviceAreas` | Free-text description of delivery areas |
| `openingHours` | Structured JSON hours object |
| `openingHoursNote` | e.g. "Closed public holidays" |
| `websiteUrl` | Store website |
| `instagramUrl` | Instagram profile URL |
| `facebookUrl` | Facebook page URL |
| `preferredContactMethod` | How buyers should reach you |
| `orderNotesHint` | Hint shown to buyers at checkout (e.g. "Please specify delivery window") |
| `showInMarketplace` | `true` to appear in the public marketplace (default `true`) |
| `acceptDirectOrders` | `true` to accept orders (default `true`) |
| `minimumOrderAmount` | Minimum order value in NOK |

### Image uploads

| Endpoint | Field name | Description |
|---|---|---|
| `POST /api/suppliers/:id/logo` | `image` | Square logo shown in marketplace listings |
| `POST /api/suppliers/:id/banner` | `image` | Hero/banner image shown at the top of your storefront |

Both endpoints accept `multipart/form-data`.

---

## Products

Products are supplier-owned items that buyers can order directly. They are distinct from catalog products (Kassal data).

### Create a product

```
POST /api/suppliers/:id/products
Authorization: Bearer <supplier-token>
Content-Type: multipart/form-data

name        — required, 2–120 characters
unit        — required, e.g. "kg", "stk", "liter"
price       — required, NOK, must be > 0
stockQty    — required, non-negative integer
description — optional
image       — optional file upload (field name: "image")
```

### Update a product

```
PATCH /api/suppliers/:id/products/:productId
Authorization: Bearer <supplier-token>

name, description, unit, price, stockQty, isActive — all optional
```

### Upload a product image

```
POST /api/suppliers/:id/products/:productId/image
Authorization: Bearer <supplier-token>
Content-Type: multipart/form-data
Field: image
```

### Delete a product

```
DELETE /api/suppliers/:id/products/:productId
Authorization: Bearer <supplier-token>
```

---

## Order flow

| Status | Meaning |
|---|---|
| `PENDING` | Order placed, awaiting confirmation |
| `CONFIRMED` | Supplier confirmed the order |
| `IN_TRANSIT` | Order dispatched / out for delivery |
| `DELIVERED` | Delivered to buyer |
| `CANCELLED` | Order cancelled |

Advance status via `PATCH /api/orders/:id/status` (supplier auth required). Delivery is coordinated through Wolt Drive — tracking URLs are attached to orders when available.

---

## Verification

Accounts are verified against Brønnøysund (Brreg) by org number at registration. The Brreg lookup confirms the business is active and not in bankruptcy or liquidation. An admin approves or rejects the account before you can appear in the marketplace.

```
UNVERIFIED → PENDING (after registration) → VERIFIED (admin approves) / REJECTED (admin rejects)
```

You'll receive an email notification when your account is approved or rejected.

---

## Deleting your account

```
DELETE /api/suppliers/account
Authorization: Bearer <supplier-token>
```

Permanently deletes your supplier account and all associated data. Irreversible.
