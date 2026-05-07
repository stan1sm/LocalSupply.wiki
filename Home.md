# LocalSupply

A B2B/B2C grocery marketplace for the Norwegian market. Buyers build carts, compare store prices, and get same-day delivery. Suppliers manage their catalog and receive orders. Three independently deployed services power the platform.

## What it does

- **Marketplace** — buyers browse the Kassal grocery catalog (~50k products across 7 chains), add to cart, and compare prices across every Norwegian supermarket chain
- **Smart cart matching** — `/api/cart/match` finds the cheapest store combination for the full cart; items missing at a given store are automatically substituted with the nearest equivalent using AI embedding similarity + category/token fallback
- **AI meal planner** — free-text input (e.g. "taco night for 4") generates a structured ingredient list and picks the cheapest store that fulfils the most items
- **Checkout with AI recommendation** — live delivery pricing based on distance to the nearest branch per chain (OpenStreetMap Overpass API); AI callout explains why a store was chosen and shows cheapest vs. fastest tradeoff
- **Own delivery service** — drop-in Wolt Drive replacement: estimates fee (29 kr + 3 kr/km, max 149 kr / 90 min), creates delivery records, simulates courier progress, and serves a real-time tracking page
- **Supplier portal** — suppliers register with their Norwegian org number (Brreg verification), manage products, and receive + fulfill orders
- **Buyer–supplier chat** — 1-to-1 conversation threads per buyer/supplier pair, REST-polled
- **Admin dashboard** — approve suppliers, manage users, view all orders

## Services

| Service | Stack | Default port | Deployed on |
|---|---|---|---|
| `frontend/` | Next.js 15 (App Router), React 19, Tailwind CSS 4, TypeScript | 3000 | Vercel |
| `backend/` | Express 5, TypeScript (ESM), Prisma 7, PostgreSQL | 3001 | Vercel |
| `delivery-service/` | Express 5, TypeScript (ESM), PostgreSQL | 3002 | Vercel |

## Wiki pages

- [[Development Setup]]
- [[Architecture]]
- [[Database Models]]
- [[Authentication]]
- [[API Overview]]
- [[Cart and AI]]
- [[Checkout and Delivery]]
- [[Catalog Sync]]
- [[Chat]]
- [[Supplier Guide]]
- [[Admin Guide]]
- [[CI CD]]
- [[Roadmap]]
