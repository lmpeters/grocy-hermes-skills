---
name: grocy-setup
description: "Bootstrap a personal Grocy server and connect Hermes to its API."
version: 1.0.0
author: Lincoln Peters + Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [grocy, setup, inventory, food, docker]
    related_skills: [grocy-stock-intake, grocy-food-diary]
---

# Grocy Setup — bootstrap a personal Grocy instance

## When to use

- The user wants their own Grocy server (stock, recipes, meal plan, shopping lists) managed by their Hermes agent.
- Not for: day-to-day purchase booking (`grocy-stock-intake`) or meal logging (`grocy-food-diary`).

## Prerequisites to confirm with the user

1. **Where Grocy runs.** Any machine that can run Docker (Linux box, NAS, VM). Grocy is one container
   with an embedded SQLite database — no external DB. If the agent runs on a different machine than
   Grocy, confirm network reachability (LAN IP or tunnel) before building anything on top.
2. **Exposure.** Recommend LAN-only. If the user wants internet access, it must go behind a reverse
   proxy with valid TLS and Grocy auth — never expose the raw container port.
3. **Hermes is installed** where the agent runs (skills resolve under `${HERMES_HOME}/skills`).

## Procedure

1. **Deploy Grocy.** Use the LSIO image `linuxserver/grocy` — the official `grocy/grocy` image no
   longer exists in registries (pulls are denied). Example stack: `assets/docker-compose.yml`.
   Keep the config volume persistent; the SQLite DB lands at `<config-volume>/data/grocy.db`.
2. **First login.** The LSIO image seeds default credentials (admin/admin on first run) — have the
   user change the admin password immediately. Never assume defaults persist.
3. **Create the API key.** In the Grocy web UI, the user's profile settings carry API key management
   (exact menu varies by version; if it can't be found, the DB-side requirement is an `api_keys` row
   with `key_type='default'` and a future `expires` — a `user` key type or NULL expires yields 401).
   Store the key at `${HERMES_HOME}/secrets/grocy_api_key`, mode 600.
4. **Verify the connection.** From the terminal (curl is the reliable path — sandboxed HTTP clients in
   some runtimes get empty bodies from LAN endpoints):

   ```bash
   read -r KEY < "${HERMES_HOME:-$HOME/.hermes}/secrets/grocy_api_key"
   curl -s -H "GROCY-API-KEY: $KEY" "$GROCY_URL/api/objects/products" -w '\n%{http_code}\n'
   ```

   Expect a JSON product list and HTTP 200. If Grocy is behind a self-signed cert, pin the CA
   (`--cacert`) rather than using `-k`.
5. **Round-trip test.** Create a product ("API smoke test"), book 1 unit of stock, consume 1 unit,
   delete the product. Judge every write by HTTP status — successful writes return empty 200/204
   bodies, which is normal, not a failure.
6. **Collect household facts and record them.** Ask the user (once, conversationally):
   - Household size and any dietary restrictions/preferences
   - Primary grocery stores and how purchases arrive (email receipts? paper only?)
   - Where a food diary should live (a markdown file, an Obsidian vault note, or nowhere)

   Write the answers into a single personal config note the user can edit (e.g. an Obsidian note or
   `${HERMES_HOME}/grocy-config.md`). The intake and diary skills read these facts each session;
   re-confirm when circumstances change.
7. **Optional: backups.** Nightly consistent SQLite snapshot via `VACUUM INTO` piped through
   `docker exec -i grocy php` (the container PHP has pdo_sqlite). Pitfall: container PHP runs as
   root, so snapshot files come out root-owned — chown them back on the host each run. Schedule with
   Hermes cron if the user wants it hands-off.
8. **Hand off.** Tell the user the daily loop: "book my groceries from this receipt" and "I had X for
   breakfast" — the companion skills take it from there.

## API quick reference

Full verified behavior (Grocy 4.7.1): `references/grocy-api.md`. The items that bite hardest:

- Auth header is **`GROCY-API-KEY`** (older docs say GROCY-AUTH — that's wrong for current versions).
- `POST /api/objects/products` requires explicit `location_id`, `qu_id_purchase`, `qu_id_stock` —
  NOT NULL columns the API does not default. Look up ids via `/api/objects/locations` and
  `/api/objects/quantity_units`; never hardcode them.
- Create responses are `{"created_object_id": "<id>"}`, not the full object.
- Writes return empty 200/204 bodies — judge success by HTTP status, never by stdout.
- `PUT /api/objects/products/{id}` must strip the `userfields` key first (SQLSTATE 400 otherwise).
- Stock movement: `/api/stock/products/{id}/add` and `/consume`, body key **`amount`** (not
  `quantity`). There is no `/remove` route — `/consume` is the decrement path.
- Over-consumption is rejected with HTTP 400 — that rejection is a drift signal to surface, never to
  work around.

## Privacy

Food data and receipts are personal. Keep the server LAN-only unless the user deliberately exposes
it. Never commit the API key or the household-facts note to a public repo.