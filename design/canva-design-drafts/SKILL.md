# Canva Design Drafts

Turn a written brief into an editable Canva draft — social post, carousel cover,
poster, flyer, presentation, or document — then verify it before showing it.
Trained Day 1 of One MCP a Day, 2026-12-18.

## When to use it

- A travel creator needs a carousel cover, city-guide post, itinerary graphic, or
  story/post layout as an editable draft they can tweak in Canva.
- A personal-brand or business builder needs a one-pager, pitch slide, or
  announcement graphic without opening Canva first.
- You need to find, read back, resize, copy, or export an existing Canva design.

Do not use it for a standalone photo/illustration request (that is image
generation, not an editable layout), and never to publish or post — drafts only
until the owner approves the exact design.

## Exact prompt to copy

> Kimmi, make a Canva draft: portrait Instagram post, 1080 x 1350.
> Headline: "[exact headline]". Subtitle: "[exact subtitle]".
> Include exactly: [numbered points]. Style: [colours, type, mood].
> Label it a draft, show me the preview and link, and don't post anything.

The brief must carry every fact and all exact wording — Canva does not inherit
the conversation. State dimensions and orientation explicitly, or the format
can resolve to square.

## Steps

1. Verify connection: `/opt/hatch/bin/canva status`.
2. Read-only checks first as needed: `search-designs` (find existing work),
   `list-brand-kits` (on-brand colours/fonts/logo — let the owner choose a kit;
   if none exist, say so and design unbranded rather than inventing a brand).
3. Create exactly one design per approved count with `create-design`, putting
   all wording, size, and orientation in `brief` and a concise `user_intent`.
4. Poll `get-create-design-async-job` with the returned `job_id` and latest
   `continuation_token`, honouring each `wait_seconds`. Never start a
   replacement design because a job is pending.
5. Verify before presenting: `read-design` for exact wording/title/page count,
   `get-design-pages` for dimensions and a thumbnail preview, and
   `get-export-formats` before any export. Download the thumbnail, inspect it,
   and show the preview with the Canva link.
6. If wording/layout is off, report the mismatch and share the link for editing
   in Canva. Do not create/copy/resize another design to fix it unless the
   owner explicitly authorises another design.

## Demo proof (2026-12-18)

- `status` returned connected.
- `search-designs` (owned, newest first, limit 5) returned recent designs —
  read access verified. Titles are private and are not recorded here.
- `list-brand-kits` returned no brand kits, so the demo was unbranded.
- One private training draft was created from a brief: portrait Instagram post,
  verified at 1080 x 1350, 1 page, exact headline/steps/footer read back via
  `read-design`, thumbnail preview inspected. Export formats reported:
  pdf, jpg, png, pptx, gif, mp4.
- Nothing was published, posted, shared, or sent. The draft is labelled
  "TRAINING DRAFT" so the owner can delete it.

## Limits & guardrails

- AI generation uses Canva AI credits; some tools need Canva Pro/Enterprise.
  Check credit/quota signals in results and warn before repeated generation.
- Local files cannot be uploaded directly, and `create-design` takes no asset
  input — exact supplied photos cannot be placed into a generated layout.
  Upload/import only accept already-public HTTPS URLs; never publish a private
  file to use them.
- Brand templates cannot be applied by `create-design`; a chosen template is
  copied via `create-design-from-brand-template`, and publishing a brand
  template needs explicit owner confirmation.
- Comments/replies are visible to collaborators — only when asked.
  `merge-designs` asks approval as page deletion; get exact approval first.
- Never present a capability as tested if it was only read in the doc.
  Tested here: status, search-designs, list-brand-kits, create-design,
  async-job polling, read-design, get-design-pages, get-export-formats.
  Not yet tested: edit-design, resize/copy, export-design, generate-image,
  remove-background, folders, comments, brand templates.

## Teach-back

See `teach-back.md` beside this skill in the skills library: hook, 3-step
demo, copy-paste prompt, limits, and CTA.
