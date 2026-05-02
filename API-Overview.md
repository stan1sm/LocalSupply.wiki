# API Overview

All routes are mounted under `/api`. The backend runs on port 3001.

Authentication uses `Authorization: Bearer <token>`. Buyer token from `/api/auth/login`, supplier token from `/api/suppliers/login`.

## Auth (`/api/auth`)

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/register` | — |
| POST | `/login` | — |
| GET | `/verify-email?token=` | — |
| POST | `/resend-verification` | — |
| POST | `/forgot-password` | — |
| POST | `/reset-password` | — |
| GET | `/me` | buyer |
| PATCH | `/profile` | buyer |
| PATCH | `/password` | buyer |
| DELETE | `/account` | buyer |
| GET | `/vipps` | — |
| GET | `/vipps/callback` | — |
| GET | `/addresses` | buyer |
| POST | `/addresses` | buyer |
| PATCH | `/addresses/:id` | buyer |
| DELETE | `/addresses/:id` | buyer |
| GET | `/payment-methods` | buyer |
| POST | `/payment-methods` | buyer |
| PATCH | `/payment-methods/:id` | buyer |
| DELETE | `/payment-methods/:id` | buyer |

## Suppliers (`/api/suppliers`)

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/register` | — |
| POST | `/login` | — |
| GET | `/verify/:orgnr` | — |
| GET | `/` | — |
| GET | `/:id` | — |
| GET | `/:id/products` | — |
| PUT | `/:id/profile` | supplier |
| POST | `/:id/products` | supplier |
| POST | `/:id/logo` | supplier |
| POST | `/:id/banner` | supplier |
| DELETE | `/account` | supplier |

## Products (`/api/products`)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Paginated catalog search |
| GET | `/stores` | List store codes |
| GET | `/:id/substitutions` | Embedding-based substitutions |
| POST | `/sync` | Trigger Kassal catalog sync |

## Cart (`/api/cart`)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/match` | Match ingredient list against catalog |
| POST | `/intent` | AI meal planner — free text to ingredient slots |

## Orders (`/api/orders`)

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/` | buyer |
| GET | `/buyer/:buyerId` | buyer |
| GET | `/supplier/:supplierId` | supplier |
| PATCH | `/:id/status` | supplier |

## Chat (`/api/chat`)

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/conversations` | buyer/supplier |
| GET | `/conversations` | buyer/supplier |
| GET | `/conversations/:id` | buyer/supplier |
| POST | `/conversations/:id/messages` | buyer/supplier |
| GET | `/conversations/:id/messages` | buyer/supplier |

## Admin (`/api/admin`)

| Method | Endpoint | Auth |
|---|---|---|
| POST | `/login` | — |
| GET | `/suppliers` | admin |
| PATCH | `/suppliers/:id` | admin |
| DELETE | `/suppliers/:id` | admin |
| GET | `/users` | admin |
| DELETE | `/users/:id` | admin |
| GET | `/orders` | admin |
