# Grocy REST API — verified behavior (Grocy 4.7.1)

Endpoint behavior verified against a live 4.7.1 install. If your Grocy version differs and something
below doesn't match, trust your live instance and file an issue with the repo.

## Auth

- Header: **`GROCY-API-KEY`** (not `GROCY-AUTH` — older docs are wrong for current versions).
  A query param of the same name also works but is not recommended.
- DB-side requirement for a usable key: `api_keys` row with `key_type='default'` and a **future**
  `expires`. `key_type='user'` or NULL expires yields 401.

## Generic object CRUD

- Base: `/api/objects/{entity}` — GET list, POST create, GET/PUT/DELETE `/{id}`.
  Entities include: `products`, `locations`, `recipes`, `recipes_pos`, `meal_plan`,
  `meal_plan_sections`, `shopping_list`, `chores`, `tasks`, `userfields`, `quantity_units`.
- The quantity-units entity is named **`quantity_units`** (not `quantities`/`quantityunits` — those
  return "Entity does not exist").
- `POST quantity_units` accepts only `{"name": X}` — extra keys cause a SQLSTATE datatype mismatch.
- Create response is `{"created_object_id": "<id>"}`, NOT the full object.
- `DELETE` returns 204. Errors come back as 400 with `{"error_message": ...}`.
- **Successful writes return empty 200/204 bodies** — judge success by HTTP status
  (`curl -w "%{http_code}"`), never by empty stdout.
- Single-object GET (`/api/objects/products/{id}`) includes a `userfields` key that is not a table
  column — strip it before PUTting the object back (SQLSTATE "no such column" otherwise). The list
  endpoint doesn't include it.

## Products

- `POST /api/objects/products` requires explicit `location_id`, `qu_id_purchase`, `qu_id_stock` —
  NOT NULL columns; the API does not default them. Look up ids via `/api/objects/locations` and
  `/api/objects/quantity_units`; never hardcode.
- Stock amounts are DECIMAL(15,2) — fractional quantities are first-class (half-opened carton = 0.5).
- Barcodes are optional; `product_barcodes` is a separate mapping table. Bulk/loose/produce items need
  none. PLU produce stickers are not resolvable by barcode lookup — leave the field empty.
- Fresh installs seed quantity units Piece/Pack and a "Fridge" location (migration 0031). Leave them.
- **Merge duplicates natively**: `POST /api/stock/products/{keep}/merge/{remove}` — moves stock,
  stock log, barcodes, QU conversions, recipe/meal-plan/shopping-list rows (applying a QU conversion
  factor if one exists), then deletes the removed product. Prefer this over manual re-entry.
- Parent products: a product can have a `parent_product_id` pointing at a generic "parent" (e.g.
  "Soy sauce"); brand-specific products are children. Recipes can point at the parent; stock lives on
  the children.

## Quantity units and conversions

- Each product has `qu_id_purchase` (how it's bought) and `qu_id_stock` (how it's consumed).
- `quantity_unit_conversions` relate units (e.g. 1 lb = 453.592 g).
- **Trigger `cascade_change_qu_id_stock`:** a product's `qu_id_stock` can only change when a resolved
  QU conversion old→new exists for that product. To switch stock units on a product that already has
  stock history: create the conversion row first (from_qu_id, to_qu_id, factor, product_id), then PUT.
  Grocy then auto-converts all stock amounts through that conversion.
- Changing a product's stock unit is a propose-first decision — confirm pack-size semantics with the
  user before switching (the factor you assume encodes "1 purchase unit = how many stock units").

## Stock movement

- Add: `POST /api/stock/products/{id}/add` with `{"amount": N, "purchased_date": "YYYY-MM-DD",
  "price": P}`. The body key is **`amount`** (not `quantity`). Book in the product's STOCK unit.
- Consume: `POST /api/stock/products/{id}/consume` with `{"amount": N}`.
  **There is no `/remove` route** — POSTing to one returns 200 empty and does nothing. `/consume` is
  the decrement path.
- The API rejects over-consumption with HTTP 400 ("Amount to be consumed cannot be > current stock
  amount") — stock can never go negative via the API. A 400 is a drift signal: surface it and ask
  whether stock is unrecorded or the booking is wrong; never silently work around it.
- `/api/stock/products` (the list endpoint) has been observed returning `[]` even when individual
  `/api/stock/products/{id}` shows stock > 0 — verify stock via individual queries when in doubt.
- Other stock routes exist (`transfer`, booking, etc.) — enumerate the real routes when in doubt:
  shallow-clone `github.com/grocy/grocy` and read `routes.php` + `controllers/Api`.

## Barcodes / Open Food Facts

- The LSIO image enables the Open Food Facts barcode-lookup plugin by default
  (config setting `STOCK_BARCODE_LOOKUP_PLUGIN`).
- `GET /api/stock/barcodes/external-lookup/{barcode}` resolves EAN-13 → name/image/location
  (with `?add=true` it also creates the product). The bundled plugin requests only
  product_name + image from OFF — **no nutrition data**.
- Full nutriments (energy-kcal, macros) live in the OFF API directly:
  `https://world.openfoodfacts.org/api/v2/product/{barcode}.json` — useful for agent-side
  enrichment batches, but verify matches: OFF data contains wrong-brand and swapped-name entries.

## Recipes

- `recipes` and `recipes_pos` are exposed via `/api/objects` (POST create works).
- `recipes_pos.amount` is expressed in the target product's STOCK unit. When a unit can't convert
  (e.g. "cups" against a Piece-stock product), use amount=0 and preserve the original text in notes —
  an honest placeholder beats a wrong number.
- Recipe nutrition math computes Σ(ingredient amount × product calories). Grocy's product form labels
  the calories field "kcal per stock unit" — decide deliberately whether you store per-serving or
  per-stock-unit values; mixing them makes recipe totals wrong by the servings factor.

## Misc

- Login form posts `username` + `password_base64` (base64 of the password, not encryption); no CSRF
  token. Browser camera barcode scanning needs a secure context — plain `http://LAN-IP` is never one;
  that's the only reason an HTTPS proxy is required for in-browser scanning.
- Agent-side writes are most reliable from terminal curl; some sandboxed HTTP clients get intermittent
  empty bodies from LAN endpoints.