# ElevenLabs creator voiceover (Day 11, trained 2026-12-23)

Audience: creators learning how to use Muse to improve their everyday work.
MCP: ElevenLabs (connected 2026-12-21; used in reels before, trained singly Day 11).

## Objective / learning
Objective: test whether Muse via ElevenLabs can turn an approved short script into a publish-ready narration take in one consistent voice, priced before generating, then prove it inside a real reel.
Learning: the voice is channel identity when there is no face; spell numbers/names as they should sound, estimate credits first, generate one take, anchor captions to the actual audio, disclose AI voice.

## Problem
Creators who narrate explainers/reels either re-record every script change themselves or use robotic built-in TTS, so publishing slows down and the channel has no consistent, recognisable voice.

Distinct from earlier days: Canva/Figma made visuals, Instagram/Threads/Facebook/Messenger/DMs/mail triaged attention, GitHub published method. ElevenLabs makes the spoken track itself.

## Copy this prompt
> Turn this approved script into one narration take with ElevenLabs. First list voices matching [deep documentary narrator] and pick one consistent voice for the channel. Rewrite numbers, dates and names phonetically in the voice prompt only (captions keep digits). Estimate credits before generating and tell me the cost; generate exactly 1 take, never retry a generation call blindly because a second call charges again. Then anchor EN + Traditional Chinese captions to silence detection on the actual audio, export SRT/VTT/transcript, disclose AI voice in the caption, and stop before posting for my final yes.

## Steps
1. Script locked first (hook, facts, qualifiers) — voice never fixes a weak script.
2. `creative_list_voices` search by described speaker; pick voice_id from results only, never memory.
3. Voice prompt: numbers/names spelled as spoken; captions keep numerals.
4. `creative_generate_speech` with `estimate_only:true`, generations_count 1; report credits.
5. Generate once on same flow_id; poll `creative_get_flow_run_status`; download audio.
6. Silence-detect sentence starts; build 1:1 bilingual cues; audit CPS/duration; word karaoke weighted = approximate, label it.
7. Render fast ffmpeg segments; verify 1080x1920 H.264 High yuv420p 30fps AAC-LC faststart + full decode + contact sheet.
8. Disclose AI voice; stop before posting.

## Demo proof (2026-12-23, merged with Kai Tak reel)
- Research: faceless-short workflows (script 30-60s -> ElevenLabs voice -> caption/export), paid plan for commercial licence, clone only own/consented voice, AI disclosure rules. Candidates rejected: voice cloning (no consent need), dubbing (untested, ZH subtitles chosen), conversational agents (not creator publishing pain).
- Voice: Magellan - Deep Documentary Narrator, eleven_v4, 1 take.
- Estimate first: 680 credits. Generated take: 51.52s audio.
- End product: Kai Tak concert-economics reel 52.0s rendered with that take, 13 EN cues + 13 zh-Hant cues silence-anchored, SRT/VTT/transcript sidecars, 8 distinct licence-clear photos, contact sheet inspected, decode verified. Nothing posted; XT final yes required.
- Score 23/25: use case 5, problem 5, demo 4 (one voice/model proved; cloning/dubbing/agents untested), end product 4 (usable reel, unposted), limits 5.

## Limits
- Every generation charges credits; a retry/second take charges again. Estimate first, 1 take default.
- Commercial use depends on plan; free tier may not include commercial licence — check plan before monetised posting.
- Clone only your own voice or with explicit consent. Disclose AI voice.
- Mispronunciation risk on names/numbers: phonetic voice prompt + listen/QC; word timing approximate without forced alignment.
- Approval cards can time out; timed-out generation was not performed — check status/head before any retry, never double-charge.
