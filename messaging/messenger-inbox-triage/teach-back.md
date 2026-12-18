# Day 3 — Messenger: stop losing work in your DMs

**Audience:** creators learning how to use Muse to improve their everyday work.
**Status:** draft only — nothing sent, nothing posted.

## 1. Creator workflow / problem
Creators get collab offers and make plans in Messenger, but chats have no state or due date, so replies, follow-ups and commitments get buried and work is lost.

Why this is real (researched 2026-12-19, before the demo):
- Brand deals arrive scattered across DMs and inboxes; DMs lack one-thread-per-deal, state, and due dates, so follow-ups and deadlines leak — https://flossi.app/blog/stop-managing-brand-deals-in-dms
- Creator inbox triage sorts messages into business / fans / risk / noise and flags business threads owed a reply — https://loquent.io/blog/creator-inbox-triage/
- Inbox fragmentation across DMs, email and portals means partnerships die in DMs without a repeatable sort-and-track system — https://influencerdb.net/social-media-marketing/social-media-inbox-management/
- Candidate use cases considered: (a) broadcast-channel posting — rejected, the connected Messenger is personal Messenger, not a Page broadcast tool; (b) auto-replying to fans — rejected, sending without approval is unsafe and not the recurring pain; (c) privacy-first triage of collab/event threads into a private action list — picked, it matches the researched pain.

## 2. MCP named
**Messenger MCP** (personal Messenger: read/search threads, draft replies; sending only with explicit approval for that specific send).

## 3. What Muse does via that MCP, step by step
1. You point Muse at the threads or narrow query to check — Muse does not bulk-read your inbox.
2. Muse checks unread / named threads and classifies each: needs reply / waiting on them / agreed commitment / noise-risk.
3. Muse turns that into one private action list: who, what was agreed, next step, due hint.
4. Muse drafts replies for the "needs reply" rows. Drafts only — nothing is sent until you approve that exact message.

Copy-prompt:
> Use Messenger to triage only the threads I name. Classify each as needs reply / waiting on them / agreed commitment / noise-risk. Give me a private action list (who, what was agreed, next step) and draft replies for anything I owe. Do not send anything — I approve each reply first.

## 4. End product (synthetic example — no real chats shown)
| Thread (synthetic) | State | Next step | Draft ready? |
|---|---|---|---|
| Brand A — hotel collab | Needs reply | Ask budget, usage rights, dates | Yes |
| Photographer B — shoot plan | Waiting on them | Nudge if no reply in 3 days | Yes |
| Event organiser C | Agreed commitment | Confirm arrival time, add to calendar | Yes |
| Unknown account D — "collab portal" link | Noise / risk | Do not click, do not reply | No |

Visual card: `2026-12-19-messenger-triage-card.png` (synthetic data, labelled).

Demo proof (2026-12-19, read-only, aggregate only): Messenger connection verified; unread-thread check ran successfully; keyword search was tested and returned no matches in the retained messages checked, so keyword triage is **not** claimed as working — named-thread / unread triage is the tested path. No message was sent, no private names or chat content are in this teach-back or the public skill.

## 5. CTA
Pick one thread you owe a reply to. Run the copy-prompt on just that thread. Approve the draft before anything sends.

## Format note
4 beats, not 5 padded slides: problem → Messenger MCP + steps → synthetic action list → CTA/approval gate. Carousel or screen-record both fit; the action-list card is the proof frame.

## Limits
- Personal Messenger, not Page broadcast channels or Creator Marketplace partnership inbox.
- Search is literal substring over retained messages; it can return nothing even when threads exist — verify, don't assume.
- Never bulk-export chat history. Public examples must be synthetic.
- Sending, group changes and polls always need explicit approval.
