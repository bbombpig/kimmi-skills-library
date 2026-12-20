# Day 6 — Instagram Messages: find the brand deals hiding in your requests

**Audience:** creators learning how to use Muse to improve their everyday work.
**Status:** draft only — nothing sent, nothing posted.

**Objective:** test whether Muse via the Instagram Messages MCP can find real brand/collab inquiries hiding in DMs/requests and turn them into a private, decision-ready pipeline — without sending anything.
**Learning:** (1) tool limits — what search/folders/requests the connector actually exposes, tested honestly; (2) creator need — pitch language and scam signals, not generic DM triage.

## 1. Creator workflow / problem
Creators receive brand and collab pitches in Instagram message requests mixed with story replies and short fan messages, so real paid offers sit unseen for days and campaigns get cast to someone else.

Why this is real (researched 2026-12-20, before the demo):
- Brands who don't follow you land in Requests with a quieter notification; real pitches are longer and rarely say "collab" — search pitch language instead: would you be open, send you, in exchange, barter, gifting, budget, deliverables, rate card, brief, usage rights — https://www.hooksend.app/blog/find-brand-deals-instagram-dms
- DMs have no state or due date, so the pipeline has to live outside the DM — flossi.app creator CRM guide
- Genuine inquiry = named person/role, verifiable brand, campaign detail, willing to move to email; scam flags = pay-to-join, login links, urgency, too-good fees — Creators MG, 2026-12-17
- Instagram's own creator inbox filters exist in-app; what Muse adds is cross-thread extraction into a pipeline with next actions, not another filter.
- Public GitHub skills consulted read-only (ideas adapted with attribution, nothing copied or installed): archive-dot-com/creator-marketing-skills `reply-triage-classifier` — classify into states with a next action each; fliqrlabs `brand-pitch` — real numbers only, never fake collabs.

## 2. MCP named
**Instagram Messages MCP** (read inbox/requests/spam folders, keyword/contact search, filtered inbox; sending, accepting, and declining only with explicit approval for that specific action).

## 3. What Muse does via that MCP, step by step
1. Muse reads your **message requests folder directly**, page by page — not keyword search (see limits: search missed the requests pitches in testing).
2. Muse scans for pitch language in English **and your other languages**, and reads the long messages — real pitches are almost never two words.
3. For each candidate Muse extracts six facts: brand, contact/role, deliverables, timing, budget or comp type, usage rights — and flags what is missing instead of negotiating.
4. Muse runs the scam filter, then sorts everything into inbound / needs-info / ignore-scam with one next action each.

Copy-prompt:
> Use Instagram Messages to sweep my message requests on @yourhandle for brand and collab pitches. Read the requests folder directly, look for pitch language in English and my other languages (budget, deliverables, rate card, usage rights, gifting, barter — and the local equivalents), and build me a private pipeline: brand, contact, deliverables, timing, budget or comp type, usage rights, what is missing, and any scam signals. Do not reply, accept, decline, or mark anything — I decide first.

## 4. End product (synthetic example — no real DMs shown)
| Pitch (synthetic) | State | Facts present | Missing / flags | Next action |
|---|---|---|---|---|
| Hotel group — 1 Reel + Stories, fee named | Inbound | Brand, contact, deliverables, budget | Usage rights, dates | Reply asking usage + timeline |
| Skincare brand — free product, "post if you like it" | Needs-info | Brand, comp type (gifting) | Paid option? Deliverables? Deadline? | Ask if budget exists for a Reel |
| "Brand ambassador" — buy starter kit first | Ignore / scam | — | Pay-to-join red flag | Do not reply, do not click |

Demo proof (2026-12-20, read-only): on a real creator account, Muse read requests page 1 directly and found real collab pitches sitting there months old, written in a language English pitch terms would have missed; each was extracted into the six facts with missing facts flagged, and a private pipeline was produced. Keyword search with English and local-language pitch terms returned main-inbox matches only and did **not** surface the requests pitches. Nothing was sent, accepted, declined, or marked; no private names, content, or counts are in this teach-back or the public skill.

## 5. CTA
Run the copy-prompt on your requests folder once this week. Read the pipeline, pick the one real pitch, and approve any reply yourself before it sends.

## Limits
- Keyword search does not replace reading requests — tested, it missed them.
- Pitch language must match your markets: English terms alone miss pitches written in your other languages.
- Requests are read page by page; partial coverage is stated, never dressed up as the whole folder.
- Accepting a request lets the sender message freely and see read status — accept/decline/send always need your explicit approval.
- Never bulk-export DM history; the pipeline stays private and narrow.
