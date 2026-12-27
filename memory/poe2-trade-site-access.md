---
name: poe2-trade-site-access
description: "How to search the PoE2 trade site for this user — use Claude in Chrome, not the built-in browser; trade2 API quirks"
metadata:
  node_type: memory
  type: reference
  modified: 2026-12-21T17:35:05.863Z
---

PoE2 trade site: https://www.pathofexile.com/trade2/search/poe2/Conquerors%20of%20Wraeclast (user is logged in there in their own Chrome).

- Built-in browser gets stuck on a Cloudflare "Verify you are human" checkbox (Claude may not click it). Claude in Chrome passes automatically — use Chrome.
- From the trade page, `fetch('/api/trade2/search/poe2/<league>')` (POST query JSON) and `/api/trade2/fetch/<ids>?query=<id>` work. Filter ids: `/api/trade2/data/filters` (e.g. equipment_filters.pdps, req_filters.lvl, trade_filters.price, status `online` / `securable` = Instant Buyout).
- Keep requests few and without long sleep loops: too many triggers a Cloudflare re-challenge, and long multi-fetch scripts were interrupted by the user twice.
- Trade-site pDPS is normalized to 20% quality (Rift Fang 10% quality: trade 111.35 = PoB at 20%).
- Instant Buyout listings are far pricier than whisper listings, plus a gold fee (~7–9k).
- Weighted search: put `{type:'weight',value:{min:1},filters:[{id,value:{weight}}]}` FIRST in `stats` and sort by `statgroup.0` desc (`statgroup.1` is rejected). Max 10 ids per fetch; a sold item comes back with `gone: true`. The search `id` works as the URL suffix for a shareable link.
- Re-check `gone` right before recommending: Demon Span boots sold within minutes on 2026-12-23.
- User compares candidates by pasting "Copy Item" text into PoB (Items → Create custom) and sending tooltip screenshots.

Related: [[dagger-upgrade-search]], [[armour-ring-search]]
