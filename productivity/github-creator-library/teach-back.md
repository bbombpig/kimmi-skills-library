# Day 10: GitHub creator library — teach-back (draft, not posted)

**Objective:** test whether Muse via GitHub can publish a creator's reusable prompts/skills as a versioned public library, audit drift first, and verify the push actually landed.
**Learning:** GitHub is not just for code. A folder of Markdown skills + a README index is a creator product others can copy — if you scan for private material before pushing and read it back after.

**Problem:** Creators build reusable prompts, scripts and templates inside chats and notes, but they stay scattered and unversioned, so neither the creator nor their audience can find, copy or trust the latest version.

Distinct from Days 1-9: those made the work; GitHub publishes the reusable method.

## Copy this prompt
> Audit my GitHub skills library before publishing anything. State coverage first: repo, branch, latest commit, and which local files differ from remote. Scan everything I plan to push for secrets, tokens, private chats and personal data, and stop if you find any. Then push only the named files with a clear commit message, and verify by reading the pushed file back from GitHub and checking the new head commit. If the push fails or times out, check whether it landed before retrying — never claim published until read-back proves it.

## What Muse does via GitHub
1. Audits first, read-only: latest commit, README index, local-vs-remote drift.
2. Structures by job: category folder, one skill folder each, SKILL.md + teach-back, index table.
3. Scans for secrets/private data; synthetic examples only in public files.
4. Pushes named files only, then reads them back and checks the new head commit.

## Proof from Day 10 (2026-12-22)
Live audit of a real creator skills library: head commit and README matched local through Day 9, zero drift. Day 10 skill then pushed and verified by read-back. Earlier days proved the failure mode too: pushes that timed out and had not landed were caught by head-check before retry, so nothing was ever claimed published falsely.

## Limits
Public is forever. Connected does not prove repo access (App + selected repos decide). Publishing makes work copyable, not discovered — audience still does distribution.

**CTA:** Pick 3 prompts you reuse weekly, put them in a repo with a README index, and run the audit prompt before your first push.
