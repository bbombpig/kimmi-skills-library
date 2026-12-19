---
name: instagram-insights-decisions
description: Instagram insights-to-decision review for creators — grade own reels/posts against the account's own median by Shares per 1,000 Views via the Instagram connector, spot-check Saves/Follows, end with repeat/rework/pause actions. Read-only; never post or share private metrics.
---

# Instagram insights to decision (Day 5, trained 2026-12-19)

## Problem
Creators check Instagram Insights post by post, but raw likes and views do not show which formats earn saves and shares for their size, so they repeat what felt good instead of what worked and waste the next shoot.
Researched sources: blog.viralfy.ai/en/content-performance/instagram-insights-to-actions-workflow; brandwheel.in/blog/instagram-saves-and-shares-tracker; tareno.co/resources/blog/social-media-analytics-workflow-metrics-to-content-decisions. Public GitHub skills consulted read-only (own-baseline grading idea adapted with attribution, nothing copied/installed): coopersimson96/ai-content-system `ig-analytics` via SkillsDojo; postzen-dev/instagram-agent-skill; windsor-ai instagram skill (MIT listing).

## Exact prompt to copy
> Use Instagram to review my last 180 days on @yourhandle: list my own reels and posts with Views, Likes, Comments and Shares, exclude stories and posts other people authored where I am only a co-author, grade each against my own median (outlier / typical / quiet) using Shares per 1,000 Views, spot-check Saves and Follows on the top few, then give me a decision list of at most 3 actions: repeat, rework, pause. State the window, note that values are lifetime-to-date, and do not post or change anything.

## Steps
1. Resolve the account first: list linked accounts, use the one the creator named; never pick arbitrarily among linked accounts. Keep account IDs out of public files.
2. Read the Instagram connector doc + insights reference + Social Content Performance skill before reporting figures. Report only official metric names exactly as returned; a status is unavailable, not zero.
3. Pull `insights-media-list` for a stated window (e.g. last_180_days), reels and posts separately; page with the cursor. Window selects by posted date; values are lifetime-to-date, so older media had longer to accumulate — say so.
4. Exclude stories (different format) and items authored by others where the creator is only co-author; note collabs borrow other audiences. Never assign account totals to posts.
5. Compute the account's own median (Views, Likes, Comments, Shares) and Shares per 1,000 Views with a script; grade outlier / typical / quiet vs that median, not industry benchmarks. Keep one denominator: list Views for crossposted media can include Facebook, while per-media Views may be Instagram-only — state which and never mix.
6. Spot-check `insights-media` on top items for Saves, Viewers, Follows. On 429, stop every Instagram call for the task and report what remains; do not retry around it.
7. End product: private decision list, max 3 actions (repeat / rework / pause), each tied to compared numbers. Public teach-back uses synthetic examples only — no private metrics, captions or IDs.

## Demo proof (2026-12-19)
Read-only run on a real creator account (named by the creator): 17 own-authored reels + 2 own posts posted in a 180-day window, graded vs own median by Shares per 1,000 Views; co-authored items and stories excluded from baseline; Saves/Follows spot-checked on the 2 newest reels before Instagram returned 429, at which point all Instagram calls stopped. Private 3-action decision list produced; synthetic teach-back written. Nothing posted, followed, commented or changed.

## Limits & guardrails
Small samples and differing post ages limit conclusions; correlation is not cause and no algorithm claims. Viewers is estimated/in development. List view has no Saves — per-media calls are rate-limited, so spot-check, don't bulk-pull. Posting, following, commenting, caption edits and profile changes are approval-gated and outside this workflow. Keep real metrics private; publish only synthetic examples.
