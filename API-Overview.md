# API Overview

All routes are mounted under `/api/*`. The backend runs on port 3001 by default.

## Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new buyer account |
| POST | `/api/auth/login` | Login (returns JWT) |
| GET | `/api/auth/verify-email` | Verify email with token |
| GET | `/api/auth/vipps/callback` | Vipps OAuth callback |

Supplier auth follows the same pattern under `/api/suppliers/auth/*`.

## Products & Catalog

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Paginated catalog search |
| GET | `/api/products/search` | Embedding similarity search |
| GET | `/api/products/:id` | Single product detail |

## Cart

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/cart/match` | Match ingredient list against catalog stores |
| POST | `/api/cart/plan` | LLM meal planner — free-text input → ingredient slots |

## Orders

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Create order |
| GET | `/api/orders` | List orders for current user |
| GET | `/api/orders/:id` | Order detail + status |
| PATCH | `/api/orders/:id/status` | Update order status (supplier) |

## Suppliers

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/suppliers/register` | Register supplier account |
| GET | `/api/suppliers/:id` | Supplier profile |
| PUT | `/api/suppliers/:id` | Update supplier profile |
| POST | `/api/suppliers/:id/products` | Upload product |
| DELETE | `/api/suppliers/:id/products/:pid` | Remove product |

## Addresses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/addresses/autocomplete` | Address autocomplete |

## Authentication headers

```
Authorization: Bearer <token>
```

Buyer token is returned from `/api/auth/login`. Supplier token from `/api/suppliers/auth/login`.
