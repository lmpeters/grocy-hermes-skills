---
name: grocy-stock-intake
description: "Book grocery purchases (email or paper receipts) into Grocy stock."
version: 1.0.0
author: Lincoln Peters + Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [grocy, groceries, receipts, inventory, intake]
    related_skills: [grocy-setup, grocy-food-diary]
---

# Grocy Stock Intake — receipts become stock

## When to use

- The user reports purchases: an email order confirmation/receipt (pasted or in their mailbox), or a
  photo of a paper receipt.
- Not for: meals eaten (`grocy-food-diary`), server bootstrap (`grocy-setup`).

## Source of truth

Grocy stock is the record; receipts are input. Never maintain a parallel purchase list — every booked
order lives in Grocy's stock (and stock log). Emails are ephemeral.

## Paper receipt path

1. User sends a photo of the receipt → extract line items (name, quantity, price) with vision.
2. Show the extracted list back; ask at most one clarifying question, only for genuinely illegible
   lines.
3. Book via the same flow below.

## Email receipt path

1. **Find mailbox access.** Whatever the user has: Gmail (google-workspace skill / `gws`), IMAP
   (himalaya skill), or simply pasting receipt text into chat. Don't assume Gmail.
2. **Locate the item list before writing any parser.** Each retailer hides line items differently
   (markdown link text, flattened quantity tokens, HTML `alt` attributes, JSON-LD). Examples and a
   discovery procedure: `references/receipt-email-formats.md`. Subject lines and preheaders are
   truncated summaries ("... + 3 items") — never book from them.
3. **Dedupe.** Stores send several emails for ONE order (confirmation + ready + receipt). Dedupe by
   order number when present, else by order date. Keep state in
   `${HERMES_HOME}/state/grocy-intake-seen.json` — check before parsing, append only after bookings
   succeed. A missing state file means treat the corpus as new and say so.
4. **Non-food lines** (household paper, medicine, pet food) are not booked into food stock — list
   them in the summary so the user sees them.

## Booking flow (both paths)

1. **Match to products.** GET `/api/objects/products` (header `GROCY-API-KEY`; key at
   `${HERMES_HOME}/secrets/grocy_api_key`). Match order: exact name (case-insensitive, size suffixes
   like "12 Oz" / "8 Count" ignored) → normalized/fuzzy → barcode when the line carries one.
   Ambiguous match → ask the user, don't guess.
2. **Create unknown products first.** POST `/api/objects/products` with explicit `location_id`,
   `qu_id_purchase`, `qu_id_stock` (NOT NULL columns, no API defaults — look up ids via
   `/api/objects/locations` and `/api/objects/quantity_units`, never hardcode). Set the product's
   default shopping location to the store where it was bought — a soft "most often bought" hint, not
   an identity constraint.
3. **Book.** POST `/api/stock/products/{id}/add` with an amount, purchased_date, and price. The body
   key is **`amount`** (not `quantity`). Book in the product's STOCK unit. Judge success by HTTP
   status; empty 200/204 bodies are normal.
4. **Units.** Fractional stock is native (half-opened carton = 0.5). Unknown pack→stock conversions:
   ask, don't guess; record confirmed factors in the household-facts note (see `grocy-setup`).
5. **Confirm in one line per order:** store, order id/date, item count, booked lines.

## Conventions

- **Brand defines the product, not the store.** The same branded item bought at different stores is
  ONE product. Never split products by store; never book a different brand into an existing
  brand-specific product. When the right granularity is unclear, ASK.
- Optional price-tracking description convention: `<Store> <date>: $<price>, <pack size>` — append,
  never overwrite user-written text.
- Corrections are conversational ("that was 2, not 1", "remove X") — apply them in Grocy immediately;
  repeated correction patterns mean the parser needs a fix in the reference notes.
- Negative or zero stock after booking is a signal, not an error — investigate before "fixing".
- In-store purchases often generate no emails at all — don't hunt for receipts that can't exist;
  infer bulk staples from what gets rebought elsewhere.

## API pitfalls

See the `grocy-setup` skill's `references/grocy-api.md` (same install). The ones that bite here:
empty-body success (judge by status), `userfields` must be stripped before PUT, product POST needs
explicit location/QU ids.