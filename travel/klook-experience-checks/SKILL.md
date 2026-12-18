---
name: klook_experience_checks
description: Use the Klook MCP via Muse to turn a creator's "what should I film/book in this city?" into a checked shortlist — search experiences, open package details, and verify the price and availability for a specific date before posting a deal or booking. Search/check only unless the owner explicitly approves a booking and payment.
---

# Klook experience checks for creators

**Audience:** creators learning how to use Muse to improve their everyday work.
**MCP:** Klook — the connector that lets Muse search Klook activities,
attractions, tours, transport, eSIMs and hotels, check package prices and
date availability, and (only with explicit approval) create an order and get
a payment link.

## Creator problem

Travel creators post deals from headline prices without naming the package.
A "from" price usually belongs to the smallest package (e.g. one-way, no
extras) — post it as if it were the full experience and your audience finds
a different number at checkout. The fix is a package-labelled price ladder
for the exact date, not a headline-vs-bigger-package comparison.

## Exact prompt to copy

> Muse, use the Klook MCP: find Instagrammable attractions in Hong Kong for
> this weekend (19–20 Dec), prices in HKD. Shortlist the best 5 for filming,
> then open the top pick and check the actual package price and availability
> for Sunday 20 Dec. Show me which package each price belongs to, checked for that date.
> Don't book anything — I approve before any order or payment.

Swap city, dates, currency and vibe (food, night, family, budget) to reuse.

## Steps Muse takes

1. Verify the Klook connection (`status`), then `search_ttd_products` with
   destination, dates, currency and category. Keep results identifiable:
   title linked to its Klook page.
2. Shortlist for the creator's angle (filming value, rating, bookings,
   instant confirmation) — compare only within the returned Klook results;
   never claim "cheapest" or "best" market-wide.
3. Open the top pick: `get_play_info` for package overview/crowd/weather
   notes, then `ttd_get_booking_options` — first packages, then the chosen
   package + exact date for timeslots and per-person prices.
4. Report a package-labelled price ladder for the exact date (same-package
   comparisons only; never compare a headline for one package against the
   price of a larger package), with the
   caveat that final prices and availability may change on Klook. Stop there
   unless the owner picks an option and approves booking/payment.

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
