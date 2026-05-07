# Chat

Buyers and suppliers communicate via a simple REST-polled messaging system. There is one `Conversation` per buyer–supplier pair (enforced by a unique constraint on `[buyerId, supplierId]`).

---

## Data model

```
Conversation (1)  ←→  (many) Message
  buyerId FK → User
  supplierId FK → Supplier
  updatedAt — refreshed on every new message (used for inbox sort order)
```

Each `Message` has:
- `senderType`: `"buyer"` or `"supplier"`
- `senderId`: ID of the sender
- `content`: up to 4 000 characters (silently truncated on write)
- `createdAt`: timestamp

---

## Authentication

All chat endpoints accept either a buyer or a supplier JWT. The server tries the buyer secret first, then the supplier secret. Both token types are passed as `Authorization: Bearer <token>`.

Creating a conversation (`POST /conversations`) is buyer-only — suppliers cannot initiate.

---

## Endpoints

### Create or retrieve a conversation

```
POST /api/chat/conversations
Authorization: Bearer <buyer-token>
{ "supplierId": "..." }
```

Upserts — returns the existing conversation if one already exists for this buyer–supplier pair. Returns `200` with the full `Conversation` object (including nested buyer and supplier fields).

---

### List conversations

```
GET /api/chat/conversations
Authorization: Bearer <buyer-or-supplier-token>
```

Returns all conversations for the authenticated user, ordered by `updatedAt` descending (most recent message first). Each entry includes the last message preview (`content`, `senderType`, `createdAt`).

---

### Get a conversation

```
GET /api/chat/conversations/:id
Authorization: Bearer <buyer-or-supplier-token>
```

Returns `403` if the caller is not a participant (buyer or supplier linked to this conversation).

---

### Send a message

```
POST /api/chat/conversations/:id/messages
Authorization: Bearer <buyer-or-supplier-token>
{ "content": "Hello, do you have organic carrots?" }
```

- Content is trimmed and capped at 4 000 characters
- Returns `201` with the created `Message` object
- Updating `conversation.updatedAt` keeps inbox order correct

---

### Fetch messages (with optional long-poll filter)

```
GET /api/chat/conversations/:id/messages
GET /api/chat/conversations/:id/messages?after=2024-01-01T12:00:00.000Z
Authorization: Bearer <buyer-or-supplier-token>
```

Returns up to **200 messages** in chronological order (`createdAt` ascending).

The `after` query parameter (ISO 8601 timestamp) returns only messages created strictly after that timestamp. The frontend uses this for polling: after the initial load, it passes the timestamp of the last message to fetch only new ones.

---

## Polling pattern

The frontend polls `GET /messages?after=<lastMessageTimestamp>` on an interval. Since this is REST polling (not WebSockets or SSE), there is some latency between message send and delivery to the other party. The `after` filter prevents re-fetching already-seen messages.

---

## Access control

| Endpoint | Who can call |
|---|---|
| `POST /conversations` | Buyer only |
| `GET /conversations` | Buyer or supplier (sees own conversations) |
| `GET /conversations/:id` | Buyer or supplier (must be a participant) |
| `POST /conversations/:id/messages` | Buyer or supplier (must be a participant) |
| `GET /conversations/:id/messages` | Buyer or supplier (must be a participant) |

Non-participants receive `403 Forbidden`.
