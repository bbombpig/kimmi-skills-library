---
name: klook_experience_checks
description: Use the Klook MCP via Muse to audit a creator's bookable recommendations (e.g. a Klook Kreator Shop / link-in-bio shortlist) — search each pick, open package details, check availability for upcoming dates, and flag sold-out, changed or duplicated listings to remove or replace. Search/check only unless the owner explicitly approves a booking and payment.
---

# Klook experience checks for creators

**Audience:** creators learning how to use Muse to improve their everyday work.
**MCP:** Klook — the connector that lets Muse search Klook activities,
attractions, tours, transport, eSIMs and hotels, check package prices and
date availability, and (only with explicit approval) create an order and get
a payment link.

## Creator problem

Travel creators curate bookable recommendations — Klook's Kreator Shops
hold a creator's full slate in one storefront link instead of a separate
affiliate link per post — but listings change, sell out and go stale, so
an outdated shop quietly kills trust and bookings. Creators do not fix
this by posting prices; prices change. The everyday work is keeping the
picks behind the content current and bookable. (Researched 2026-12-18;
see teach-back sources. Earlier Day 2 drafts invented a price-posting
use case — corrected after XT's feedback.)

## Exact prompt to copy

> Muse, use the Klook MCP to audit my Hong Kong picks for this weekend
> (19–20 Dec): search each one, open its packages, and check availability
> for Sunday 20 Dec. Flag anything sold out, changed or duplicated, give
> me the current Klook link for each pick, and tell me what to remove or
> replace in my shop. Don't book anything — I approve before any order
> or payment.

Swap in your city, dates and pick list to reuse weekly.

## Steps Muse takes

1. Verify the Klook connection (`status`), then `search_ttd_products` for
   each pick (destination, dates, currency, category). Keep results
   identifiable: title linked to its current Klook page. If a search
   returns unrelated results (seen for transport/eSIM), say so — never
   invent a pick.
2. Open each pick: `get_play_info` for package overview/crowd/weather
   notes, then `ttd_get_booking_options` — packages first, then the
   chosen package + exact date for availability and per-person prices
   (for planning/audit only, not for posting).
3. Report keep / remove / replace per pick, organised around a trip
   rather than the whole catalog, with who-it-suits notes. Same-package
   comparisons only; never compare a headline for one package against a
   larger package. Surface duplicates and uncertainty, never substitute
   silently. Stop there unless the owner picks an option and approves
   booking/payment. Editing an actual Kreator Shop is untested — the
   tested end product is the checked shortlist/audit.

## Demo proof (2026-12-18, actually tested)

- `status` returned connected. `list_supported_currencies` returned 45
  currencies including HKD, USD, THB, JPY, SGD.
- Search: Hong Kong attractions/experiences, 19–20 Dec 2026, HKD — 8 results,
  e.g. [The Peak Tram Ticket in Hong Kong](https://www.klook.com/en-US/activity/765-peak-tram-sky-terrace-hongkong/)
  from HK$82 (4.6 stars, 42.5K+ reviews, instant), Ngong Ping 360 from
  HK$164, Ocean Park from HK$190, Hong Kong Disneyland from HK$567.
- Deep check on Peak Tram, Sun 20 Dec 2026, adult: one-way HK$82 (exactly
  the search headline — it was correct, for that package); round-trip
  HK$116; round-trip + Sky Terrace 428 HK$159 and HK$160 (duplicate adult
  rows); Sky Terrace alone HK$71. Lesson: label the package. Comparing
  HK$82 one-way against HK$159 round-trip+terrace as "headline was wrong"
  is misleading — self-check caught this in the first Day 2 draft.
- `get_play_info` added creator-useful context: high crowd risk at peak
  times, high weather sensitivity for the outdoor Sky Terrace.
- Nothing was booked, ordered, or paid. No order tools were called.

## Limits & guardrails

- Prices are as returned by Klook at check time; do not call them "live" or
  "real-time", and always say final prices/availability may change.
- Some packages return no from-price in the package list; only the
  date-level check gives per-person prices. Duplicate ticket-type rows can
  appear (two Adult rows, HK$159 and HK$160) — surface both, don't guess
  which applies; confirm at selection time.
- Booking flow exists (select option → create unpaid order → payment link /
  saved card) but is **not** tested here and never runs without the owner's
  explicit pick + approval. Never ask for card numbers or the Klook
  password in chat. Hotel orders may confirm hours after payment.
- Changing language/currency preferences writes to the owner's Klook
  account — only when asked. Order history/vouchers are private account
  data — only when asked, never into a public skill or post.
- Not yet tested: hotels search/booking, order creation, payment, vouchers,
  eSIM/transport products.

## Teach-back

See `teach-back.md` beside this skill in the skills library: hook, 3-step
demo, copy-paste prompt, limits, and CTA.
