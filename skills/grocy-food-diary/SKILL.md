---
name: grocy-food-diary
description: "Log meals conversationally; decrement Grocy stock."
version: 1.0.0
author: Lincoln Peters + Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [grocy, food-diary, nutrition, inventory]
    related_skills: [grocy-setup, grocy-stock-intake]
---

# Grocy Food Diary — conversational consumption logging

## When to use

- The user reports meals/snacks/drinks they ate or cooked ("had eggs for breakfast",
  "finished the hummus", "made the curry last night") — in ANY session, any surface.
- Not for: incoming stock from receipts (that's `grocy-stock-intake`).

## Disposable-conversation paradigm

The conversation is an ephemeral intake channel, NOT the record. State lives in Grocy (stock amounts)
and optionally a user-chosen diary file (the location was collected during `grocy-setup`). Never rely
on conversation context for history — any session can take an entry, and threads can be abandoned
without loss. Do not cultivate one long-running "food diary conversation"; that is exactly the
context bloat this design avoids.

## Procedure

1. **Parse the report** into items. Batch-friendly: accept "yesterday: breakfast X, lunch Y" dumps.
   Ask at most one targeted question, only when genuinely ambiguous.
2. **Map each item to a Grocy product**: GET `/api/objects/products` (header `GROCY-API-KEY`; key at
   `${HERMES_HOME}/secrets/grocy_api_key`). Match names case-insensitively, ignoring size suffixes.
   Ambiguous → ask. Not found → create the product first (see `grocy-stock-intake` booking flow for
   the required fields) or log as untracked and offer to add it.
3. **Decrement stock**: POST `/api/stock/products/{id}/consume` with an amount in the product's STOCK
   unit (fractional fine; half-opened carton = 0.5). Judge success by HTTP status; empty 200 body is
   normal. There is no `/remove` route — `/consume` is the decrement path.
4. **Recipe case**: "cooked/made X" where X is a Grocy recipe → consume EVERY ingredient by its
   `recipes_pos` amount (amounts are expressed in stock units; amount=0 placeholder rows are
   unconvertible — skip and mention them). One pass, all ingredients. Rows may point at generic
   PARENT products (e.g. "Soy sauce") — parents carry no stock; consume the stocked CHILD instead.
   Prefer brand-agnostic parent rows when creating recipes.
5. **Log to the diary** (if the user has one): append a dated entry to their chosen file — loose
   markdown, no strict schema. Corrections are APPENDED, never overwriting history.
6. **Confirm in one line**: what was decremented, what wasn't, any drift signal.

## Policy

- Accept batch reports; never demand per-meal bookkeeping (it dies after a week).
- The API REJECTS over-consumption (HTTP 400: "Amount to be consumed cannot be > current stock
  amount") — stock can never go negative via the API. A 400 on consume is the drift signal: surface
  it, ask whether stock is unrecorded or the booking is wrong; never silently absorb or work around it.
- Don't fabricate consumption; if unclear what was eaten or how much, ask one targeted question.
- Recurring untracked items (eaten 2–3 times, no Grocy product) → offer to create one.
- Keep the diary entry and Grocy booking consistent in the same turn — partial booking with no log
  entry is a bug, not a state.
