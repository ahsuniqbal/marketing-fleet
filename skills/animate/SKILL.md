---
name: animate
description: Turn a locked story or script into a campaign's animated clips — a shot list, scene scripts built on the client's Blender studio, a low-cost animatic for user approval, then final headless renders of every shot in every ratio the brief asks for, checked frame by frame and logged. Also renders new mascot poses when graphic-designer requests one. Use at stage C.4c for deliverables whose video mode is `animation`, after the script is locked.
---

# Animate

**Stage:** C.4c · **Agent:** animator
**Reads:** `campaigns/NN/creative-brief.md`, `campaigns/NN/copy/scripts/<id>.md` (locked),
`foundation/story-bible.md`, `foundation/brand-kit/tokens.json`, `studio/animation/README.md`,
`playbook.md`, `CONVENTIONS.md` (Animation & story, Render settings, safe zones, Video length)
**Writes:** `campaigns/NN/animation/shotlist.md` (template: `templates/campaign-shotlist.md`),
`studio/animation/campaigns/NN/<id>_sh<NN>.py`, `campaigns/NN/animation/animatic/<id>.mp4`,
`campaigns/NN/animation/clips/<id>-sh<NN>-<WxH>.mp4`, `campaigns/NN/animation/assets.md`

## Why an animatic gate

A final render costs minutes per second of video, and a staging mistake found in review costs
all of them again. The animatic shows timing, staging, and the story's turn at a tiny fraction of
the cost. While CONVENTIONS sets the animatic gate to `every`, no shot is final-rendered until
the user approves the animatic for that deliverable.

## Scope

Only deliverables whose **Video mode** is `animation` (or the animated parts of a `hybrid`).
You deliver clean clips — no text, captions, VO, music, or end card. `video-producer` assembles
them in Remotion with `produce-video`.

## Procedure

1. **Locked script only.** Check `Status: locked`. Before lock you may only rough out the shot
   list and block scenes; do not render anything final.
2. **Shot list.** Break the script's scenes into shots: shot number, time range, what happens,
   characters and props, setting, camera (framing and move), look (3D or 2D, from the brief or
   the CONVENTIONS default), where the script's on-screen text will sit (keep that area clean),
   and an estimated render time. Totals match the brief's duration.
3. **Ratios.** For each ratio the brief asks for, decide per shot: a separate camera framing
   (preferred for 9:16 vs 16:9), or one wider render reframed in Remotion. Never a blind centre
   crop. Keep action inside the CONVENTIONS safe zones of every platform the ID goes to.
4. **Build scenes.** One script per shot in `studio/animation/campaigns/NN/`, importing the
   client helpers and the bible's characters. With the MCP connected, build and `look` live, then
   fold every change back into the script. Characters stay on-model.
5. **Animatic.** Render every shot cheaply — low samples, key frames only, or the Workbench
   engine — and join them to the script's timing with `ffmpeg` into
   `animation/animatic/<id>.mp4`. Add a draft VO or the scene text as a burned-in slate only in
   the animatic, so the user can follow it.
6. **🚦 Animatic gate.** Show the user the animatic with the shot list. Record
   `user-approved (<name>, <date>)` in `shotlist.md`, or the changes asked for. Repeat until
   approved. Story changes go back to `story-writer` (unlock and re-lock), not into the shots.
7. **Final render.** Run `scripts/render.sh` for each shot and ratio at the CONVENTIONS samples
   and fps, to `campaigns/NN/animation/clips/<id>-sh<NN>-<WxH>.mp4`. Log render minutes per shot
   in `shotlist.md`.
8. **Self-check by eye.** Extract frames every second plus the first and last
   (`ffmpeg -i <clip> -vf fps=1 campaigns/NN/animation/frames/<id>-sh<NN>/%03d.png`) and look at
   them: characters on-model, token colours, no flicker or popping, no intersecting geometry, safe
   zones clear, clean area for text. Fix in the script and re-render — never patch an MP4.
9. **Asset log.** Every imported or generated model, texture, or HDRI in `animation/assets.md`
   with source, licence, and credits; the running render minutes and credit total against the
   CONVENTIONS budget.
10. **Hand over.** Tell `video-producer` the clips are ready, with the shot order and any reframe
    notes.

## Mascot pose on request

When `graphic-designer` needs a pose that `foundation/brand-kit/mascot/` does not have: render it
from the mascot script as a transparent PNG at 2048 px on the long side, in the client's default
look, to `brand-kit/mascot/<pose>.png`, and add the pose script to
`studio/animation/characters/`. Never redesign the mascot to fit a layout.

## Checklist

- [ ] Script locked before any final render
- [ ] Shot list totals match the brief's duration; render time estimated
- [ ] Each ratio framed deliberately; no blind centre crop
- [ ] Every shot is a script in the repo; nothing only in the live session
- [ ] Animatic approved by the user and recorded (while the gate is `every`)
- [ ] Clips named `<id>-sh<NN>-<WxH>.mp4`, CONVENTIONS fps, H.264
- [ ] Frames looked at; characters on-model; safe zones and text areas clear
- [ ] Assets, licences, credits, and render minutes logged
- [ ] video-producer notified with shot order

## Failure modes

- **Final render before the animatic gate.** A staging change costs the whole render again.
- **Story fixes made in the shots.** The script and the video disagree at review.
- **Off-model mascot.** A different colour or proportion than last campaign; review fails it.
- **Text baked into the 3D.** A typo means a re-render instead of a seconds-long Remotion fix.
- **Action under the platform UI.** The payoff happens behind TikTok's buttons.

## Handoff

Clips → `video-producer` (`produce-video`) for text, captions, VO, music, and the end card. Then
`brand-reviewer` at C.6.
