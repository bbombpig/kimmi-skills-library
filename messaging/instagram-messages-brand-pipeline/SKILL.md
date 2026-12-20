---
name: instagram-messages-brand-pipeline
description: Instagram Messages brand/collab inquiry sweep for creators — read message requests directly, spot real pitches by pitch language in the creator's own languages, extract the deal facts, flag scams, and build a private pipeline. Read-only; never send, accept, or decline without explicit approval.
---

# Instagram Messages brand pipeline (Day 6, trained 2026-12-20)

## Problem
Creators receive brand and collab pitches in Instagram message requests mixed with story replies and short fan messages, so real paid offers sit unseen for days and campaigns get cast to someone else.
Researched sources: hooksend.app/blog/find-brand-deals-instagram-dms (brands who don't follow you land in Requests; search pitch language, not "collab"); flossi.app creator CRM guide (DMs have no state/due date, pipeline must live outside the DM); Creators MG scam flags (pay-to-join, login links, urgency). Public GitHub skills consulted read-only, ideas adapted with attribution, nothing copied/installed: archive-dot-com/creator-marketing-skills `reply-triage-classifier` (classify into states + next action; no licence file found, so idea only); fliqrlabs `brand-pitch` via SkillMD (real numbers only, never fake collabs).

## Exact prompt to copy
> Use Instagram Messages to sweep my message requests on @yourhandle for brand and collab pitches. Read the requests folder directly, look for pitch language in English and my other languages (budget, deliverables, rate card, usage rights, gifting, barter — and the local equivalents), and build me a private pipeline: brand, contact, deliverables, timing, budget or comp type, usage rights, what is missing, and any scam signals. Do not reply, accept, decline, or mark anything — I decide first.

## Steps
1. Resolve the account first: list linked accounts, use the one the creator named; messaging connection is separate from the Instagram posts connection. Keep account IDs out of public files.
2. Read the requests folder directly (`inbox --folder pending`), one page at a time, and say when more pages remain. Do not rely on keyword search for requests — in the Day 6 test it searched the main inbox and missed pitches sitting in requests.
3. Scan for pitch language, not the word "collab": would you be open, send you, in exchange, barter, gifting, budget, deliverables, rate card, brief, usage rights — plus equivalents in every language the creator gets pitched in. Real pitches are usually long; two-word messages almost never are.
4. For each candidate, extract six facts before any reply: brand, named contact/role, deliverables, timing, budget or comp type (paid / barter / gifting), usage rights. Flag every missing fact; do not negotiate in the same pass.
5. Scam filter: genuine = named person/role, verifiable brand, campaign detail, willing to move to email. Red flags = pay-to-join or buy product first, login/account-disabled links, urgency, too-good fees, sender is an ad account pushing you off-platform before verification.
6. End product: private pipeline with three states — inbound (real, facts mostly present), needs-info (real but missing facts), ignore/scam — each with one next action. Public teach-back uses synthetic examples only; no private names, content, or counts.

## Demo proof (2026-12-20)
Read-only run on a real creator account (named by the creator): requests folder page 1 read directly and real brand/collab pitches found sitting there, months old, written in a language English pitch terms would have missed; each extracted into the six facts with missing facts and verification flags. Keyword search tested with English and local-language pitch terms: it returned main-inbox matches only and did not surface the requests pitches, so keyword-only sweeping is **not** claimed as working. Private pipeline produced; synthetic teach-back written. Nothing sent, accepted, declined, or marked.

## Limits & guardrails
Requests coverage is page by page — state partial coverage, never claim the whole folder. Keyword search does not replace reading requests. Pitch language must match the creator's markets/languages or real offers are missed. Accepting a request lets the sender message freely and see read status, so accept/decline/send/react are approval-gated and outside this workflow. Never bulk-export message history; keep the pipeline summary narrow and private.
