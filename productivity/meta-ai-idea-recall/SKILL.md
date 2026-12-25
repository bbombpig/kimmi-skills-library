# Meta AI Idea Recall (Day 13, trained 2026-12-25)

## What it does / when to use it
Muse searches your past Meta AI chats (Meta AI app and meta.ai) and brings back ideas, angles and research you already explored, so a new episode/post starts from your earlier thinking instead of a blank page. This connector is recall only: it does not ask Meta AI anything new, generate content, or post.

Use it at the start of planning (HK Stories Gate 1 story brief): before researching a topic from scratch, check whether you already brainstormed it in Meta AI.

Distinct from earlier days: Day 3/6/9 triaged other people's messages/mail; Day 10 published methods. This retrieves your own prior AI brainstorming.

## Exact prompt to copy
"Check my Meta AI chats for anything about [topic] before we research it fresh. Try a few word forms, tell me the coverage (date range, synced or backfilling), separate what I asked from what Meta AI suggested, and flag every number or claim as unverified until we check a primary source. If the archive is empty, say so plainly and give me one seed chat to create."

## Steps Muse takes
1. Access/volume first: `meta-ai status` — connected? `backfilling`, `caught_up`, `checked_back_to`, `synced_through`. Never promise recall before this.
2. List by date range (`recall --start --end`) to prove volume, then keyword recall with up to 4 phrasings. Matching is whole-word: try singular/plural and local-language forms; zero hits does not prove the topic never came up.
3. Drill down only into relevant chats (`read --thread`), oldest first, paging with `next_after`. Open files only when needed (`media`); only opening a file shows its contents.
4. Sieve, do not compile blindly: label every item "you asked / Meta AI suggested / you decided", keep rejected ideas rejected, and treat all Meta AI numbers/claims as unverified leads for the trust gate, never as sources.
5. Report coverage up front: ranges and queries checked, hits found, what remains unproven. Private chat content stays private; public teach-backs use synthetic examples only.

## Demo proof (2026-12-25, inside HK Stories workflow)
Planned account task: recover any prior Meta AI brainstorming for The Hong Kong Base Stories ahead of the Sat 2026-12-26 VisualCap-style carousel rundown (and the held NYE/Mid-Levels episodes), so tomorrow's rundown does not re-research or lose an idea.
- Status: connected, `backfilling: false`, `caught_up: true`, checked back to 2023-01-01, synced through 2026-12-25 10:45 HKT.
- Date-range lists: Dec 2026, all 2026, 2025, 2024, and 2023-2026 — 0 chats every time.
- Keyword recall: "Hong Kong / Octopus / Kai Tak / escalator", "reel / Instagram / carousel / fireworks", plus control words "the" and "hello / thanks / what / how" — 0 chats every time.
- End product: empty-archive audit + one-chat seed test (below) + Gate 1 recall check added to the hk-stories-preproduction skill. Nothing sent, posted, generated or deleted.

## Seed test (the one thing only the creator can do)
The archive is empty, so content recall is unproven until one real chat exists. Create one chat in the Meta AI app or meta.ai, e.g.: "Hong Kong data carousel ideas: rank Hong Kong systems people use daily — station rents, ferry times, district prices. Give me 5 ranked comparisons with a number, a comparator and a year for each." Then ask Muse to recall "Hong Kong carousel" — a hit with the exchange intact proves the loop end to end, and the ideas feed the Saturday rundown as unverified leads.

## Limits & guardrails
- Empty archive = no proof. Connected + synced does not mean chats exist; chats held only in other apps may not be in this copy (the connector covers the Meta AI app and meta.ai).
- Whole-word matching misses variants; `has_more: true` means narrow the range; `caught_up: false` / `backfilling: true` means recent/older chats may be missing.
- Meta AI suggestions are not sources. Every fact still passes the normal trust gate (primary source, year, qualifier) before a script.
- A deleted Meta AI chat leaves Muse's copy at next sync; disconnecting deletes the copy. Saved files remain until deleted.
- Never publish private chat content in a skill/teach-back; synthetic examples only.

## Teach-back
Hook: "Your best idea might already be in a chat you forgot."
Demo: 1) Muse checks Meta AI sync + archive volume. 2) Muse recalls by topic with several word forms and sieves asked/suggested/decided. 3) Verified leads enter the rundown; unverified claims stay flagged.
CTA: before your next post, ask Muse what you already explored in Meta AI — and if the archive is empty, seed one brainstorm chat today so tomorrow's planning starts ahead.
