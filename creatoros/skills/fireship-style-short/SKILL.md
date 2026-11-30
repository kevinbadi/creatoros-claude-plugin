---
name: fireship-style-short
description: "Vertical (9:16, 1080x1920) faceless news short in the Fireship 'Code Report' style for Shorts, Reels and TikTok, 30 to 60 s over a voiceover or any audio overlay: 100% B-roll that literally shows each line (real news/event footage as full-width bands over a blurred fill, Wikipedia/doc highlighter cards, real tweet cards, built-up diagrams, meme cut-ins, slapped-on stickers), a hard cut every ~1.5 s and word-chunk captions in the safe zone. Use for a faceless news short or a vertical version of a Faceless News Video. For 16:9 long-form use fireship-style-edit."
metadata:
  version: "1"
  group: "Editing"
  title: "Faceless News Short"
  beta: "true"
---

# Faceless News Short (vertical Fireship-style news short)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/fireship-style-short` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

Same as `fireship-style-edit`: your voiceover (or any audio overlay), `yt-dlp`, `GIPHY_API_KEY` for memes, and a music
bed you own or that is royalty-free if you add one.

The long-form skill (`fireship-style-edit`) is the source of truth for the grammar: **read its section 0 (LITERAL
VISUALS) and section 3 (devices) first.** This skill only changes what a phone needs. Both skills share one engine,
`skills/fireship-style-edit/templates/fireship_engine.py`, which switches to 1080x1920 when `FIRESHIP_CANVAS=9:16` is
set before import. `templates/short_kit.py` sets that and adds the vertical helpers, so a short's `render.py` starts
with `from short_kit import *`.

## 0. Critical rules

### Don'ts (hard bans)

- No black or empty first frame. No static frame > 1.2 s.
- No sticker or card inside the safe zones, none over a face or a news lower third.
- No long-form-sized cards dropped in unscaled (they spill off a 1080-wide frame).
- No caption track fighting a sticker at the same height: stickers above the band or at 1080 to 1280, captions on 1360.
- Everything in the long-form Don'ts still applies (literal visuals, real tweet cards, no em/en dashes in sticker
  text, no Fireship branding).

### Clip rule

No single third-party clip on screen for more than 10 s in a row. Cut away (sticker shot, diagram, meme) before 10 s
and come back if needed. A continuous music bed must be owned or royalty-free, because it runs the whole video.

## 1. What changes for vertical

| | Long-form (16:9) | Short (9:16) |
|---|---|---|
| Canvas | 1920x1080 | **1080x1920** |
| Length | 5 min | **30 to 60 s** (one story, one payoff) |
| Cut rate | ~2.2 s median | **~1.5 s median**, nothing static > 1.2 s, diagram builds <= 8 s |
| Captions | none | **word-chunk captions ON** (most views start muted): Luckiest Guy, white + black stroke, keywords yellow, the spoken word pops. `CAPTIONS=0` for a pure Fireship look |
| 16:9 footage | full-bleed | **`footage_band()`**: full-width band over a blurred, darkened fill of the same footage. Keeps news lower thirds and faces. `footage_fill(fx=...)` only when the subject is centred |
| Memes | full-bleed | **`gif_band()`**: same band treatment, so burned-in captions stay readable |
| Cards | 1200 to 1500 wide | **`card(...)` / `fit_w()`** shrink every tweet / headline / doc / bench card to 960 wide |
| Diagram | wide, left to right | **tall, top to bottom** inside `(60, 260, 1020, 1300)`; blocks >= 420 wide so labels stay readable |
| Hook | kinetic words on black | **frame 0 must be a picture**: footage band + the first words as a big sticker. A black opener loses the swipe |
| Ending | title card + outro | **payoff or loop line** as the last shot; a "comment X" sticker if there is a CTA |

## 2. Safe zones (platform UI covers these)

- **Top 200 px**: status bar, search, "Shorts" header. Stickers start at y >= 220.
- **Bottom 460 px (y > 1460)**: title, channel, audio ticker. Captions sit ON the 1360 line (baseline), nothing else
  goes below 1300.
- **Right rail** (x > 960, y > 900): like / comment / share buttons. Keep stickers left of it down there.
- The band's centre is `BAND_Y = 760`: stack a sticker ABOVE the band (y 220 to 420) and one BELOW it (y 1080 to 1210,
  slot `STICKER_BELOW = 1150`). Never on top of the faces / lower third inside the band.

## 3. Pipeline

```bash
PROJECTS_DIR=work bash skills/fireship-style-short/scripts/setup_short.sh <slug>   # work/<slug>-short/ with engine + kit + render.py
cd work/<slug>-short
# audio: the VO / overlay, trimmed to the short (30-60 s)
ffmpeg -t 60 -i "<your audio>" -ar 48000 audio/voice.wav
# words -> audio/words.json ([[word, start, end]]), names as the prompt
python3 ../../lib/words.py audio/voice.wav --initial_prompt "<names>" --output_dir audio
python3 -c "import json;d=json.load(open('audio/voice.json'));json.dump([[w['word'].strip(),w['start'],w['end']] for s in d['segments'] for w in s['words']],open('audio/words.json','w'))"
# footage: the long-form skill's fetch_footage.py (search -> download -> 1 fps sheet -> --cut [--crop])
python3 ../../skills/fireship-style-edit/scripts/fetch_footage.py --search "<person> <event>"
```

1. **Shot list** (`time | exact VO words | what is literally on screen | source`), ~1 shot per 1.5 s.
2. **Assets**, literal first: footage of the named people/events, real docs (`wikipedia_extract` + `wiki_doc`), real
   tweet cards (X mark + avatar), logos, memes (check where each GIF's burned-in caption sits).
3. **`render.py`** (from `templates/render_short_template.py`, already copied by setup): `Shot(...)` list exactly like
   long-form, but backgrounds come from `footage_band` / `gif_band` / `image_band`, cards go through `card()`, and
   `render(SHOTS, DUR, post=make_captions(WORDS, KEYWORDS))`. `LIST=1 python3 render.py` prints the shot table.
4. **Preview** one frame per shot (`PREVIEW=...`), tile at 270x480, LOOK: captions clear of stickers, nothing in the
   safe zones, faces/lower thirds in the band uncovered.
5. **Render** in 4 parallel `RANGE` chunks (one background command: `... & ... & wait`), then
   `python3 -c "from short_kit import short_mux; short_mux('frames/out', 'audio/voice.wav', 'renders/final.mp4')"`.
   Output: `work/<slug>-short/renders/final.mp4`.

To post it: upload with `POST https://api.creatoros.ca/v1/media` (or MCP `create_upload_link` / `upload_media_from_url`), then
`create_post` / `POST /v1/posts` with `post_type: "short_video"` and the networks you want, only when you say to.

## Examples

**Example 1: vertical cut of a long-form edit**
User says: "Make a shorts version of my faceless news video."
Actions:
1. `PROJECTS_DIR=work bash skills/fireship-style-short/scripts/setup_short.sh <slug>`.
2. Trim the VO to 30 to 60 s into `audio/voice.wav`, transcribe to `audio/words.json`.
3. Reuse the long-form footage; backgrounds via `footage_band()` / `gif_band()`, cards via `card()`.
4. Preview one frame per shot, check safe zones, render 4 `RANGE` chunks, `short_mux(...)`.
Result: a 1080x1920 short at `work/<slug>-short/renders/final.mp4`.

**Example 2: faceless news short from scratch**
User says: "Faceless news short on the new GPU launch, 45 seconds, here's the audio."
Actions:
1. Same setup; fetch footage of the named people/events with `fireship-style-edit/scripts/fetch_footage.py`.
2. Shot list at ~1 shot per 1.5 s, frame 0 is a footage band plus the first words as a sticker.
3. Render with `post=make_captions(WORDS, KEYWORDS)` (or `CAPTIONS=0` for a pure Fireship look).
Result: a captioned vertical short with a payoff or loop line as the last shot.

## Troubleshooting

Error/Symptom: cards spill off the frame.
Cause: long-form-sized cards (1200 to 1500 wide) dropped in unscaled.
Solution: wrap every tweet / headline / doc / bench card in `card()` / `fit_w()` (960 wide).

Error/Symptom: the render comes out 1920x1080.
Cause: `fireship_engine.py` was imported before `FIRESHIP_CANVAS=9:16` was set.
Solution: start `render.py` with `from short_kit import *`, which sets it before importing the engine.

Error/Symptom: captions fight a sticker, or stickers hide under platform UI.
Cause: elements placed in the safe zones (top 200 px, bottom 460 px, right rail).
Solution: stickers above the band (y 220 to 420) or at 1080 to 1280, captions on the 1360 line; see section 2.

For footage download issues (YouTube 403, wrong moment picked) see the Troubleshooting section of `fireship-style-edit`.
