# Authentication

LocalSupply has three completely separate auth domains — buyer, supplier, and admin. Each has its own JWT secret, its own token, and its own middleware. Tokens from one domain are rejected by another.

---

## Token overview

| Role | Login endpoint | JWT secret env var | localStorage key |
|---|---|---|---|
| Buyer | `POST /api/auth/login` | `JWT_SECRET` | `localsupply-token` |
| Supplier | `POST /api/suppliers/login` | `SUPPLIER_JWT_SECRET` | `localsupply-supplier-token` |
| Admin | `POST /api/admin/login` | `ADMIN_JWT_SECRET` | — (not stored in browser) |

All tokens are passed as `Authorization: Bearer <token>` on protected requests.

---

## Buyer auth

### Registration

`POST /api/auth/register`

```json
{
  "email": "buyer@example.com",
  "password": "...",
  "name": "Ola Nordmann",
  "accountType": "INDIVIDUAL"   // or "BUSINESS"
}
```

`accountType` determines payment options at checkout: `INDIVIDUAL` gets Vipps; `BUSINESS` gets invoice net-30.

Registration sends a verification email via Resend. The buyer cannot log in until their email is verified. In development, set `EMAIL_VERIFICATION_ALLOW_FALLBACK=true` — the API response will include the verification URL instead of sending email.

### Login

`POST /api/auth/login` — returns `{ token, user }`. The `user` object is stored under `localsupply-user` in localStorage.

### Password reset

1. `POST /api/auth/forgot-password` — sends a reset link to the buyer's email
2. `POST /api/auth/reset-password` — accepts `{ token, password }`

### Vipps OAuth login

The Vipps login flow registers or signs in a buyer using their Vipps identity.

```
browser                       backend                       Vipps
   │── GET /api/auth/vipps ──▶│                              │
   │                          │── redirect ─────────────────▶│
   │◀─────────── redirect ────│◀─ user authorizes ──────────│
   │── GET /api/auth/vipps/callback?code=... ──▶│            │
   │                          │── exchange code ────────────▶│
   │                          │◀─ access token + user info ──│
   │                          │── upsert buyer ──────────────│
   │◀─── redirect /auth/vipps-return?token=... ─│            │
```

The redirect URI `https://api.localsupply.site/api/auth/vipps/callback` must be registered in the Vipps portal. The callback page wraps `useSearchParams` in a `Suspense` boundary to avoid Next.js static prerender errors.

Required env vars: `VIPPS_CLIENT_ID`, `VIPPS_CLIENT_SECRET`, `VIPPS_REDIRECT_URI`, `VIPPS_SUBSCRIPTION_KEY`.

---

## Supplier auth

### Registration

`POST /api/suppliers/register`

Requires a valid Norwegian org number. The backend calls Brreg (`data.brreg.no/api/enheter/:orgnr`) to verify the business is active and registered in `foretaksregisteret`. Unverified suppliers are created with status `PENDING` and hidden from the marketplace until an admin approves them.

### Login

`POST /api/suppliers/login` — returns `{ token, supplier }`.

### Supplier verification states

```
UNVERIFIED → PENDING (after registration) → VERIFIED (admin approves) / REJECTED (admin rejects)
```

Only `VERIFIED` suppliers appear in `GET /api/suppliers` (the public marketplace list).

---

## Admin auth

Admin accounts cannot self-register. The first admin must be created via the bootstrap endpoint:

```bash
POST /api/admin/seed
{ "email": "admin@example.com", "password": "..." }
```

This endpoint returns an error if any admin already exists. Subsequent admins must be created directly in the database.

Admin login: `POST /api/admin/login` — returns `{ token }`.

---

## Auth middleware

All three middleware modules follow the same pattern:

1. Extract `Authorization: Bearer <token>` from the request header
2. Verify the JWT with the appropriate secret
3. Attach the decoded payload to `req.user` / `req.supplier` / `req.admin`
4. Call `next()` on success, return `401` on failure

Middleware files:
- `src/middleware/requireBuyerAuth.ts`
- `src/middleware/requireSupplierAuth.ts`
- `src/middleware/requireAdminAuth.ts`

---

## Frontend auth guards

Pages redirect to `/login?redirect=<path>` if the buyer token is missing or expired. Supplier pages redirect to `/supplier/login`. The redirect param is used to send the user back after a successful login.
