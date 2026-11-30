---
name: kb-robo-longform
description: "YouTube Longform Edit V2 (KB-ROBO): the newest long-form YouTube edit. Turns a raw landscape talking-head take into a finished 1920x1080 video on a navy graphite canvas: your face in a big rounded card on the right, and beside it every idea you say animated on the word, with chapter eyebrows, big white headers with one orange accent word, Claude chat UIs, MCP servers, cursor clicks, browsers, flow diagrams, bar races, phones, 3D monitors, mascots, real logos and real B-roll, plus a SCREEN layout for screen recordings. No captions, sound designed, -14 LUFS. Use when you hand over a raw long-form take to edit for YouTube in the newest style. For the original animated look use YouTube Longform Edit V1 (longform-animated-talking-head); not for vertical shorts."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Longform Edit V2"
  beta: "true"
---

# YouTube Longform Edit V2

## What it does

The newest long-form YouTube edit. Hand it a raw landscape take of you talking to camera and it gives back a
finished, upload-ready 1920x1080 video in the KB-ROBO look: a navy graphite canvas, your face in a big rounded card
on the right, and the left side building every idea you say as you say it.

## How it works

1. **Cut**: your take is transcribed word by word, and dead air, ums and restarts are cut out (`filler_cut.py`).
2. **Chapters**: the transcript is split into chapters; each opens on a CHAPTER eyebrow and a big white header
   with one orange accent word.
3. **Animate**: one device per idea, landing on the word: Claude chat UIs that type out, MCP servers, cursor
   clicks, browsers, flow diagrams, bar races, phones, 3D monitors, recoloured mascots, real logos and real B-roll.
   When you show your screen it switches to the SCREEN layout (the recording big, your face small).
4. **Finish**: no captions, sound effects on every on-screen action, a music bed under your voice, -14 LUFS.
5. **Check**: preview frames of every chapter are rendered and looked at before the final render.

## What you get

`work/<slug>-longform/renders/final.mp4`: a 16:9 video ready to upload, plus the preview frames. Post it through
Creator OS when you say so.

## V1 or V2?

V2 is the default for new long-form videos. **V1** (`longform-animated-talking-head`, YouTube Longform Edit V1) is
the original animated look: full-screen explainers with massive headers and arrow callouts, or the busier
hyper-edit layouts with captions.


## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/kb-robo-longform` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** your raw landscape take, your logo as a PNG (`assets/logos/<yourbrand>.png`, it sits top-right on
every frame), yt-dlp for B-roll, and time: a 7 to 8 minute edit renders in ~10 minutes on a laptop at 3 parallel
workers.

This style merges two other pack skills: `longform-animated-talking-head` (the KB system: layouts, `kb.py`, flow
diagrams) and `robo-edit` (devices, mascots, iso objects). This skill freezes the combination that works best. Two
reference renders show it end to end:
- `templates/reference_render_mcp_skills.py`: a Claude MCP Skills explainer (cursor clicks, Claude chat UIs, MCP
  servers, bar races, phones, monitors).
- `templates/reference_render_clipping_engine.py`: adds the SCREEN layout for screen recordings with a baked webcam.
Both were written for specific past videos: their anchors, `REMAP` / `raw/keep_*.json` cut maps, crops, copy and
assets belong to those videos. Keep the compositor, `SFX_EVENTS` and helpers; rewrite everything else for yours.

## Critical (all apply by default)

1. **No captions. Nothing over your face.** The face never moves or zooms. Eased push-ins go on the animation layer
   only. No shake, no grain, no noise, no scanlines. No music bed under your voice; SFX are soft whooshes on layout
   changes and the soft level cue on chapters.
2. **Big face card is the default** (STAGE / SCALED: animation canvas left, tall rounded face card right with a
   coloured rim). The small face card only for full-page content (chapter cards, video grids, full B-roll). FULL face
   only for the hook. The outro keeps the face card steady, with no full-screen jump cuts.
3. **Never an empty stage.** Run `COVERAGE=1` or contact sheets and fill gaps with content. Text never gets cut off;
   every card measures itself. Big white headers plus white callout arrows, not pill tags. Arrows point at something
   and leave quickly.
4. **Explainer visuals start when you start explaining**, not when you first name the thing.
5. **Real things.** Real logos (`assets/logos`, fetch missing ones) and real B-roll when you name a company, person,
   event or niche. For niches, use real short-form clips (yt-dlp `https://www.youtube.com/hashtag/<tag>/shorts`,
   or `skills/split-animated-talking-head/scripts/fetch_niche_shorts.py <tag>`), eyeball every clip, one eased swipe
   every ~3 s. Plain YouTube search returns other creators' faces; prefer stock phrasing. Don't overuse iPhone
   mockups; vary profile pages, clips, GIFs, diagrams, charts and chat UIs.
6. **Background brightness:** `kb.background` top (32,35,48) / bottom (17,19,26), glow 0.22 (darker reads dead). Your
   logo top-right on every frame (the references draw `logo("creatoros-badge", ...)` there: swap the slug for your
   logo's file name in `assets/logos/`).
7. **Cut hygiene** (raw takes): `scripts/filler_cut.py` transcribes verbatim with the pack's `lib/words.py`, cuts
   ums and restarts on force-aligned word times, extends any keep end that sits < 0.10 s past a word end to word end
   + 0.14 s (so soft endings like "integration", "monetize" survive), then runs silencedetect (-36 dB, 0.7 s) and
   trims every gap that is left: no dead air.
8. **Baked webcam in screen recordings** is re-pasted untouched on every SCREEN frame. Never re-crop it and never add
   a second head.
9. Opens on the first spoken word; frame 0 is a picture, never black; video and audio both start at 0.
10. No em or en dashes on screen. Cap render workers at 2-3 on a laptop (`PAR=3` in `render_full.sh`) and watch disk
    space.

## Pipeline

```bash
bash skills/kb-robo-longform/scripts/new_project.sh <slug>      # -> work/<slug>-longform
cd work/<slug>-longform
```

`new_project.sh` copies the engines, reference renders, fonts and base logos, copies `audio/sfx/level.wav` (the soft
marimba cue) and a whoosh from the `sound-design` effect bank (fetched once from Mixkit's free library on
first run).

1. **Source:** put your raw take in `raw/` and cut it:

```bash
python3 ../../skills/kb-robo-longform/scripts/filler_cut.py raw/take.mov --prompt "your name, brand, product names"
# --plan prints the keep list only; --gap / --keep-gap / --restart-window tune it
```

   It writes `source/talking_head.mp4` (h264 30 fps), `audio/words.json` (`[[word, start, end], ...]`, the shape the
   references read), `source/meta.json` (`DUR`) and `raw/keep.json`. Play the first 10 s and a few joins before you
   build on it. (For an already-clean take, `skills/longform-animated-talking-head/scripts/prep_longform_head.py
   --clip <take> --whisper` writes the same files without cutting.) Lock the face crop by hand: `CROP = (x0, y0, x1,
   y1)` in render.py.
2. **Plan:** read the whole transcript, cut it into chapters and sections on spoken anchors (`A(word, approx)`) and
   pick a layout per section (FULL hook, SCALED default, CANVAS full page, SCREEN for recordings, BROLL).
3. **Author render.py** starting from `reference_render_clipping_engine.py` (copy it to `render.py`): keep the
   compositor, `SFX_EVENTS` and helpers, then rewrite the `s_*` section functions (and drop that video's `REMAP`
   cut map). Devices: `kb.py` (headers, cards, chapter cards, background, logos, shorts strip, invader mascot),
   `fx2.py` (cursor, browser, claude_chat, mcp_server, md_file, fly, price_tag, bars, race), `robo_fx.py`
   (recoloured pixel mascots, iso monitor, phones, B-roll clips), `flow_diagram.py`, `apple_counter.py`, `cards.py`
   (bespoke cards from a past video: reuse the patterns, replace the numbers and copy with yours; only numbers you
   actually say get drawn).
4. **Preview:** `PREVIEW="t1,t2,..." python3 render.py` (or `RANGE=a:b OUT=dir`), tile with `python3 sheet.py` and
   look as a designer. Fix empty stages, overlaps, cut-off text and anything near the face before the full render.
5. **Full render:** `bash render_full.sh "Readable Name"` renders 24 segments (3 parallel), runs `mux.py` (voice +
   SFX, -14 LUFS; the level cue at most 3 times and never on back-to-back levels) and writes `renders/final.mp4`
   (plus a named copy in `renders/`). Then write a final contact sheet and check it.
6. **Post (only when you say so):** upload with the Creator OS MCP `upload_media_from_url` / `create_upload_link` (or `POST
   https://mcp.creatoros.ca/v1/media`), then `create_post` / `POST /v1/posts` with post type `long_video`.

## Examples

**Example 1:** "Re-edit my autonomous marketer video in the KB-ROBO style." Run `new_project.sh`, cut the raw take
with `filler_cut.py`, author sections from the transcript, preview, full render, deliver `renders/final.mp4`.

**Example 2:** a raw take with a screen-recording half. Cut first (rule 7), then use SCREEN sections for the
recording with the baked webcam re-pasted untouched (rule 8), as in the clipping engine reference.

## Troubleshooting

- `audio/sfx/whoosh.mp3` missing: the sound-design bank could not download; drop any short whoosh there.
- Want a different level cue: `cd audio/sfx && python3 level_synth_recipe.py variants` writes a few soft variants into `variants/` (needs
  scipy); copy the one you like over `level.wav`.
- Reference render crashes on `raw/keep_v1.json`: that is the past video's cut map; delete the `REMAP` lines and use
  `A(word, approx)` on your own words.
- Laptop runs out of RAM or disk mid-render: lower `PAR` (`PAR=2 bash render_full.sh ...`); finished segments in
  `renders/segs/` are skipped on rerun.
