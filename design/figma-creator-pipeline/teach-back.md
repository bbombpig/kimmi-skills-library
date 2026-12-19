# Day 4 — Figma: your content pipeline, on one board

**Audience:** creators learning how to use Muse to improve their everyday work.
**Status:** draft only — board created in XT's Figma drafts, nothing shared or posted.

## 1. Creator workflow / problem
Creators run their content pipeline from chat threads and memory, so every editor/collaborator handoff gets re-explained and steps like approval, caption and repurposing get skipped.

Why this is real (researched 2026-12-19, before the demo):
- Ideas in chat threads scroll away and only some reach the notes; a shared board keeps every idea visible — https://ynteractive.com/courses/ai-for-recruiting-and-hr/15
- FigJam is for the messy work before a design file: brainstorming, flows, grouping ideas, then codifying decisions so they can be exported/shared — https://hackdesign.org/toolkit/figjam/ and https://www.figma.com/best-practices/collaborating-in-figjam
- Candidate use cases considered: (a) reusable brand/template system in Figma (components + variables; real creator pain, sources: https://www.brandghost.ai/blog/posts/figma-for-social-media-creators, https://www.lemon-web.net/lemon-blog/designs-artworks/a-smarter-way-to-produce-social-media-graphics) — not picked today: it overlaps Day 1 Canva and needs hours of setup plus an existing file to audit honestly; good future combo. (b) Design-to-code for a creator site/media kit via `get_design_context` + variables — real for creator-builders, but no existing design file/codebase was supplied today, so it would be untested; not claimed. (c) FigJam pipeline board an editor/collaborator can follow — picked: recurring handoff pain, demonstrable end-to-end today.

## 2. MCP named
**Figma MCP** (official Figma MCP server: read designs/FigJam, create files, generate editable FigJam diagrams; writes ask for approval).

## 3. What Muse does via that MCP, step by step
1. You list your real steps (5–9 is enough) and where you approve/reject.
2. Muse checks the Figma connection and your plan, then creates a clearly labelled FigJam draft file.
3. Muse generates the flow as an editable diagram (not a flat image) with the approval loop back to editing.
4. Muse reads the board back and screenshots it, so you see proof — then you tidy/share it with your editor yourself.

Copy-prompt:
> Use Figma to turn my content pipeline into an editable FigJam board: capture idea → pick hook and format → research and plan shoot → shoot → edit draft → I approve? (no: back to edit with notes) → caption and cover → post → repurpose and save learnings, then loop. Create it as a labelled draft, read it back to verify every step and connector, and show me the board link and a screenshot. Do not share it with anyone.

## 4. End product (actually made, 2026-12-19)
- Board: [Creator content pipeline](https://www.figma.com/board/ee2KXzK1nIAkfjLVqiukUo) — file "TRAINING DRAFT — Day 4: Figma creator pipeline", in drafts, not shared.
- Verified by reading it back: all 9 steps present, approval diamond with "No: notes" loop to Edit draft and "Yes" to Caption and cover, and the learnings loop back to Capture idea.
- Visual card: `2026-12-19-figma-teach-back-card.png`; raw board screenshot: `2026-12-19-figma-pipeline-board.png`.

## 5. CTA
Write your 5–9 pipeline steps in one message. Ask Muse for the FigJam board. Open it with your editor and move one box — if it still makes sense, your handoff is documented.

## Format note
One card / 4 beats: problem → Figma MCP + steps → real board proof → CTA. The board screenshot is wide, so the card lists the steps in text and uses the screenshot as proof, not as the reading surface.

## Limits (honest)
- Auto-layout wraps the flow (approval step lands at the left); the logic is correct and editable, but expect to tidy positions in FigJam.
- Diagram types are limited (flowchart/sequence/state/gantt/ER; no mind maps, Venn, timelines). Fonts and individual shape moves are done in Figma, not via the diagram tool.
- Figma MCP usage is limited by plan/seat (XT: Starter, View seat) — reuse reads, don't regenerate repeatedly. Design-to-code, variables/components audit, and canvas editing were **not** tested today.
- Creating files/diagrams asks for approval each time; sharing/posting is never automatic.
