# Cart and AI

## Cart matching (`POST /api/cart/match`)

Takes a list of `{ priceId, quantity }` pairs (where `priceId` is a `CatalogProductPrice.id`) and returns every store that stocks at least one of the requested products, ranked by:

1. `itemsAvailable` descending — stores with more items first
2. `total` ascending — cheaper first within the same availability tier

### Substitution logic

For every item a store doesn't carry, the endpoint tries to find an equivalent substitute:

1. **Embedding similarity** — calls `findSimilarProductsForProduct(catalogProductId, { limit: 40 })` for each missing item. Returns products with cosine similarity ≥ 0.68 against the base product's embedding.
2. **Category + token fallback** — also queries all products in the same Kassal category at the relevant stores. This path works even when embeddings haven't been generated.
3. **Candidate filtering** — same category as the original, token overlap on meaningful words (stopwords like brand/store names stripped, tokens < 3 chars dropped).
4. **Ranking** — highest similarity score wins; lowest price breaks ties.
5. **Timeout guard** — the entire substitution block runs inside `Promise.race` with a 4-second timeout. If it takes too long, the endpoint returns the unsubstituted result so the endpoint never regresses.

Substituted items in the response have:
```json
{
  "name": "SPAR Spaghetti 500g",
  "isSubstitute": true,
  "originalName": "Barilla Spaghetti 500g",
  ...
}
```

The checkout page renders these with a blue `↔` badge and "sub for {original name}" label. They don't count toward the "not available" total.

### Token matching rules (`lib/substitutions.ts`)

```
tokenise(name):
  - lowercase
  - strip non-alphanumeric (except æøå)
  - split on whitespace
  - keep tokens ≥ 3 chars, not starting with a digit, not in stop-word list

stop words: store brand names (coop, meny, rema, spar, joker, kiwi, bunnpris, oda, ...)
            and generic Norwegian function words (den, norske, for, med, fra, ...)
```

---

## Product search relevance scoring

When a search query is present, `GET /api/products` re-ranks results client-side by a relevance score computed per product:

| Signal | Points |
|---|---|
| Exact word boundary match in name | +50 |
| Name starts with the search term | +30 |
| Name contains the search term (substring) | +5 |
| Brand has exact word boundary match | +15 |
| Category has exact word boundary match | +10 |
| Product has an image | +20 |
| Product has a price | +10 |

Scoring is applied per search term. Products with equal scores are further sorted so those with images come first. Products with placeholder/broken images are filtered from all results before scoring.

---

## AI meal planner (`POST /api/cart/intent`)

Seven-step pipeline:

| Step | What happens |
|---|---|
| 1 | LLM (`gpt-4.1-mini` by default) parses the free-text input into a structured ingredient list with quantities, required/optional flags, and search terms |
| 2 | Each ingredient (name + synonyms) is embedded via `text-embedding-3-small` |
| 3 | Per-ingredient text search against `CatalogProduct` (name / brand / category) |
| 4 | Batch-fetch stored product embeddings for all candidate IDs |
| 5 | Rank candidates per ingredient by cosine similarity; keep top 10 above 0.25 threshold |
| 6 | Batch-fetch all `CatalogProductPrice` rows for top products across every store |
| 7 | Score each store by required-ingredients fulfilled → total ingredients fulfilled → lowest total cost; return the winner |

**Request:**
```json
{ "text": "taco night for 4", "language": "no" }
```

**Response:**
```json
{
  "items": [
    { "priceId": "...", "name": "Santa Maria Taco Seasoning 28g", "unitPrice": 24.9, "quantity": 1, "lineTotal": 24.9 }
  ],
  "explanation": [
    "Planned a \"Taco\" meal for 4 people.",
    "Chose store KIWI as the cheapest option including delivery (8 items)."
  ],
  "storeChoice": {
    "storeCode": "KIWI_NO", "storeName": "KIWI",
    "subtotal": 189.3, "deliveryCost": 49, "total": 238.3, "eta": "1 hour"
  },
  "totalPrice": 238.3
}
```

---

## Per-item substitutions (`GET /api/products/:id/substitutions`)

Finds up to 5 cheaper alternatives for a specific `CatalogProductPrice` entry. Used in the "Find substitutions with AI" button on the cart page.

Filters:
- **Strict** (similarity ≥ 0.70): same category, similar unit, token overlap, price ≤ original
- **Loose fallback** (similarity ≥ 0.68): same category, token overlap, price ≤ original, unit ignored

Results are sorted by savings amount descending. Each suggestion includes a human-readable `reason` (e.g. "Same brand (Tine), lower price" or "Alternative in Yoghurt").

---

## Generating embeddings

Embeddings are stored in the `ProductEmbedding` table (`modelName`, `productId`, `vectorJson`). The cart substitution and meal planner features degrade gracefully without them, but quality improves significantly with fresh embeddings.

```bash
cd backend
npm run embeddings:generate
```

This generates `text-embedding-3-small` vectors for every `CatalogProduct` that doesn't yet have one. Re-run after a catalog sync to cover new products.

---

## Cart page (`/cart`)

The `MyCartPage` component:

- Reads the cart from `localStorage` (`localsupply-marketplace-cart`)
- Debounces the `/api/cart/match` call by 400ms to avoid firing on every quantity change
- Uses an `AbortController` to cancel in-flight match requests when the cart changes — prevents stale results from overwriting a cleared cart
- Clears the match result immediately when the cart becomes empty (no debounce wait)
- Shows "No store matches found" only after a match has completed and returned no results — never during initial load or the debounce window
