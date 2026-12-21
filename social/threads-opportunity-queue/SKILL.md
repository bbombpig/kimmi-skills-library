---
name: threads-opportunity-queue
description: Threads opportunity queue for creators — search Recent for live public collab/opportunity calls in the creator's niche and city (English + local language), filter by fit, paid vs barter, reply crowding and sender verification into a private worth-replying queue with draft replies. Read-only; never post, reply, DM or follow without explicit approval of exact text.
---

# Threads opportunity queue (Day 8, trained 2026-12-21)

## Problem
Creators miss paid collab calls posted publicly on Threads because the calls are buried among barter posts, off-niche recruitments and noise, so by the time they scroll to one it already has hundreds of replies and the slot is gone.
Researched sources: Meta Threads creator guidance via 2026 guides (replies account for almost half of Threads views; replying is as important as posting; 2-5 posts/week); Buffer analysis reported Feb 2026 (replying linked to ~42% more engagement on Threads); Sendible/Tesselith 2026 Threads guides (conversation over broadcasting, join niche conversations, daily replies). Public GitHub skills consulted read-only, ideas adapted with attribution, nothing copied/installed: kolant/threads-skills (draft-then-approval pattern, reply drafter + audience-insights split); social-media-skills threads-post, MIT (replies beat likes, never fabricate metrics); TerminalSkills/skills social-content, Apache-2.0 (write natively per network, hard limits checked).
Distinct from Instagram insights-to-decision (own format performance), Instagram Messages brand pipeline (private DM pitches) and Facebook comment triage (comments under own posts): this is outbound public calls, filtered before replying.

## Exact prompt to copy
> Use Threads to build me a private opportunity queue. Search Recent for collab calls in my niche and city, in English and my local language. State coverage first: queries used, how many posts you actually read, what you did not cover. For each call, extract brand/sender, city, niche, follower minimum, paid or barter, deliverables, reply count and how old it is. Sort into worth-replying, reject with a one-line reason, or verify-first when no brand/rate is named. Draft one short reply for the worth-replying ones — no invented stats, no personal data. Do not post, reply, DM, or follow anyone — I approve each reply first.

## Steps
1. Resolve account (`threads-cli accounts`); if several fit and none chosen, ask — never pick arbitrarily. Check surface/volume first (Day 7 fix): own `profile` post count, `saved-posts`, `trends`, `feed`. Sparse own surface = outbound search; state coverage up front.
2. Search Recent (`search --query ... --recent 1`) with niche + city terms in English AND the local language brands post in. Note actual page size returned — it may be far smaller than `--first` requested; first pages only unless paging is needed and rate limits allow. Stop on any 429.
3. Extract per call: sender/brand named?, city, niche, follower minimum, paid vs barter, deliverables, direct reply count, age. Keyword false positives (jobs, news) are rejects, not opportunities.
4. Filter: worth-replying = fit + paid (or paid-hinted) + fresh + uncrowded; verify-first = fit but no brand/rate/deliverables named; reject = wrong city/niche, barter-only, stale, or crowded (hundreds of replies), each with a one-line reason.
5. Draft one short reply per worth-replying/verify-first call, in the post's language, asking brand/deliverables/timeline/budget when unstated. No invented stats, rates or personal data.
6. End product: private queue (worth-replying + drafts, verify-first flags, rejects with reasons, coverage statement). Public teach-back uses synthetic examples only; no private account data.

## Demo proof (2026-12-21)
Read-only run on a real creator account: own profile sparse (4 posts), trends empty, saved posts 0, feed 3 posts — outbound search chosen and stated. Five searches (English + Traditional Chinese, Recent) each returned 2 posts on the first page despite `--first 20`, including collab calls posted minutes before the search. Filter result: 1 local paid-hinted call worth verifying (no brand named, draft reply ready), rejects for barter/mass-recruit, wrong city/niche, a keyword false-positive job post, stale and crowded calls (92-304 replies). Nothing posted, replied, DM'd or followed. Publish/hide/pending-reply/insights commands untested today.

## Limits & guardrails
Search pages are small and coverage is first-pages only — never claim exhaustive. Trends/feed may return empty. Barter dominates public calls; many name no brand or rate, so sender verification and paid terms come before any reply. Threads rate limits are strict: plan queries, reuse results, never poll, stop on 429. Posting/replying is approval-gated per exact text and outside this workflow.
