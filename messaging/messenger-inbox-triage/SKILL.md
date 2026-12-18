---
name: messenger-inbox-triage
description: Privacy-first Messenger triage for creators — classify named/unread threads into needs-reply / waiting / commitment / risk, produce a private action list with draft replies, never send without explicit approval.
---

# Messenger inbox triage (Day 3, trained 2026-12-19)

## Problem
Creators get collab offers and make plans in Messenger, but chats have no state or due date, so replies, follow-ups and commitments get buried and work is lost.
Researched sources: flossi.app/blog/stop-managing-brand-deals-in-dms; loquent.io/blog/creator-inbox-triage; influencerdb.net/social-media-marketing/social-media-inbox-management.

## Exact prompt to copy
> Use Messenger to triage only the threads I name. Classify each as needs reply / waiting on them / agreed commitment / noise-risk. Give me a private action list (who, what was agreed, next step) and draft replies for anything I owe. Do not send anything — I approve each reply first.

## Steps
1. Verify Messenger connection (`check`); refresh before claiming freshness.
2. Scope narrowly: threads the user names, or unread list. Never bulk-read/export history.
3. Classify: needs reply / waiting on them / agreed commitment / noise-risk (scam signals: login links, urgency, money asks — do not reply).
4. Output one private action list + draft replies. Approval gate before any send.
5. Public/teach-back versions use synthetic examples only — no names, quotes, counts or private content.

## Demo proof (2026-12-19)
Read-only: connection verified, unread-thread check succeeded (aggregate only, not published), keyword search tested and returned 0 matches in retained messages checked — so do not claim keyword triage works; named-thread/unread triage is the tested path. Nothing sent.

## Limits & guardrails
Personal Messenger, not Page broadcast channels. Literal substring search, may miss. Sending/group/poll actions need explicit approval per action. Never target Muse's own conversation. No raw IDs in replies.
