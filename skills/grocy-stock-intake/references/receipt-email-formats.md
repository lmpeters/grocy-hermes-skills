# Receipt email formats (examples + discovery procedure)

Where the item list actually lives in retailer order emails. These are EXAMPLES from real mailboxes —
formats change and vary by region/store. **Verify against the user's actual mail before writing a
parser**; the discovery procedure at the bottom is the reliable path for any retailer not listed here.

## Discovery procedure (any retailer)

1. Search the mailbox for the retailer's order emails (sender domain + words like "order",
   "receipt", "picked up").
2. Open one and locate where the COMPLETE item list lives — not the summary. Common hiding spots:
   - Markdown/plain-text link text repeated twice (once as link, once as plain text)
   - Flattened HTML with whitespace collapsed
   - HTML `alt` attributes (e.g. `alt="quantity N item TITLE"`)
   - JSON-LD blocks (`itemOffered` Product entries) — these can contain only a SUBSET of the order;
     treat as a hint, never as the complete list
3. Write the parser against that layer, then test on at least two orders (one recent, one older).
4. Record the verified pattern here (append, with the date verified).

## Known examples (verify before relying on them)

### Safeway — pickup order confirmations
- Subject patterns: "Your pickup order has been placed." / "...is ready!" / "Your order has been
  picked up!" — all the same order; dedupe by order number.
- Body is HTML: flatten whitespace, then a regex like `1x ([^$]+?) \$([\d,]+\.\d{2})` yields
  name+price pairs.

### Walmart — order confirmations
- Subjects: "Thanks for your order", "Picked up at ..." — same order; dedupe by order date.
- The visible body often has NO itemized list; product titles live in HTML `alt="quantity N item
  TITLE"` attributes. Regex the raw HTML for that pattern. JSON-LD may carry only a subset.

## General pitfalls

- Subject/preheaders are truncated summaries — never book from them.
- Order + ready + picked-up emails are ONE order — dedupe by order number/date before booking, or
  everything doubles.
- Some email clients (and forwarding) inject invisible characters (\u037f, \u00ad, zero-width range,
  \u00a0) that break regex splitting — strip them first.
- An email returning an empty body doesn't mean the store has no history — check other messages from
  the sender; order emails often land in promotional/updates folders.
- When a store's search URL pattern is unknown, don't guess paths: load a real order email (or the
  store's search page in a browser) and read what the actual request URL looks like.
