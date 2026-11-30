---
name: ps1-explainer
description: "End-to-end 9:16 PS1 acting-out explainer (25-35 s) on your own recorded voiceover: a low-poly PlayStation 1 version of you plus a blocky orange mascot act out each step of the workflow you describe, one generated clip per scene, swipe-left between scenes, PS1-menu overlays, 2-word captions and a comment-keyword CTA. Use when a creator asks for a PS1 edit, PS1 explainer, cartoon PS1 or a PS1 acting-out version of a voiceover take."
metadata:
  version: "1"
  group: "Editing"
  title: "PS1 Acting-Out Explainer"
  beta: "true"
---

# PS1 Acting-Out Explainer

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/ps1-explainer` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your voiceover take**: 25-35 s of you explaining a workflow in steps, ending on "comment <KEYWORD> and I'll send
  it over". Your real voice, recorded (a phone voice memo is fine).
- **Your PS1 character**: one or more PS1-style stills of you, made from your own photos (see below). Save the hero
  still as `work/characters/ps1_hero.jpg`. The pack ships no character of a real person.
- **The mascot ref** (shipped): `skills/ps1-explainer/assets/characters/claude_mascot_ref.jpg`, the blocky orange
  mascot. You can swap in your own mascot as long as it has no mouth.
- **A Higgsfield account connected as an MCP server** in your agent (stills with `nano_banana_pro`, clips with
  `magi_2`, fallback `kling3_0`). The credits come from your Higgsfield plan.
- The style was tuned on the stack above; any image / image-to-video model works if it holds the PS1 look and the
  no-mouth rules, but expect more regenerations.

The overall style: the PS1 look is locked to `scripts/render_v6.py` + `scripts/overlays6.py`. Worked examples are in
`scripts/specs/` (ADS, DM, CLIP, PIPELINE): copy one rather than starting from scratch.

### Make your PS1 character (once)

Use `nano_banana_pro` (9:16) with 2-4 clear photos of yourself as `image_references`:

```
1997 PlayStation 1 game character render of the person in the references: chunky faceted low-poly 3D, low-res
pixelated textures, flat shading, bright clean colours. Full body, standing, three-quarter view, mouth closed,
neutral background. Keep <your signature look: hat / hair / top / glasses / beard>. NO grain, NO noise, NO
scanlines, NO dithering, NO text.
```

Pick the one that reads as you at a glance, save it as `work/characters/ps1_hero.jpg`, upload it with the Higgsfield
`media_upload` tool and note its id. Optional extra poses (holding a blaster, at a phone wall) help reuse later. Use
only photos of yourself, or of someone who agreed to it.

## Critical

- **Real voice only.** Use your own recorded take, never TTS. Transcribe with `lib/words.py` (through
  `scripts/prep_take.py`). The CTA keyword is the word you say.
- **25-35 s** (the sweet spot for Instagram). Pick takes that land there. Never add words you didn't say.
- **Acting out, never lip sync.** Lip sync on a PS1 character looks bad, so the character acts the line out instead.
  - Your character appears from behind, over the shoulder, in side profile with the mouth closed, full body, or as first-person hands.
  - No talking-mouth close-ups. If a generated clip has them "talking", regenerate it with "MOUTH CLOSED".
  - A desk scene may show the face with the mouth closed. Overlays never cover it.
- **The mascot has NO mouth**, ever: ^ ^ eyes, or > < for excitement. MAGI sometimes adds a mouth after about 1.2 s. Grid every clip and regenerate if it does.
- **One idea = one SCENE = one continuous clip.**
  - The clip plays straight through all the words of that scene at 1.0-1.3x speed.
  - No cutting between parts of the same clip, no reusing a clip, no loops or reverses.
  - Generate each clip at least `duration*speed + 0.4 s` long.
  - The renderer asserts all of this. A banked clip is OK only if it fits that exact scene.
- **Transitions:** the same clean SWIPE LEFT, only at scene boundaries (scenes - 1 swipes, usually 6-9). It runs 0.27 s, stretched up to 0.45 s only when the two scenes differ a lot in brightness. No whips, punch-ins, zoom transitions, shake or blur.
- **No flashing (epilepsy).**
  - No white hit flashes, strobes, blinking UI or brightness pops.
  - The flash guard flattens pulses to within 4% of a 6-frame median.
  - `flash_check` fails the render if any frame-to-frame brightness change exceeds 10% or there are more than 3 flashes per second.
- **No pops.** Captions just appear (2-word Luckiest Guy). Overlays fade in over 0.15 s or open like a PS1 menu (vertical grow), with no spring or overshoot.
- **Face-safe overlays.**
  - Each spec has `FACES`: your character's head plus the mascot's face, per scene, in output pixels.
  - Measure them on a gridded 3-frame strip of each clip.
  - `face_check` fails the render if any overlay pixel (step panel and CTA included) lands in a box.
  - Use `STEP_X` to move the step panel when a head sits top-left.
- **PS1 look.** The low-poly art does most of the work, plus `ps1_look.ps1()`: 270x480 internal resolution, 15-bit colour, nearest-neighbour upscale, picture held at 15 fps. NO grain, scanlines, noise or dithering.
- **Overlays tell the workflow.**
  - A STEP n/N panel per workflow step, real logos (`assets/logos`), PS1-menu UI cards, counters and arrows, one hero overlay per beat.
  - Counters are illustrative unless the take states the number (125,000 views, 50 accounts).
  - Cover a generated scoreboard or sign that shows a different number.
  - Add your own logos as PNGs in `skills/ps1-explainer/assets/logos/<name>.png` and use them by name (`tile("<name>")`, `card(..., icon="<name>")`).
- **Frame 0 moving, first word ~0.04 s, -14 LUFS, video and audio start_time 0, inside the IG safe zone (y 250-1570).** These are all checked or enforced by the renderer.
- Publish only when you say so, through Creator OS (see "Post it").

## Pipeline

Pick a project name, e.g. `my-video`. Everything for it lives in `work/my-video/` (`audio/`, `clips/`, `renders/`).

1. **Take.** `python3 skills/ps1-explainer/scripts/prep_take.py <your take file> work/my-video`. It transcribes,
   cuts every pause to 70 ms with a 40 ms lead, normalises to -14 LUFS and writes `audio/voice.wav` +
   `audio/words.json` (`[{raw, s, e}]`), then prints every word with its index (you need the indices next).
2. **Scene plan.** Run `python3 skills/ps1-explainer/scripts/scene_plan.py work/my-video/audio/words.json --breaks <word idx,...>`
   and iterate until there are 7-10 scenes of 1.5-4.5 s, each one acting out its line. The first scene is a strong
   action intro, varied per video: blaster, hammer, kick, cannon, stage reveal. It prints the clip length to
   generate per scene, a credit estimate and an EDL skeleton.
3. **Stills.** Use `nano_banana_pro` (2 credits) with your PS1 hero still + the mascot ref. The templates are in
   `skills/ps1-explainer/templates/prompts.md`. Look at every still and regenerate any that have text or a mouth.
4. **Clips.** Use `magi_2` with the still as `start_image`, `generate_audio: false`, length from the plan (4 s = 10
   credits). If moderation keeps failing, fall back to `kling3_0` std (5 credits). Download each clip into
   `work/my-video/clips/<scene>.mp4` and grid it (start / mid / end frame).
5. **Spec.** Copy `skills/ps1-explainer/scripts/specs/spec_dm.py` to `spec_my_video.py` in the same folder. Set
   `project("my-video")`, `KEYWORD`, `CLIPS`, `EDL` (from the planner), `STEPS`, `FACES` (measured), `CTA` placement
   and `build()` overlays (word-timed, all clear of `FACES`).
6. **Render:** `python3 skills/ps1-explainer/scripts/render_v6.py --spec skills/ps1-explainer/scripts/specs/spec_my_video.py --sheet`.
   It prints every scene, the FLASH CHECK and the FACE CHECK, and writes into `work/my-video/renders/`: `final.mp4`,
   `sheet.jpg` (one row per scene: start/mid/end), `timeline.json`, `flash_check.json` and `face_check.json`.
7. **Look** at the sheet: your character reads as you, PS1 on every scene, no mouths, no overlay on a face, the
   action matches the words. The deliverable is `work/my-video/renders/final.mp4`.

`PS1_BANK` (default `work/` under the pack root) is where `project()` looks for project folders; point it elsewhere
to keep your clip bank outside the pack.

## Example commands

```bash
cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"
python3 skills/ps1-explainer/scripts/prep_take.py takes/pipeline.m4a work/e4-pipeline
python3 skills/ps1-explainer/scripts/scene_plan.py work/e4-pipeline/audio/words.json --breaks 12,19,36,46,54,61,78,89
python3 skills/ps1-explainer/scripts/render_v6.py --spec skills/ps1-explainer/scripts/specs/spec_pipeline.py --sheet
ffmpeg -hide_banner -i work/e4-pipeline/renders/final.mp4 -af ebur128 -f null - 2>&1 | grep "I:"
```

## Post it

Only when you say so. Upload `work/<project>/renders/final.mp4` with the Creator OS MCP `upload_media_from_url` /
`create_upload_link` (or `POST https://api.creatoros.ca/v1/media` with your `CREATOROS_API_KEY`), then publish with
MCP `create_post` (or `POST /v1/posts`). For the comment-keyword CTA, set up a Creator OS comment-to-DM automation on
the same keyword.

## Cost

About **100-130 Higgsfield credits per 25-35 s video**: roughly 8-10 stills (2 each) plus 8-10 MAGI clips (10-13
each). It falls as your bank grows, because hero stills, common action clips and your identity refs get reused.
Rendering is local, about 40 s per video.

## Files

- `scripts/prep_take.py`: raw take to `audio/voice.wav` + `audio/words.json` (70 ms gaps, 40 ms lead, -14 LUFS).
- `scripts/render_v6.py`: the renderer (scene EDL, swipe-left, PS1 pass, captions, overlays, CTA, flash guard + check, face check, audio mix at -14 LUFS, per-scene sheet).
- `scripts/ps1_look.py`: the PS1 pass and shared constants (paths are skill-relative).
- `scripts/overlays_base.py`, `scripts/overlays6.py`: PS1-menu overlay kit (box / tile / card / counter / stamp / arrow / thin ring) plus the ADS beat sheet.
- `scripts/specs/`: one spec per video. `spec_common.py` has `PS1_BANK`, `project()`, `clips()`, `Sheet` and the `big_counter` helper.
- `scripts/scene_plan.py`: the scene planner and credit estimate.
- `templates/prompts.md`: still and clip prompt templates.
- `assets/`: mascot ref, logos, Press Start 2P, SFX (whip, hit, menu blip). Your character stills go in `work/characters/`.
- Captions come from the sibling skill `split-animated-talking-head/templates` (`kev_devices`, `light_fx`), which ships in the same pack. Override the folder with `PS1_TEMPLATES`.
