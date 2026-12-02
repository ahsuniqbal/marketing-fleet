---
name: produce-video
description: Produce a campaign's motion and animated videos from locked scripts and stories — storyboard, stock assets or animator's Blender clips, voiceover, word-level captions, a Remotion composition built from the brand kit, and loudness-normalised renders in every ratio the creative brief asks for. Use at stage C.4c for script-driven and animated video with no client footage. For client-shot footage use edit-footage.
---

# Produce video

**Stage:** C.4c · **Agent:** video-producer
**Reads:** `campaigns/NN/creative-brief.md`, `campaigns/NN/copy/scripts/<id>.md` (locked),
`foundation/brand-kit/tokens.json`, `foundation/brand-kit/brand-kit.md`,
`foundation/voice-guide.md`, `playbook.md`, `CONVENTIONS.md` (render settings, sizes, budgets)
**Writes:** `campaigns/NN/video/storyboard.md` (template: `templates/campaign-storyboard.md`),
`studio/video/src/campaigns/NN/<id>.tsx`, `campaigns/NN/video/renders/<id>-<WxH>[-v<variant>].mp4` + `.srt`,
`campaigns/NN/video/assets.md` (every stock asset, its source URL, and its license)

## Why this is built in code

The video is a Remotion composition, not a timeline in an editor. That means it reads the same
`tokens.json` the static creatives read, re-renders in every ratio from one source, and can be
changed by `fix-review` without starting over. A colour or font that is not a token is a defect,
not a style choice.

## Before starting

- Only work deliverables the creative brief assigns to `video-producer` with mode `motion` or
  `animation`. A `hybrid` deliverable uses this skill for the motion and animated parts and
  `edit-footage` for the client footage, assembled in one composition.
- The script must be **locked** — its header says `Status: locked`. Until then, storyboard and
  gather assets only. Never record final voiceover against an unlocked script. For a
  `Story: yes` deliverable the script is `story-writer`'s story script; read its Action column as
  the visual brief.
- **Stock story footage check.** When `story-writer` sends the beats of a stock story before
  lock, search stock for each beat and answer found / not found with a candidate link. They
  rewrite unfindable beats; you do not improvise a different story at C.4c.
- **Animation mode.** You do not make the animated shots. Wait for `animator`'s clips in
  `campaigns/NN/animation/clips/` and the shot order in `animation/shotlist.md`. Until then,
  storyboard, draft VO, and set up the composition with placeholder clips.
- Read `playbook.md` for hook lengths, pacing, and caption styles that have already won or lost.

## Where tooling runs

Run every `npm`, `npx`, `remotion`, and `playwright` command from inside `studio/video/`
(`cd studio/video` first, or `npm --prefix`). Never at the repo root: that leaves a stray
`package-lock.json`, `node_modules/`, `.cache/`, and `.remotion/` in the client repo.
All dependencies live in `studio/video/package.json`.

## Procedure

1. **Storyboard.** One row per scene: timecode, duration, visual, on-screen text, VO line,
   asset source, transition. The total matches the duration in the creative brief to the second.
   The first 3 seconds carry the hook from the script — no logo-first openings unless the brief
   says so.
2. **Gather assets.** Stock footage and music from Pexels / Pixabay (`PEXELS_API_KEY`,
   `PIXABAY_API_KEY`). Download into `studio/video/public/campaigns/NN/`. Record each in
   `video/assets.md` with URL, creator, and license. No asset without a recorded license.
   Animation mode: copy animator's clips from `campaigns/NN/animation/clips/` into
   `studio/video/public/campaigns/NN/` (the source of truth stays in `animation/clips/`) and list
   them in `assets.md` as `animator — <clip>`; their licences live in `animation/assets.md`.
   Music for a video that goes to TikTok must be cleared for business accounts (licensed stock
   or TikTok's Commercial Music Library added at upload); note it in the storyboard. A Short
   longer than 60 s with a Content ID claim is blocked — avoid claimable tracks there.
3. **Draft voiceover.** For timing, use Kokoro TTS or macOS `say -o draft.aiff`. Drafts never use
   ElevenLabs credits.
4. **Final voiceover.** On a locked script, generate with the ElevenLabs MCP using the voice named
   in `brand-kit.md` (or ask). Before the call, count characters and log them in
   `video/assets.md` under **ElevenLabs usage** with the running monthly total. If the call would
   exceed the free ~10k characters/month, or no key is set, stop and offer Kokoro as the fallback
   — record which was used.
5. **Captions.** Transcribe the final VO with whisper.cpp (`@remotion/install-whisper-cpp`) for
   word-level timestamps. Fix spellings of brand and product names against `voice-guide.md`.
   Export `.srt` and feed the same data to the `Captions` component.
6. **Compose.** Build `<id>.tsx` in `studio/video` from the components `video-foundation`
   created — `BrandIntro`, `BrandOutro`, `LowerThird`, `Captions` — and values from `tokens.json`
   only. Register one composition per ratio (9:16, 1:1 or 4:5, 16:9 as the brief requires). Keep
   text inside the safe zones in `CONVENTIONS.md`. Animation mode: build on `AnimationClip`, place
   on-screen text where `shotlist.md` says the animator kept the frame clear, and follow its
   reframe notes per ratio. A problem in a shot itself goes back to `animator` — never patch an
   animated shot in Remotion beyond the reframe.
   - **9:16 cross-posted** to Reels, TikTok, and Shorts: one render, laid out inside the
     *Vertical short-form, all three* safe area (it adds TikTok's and Shorts' right-side
     buttons and deeper bottom band to the Reel zone). Render once; never a separate file per
     platform unless the brief gives that platform its own variant.
   - **16:9 long-form**: chapters from the script are section changes in the composition; the
     last 5–20 s is the end-screen window — CTA in the composition, frame clear for YouTube's
     elements. Captions are **not** burned in for long-form; deliver the `.srt` for upload.
7. **Render.** From `studio/video/`:
   `npx remotion render <CompositionId> ../../campaigns/NN/video/renders/<id>-<WxH>[-v<variant>].mp4`
   at the fps and codec in `CONVENTIONS.md`.
8. **Normalise loudness.** `ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy out.mp4`
   (target per `CONVENTIONS.md`). Replace the render with the normalised file.
9. **Self-check by eye.** Extract frames every 2 seconds plus the first and last frame
   (`ffmpeg -i <file> -vf fps=1/2 video/frames/<id>/%03d.png`) and look at them: tokens, safe zones,
   caption legibility, no cut-off text, logo correct. Fix before handoff.

## Checklist

- [ ] Script locked before final VO
- [ ] Storyboard duration matches the brief
- [ ] Hook in the first 3 seconds
- [ ] Every stock asset in `assets.md` with license
- [ ] ElevenLabs characters logged; fallback recorded if used
- [ ] Captions word-timed, brand names spelled right, `.srt` delivered
- [ ] Only tokens — no hardcoded colour, font, or spacing
- [ ] Every ratio in the brief rendered, named `<id>-<WxH>[-v<variant>].mp4`
- [ ] 9:16 cross-posts laid out in the all-three short-form safe area; one render, not one per platform
- [ ] Duration inside CONVENTIONS "Video length" for every platform the ID goes to
- [ ] Music cleared for TikTok business use where the ID goes to TikTok
- [ ] Long-form: chapters as sections, end-screen window clear, captions as `.srt` not burned in
- [ ] Loudness normalised
- [ ] Frames reviewed by eye

## Failure modes

- **Voiceover before the script is locked.** Credits spent twice, and the free tier is small.
- **One ratio cropped into the others.** A 16:9 centre-crop to 9:16 cuts text and faces. Lay out
  each ratio.
- **Unlicensed music.** The ad gets muted or taken down after launch.
- **Captions copied from the script, not the audio.** They drift from what is said.
- **Hardcoded brand values.** `brand-review` fails it, and the next brand-kit change misses it.
- **Reel safe zone used for TikTok.** The CTA sits under TikTok's share button.
- **Trending sound on a brand account.** TikTok mutes it, or the client gets a claim.

## Handoff

Renders and `.srt` files go to `performance-marketer` for `ads-export` and to `brand-reviewer`
for `brand-review` at C.6.
