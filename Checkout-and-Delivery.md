# Checkout and Delivery

## Checkout flow overview

1. **Cart matching** — on load, `POST /api/cart/match` compares the buyer's cart across every store in the catalog. Results are ranked by items available (descending) then total cost (ascending).
2. **AI recommendation** — the checkout page shows a "Smart recommendation" callout explaining why the top store was picked and offering a fastest vs. cheapest tradeoff (e.g. "Need it faster? Meny delivers in 45 mins — 32.50 kr more").
3. **Address entry** — GeoNorge Adresser autocomplete. Uses `sokemodus=AND` to match address components strictly (do **not** use `fuzzy=true` — it returns phonetically similar places across all of Norway).
4. **Store locator** — once the delivery address is geocoded, `GET /api/delivery/store-locator?lat=X&lon=Y` finds the nearest branch of each chain and updates delivery prices and ETAs based on actual distance.
5. **Delivery map** — a Leaflet map renders all located store branches with route lines to the delivery address. The selected chain is highlighted; others are dimmed.
6. **Payment** — Vipps (individual buyers) or Invoice net-30 (business buyers). Card via Stripe is coming soon.
7. **Order placement** — `POST /api/orders` creates the order record and triggers a delivery via the delivery service.

---

## Store locator

`GET /api/delivery/store-locator?lat=X&lon=Y[&radius=15000]`

Queries OpenStreetMap Overpass API in parallel for all 7 Norwegian chains. Norwegian supermarkets in OSM are stored as **way polygons**, not point nodes — the query uses `nwr` (node/way/relation) with `out center` to get centroid coordinates.

| Chain | DB store code | Color |
|---|---|---|
| KIWI | `KIWI_NO` | `#f9c000` |
| Rema 1000 | `REMA1000_NO` | `#e8100d` |
| Coop | `COOP_NO` | `#00a0e1` |
| Meny | `MENY_NO` | `#d4001a` |
| Spar | `SPAR_NO` | `#007f3e` |
| Joker | `JOKER_NO` | `#e55b00` |
| Bunnpris | `BUNNPRIS_NO` | `#003d7a` |

If the backend locator returns no data for the selected chain, the frontend falls back to a direct Overpass query in the browser (same `nwr` + `out center` approach).

---

## Delivery pricing

Fee formula (own delivery service):

```
fee = min(29 + 3 × distanceKm, 149)   NOK
eta = min(round(15 + 2 × distanceKm), 90)   minutes
max_radius = 40 km
```

Priority order for the checkout page's displayed delivery cost:
1. Store locator fee (distance-based, most accurate)
2. Wolt Drive estimate (if store locator has no data for this chain)
3. Hardcoded fallback per store code

---

## Delivery service

The delivery service (`delivery-service/`) is a drop-in replacement for Wolt Drive. The backend points to it via `WOLT_DELIVERY_SERVICE_URL`.

**Simulation lifecycle:**

```
CREATED → PICKED_UP (at 30% of ETA elapsed) → DELIVERED (at 100% of ETA)
```

The cron endpoint `GET /api/cron/advance-deliveries` is called every minute by cron-job.org. It advances all `CREATED` deliveries that have passed 30% of their ETA to `PICKED_UP`, and all `PICKED_UP` deliveries past 100% of ETA to `DELIVERED`.

The public tracking page at `/track/:deliveryId` serves HTML for browsers or JSON (with `Accept: application/json`) for API consumers.

---

## Delivery Map component

`frontend/src/features/components/DeliveryMap.tsx`

Props:
```ts
{
  dropoffLat: number      // delivery address latitude
  dropoffLon: number      // delivery address longitude
  dropoffLabel: string    // label for the delivery address marker popup
  stores?: StoreMarker[]  // one entry per chain
}
```

`StoreMarker`:
```ts
{
  chain: string       // chain key, e.g. "kiwi"
  name: string        // branch name
  lat: number
  lon: number
  color: string       // hex colour for this chain
  isSelected: boolean // selected chain gets a larger marker and solid route line
  distanceKm?: number
  feeNok?: number
  etaMinutes?: number
}
```

The map is lazy-loaded via `import('leaflet')` to avoid SSR issues. Uses `divIcon` with plain CSS circles — no image assets required.

---

## GeoNorge address search

Used for autocomplete in the checkout address field and for geocoding the delivery address to coordinates.

**Important**: always use `sokemodus=AND`, never `fuzzy=true`. Fuzzy mode returns phonetically similar results from across Norway, which causes irrelevant suggestions to appear first.

Proxy endpoint `GET /api/addresses/sok?sok=<query>` forwards to the Kartverket API to avoid browser CORS restrictions. The frontend calls this proxy instead of the public API directly.
