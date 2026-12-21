---
name: facebook-comment-triage
description: Facebook comment triage for creators — read comments under the creator's own posts (profile, or Page when consent allows), sort by intent into a private answer-first queue with draft replies, flag spam with reasons. Read-only; never post, reply, or hide without explicit approval of exact text.
---

# Facebook comment triage (Day 7, trained 2026-12-21)

## Problem
Creators who post on Facebook get real questions and buying intent buried under praise, spam and link drops in post comments, so the comments most likely to become bookings, sales or trust go unanswered while they scroll.
Researched sources: Outgainer social-comments guide (sort by intent/urgency; buying question vs complaint vs praise need different replies; public answer, private only for personal details); ModerationHQ comment-pipeline guide (classify by intent not tone; objections are buying-adjacent; answer publicly, invite privately); Facebook moderation guides from Day 7 prep (hide/reply/escalate; keyword moderation cannot tell praise from complaint). Public GitHub skills consulted read-only, ideas adapted with attribution, nothing copied/installed: zetmar-collab/facebook-page-skills `fb-reply` (triage comments under own posts); Hiberius/commenthide-facebook-comment-moderation (audit-reason idea, not auto-hide); sergebulaev fb-engagement-drafter (reply categories: answer question, handle complaint, thank+add value — own drafts written).
Distinct from Instagram insights-to-decision (format performance) and Instagram Messages brand pipeline (private DM pitches): this is public comments under own posts.

## Exact prompt to copy
> Use Facebook to triage comments under my own recent posts. State your coverage first: which posts, what date range, how many comments you actually read. Sort every comment into answer-first (question, buying/booking intent, complaint), thank/engage (praise), ignore, or flag spam/scam with a one-line reason. Draft replies for the answer-first ones — public answer for general info, invite to DM only when personal details are needed, no invented facts or promises. Do not post, reply, hide, or mark anything — I approve each reply first.

## Steps
1. Resolve surface first: `facebook-cli me` for the profile; `facebook-cli pages list` for Pages. If Page access returns professional-consent-required, state it and fall back to own profile posts — never claim Page coverage.
2. State coverage up front: how many recent own posts (author = owner), date range, comments actually read per post (reads page at 20; follow cursors), what was not covered. Check expected volume before promising an answer-first queue — a sparse profile yields praise only.
3. Read comments post by post (`post comments read --post-id ... --limit 20`). Note `reply_count`: replies themselves are not shown, so a comment with replies may already be answered — flag that before drafting.
4. Classify by intent, not tone: answer-first = question, buying/booking intent (price, availability, how to book), complaint/objection; thank/engage = praise, playful; ignore = emoji-only/noise; flag = spam/scam/link-drop with a one-line audit reason. Never auto-hide.
5. Draft replies only for answer-first and worthwhile thank/engage items, in the commenter's language. Public answer for general info (helps every reader); invite to DM only when personal details are needed, never ask for them publicly. No invented facts, prices, stock, or promises — leave a marked blank or ask.
6. End product: private answer-first queue (comment, reason, draft) + thank/engage list + spam flags. Public teach-back uses synthetic examples only; no private commenter names/content/counts.

## Demo proof (2026-12-21)
Read-only run on a real creator account: personal profile connected; Page list blocked with professional consent required (re-checked on the day), so the demo ran on own profile posts. Full sweep completed — recent own posts read, comments read on every one, every returned comment classified with a reason, private queue with draft replies produced. Honest result: returned comments were all praise/playful; no question, buying intent, complaint, or spam existed in coverage to prioritise, so answer-first prioritisation on real intent comments is **not** claimed as proven. Nothing posted, replied, hidden, or marked.

## Limits & guardrails
Page route needs professional consent; without it only profile comments are reachable, and replies would post as the personal profile. Sparse surfaces give short queues — state volume honestly. Comment reads show reply counts, not reply text. Posting/replying/hiding are approval-gated per exact text and outside this workflow. Keep the queue private; never bulk-export commenter data or rank people.
