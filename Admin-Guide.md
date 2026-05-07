# Admin Guide

Admin accounts manage supplier verification, buyer accounts, and have a read-only view of all orders. The admin panel is at `/admin`.

---

## Creating the first admin account

Admin accounts cannot self-register. Bootstrap the first admin via a one-time endpoint:

```bash
curl -X POST https://api.localsupply.site/api/admin/seed \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "password": "yourpassword", "name": "Admin"}'
```

This returns `409 Conflict` if any admin already exists. Subsequent admins must be created directly in the database.

---

## Logging in

```
POST /api/admin/login
{ "email": "admin@example.com", "password": "..." }
→ { "token": "...", "admin": { "id", "email", "name" } }
```

Pass the token as `Authorization: Bearer <token>` for all subsequent admin requests. Admin tokens use a separate JWT secret (`ADMIN_JWT_SECRET`) and are not accepted by buyer or supplier routes.

---

## Supplier management

### List all suppliers

```
GET /api/admin/suppliers
Authorization: Bearer <admin-token>
```

Returns all suppliers ordered by registration date (newest first). Each entry includes:
- `verificationStatus`: `UNVERIFIED` | `PENDING` | `VERIFIED` | `REJECTED`
- `isVerified`: boolean (true only when status is `VERIFIED`)
- `productCount`, `orderCount`: aggregated counts
- `showInMarketplace`: whether the supplier is publicly visible

### Approve or reject a supplier

```
PATCH /api/admin/suppliers/:id
Authorization: Bearer <admin-token>
{
  "verificationStatus": "VERIFIED",       // or "REJECTED", "PENDING", "UNVERIFIED"
  "verificationRejectedReason": "...",    // required when rejecting
  "showInMarketplace": true               // optional visibility toggle
}
```

Setting `verificationStatus` to `VERIFIED`:
- Sets `isVerified = true`
- Clears any existing rejection reason
- Sends an approval email to the supplier via Resend

Setting `verificationStatus` to `REJECTED`:
- Sets `isVerified = false`
- Saves the rejection reason
- Sends a rejection email to the supplier via Resend

### Supplier verification lifecycle

```
UNVERIFIED → PENDING (after registration with valid Brreg orgnr)
           → VERIFIED (admin approves)
           → REJECTED (admin rejects)
```

Only `VERIFIED` suppliers appear in `GET /api/suppliers` (the public marketplace list) and can accept orders.

### Delete a supplier

```
DELETE /api/admin/suppliers/:id
Authorization: Bearer <admin-token>
```

Permanently deletes the supplier and all associated data. Irreversible.

---

## Buyer management

### List all buyers

```
GET /api/admin/users
Authorization: Bearer <admin-token>
```

Returns all buyer accounts ordered by registration date (newest first). Each entry includes `orderCount`.

### Delete a buyer

```
DELETE /api/admin/users/:id
Authorization: Bearer <admin-token>
```

Permanently deletes the buyer account and all associated data. Irreversible.

---

## Order overview

```
GET /api/admin/orders
Authorization: Bearer <admin-token>
```

Returns the 200 most recent orders across all suppliers, ordered by creation date (newest first). Each entry includes buyer name and email, supplier name, item count, order total, status, and Wolt delivery status.

---

## Email notifications

When a supplier is approved or rejected, an email is sent via Resend. This is fire-and-forget — the API response is returned before the email send completes, and send failures are logged but don't affect the API response.

Requires `RESEND_API_KEY` and `EMAIL_FROM` to be set. In development, set `EMAIL_VERIFICATION_ALLOW_FALLBACK=true` to skip email sends.
