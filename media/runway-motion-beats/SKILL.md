# Runway motion beats (Day 12, trained 2026-12-24)

Audience: creators learning how to use Muse to improve their everyday work.
MCP: Runway (connected 2026-12-21; trained singly Day 12, proved inside The Hong Kong Base Stories workflow).

## Objective / learning
Objective: test whether Muse via Runway can add exactly one honest motion beat to an explainer reel — animating our own labelled diagram, never a real photo — priced and access-checked before any credit spend.
Learning: credits are not access. A workspace can hold credits and still have zero video models available on a Free plan, so check `whoami` model availability first, price the beat second, and build a free fallback so the episode never depends on a generation succeeding.

## Problem
Creators making explainers hit one mechanism a still photo cannot show — a direction reversing, a system flipping state — so they either skip the clearest beat, fake motion on a real photo, or burn credits generating whole scenes they then have to trust-check frame by frame.

Distinct from earlier days: Canva/Figma made static visuals, ElevenLabs made the spoken track. Runway is the moving-image layer, and the discipline is using it for one labelled beat, not the whole reel.

## Copy this prompt
> For this explainer, find the one beat a still cannot show. Build our own labelled diagram for it first (not a fake photo), animate it free with ffmpeg as the fallback, then check Runway with `whoami` before promising anything: which video models are actually available in this workspace, what plan, how many credits? Price the exact Runway test (model, seconds, credits per second, total) and stop for my approval before generating. If Runway distorts any label, number or arrow direction, reject the clip and ship the fallback. Never animate a real licence-clear photo to fake motion, and never retry a failed generation without checking the task first — a retry can charge again.

## Steps
1. Name the single motion beat in the rundown; everything else stays real photos / own graphics.
2. Build the labelled diagram still (1080x1920) and a free ffmpeg fallback animation; verify decode + inspect frames. The episode must work without Runway.
3. `whoami` first: authenticated, availableVideoGenerationModels, credits, plan gates. Empty video list = no generation, whatever the credit balance says.
4. `show_plans_and_credits` for plan/price if gated; report the upgrade as a decision, never buy.
5. Price from researched per-second rates, labelled as researched not live-quoted: e.g. Gen-4 Turbo ~5 credits/sec (image required, 5s = 25), Gen-4.5 ~12 credits/sec (5s = 60). Confirm live price at generation time.
6. On approval only: upload diagram via `init_upload`, `generate_video` image-to-video with a motion-only prompt ("arrows reverse direction, all text and labels stay exact and still"), one take, poll `get_task`.
7. QC every label/number/arrow against the still. Any distortion = reject, use fallback. Disclose AI animation on frame/caption.

## Demo proof (2026-12-24, Mid-Levels Escalator rundown beat)
- Research: creators use Runway for short B-roll / image-to-video inserts (2-10s clips), Turbo drafts before premium finals; public GitHub skills consulted read-only, ideas only (runwayml/skills rw-generate-video model/price table; calesthio generative-media-skills explicit paid-call approval + duplicate-create protection; social-media-skills runway MIT director-brief framing). Nothing copied or installed. Rejected: full AI B-roll scenes (trust-check burden, replaces real photos), character performance (no character), video restyle (fakes real footage).
- Live read-only checks: status connected; `whoami` authenticated, Free plan workspace, 500 credits, availableVideoModels = [] (no video generation/edit/motion/extension route), image models available; `list_workflows` 0; recent assets are images only. No generation attempted, nothing charged.
- End product actually made: own direction-reversal diagram stills (down 6-10am / up 10am-midnight, labelled "Own diagram · not a photo") + 4s ffmpeg fallback animation (1080x1920, H.264 High, yuv420p, 30fps, AAC, faststart, full decode verified, frames inspected, one label overlap caught and fixed) + priced Runway test pack (Turbo 5s = 25 credits / Gen-4.5 5s = 60 credits, researched rates) awaiting a plan decision.
- Score 22/25: use case 5, problem 5, demo 3 (access limit proven live + fallback beat made; generation itself plan-gated, not proved), end product 4 (usable beat + approve-ready test), limits 5.

## Limits
- Free plan = no video models, even with credits in the balance. Standard (625 credits/mo) is the first tier with video access; check live price before quoting.
- Generation spends credits per second; a retry/second take charges again. Check `get_task`/`list_recent` before any repeat.
- AI animation can distort text, numbers and arrow direction — the exact things a diagram beat exists to keep true. Label QC is the gate, fallback is the insurance.
- Never animate real photos to imply real motion, never replace licence-clear photos with AI scenes. Disclose AI animation.
- Media tools ask approval on every call; approval timeout = not generated, verify before retrying.
