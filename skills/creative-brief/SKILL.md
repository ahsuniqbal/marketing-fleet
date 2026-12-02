---
name: creative-brief
description: Author and freeze the campaign's creative brief — message hierarchy, tone, visual direction, and a deliverables table keyed by deliverable ID with format, size, duration, message, CTA, owner, variants, and due date. Use at stage C.3, after strategy and calendar are approved. This document is what lets copy, design, video, and ads work in parallel.
---

# Creative brief

**Stage:** C.3 · **Agent:** campaign-strategist
**Reads:** `playbook.md`, `campaigns/NN/strategy.md`, `campaigns/NN/calendar.csv`,
`campaigns/NN/brief.md`, `foundation/brand-strategy.md`, `foundation/voice-guide.md`,
`foundation/brand-kit/brand-kit.md`, `studio/creatives/` and `studio/video/` template lists,
`CONVENTIONS.md`
**Writes:** `campaigns/NN/creative-brief.md` (template: `templates/campaign-creative-brief.md`)

## Why freeze

C.4 runs four agents at once: copywriter, graphic-designer, video-producer, performance-marketer —
plus story-writer and animator when CONVENTIONS "Animation & story" turns them on.
They can only work in parallel if they agree on what is being made. The frozen deliverables table
is that agreement — the marketing equivalent of a frozen API contract. After the freeze, any
change goes through `amend-brief`. No exceptions, no "small tweaks" in chat.

## Procedure

1. **Lift every deliverable from the calendar.** Each unique `deliverable_id` in `calendar.csv`
   becomes one row. Add ad-only deliverables (search ads, extra paid variants) that have no
   organic slot. Nothing appears here that is neither scheduled nor in the ads plan.
2. **Fill every column.**
   - **Placement / size** — from CONVENTIONS "Creative sizes"; list every ratio to render
   - **Duration** — for video, in seconds; must suit the placement and sit inside CONVENTIONS
     "Video length". A `reel` cross-posted to all three short-form platforms uses the shortest
     platform maximum among them
   - **Message** — one line, from the message hierarchy
   - **CTA** — exact wording, or the copy field that will carry it
   - **Owner** — the producing agents; copy owner always listed for anything with words
   - **Variants** — what varies and how many (e.g. "3 headlines", "2 hooks"); this sets the A/B
     test surface `ads-plan` builds on
   - **Due** — leaves time before C.6 review for up to three review runs
3. **Message hierarchy.** Primary message, support points, proof, CTA. Proof cleared against the
   claims policy — anything not cleared is removed, not softened.
4. **Copy needs.** Per ID, the exact field keys from `templates/campaign-copy.md` the copywriter
   must deliver, and whether a script is needed.
5. **Video mode.** Per video ID: motion, footage, or hybrid; footage source and arrival date;
   voiceover yes/no; which platforms it cross-posts to; and where the music comes from. A video
   going to TikTok from a business account needs Commercial Music Library or licensed stock
   music — not a trending sound. Footage that has not arrived blocks that ID — say so.
   - **Long-form YouTube** (`video`) is a bigger unit of work: script, edit, a thumbnail (owner
     graphic-designer, 2 variants for YouTube's thumbnail test), and copy for title, description
     with chapters, and tags. Budget its due date accordingly — usually footage or hybrid mode.
   - **Animation** is a fourth mode, available only if CONVENTIONS **Animation & story** has
     animated videos on. Name the look (3d / 2d; default from CONVENTIONS). Owners:
     `animator` (clips) + `video-producer` (assembly) + `copywriter` (captions). Animated
     deliverables take the longest in C.4 — shot list, animatic gate, render — so give them the
     earliest script date and the latest due date the review time allows.
6. **Story and mascot — ask the user, per deliverable.** Only when CONVENTIONS turns them on.
   - **Story** (story on): for every video deliverable, propose `yes` or `no` starting from the
     CONVENTIONS default, and ask the user to confirm or change each one. `Story: yes` means
     `story-writer` writes and locks its script (`write-story`); `Story: no` means `copywriter`
     does (`write-script`). Story on a stock-footage video (`motion` mode) is allowed only if
     CONVENTIONS lists stock or both; on an `animation` video only if it lists animated or both.
   - **Mascot** (mascot yes): ask the user, deliverable by deliverable — videos and statics — 
     whether the mascot appears. Never assume it from the previous campaign. `Mascot: yes` on a
     static adds graphic-designer's use of a pose from `brand-kit/mascot/`; on a video, the
     story or script must include it.
   Record each answer in the deliverables table. A `Story` or `Mascot` cell left blank is a gap,
   and the brief does not freeze with gaps.
7. **Visual direction.** Name the existing templates to use. A new template is allowed only with a
   reason; it is built inside `produce-creatives` and goes in the playbook at close.
8. **Ad-account export templates.** If the ads plan has paid placements, check for
   `ads/templates/meta-export.csv`, `ads/templates/tiktok-template.*`, and
   `ads/templates/google-editor-export.csv` — for the paid platforms in scope (`ads-export`
   cannot build import files without them). If absent, add a client/user ask to the brief's open
   items with a due date before C.5, so it is not discovered at the approval pack.
9. **Freeze.** Set `Frozen: <date>`, add an empty Changelog, get approval, and tell every C.4
   agent the brief is frozen — including story-writer and animator when they have deliverables.

## Checklist

- [ ] Every calendar `deliverable_id` has exactly one row; no orphans either way
- [ ] Every size exists in CONVENTIONS "Creative sizes"
- [ ] Every row has owner, variants, and due date
- [ ] Message hierarchy has one primary message
- [ ] All proof cleared against the claims policy
- [ ] Copy field keys listed per deliverable
- [ ] Video mode, footage status, cross-post platforms, and music source listed per video deliverable
- [ ] Every long-form `video` has a thumbnail row owner and title/description/tags copy needs
- [ ] Animation mode used only if CONVENTIONS turns it on; look named; due date allows the animatic gate
- [ ] Story on: every video row has `Story: yes/no`, confirmed by the user
- [ ] Mascot on: every row has `Mascot: yes/no`, asked of the user for this campaign
- [ ] Templates named; any new template justified
- [ ] Ad-account export templates present, or requested with a due date before C.5
- [ ] `Frozen:` date set and Changelog section present
- [ ] Every C.4 agent with a deliverable notified

## Failure modes

- **Freezing with gaps.** "TBD" in a row means two agents guess differently.
- **No variants column.** `ads-plan` has nothing to test.
- **Due dates with no review time.** C.6 has up to three runs; plan for them.
- **Footage assumed.** Video blocked mid-C.4 waiting for client files.
- **Changing the brief in chat.** Use `amend-brief`.

## Handoff

🚦 Brief frozen. C.4 starts in parallel: `write-story` (story-writer, `Story: yes` IDs),
`write-script` then `write-copy` (copywriter), `produce-creatives` (graphic-designer),
`animate` (animator, `animation` IDs), `produce-video` / `edit-footage` (video-producer),
`ads-plan` (performance-marketer).
