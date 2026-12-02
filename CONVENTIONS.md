# Conventions

Every agent in this fleet reads this file before producing anything. It lives at the root of
each client's repository — one client, one repo, one `CONVENTIONS.md`.

Keep one filled master copy for your agency (agency, platforms, sizes, gates) outside any client
repo and point `MARKETING_FLEET_CONVENTIONS` at it; `/onboard` copies it into each new client repo
and fills the **Client** table. Edit a client's copy freely — it only affects that client.

If a field says `TBD`, agents must ask rather than guess.

## Client

| Field | Value |
|---|---|
| Client name | TBD |
| Client slug | TBD (kebab-case; used in UTMs and commit messages, e.g. `acme`) |

## Agency

| Field | Value |
|---|---|
| Agency name | TBD |
| Working languages | TBD (e.g. English, Urdu) |
| Default currency | TBD |
| Default timezone | TBD |
| Client communication language | TBD |

## Platforms in scope

Delete the rows you do not serve. Agents never plan deliverables for a platform not listed here.

YouTube is split in two because the work is different: Shorts reuse the vertical short-form
video made for Reels and TikTok; long-form YouTube needs its own script, edit, thumbnail, title,
description, and chapters. Both use `platform: youtube` in `calendar.csv` and `utm_source=youtube`;
the `format` column (`reel` or `video`) tells them apart. Paid YouTube runs through Google Ads.

| Platform | Organic | Paid |
|---|---|---|
| Instagram | yes | yes |
| Facebook | yes | yes |
| TikTok | yes | yes |
| YouTube Shorts | yes | yes |
| YouTube (long-form) | yes | yes |
| LinkedIn | yes | yes |
| Google Search | — | yes |
| X | yes | no |

## Creative sizes (px)

Defaults. Platforms change these; verify against current platform help pages once a quarter and
update here — agents read this table, not their memory.

| Placement | Size | Ratio | Safe zone notes |
|---|---|---|---|
| Feed portrait (IG, FB) | 1080×1350 | 4:5 | |
| Feed square | 1080×1080 | 1:1 | |
| Story / Reel | 1080×1920 | 9:16 | keep text out of top ~250px and bottom ~340px |
| TikTok video | 1080×1920 | 9:16 | as Reel, plus right ~140px (action buttons); bottom ~420px under caption |
| YouTube Short | 1080×1920 | 9:16 | as Reel, plus right ~140px; bottom ~400px under title and channel |
| Vertical short-form, all three | 1080×1920 | 9:16 | one safe area for cross-posting: top 250, bottom 420, right 140, left 60 |
| TikTok cover / Short frame | 1080×1920 | 9:16 | cover text inside the centre 1080×1440 (profile grid crops to 3:4) |
| Carousel slide | 1080×1350 | 4:5 | |
| LinkedIn / link share | 1200×627 | 1.91:1 | |
| YouTube video | 1920×1080 | 16:9 | |
| YouTube thumbnail | 1280×720 | 16:9 | bottom-right ~180×60 hidden by the duration badge; readable at 168×94 |
| YouTube end screen | 1920×1080 | 16:9 | last 5–20 s; keep the element area free of text and faces |
| Display banners | 300×250, 728×90, 160×600, 320×50 | — | |

## Copy limits (characters)

`write-copy` validates against these with its checker script. Recommended limits are where text
stops being truncated; hard limits are where the platform rejects it.

| Field | Recommended | Hard |
|---|---|---|
| Meta primary text | 125 | — |
| Meta headline | 27 | — |
| Meta description | 27 | — |
| Google RSA headline | — | 30 |
| Google RSA description | — | 90 |
| Google RSA path | — | 15 |
| LinkedIn intro text | 150 | 600 |
| LinkedIn headline | 70 | 200 |
| Instagram caption | 125 visible | 2200 |
| Instagram hashtags | 3–5 | 30 |
| TikTok caption | 100 visible | 4000 |
| TikTok hashtags | 3–5 | — |
| TikTok ad text | — | 100 |
| YouTube title (long-form) | 60 visible | 100 |
| YouTube Short title | 40 visible | 100 |
| YouTube description | 150 visible above "more" | 5000 |
| YouTube hashtags (description) | 3 | 60 (more and YouTube ignores all of them) |
| YouTube tags | — | 500 total |
| Google video ad headline (Demand Gen) | — | 40 |
| Google video ad long headline | — | 90 |
| Google video ad description | — | 90 |
| X post | — | 280 |
| Email subject | 45 | — |

To change limits for the checker, put a `copy-limits.json` at the client repo root (see
`skills/write-copy/scripts/check-copy-limits.mjs` for the keys).

## Video length (seconds)

Platform maxima change; verify quarterly. The brief's duration is a choice inside these, made
from `social-research.md` and the playbook — not the maximum.

| Placement | Typical | Maximum | Notes |
|---|---|---|---|
| Instagram / Facebook Reel | 15–45 | 180 | |
| TikTok | 15–60 | 600 (in-app upload) | |
| YouTube Short | 15–60 | 180 | a Short over 60 s with an active Content ID claim is blocked |
| YouTube long-form | 480–900 | — | chapters need ≥3 timestamps, first at 0:00, each ≥10 s |
| TikTok in-feed ad | 9–30 | 60 | |
| YouTube in-stream ad (skippable) | 15–60 | — | hook and brand before the 5 s skip |

## Render settings

| Field | Value |
|---|---|
| Static creative scale | 2 (use 3 for print or hero assets) |
| Static format | PNG; JPG at quality 90 only where a platform file-size limit forces it |
| Video fps | 30 |
| Video codec | H.264, AAC audio |
| Loudness target | -14 LUFS (social), -16 LUFS (podcast/long form) |
| Captions | burned in for social cuts; `.srt` delivered alongside |
| Long-form YouTube captions | **not** burned in; upload the `.srt` as a caption track |
| Cross-posting | upload the clean render to each platform — never a file carrying another platform's watermark |
| Music on TikTok business accounts | only TikTok's Commercial Music Library or licensed stock; trending sounds are not licensed for brands |

## Tools and credit budgets

| Tool | Key env var | Budget rule |
|---|---|---|
| Apify | `APIFY_TOKEN` | max 50 posts per profile, 10 profiles per run; estimate cost before each run |
| ElevenLabs | `ELEVENLABS_API_KEY` | only on a locked script; drafts use Kokoro or macOS `say` |
| Pexels | `PEXELS_API_KEY` | — |
| Pixabay | `PIXABAY_API_KEY` | — |
| Unsplash | `UNSPLASH_ACCESS_KEY` | — |
| Google Analytics | `GOOGLE_APPLICATION_CREDENTIALS`, `GOOGLE_PROJECT_ID` | read-only |

Optional tools enabled for this client (agents use none of these unless listed): TBD
(e.g. Figma MCP, Canva MCP, fal.ai, Semrush)

## Animation & story

Opt-in per client. `client-intake` asks the three questions at F.0; the answers go here. With
everything off, the pipeline runs without `story-writer` and `animator`. Turning something on
later: change it here, then run the matching foundation stage on demand (`story-bible`,
`animation-foundation`) with its own gate.

| Field | Value |
|---|---|
| Animated videos | TBD (yes / no) |
| Story in videos — default | TBD (animated / stock / both / none). The creative brief sets `Story: yes/no` per deliverable; this is only the default it starts from |
| Mascot | TBD (yes / no). If yes, the creative brief asks the user `Mascot: yes/no` for every deliverable |
| Default animation look | TBD (3d / 2d) — the creative brief may override per deliverable |
| Blender | TBD (path and version, 4.2+; filled by `animation-foundation`) |
| Render engine | Eevee (Cycles only for a hero shot named in the creative brief) |
| Final render samples | 64 |
| Animatic gate | every (the user approves each animated deliverable's animatic before final render; set to `off` only when the user decides it is no longer needed) |
| Asset import (Poly Haven, Sketchfab, Poly Pizza) | TBD (allowed / not allowed) — licence logged per asset |
| 3D generation | TBD (not allowed / allowed up to <n> credits per month) — ask the user before each use |

Stages this turns on:

| Setting | Stage | Agent |
|---|---|---|
| Story on, or mascot yes | F.2c `story-bible`; C.4a `write-story` for `Story: yes` deliverables | story-writer |
| Animated videos yes, or mascot yes | F.3d `animation-foundation`; C.4c `animate` for `animation` deliverables and mascot poses | animator |

## Naming

- Clients: one git repository per client; the client slug is set in the **Client** table above
- Campaigns: `campaigns/NN-<kebab-slug>/`, `NN` zero-padded in roadmap order
- Deliverable IDs: `<campaign NN>-<format>-<seq>`, e.g. `03-reel-01`, `03-static-04`, `03-search-01`,
  `03-video-01`. `reel` means any vertical short-form video — one `reel` ID cross-posts as an
  Instagram/Facebook Reel, a TikTok, and a YouTube Short. `video` means horizontal long-form
  (YouTube); its thumbnail is a render of the same ID (`03-video-01-1280x720.png`)
- Render files: `<deliverable-id>-<WxH>[-v<variant>].<ext>` — pixel size, never a ratio, e.g.
  `03-reel-01-1080x1920.mp4`, `03-static-04-1080x1350-v2.png`. One name per file; never render the
  same size under two names
- UTM: `utm_source=<platform>`, `utm_medium=<paid_social|cpc|organic_social|email>`,
  `utm_campaign=<client slug>-<NN>-<slug>`, `utm_content=<deliverable-id>[-v<variant>]`

## Approval gates

Who signs off at each 🚦 for this agency: TBD (e.g. account lead for internal gates; client
contact for client gates). Record every sign-off with a name and a date in the stage's document.

## Git

- `campaigns/*/video/raw/` and render intermediates are gitignored; final renders are
  committed or stored at: TBD
- Commit after every stage with `<stage>: <what>`, e.g. `C.3: freeze creative brief` — the repo
  already names the client
