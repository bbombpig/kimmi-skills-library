---
name: github-creator-library
description: GitHub creator library for creators — publish reusable prompts, skills and templates as a versioned public repo others can copy, audit local vs remote drift before pushing, and verify every push by reading it back. Never publish secrets, private chats or personal data; writes are approval-gated.
---

# GitHub creator library (Day 10, trained 2026-12-22)

## Objective and learning
Objective: test whether Muse via GitHub can turn a creator's scattered reusable prompts/skills/templates into a versioned public library, audit drift, push safely and verify the push landed.
Learning: GitHub is not just for code — a folder of Markdown skills with a README index is a publishable creator product; the value is version history + copyable structure, and the risk is publishing private material or claiming a push that never landed.

## Problem
Creators build reusable prompts, scripts and templates inside chats and notes, but they stay scattered and unversioned, so neither the creator nor their audience can find, copy or trust the latest version.
Researched: prompt-library-on-GitHub practice (version-control prompt experiments, categorised folders, each prompt a Markdown file with context/prompt/use case/example, changelog — dev.to prompt-library guide, 2025-10-30); agent-skills repos trending as folders of SKILL.md Markdown with no code (top10.dev, 2026-06-14); creator skill packs split by the job to deliver with a README written for non-coders (motion-graphics-skills case). Public GitHub consulted read-only via search_repositories (anthropics skills ecosystem); ideas adapted with attribution, nothing copied or installed, no install scripts run.
Rejected candidates: (a) GitHub as content calendar/editorial PR workflow — real for teams, too heavy for a solo creator's everyday work; (b) GitHub Pages portfolio — untested here, not claimed; (c) code collaboration — not this audience's recurring pain.
Distinct from Days 1-9: those made the work (design, triage, insights, deadlines); GitHub publishes and versions the reusable method so others can copy it.

## Exact prompt to copy
> Audit my GitHub skills library before publishing anything. State coverage first: repo, branch, latest commit, and which local files differ from remote. Scan everything I plan to push for secrets, tokens, private chats and personal data, and stop if you find any. Then push only the named files with a clear commit message, and verify by reading the pushed file back from GitHub and checking the new head commit. If the push fails or times out, check whether it landed before retrying — never claim published until read-back proves it.

## Steps
1. Coverage first: `github status`, then read tools only — `list_commits` for head, `get_file_contents` for README/index. Compare local mirror vs remote; drift is a finding.
2. Structure: one category folder per job, one folder per skill, `SKILL.md` + teach-back, README index table (day/date/skill/category/status). Split by job to deliver, README for non-coders.
3. Pre-push scan: secrets/tokens/private names/metrics out of public files; synthetic examples only.
4. Push named files only via snapshot push (`github push-files` with explicit paths manifest, sync metadata excluded); write approval is fresh each call.
5. Verify: read pushed file back, check new head commit SHA/message. Timeout != failure — inspect state before retrying; a retry after a landed push creates noise, a claim before read-back creates false trust.
6. Log commit + score; update queue.

## Demo proof (2026-12-22)
Guaranteed-data surface (fix for Day 7/9 sparse demos): the live public repo bbombpig/kimmi-skills-library. Read audit: head was Day 9 commit 314b8ce, README index matched local through Day 9, no drift. Then this Day 10 skill + teach-back + README updates were pushed and verified by read-back (commit recorded in training log). Nothing private published; no repo created (GitHub App cannot create repos for this account — known limit), no issues/PRs touched.

## Limits & guardrails
Public means public forever — assume anything pushed is copied. Access = overlap of user permissions, App permissions and selected repositories; connected status does not prove repo access. Writes ask fresh approval. Snapshot push: UTF-8 text only, no deletions/binary/history. Stars/installs depend on audience, not the repo alone — publishing is distribution-ready, not distribution.
