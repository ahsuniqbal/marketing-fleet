---
name: write-story
description: Write and lock the full script of every deliverable the frozen creative brief marks `Story: yes` — animated or stock — with a logline, pillar and feeling, a beat sheet from a story-bible format, scene-by-scene action, on-screen text and optional VO, a soft brand moment, the CTA, a footage check for stock stories, and a timing check. Use at stage C.4a, first, before animator and video-producer can stage or record anything for those deliverables.
---

# Write story

**Stage:** C.4a (first) · **Agent:** story-writer
**Reads:** `playbook.md`, `campaigns/NN/creative-brief.md`, `foundation/story-bible.md`,
`foundation/voice-guide.md`, `foundation/brand-strategy.md` (claims policy),
`foundation/social-research.md` (top hooks), `CONVENTIONS.md` (Video length, safe zones)
**Writes:** `campaigns/NN/copy/scripts/<deliverable-id>.md` (template: `templates/campaign-story.md`)

## Why stories go first

`animator` cannot stage shots, and `video-producer` cannot pick footage or time voiceover and
captions, until the story is fixed. Animation is the slowest deliverable in C.4 — every day the
story is late is a day of render and review time lost.

## Scope

Only deliverables whose **Story** column in the creative brief says `yes`, in any mode. Scripts
for `Story: no` deliverables are the copywriter's (`write-script`). Captions, titles, and ad copy
for every deliverable — story or not — are the copywriter's (`write-copy`).

## Procedure

1. **One file per story deliverable ID.** Alternate hooks live in the same file.
2. **Pick the idea.** From the bible's idea bank first, or a new logline that serves the brief's
   message. Name the pillar, the feeling, and the bible format. Check `playbook.md` for stories
   and formats that already won or failed.
3. **Logline.** One sentence: who, what happens, the turn. If it does not fit in one sentence, it
   does not fit in 20 seconds.
4. **Beat sheet** from the format: hook (visual question, 0–3 s) → setup → turn → payoff → brand
   moment → CTA. One clear action per beat.
5. **Scenes.** Each row: time range, action (what the viewer *sees* happen), on-screen text, VO
   or sound cue. Describe, do not direct — "the smallest block wobbles, then lands perfectly",
   not lens or light settings. Animated: only the mascot, characters, and settings in the bible.
   Stock: actions real footage can show, without needing the same actor across shots.
6. **Sound-off test.** Read the scenes with the VO column covered. The story must still land.
7. **Brand moment.** Earned, not inserted: the brand or mascot appears as part of the payoff or
   at the end card (built by video-producer). CTA wording matches the brief exactly.
8. **Material check.**
   - **Animated:** every action is inside the bible's Production limits. Count shots — most
     15–30 s stories need 3–6; more shots means more render time, so justify it.
   - **Stock:** send the beats to `video-producer` for a footage check (they search, you do not).
     A beat with no usable footage is rewritten before lock. Record the check in the script.
9. **Timing check.** VO words ÷ 2.5 per second fits the duration, and every beat has screen time
   for its action (a drop and settle needs about 1–1.5 s; a reaction about 1 s). Cut beats, never
   ask for a longer video. The duration sits inside CONVENTIONS "Video length" for every platform
   the ID goes to.
10. **Voice and claims.** On-screen text and VO against `voice-guide.md` and the claims policy.
    No implied safety, outcome, or superlative in the action either.
11. **Lock.** Set `Status: locked` and the date, then tell `video-producer` — and `animator` for
    animated IDs — that the ID is ready. After lock, changes only through `amend-brief` or a
    `fix-review` note.

## Checklist

- [ ] One file per `Story: yes` deliverable ID
- [ ] Logline in one sentence; pillar, feeling, and bible format named
- [ ] Hook is a visual question in 0–3 s and works with sound off
- [ ] Animated: only bible characters and settings, each in character
- [ ] Every scene has time, action, on-screen text, VO or sound cue
- [ ] Animated: every action inside Production limits; shot count justified
- [ ] Stock: footage check done by video-producer and recorded; unfindable beats rewritten
- [ ] Brand moment part of the payoff; CTA matches the brief exactly
- [ ] Timing fits the target duration and the platform maxima
- [ ] No banned words; no claim in text, VO, or action outside the claims policy
- [ ] `Status: locked` with date; video-producer (and animator for animated IDs) notified

## Failure modes

- **A plot, not a moment.** Three acts in 15 seconds; nothing lands.
- **Directing the camera.** The animator knows the studio's limits; describe what happens.
- **A stock story no footage can tell.** Discovered at C.4c, after the script is locked.
- **Off-model characters.** A mascot that was calm in campaign 1 panics in campaign 3.
- **The product as the punchline of an ad.** The story turns into a pitch and the viewer leaves.
- **Editing a locked story.** The animatic and the review check different versions.

## Handoff

Locked stories → `animator` (`animate`) for animated IDs, and `video-producer`
(`produce-video`) for all of them. The copywriter writes captions and titles for the same IDs in
`write-copy`.
