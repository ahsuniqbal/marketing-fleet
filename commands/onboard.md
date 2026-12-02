---
description: Run Phase A for a new client — intake, market and social research, brand strategy and voice, brand kit, creative and video templates, and the campaign roadmap.
argument-hint: <client name> [client notes, call transcript, or file path]
---

Run **Phase A — Onboarding** for: $ARGUMENTS

Once per client, before any campaign work.

## One client, one repository

Each client lives in its own git repository, with this plugin installed there. Run `/onboard`
from the root of that client's repository — never from an agency-wide folder holding several
clients, and never from inside this plugin. Every path in this fleet (`foundation/`,
`campaigns/`, `studio/`, `playbook.md`, `CONVENTIONS.md`) is relative to the client repo root.

## Before starting

1. **Check the repo.** Confirm the working directory is a git repository (`git rev-parse
   --show-toplevel`) and that you are at its root. If it is not a repo, offer to run `git init`.
2. **Pin the plugin to the repo.** If `.claude/settings.json` lacks them, merge in the
   `extraKnownMarketplaces` and `enabledPlugins` entries from `templates/client-repo-settings.json`.
   Anyone who clones the repo and trusts the folder is then prompted to install marketing-fleet.
3. **Conventions.** Read `CONVENTIONS.md` at the repo root. If it does not exist, copy it from
   the agency's filled master copy at `$MARKETING_FLEET_CONVENTIONS` if that variable is set and
   the file exists, otherwise from this plugin's `CONVENTIONS.md`. Fill the **Client** table
   (name, and the kebab-case slug used in UTMs and commit messages) from $ARGUMENTS. If a field
   this phase depends on says `TBD` (agency languages, platforms in scope, approval gates),
   **ask the user** before F.0. Do not guess.
4. **Folders.** Create `foundation/`, `campaigns/`, and `studio/` at the repo root if absent.
5. **Git hygiene.** If the repo's `.gitignore` lacks the rules in `templates/client-repo.gitignore`,
   append them. Raw footage must never be committed. If the repo has no `.gitattributes`, copy
   `templates/client-repo.gitattributes` there; if it has one, append any missing lines. This
   stores PNG, JPG, and audio/video renders in Git LFS. Check `git lfs version`; if Git LFS is
   missing, tell the user to run `brew install git-lfs && git lfs install` before the first
   commit of media.
6. Copy the relevant file from `templates/` as each stage starts.
7. **Keys.** If the repo has no `.env`, copy this plugin's `.env.example` there as `.env` and tell
   the user to fill it and reload it (`set -a; source .env; set +a`) before restarting Claude.
   Check which keys are exported (`APIFY_TOKEN`, `PEXELS_API_KEY`, …). Report missing ones now,
   not when the stage that needs them fails.

## Stages — stop at every gate

| Stage | Agent | Skill | Output |
|---|---|---|---|
| F.0 | `account-manager` | `client-intake` | `foundation/intake.md` |
| 🚦 | — | — | **STOP.** Present open questions. Wait for client answers. |
| F.1a ⟂ | `market-researcher` | `market-research` | `foundation/research.md` |
| F.1b ⟂ | `market-researcher` | `social-research` | `foundation/social-research.md`, `foundation/research/raw/` |
| F.2a | `brand-strategist` | `brand-strategy` | `foundation/brand-strategy.md` |
| F.2b | `brand-strategist` | `voice-guide` | `foundation/voice-guide.md` |
| F.2c ◇ | `story-writer` | `story-bible` | `foundation/story-bible.md` |
| 🚦 | — | — | **STOP.** Client approves positioning, pillars, claims policy, voice, and (if F.2c ran) the story bible. |
| F.3a | `graphic-designer` | `brand-kit` | `foundation/brand-kit/` |
| F.3b ⟂ | `graphic-designer` | `design-templates` | `studio/creatives/` |
| F.3c ⟂ | `video-producer` | `video-foundation` | `studio/video/` |
| F.3d ⟂ ◇ | `animator` | `animation-foundation` | `studio/animation/`, `foundation/brand-kit/mascot/` |
| 🚦 | — | — | **STOP.** Client approves brand kit, template previews, brand intro/outro, and (if F.3d ran) the mascot, poses, and animation samples. |
| F.4 | `account-manager` + `campaign-strategist` | `campaign-roadmap` | `foundation/roadmap.md`, `playbook.md` |
| 🚦 | — | — | **STOP.** Client approves the campaign queue. |

F.1b needs the competitor list from F.1a's first pass; start F.1b as soon as that list exists.
F.3b, F.3c, and F.3d run concurrently after F.3a — all read `tokens.json`.

## ◇ Conditional stages — animation and story

F.0 asks the client three questions (animated videos? story in videos — animated, stock, both, or
none? mascot?). After the client answers, fill CONVENTIONS **Animation & story**. Then:

- **F.2c** runs if story is on (anything but none) or the mascot is yes.
- **F.3d** runs if animated videos are yes or the mascot is yes. It needs Blender 4.2+; the
  Blender MCP is optional (README → Setup). Check `blender --version` before F.3a and report
  a missing install with the other missing tools.
- If all three are off, skip both rows. The rest of Phase A is unchanged.

A client who turns one on after onboarding: update CONVENTIONS, run the matching stage on its
own, and stop for its own approval gate before the next campaign uses it.

## Gates are hard stops

Do not continue past a 🚦 on your own judgment. Unapproved positioning or an unapproved brand kit
costs rework on every campaign that follows.

## On completion

Report: the campaign queue with campaign 1 named, keys still missing, `TBD` fields still open,
and what the user must get from the client before `/campaign` runs.
