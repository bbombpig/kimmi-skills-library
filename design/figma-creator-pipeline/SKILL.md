---
name: figma-creator-pipeline
description: Figma/FigJam pipeline boards for creators — turn a creator's real content workflow steps into an editable FigJam flow via the Figma MCP, verify by reading it back, never share/post without explicit approval.
---

# Figma creator pipeline (Day 4, trained 2026-12-19)

## Problem
Creators run their content pipeline from chat threads and memory, so every editor/collaborator handoff gets re-explained and steps like approval, caption and repurposing get skipped.
Researched sources: ynteractive.com/courses/ai-for-recruiting-and-hr/15 (ideas scroll away in chat); hackdesign.org/toolkit/figjam/ and figma.com/best-practices/collaborating-in-figjam (FigJam for flows, grouping, codifying decisions); brandghost.ai/blog/posts/figma-for-social-media-creators (template-system alternative, deferred — overlaps Canva, needs existing file).

## Exact prompt to copy
> Use Figma to turn my content pipeline into an editable FigJam board: capture idea → pick hook and format → research and plan shoot → shoot → edit draft → I approve? (no: back to edit with notes) → caption and cover → post → repurpose and save learnings, then loop. Create it as a labelled draft, read it back to verify every step and connector, and show me the board link and a screenshot. Do not share it with anyone.

## Steps
1. Get the creator's real steps (5–9) and approval/reject points. Never invent steps to fill the board.
2. Verify connection (`figma status`); `whoami` only if planKey is needed (one plan → use its key; multiple → ask). Keep MCP calls lean — usage is plan/seat limited.
3. Load the figma-create-new-file guide (`get_figma_skill`) before `create_new_file`; create a labelled FigJam draft (`editorType: figjam`).
4. `generate_diagram` with simple Mermaid flowchart LR, quoted labels, no emoji/HTML/`\n`, camelCase node IDs. On revision reuse the same fileKey — no duplicate drafts.
5. Verify: `get_figjam` node `0:1` read-back (every step + connector, incl. loops) and `get_screenshot` for proof. Report layout quirks honestly.
6. Show the board link as a markdown link. Sharing/posting only on explicit approval.

## Demo proof (2026-12-19)
Connection verified (Starter plan, View seat). Created FigJam draft "TRAINING DRAFT — Day 4: Figma creator pipeline" and generated the 9-step "Creator content pipeline" diagram with approval loop; read-back confirmed all 9 nodes and 10 connectors; screenshot inspected. Board: https://www.figma.com/board/ee2KXzK1nIAkfjLVqiukUo — not shared, nothing posted. Auto-layout wraps the flow; logic correct, positions need tidying in FigJam.

## Limits & guardrails
Diagram types: flowchart/sequence/state/gantt/ER only — no mind maps/Venn/timelines. Fonts and shape moves happen in Figma. Writes (create file, generate diagram, canvas edits) ask for approval; after a failed/timed-out write, inspect before retrying. Design-to-code (`get_design_context`), variables/components, and `use_figma` canvas editing were not tested in this training — do not claim them. Never put private emails/IDs from `whoami` in public files.
