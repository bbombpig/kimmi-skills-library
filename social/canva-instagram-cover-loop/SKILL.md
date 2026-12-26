# Canva + Instagram Cover Loop (Day 14 combo, trained 2026-12-26)

## What it does / when to use it
For creators learning how to use Muse to improve everyday work: use Instagram insights from your own recent posts to decide the next cover, then brief Canva with that evidence instead of designing from taste alone. Use before a held/scheduled post's cover and caption are locked.

## Creator problem
Creators design covers from taste and check insights afterwards, so the one surface that decides the tap never learns from the last post's numbers.

## Exact prompt to copy
"Read my last 30 days of Instagram insights for [account]. Rank posts by Views, note Likes/Shares and each post's age. Tell me which hook formula actually earned attention, then brief one Canva cover for [next post] using only that formula: big number, contrast, binary end question. Check my Canva brand kit and credits before generating anything. Draft only — do not post."

## Steps Muse takes
1. Instagram: `insights-media-list` (sort by views, last 30 days) on the named account; compare like-for-like, flag age differences (older media keeps accumulating).
2. Name the winning formula in one sentence (e.g. contrast number + tension beats ranked data list) and what to stop doing.
3. Canva: `status`, `list-brand-kits`, `search-designs` for a reusable cover. No brand kit = spec the type hierarchy in the brief itself.
4. Credit gate: if AI credits were near-exhausted at last check and no credit-check tool exists, do NOT generate to prove the combo. Validate the existing cover against the formula and file the exact brief for when credits are confirmed.
5. Caption handoff: first line repeats the hook (≤10 words, question/number), end with a binary question, sources pinned. Stop before posting; owner gives final yes on exact file/account/caption/cover.

## Demo proof (2026-12-26, live)
- Instagram insights read live for the creator's explainer account: the contrast-hook reel led by roughly 10x the Views of the next reel and was the only post with Shares; a ranked-data carousel was near-zero at ~1 day old (age-flagged, not a verdict).
- Canva read live: connected, no brand kit set up, existing designs searchable.
- End product: held episode's cover validated against the winning formula (big number + subject, licence credit on frame), caption end question upgraded to binary form as a proposal, reusable cover spec filed. Nothing generated, posted, or spent — AI credits had been 93% used at last check (2026-12-21) with no way to re-check them via the connector, so generation was deliberately not forced.

## Limits & guardrails
- Small samples lie: 5 posts is a direction, not proof. Judge the pattern at 10 episodes; never kill a format on one post.
- Views favour older media; a 1-day carousel vs a 3-day reel is not like-for-like.
- Canva `create-design` cannot place your local licence-clear photo; generated imagery must never replace a real photo where trust matters.
- No posting, sending, or spending without the owner's explicit yes. Keep account metrics out of public teach-backs; use ratios or synthetic numbers.

## Teach-back
Hook: "Your cover is designed by taste. Your insights already know better."
3 steps: (1) Muse reads your last 30 days and ranks hook formulas, not just posts. (2) The winner becomes a one-line cover brief. (3) Canva drafts from that brief — after a brand-kit and credit check.
CTA: "Pick your next held post. Run the loop before you design its cover."
