---
name: prickelly
description: Look up Turkish store prices and price history, judge whether a price is a good deal, list current drops, and manage Prickelly watches. Use when the user asks about Trendyol, Hepsiburada or Amazon TR prices, "is this a good price", deals, or adding, listing or removing a price watch.
---

# Prickelly

Use the Prickelly MCP tools for live catalogue prices in Turkey (Trendyol, Hepsiburada, Amazon TR). Do not invent a price, a date, or a "good deal" verdict. If a tool is missing or fails, say so.

## When to use it

- "How much is this on Trendyol / Hepsiburada / Amazon TR?"
- "Is this a good price?" or "indirim gerçek mi?"
- Price history, the lowest price in a window, or when a price was last seen
- Current deals or real price drops
- Add, list, or remove a price watch

## How to use the tools

- `search_products` to find a catalogue row. Confirm the match before judging a price.
- `get_price_history` for one product's history and the short verdict the server returns. Prefer that verdict over a guess.
- `get_deals` for recent real drops, not a one-day blip you inferred yourself.
- `add_watch`, `list_watches`, and `remove_watch` only after the user is signed in. Searching, history and deals work without a sign-in. Watches use OAuth 2.1 with the user's Prickelly account.
- Pass `lang` when the user is clearly in English or Turkish. The default is Turkish. In English, prices look like `₺1,099.00`.

## Watches

A new watch sends a confirmation email. Alerts start only after the user taps that link. Do not tell the user the watch is already live, and do not try to confirm it for them.

## Do not

- Do not paste API keys or bearer tokens into chat or into plugin config. OAuth is the sign-in path.
- Do not call add/remove watch tools unless the user asked to change a watch.
- Do not treat a stale, unverified, or blocked store page as a live price.
