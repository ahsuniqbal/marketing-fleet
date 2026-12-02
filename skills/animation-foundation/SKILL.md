---
name: animation-foundation
description: Set up the client's Blender animation studio — brand helpers that read tokens.json, a 3D look and a 2D look (toon shading, Line Art, flat colour), reusable motion helpers, the mascot and recurring characters built from the story bible's look briefs, a headless render script, mascot pose renders for the brand kit, and sample clips for the client gate. Use at stage F.3d, after the brand kit and story bible, in parallel with design-templates and video-foundation, only when CONVENTIONS "Animation & story" turns animation or a mascot on.
---

# Animation foundation

**Stage:** F.3d · **Agent:** animator
**Reads:** `CONVENTIONS.md` (Animation & story, Render settings, Creative sizes),
`foundation/brand-kit/tokens.json`, `foundation/brand-kit/brand-kit.md`,
`foundation/brand-kit/logos/`, `foundation/story-bible.md` (mascot, characters, settings,
Production limits)
**Writes:** `studio/animation/` (`lib/`, `characters/`, `props/`, `campaigns/`, `samples/`,
`scripts/render.sh`, `README.md`); `foundation/brand-kit/mascot/` pose renders if the mascot is on

Every animated shot in every campaign is built from these helpers and characters, so a story in
month six has the same mascot, light, and colour as month one.

## When this runs

- Only if CONVENTIONS **Animation & story** has animation `yes` or mascot `yes`. Otherwise skip.
- Mascot on, animation off: build the helpers, the mascot, and its poses; skip campaign samples.
- On demand later, if the client turns animation or the mascot on after onboarding. Then it gets
  its own gate.

## Before starting

- **Blender.** `blender --version`, or on macOS `/Applications/Blender.app/Contents/MacOS/Blender`.
  Needs 4.2 or later. Record the path and version in `studio/animation/README.md` and in
  CONVENTIONS. If missing, stop and ask the user to install it.
- **Blender MCP.** If its tools are available, call `get_addon_status` and `get_scene_info`, and
  use it to build and `look`. If not, work headless and inspect rendered stills with the Read
  tool. Say which mode you are in.

## Rules for every script

- **Reproducible.** Every scene, character, and prop is a Python script. The live MCP session is a
  workbench; nothing ships that exists only there.
- **Colours from tokens.** `lib/` loads `tokens.json` and converts sRGB hex to linear (Blender
  colour inputs are linear). A value not in the kit (wood tone, light energy) is a named constant
  marked `DEFAULT` and is reviewed at the gate.
- **Version-safe.** Find shader nodes by `type` (`n.type == "BSDF_PRINCIPLED"`), never by name —
  names are localised. Never hardcode an enum: set the render engine, view transform, and Grease
  Pencil options inside `try/except TypeError` with a fallback (`BLENDER_EEVEE_NEXT` →
  `BLENDER_EEVEE`; `AgX` → `Filmic`). Check `hasattr` before setting a property that was renamed
  between versions.
- **No text in 3D.** On-screen text, captions, logos, and the end card are added in Remotion by
  video-producer, from tokens. A logo on a prop is allowed only if `brand-kit.md` allows it.

## Procedure

1. **Folder.** `studio/animation/` with `lib/`, `characters/`, `props/`, `campaigns/`,
   `samples/`, `scripts/`, and `out/` (gitignored). Name the helper module after the client slug
   with every hyphen turned into an underscore — Python cannot import a hyphenated name — e.g.
   slug `acme-toys` → `lib/acme_toys3d.py`, imported as `import acme_toys3d as L`. Scene scripts
   add `lib/` to `sys.path` before the import.
2. **Core helpers** in `lib/`:
   - `args()` — `--out`, `--frames`, `--size WxH`, `--samples`, `--style 3d|2d` after `--`
   - `reset(args)` — empty factory scene, size, fps from CONVENTIONS, engine (Eevee by default),
     colour management, PNG output path, world colour from tokens
   - `hex_lin()`, `brand(token)`, `material()`, and the materials the look briefs need (painted
     wood, plush, plastic, paper)
   - Staging: `backdrop()` (seamless sweep, no horizon line), `studio_lights()` (key, fill, rim;
     energies `DEFAULT`), `camera()` with depth of field, `focus_empty()`, `look_at()`
   - Motion: easing functions, `key_drop()` (fall, squash on landing, settle), `key_path()` (eased
     moves between keyframes), `key_pop()` (scale in with overshoot), `key_wobble()`, and an idle
     loop helper
   - `render(scene)` — the full animation, or only the frames listed in an environment variable
     (e.g. `ANIM_FRAMES=40,120`) for a quick look
3. **2D look** as a style switch, not a second pipeline: toon material (diffuse → Shader to RGB →
   constant colour ramp from tokens, or flat emission), Line Art outlines (the Grease Pencil Line
   Art API differs between 4.x and 5.x — feature-detect and record what works in the README), and
   a flat or orthographic camera with no depth of field. `--style 2d` renders any scene this way.
4. **Mascot and characters.** One script per bible mascot or character in `characters/`, with a
   `build()` function that creates it at a known scale, origin on the ground, from the look brief:
   simple shapes, rounded bevels, token colours. Add only the rig its signature move needs — a few
   bones or parented parts and shape keys, never a full character rig. Props the settings need go
   in `props/`. Check each from the front, three-quarter, and side, in both looks.
5. **Mascot poses** (if on). Render 4–6 poses (neutral, signature move, happy, pointing or
   presenting, waving) as transparent PNGs at 2048 px on the long side, in the client's default
   look, to `foundation/brand-kit/mascot/<pose>.png`. Tell `graphic-designer` they exist; the
   brand kit's mascot section is theirs.
6. **Imported or generated assets** only if CONVENTIONS allows the source. Asset search and
   import: record source URL, author, and licence. 3D generation: record the prompt and credit
   cost, and ask the user before each use. Scale from the reported bounding box and place on the
   ground. Log everything in `studio/animation/README.md`.
7. **Render script.** `scripts/render.sh <scene.py> <id> [frames] [samples] [WxH] [style]` runs
   Blender headless, writes PNG frames to `out/<id>/`, and encodes
   `ffmpeg -framerate <fps> -i out/<id>/f_%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p <dest>.mp4`.
   It prints the render minutes.
8. **Samples** (animation on). One 4–6 s sample per look, at 1080×1920, with the mascot or main
   character doing its signature move, to `samples/`. Hand them to `video-producer`, who adds the
   brand end card for the gate. Record the render time.
9. **README.** Blender path and version, MCP or headless mode, how to run a scene, the quick-look
   command, the two looks, the character list with scripts, `DEFAULT` values awaiting approval,
   render minutes per second of video at default samples, and the asset and licence log.

## Checklist

- [ ] Animation or mascot on; Blender 4.2+ found and recorded
- [ ] Every colour from `tokens.json`; `DEFAULT` values listed for the gate
- [ ] Nodes found by type; engine and enums set with fallbacks
- [ ] 3D and 2D looks render from the same scene script
- [ ] One build script per mascot or character; checked from three angles in both looks
- [ ] Rigs only as complex as the signature moves need
- [ ] Mascot poses rendered to `brand-kit/mascot/`; graphic-designer told
- [ ] Every imported or generated asset logged with source, licence, and credits
- [ ] Render script encodes H.264 at the CONVENTIONS fps and prints render minutes
- [ ] A sample per look rendered (animation on); render time recorded
- [ ] Nothing in `out/` committed; scripts, poses, and samples are

## Failure modes

- **Scene built only in the live session.** Blender closes; the shot cannot be re-made for a fix.
- **Colours set in sRGB.** Everything renders washed out or too dark against the brand kit.
- **Node lookup by name.** Works on this machine, breaks on a localised Blender.
- **Over-rigging.** A day on a full rig for a mascot that only hops and blinks.
- **Cycles by default.** Minutes per frame; one reel takes a night. Eevee unless a hero shot needs it.

## Handoff

🚦 Samples, the mascot, and its poses go to the F.3 gate with the brand kit and templates. Then
`campaign-roadmap` at F.4.
