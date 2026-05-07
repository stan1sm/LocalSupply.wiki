# Catalog Sync

The grocery catalog is sourced from the [Kassal API](https://kassal.app) and stored locally in `CatalogProduct` + `CatalogProductPrice` tables. Products are deduplicated across stores so each unique item has one `CatalogProduct` row with multiple per-store `CatalogProductPrice` rows.

---

## Running a sync

```bash
cd backend
npm run catalog:sync        # full sync (~50k products, takes several minutes)
npm run catalog:seed        # seed a small sample dataset for dev
npm run embeddings:generate # generate OpenAI embeddings after syncing
```

Or trigger it via the API (requires the `CATALOG_SYNC_SECRET` header):

```bash
curl -X POST https://api.localsupply.site/api/products/sync \
  -H "x-catalog-sync-secret: <CATALOG_SYNC_SECRET>"
```

**Always run `embeddings:generate` after a sync** to keep the embedding vectors up to date with new products.

---

## Deduplication

Products are keyed by `catalogKey`:

- **GTIN available**: `gtin:<normalized-gtin>` — EAN barcode is the canonical identifier
- **No GTIN**: `fallback:<name>|<brand>|<unit>|<category>` — composite key from normalized fields

Normalization strips accents, lowercases, removes non-alphanumeric characters, collapses whitespace.

When the same product appears across multiple stores on the same page, metadata is merged in memory before writing: longer strings win, existing values are preferred over nulls.

---

## Batch write strategy

Each sync page (default: 100 listings) runs **3–4 DB queries** regardless of page size:

| Step | Query |
|---|---|
| 1 | `findMany` — load existing `CatalogProduct` IDs by `catalogKey` |
| 2 | `createManyAndReturn` — insert net-new products (if any) |
| 3 | Raw `UPDATE … FROM VALUES` — update existing products (if any) |
| 4 | Raw `INSERT … ON CONFLICT DO UPDATE` — upsert all price rows |

This replaced the old per-product `upsert` pattern that ran 2 queries per listing (~200 queries per page), reducing database data transfer by ~90%.

---

## Scheduling

The sync is scheduled as a `setInterval` in `backend/src/index.ts` (every 24 hours). **This timer only fires in a persistent process** — it does not run on Vercel serverless deployments since the process is killed after each request.

For production, trigger the sync via the API endpoint (`POST /api/products/sync`) from an external cron service or run `npm run catalog:sync` manually.

---

## Configuration

| Env var | Default | Description |
|---|---|---|
| `KASSAL_API_KEY` | required | Bearer token for Kassal API |
| `KASSAL_API_BASE_URL` | `https://kassal.app/api/v1` | Override API base URL |
| `CATALOG_SYNC_REQUEST_DELAY_MS` | `1750` | Delay between pages (ms) |
| `CATALOG_SYNC_SECRET` | required | Header secret for `POST /api/products/sync` |

---

## Retry behavior

The sync retries failed HTTP requests up to **8 times**:

- `429 Too Many Requests`: waits for `Retry-After` header value (or 60 s default)
- `5xx` errors: exponential backoff (`attempt × 1750 ms`)
- Network errors: retries with backoff
- Non-retriable errors (4xx except 429): throws immediately

---

## Sync result

The `syncCatalog()` function returns:

```typescript
{
  fetchedListings: number  // raw API rows received
  importedProducts: number // unique CatalogProduct rows upserted
  importedPrices: number   // CatalogProductPrice rows upserted
  pagesSynced: number      // API pages fetched
  storesSynced: string[]   // sorted store codes encountered
}
```

---

## Store codes

Kassal returns products from these Norwegian grocery chains:

| Store code | Chain |
|---|---|
| `KIWI_NO` | KIWI |
| `REMA_1000_NO` | REMA 1000 |
| `COOP_NO` | Coop |
| `MENY_NO` | MENY |
| `SPAR_NO` | SPAR |
| `JOKER_NO` | Joker |
| `BUNNPRIS_NO` | Bunnpris |

---

## Frontend category mapping

The product search maps frontend category slugs to Kassal category strings:

| Slug | Kassal categories |
|---|---|
| `produce` | Salater, Grønnsaker, Frukt, Bær, Urter, Rotgrønnsaker |
| `dairy` | Gulost, Yoghurt, Smøreost, Brunost, Melk, Smør, Egg, … |
| `bakery` | Brød, Rundstykker, Kaker, Boller, Tortilla og wrap, … |
| `pantry` | Pastasaus, Pizza, Pasta og nudler, Ris og gryn, Hermetikk, … |
| `protein` | Kjøttpålegg, Bacon, Fisk og sjømat, Kylling, Kjøtt, … |
| `snacks` | Chips, Sjokolade, Godteri, Is og dessert, … |
| `condiments` | Dressinger, Ketchup, Krydder, Honning, … |
| `frozen` | Grønnsaker frosne, Fisk frossen, Pizza frossen, … |
| `drinks` | Brus, Juice, Kaffe, Energidrikk, Vann, … |
| `cleaning` | Rengjøringsmidler, Oppvask, Klesvask, Toalettpapir, … |
| `local-suppliers` | (special) — returns supplier-owned products only |
