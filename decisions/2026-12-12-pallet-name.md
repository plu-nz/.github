# Pallet as the name of the inventory app

- **Date:** 2026-12-12
- **Status:** Accepted

## Context

The experimental inventory app shipped under the working name Stock, at `stock.plu.nz` and in `plu-nz/mono.stock`. "Stock" is generic and hard to search for. The app also translates it as its title (Stock, Estoque, Inventario), unlike other PLUNZ products, which keep one brand name in every language. Inside the app, "stock" is also the domain term for an inventory location (the `stocks` table, `/admin/stocks`, `/stocks/:stockId`), so the product name and the entity were easy to confuse.

The alternatives were Bip (scanning a barcode, "bipar"), Shelf, and keeping Stock. Pallet was chosen: it is short and concrete like the other product names, and it reads the same in English, Portuguese (palete) and Spanish (palé).

## Decision

- The product is named **Pallet** in every language. Its address is `pallet.plu.nz` and its repository is `plu-nz/mono.pallet`.
- Only the product name changes. The inventory-location entity stays "stock" in the database, the API, the routes and the interface copy.
- Infrastructure names follow the product name:
  - the Cloudflare Worker becomes `plunz-pallet`;
  - the Switch project becomes `pallet`;
  - product-prefixed environment variables become `PALLET_*` (`PALLET_ALLOWED_ORIGIN`, `PALLET_IT_*`).
- Browser storage keys stay as they are. They are scoped to the origin, and some name the stock entity.
- `stock.plu.nz` is turned off at the cutover, with no redirect. Only testers with fictional data used it.

## Consequences

- Moving to a new origin drops browser state from `stock.plu.nz`: sessions, the installed PWA, pending movements and pending imports. Testers sign in again and reinstall. Nothing may be pending at the cutover.
- The `api` Edge Function accepts one origin, so the old origin loses API access when `PALLET_ALLOWED_ORIGIN` takes effect.
- The Supabase Auth site URL and redirect allowlist move to `https://pallet.plu.nz`. The Google OAuth callback is Supabase's and does not change. The consent screen name is updated by the owner.
- Earlier decisions and the `lib.switch` plans keep their historical references to Stock.
