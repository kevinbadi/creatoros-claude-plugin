---
name: longform-animated-talking-head
description: "YouTube Longform Edit V1: turns a raw landscape talking-head take (a YouTube episode, tutorial or intro recorded to camera) into a finished 1920x1080 animated edit. Dead air and restarts are cut, then every idea you say gets an animation on the word: full-screen explainers, massive headers with arrow callouts, workflow diagrams, mascots, real logos and real B-roll, with your face in a card beside them (KB system), or the hyper-edit layouts (hero slot, full-bleed, split, round face cam over screen recordings) with phrase captions. Sound designed and levelled to -14 LUFS. Use when you hand over a long-form take and want it edited for YouTube. For the newer navy KB-ROBO look use YouTube Longform Edit V2 (kb-robo-longform); not for vertical shorts."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Longform Edit V1"
  beta: "true"
---

# YouTube Longform Edit V1

## What it does

Hand it a raw landscape take of you talking to camera (any length, from a 2-minute intro to a full episode) and it
gives back a finished, upload-ready 1920x1080 YouTube edit. You never touch a timeline.

## How it works

1. **Cut**: your take is transcribed word by word, and dead air, ums and restarts are cut out (`filler_cut.py`).
2. **Plan**: the agent reads the transcript and picks one visual per idea: a header for every new point, a
   diagram when you explain a flow, a real logo when you name a tool, real B-roll or a GIF for a reaction.
3. **Animate**: each visual lands on the exact word you say it. Two systems:
   - **KB system (default)**: your face in a big rounded card beside full-screen animated explainers, massive
     white headers with arrow callouts, workflow diagrams and mascots. No captions.
   - **Hyper-edit layouts**: a faster, busier look with your head in a corner card over an animated hero slot,
     full-bleed, split and round-face-cam-over-screen-recording layouts, and phrase captions on an accent line.
4. **Finish**: sound effects on every on-screen action, a music bed that ducks under your voice, -14 LUFS.
5. **Check**: preview frames from every section are rendered and looked at before the final render.

## What you get

`work/<slug>-longform/renders/final.mp4`: a 16:9 video ready to upload, plus the preview frames. Post it through
Creator OS when you say so.

## V1 or V2?

V1 is the original animated look with two systems to pick from. **V2** (`kb-robo-longform`, YouTube Longform Edit
V2) is the newer default: a navy canvas, chapter eyebrows, one orange accent word per header and the ROBO devices
(Claude chats, MCP servers, cursor clicks, bar races, 3D monitors).


## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/longform-animated-talking-head` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** your landscape take (1920x1080 expected; others cover-crop), your logo as a PNG if you want it on
screen, and optionally a free Giphy key for meme GIFs (`export GIPHY_API_KEY=...`). Rendering is local and CPU heavy:
a 10-minute episode is ~18k frames (~12 min on 4 parallel chunks).

`S=skills/longform-animated-talking-head`. The asset fetchers live in the short-form skill:
`T=skills/split-animated-talking-head/scripts`.

## Two systems

- **The KB system (default for new edits):** `templates/kb.py` + the worked example
  `templates/kb_render_reference.py`. Calm, designed pages, no captions. Rules in "The KB system" below.
- **The hyper-edit layouts:** `templates/longform_engine.py` + `templates/render_template.py`. Fast, phrase
  captions, layout switching. Rules in "Hyper-edit layouts" below.

Both share the footage rule, the beauty rule and the pipeline.

## Critical (both systems)

- **Your footage ships as shot.** No look pass touches the camera footage: no film grain, noise, denoise, sharpen,
  re-grade or vignette over the head. Grain and light fx are a finish for the GENERATED graphics only, and on
  long-form, never add `PF.grain` at all, not even on the slot. On HERO / SPLIT any slot effect passes
  `exclude=[PIP]` / `exclude=[HEAD_CARD]` so the head comes back untouched. Verify before delivering: crop a flat
  patch inside the head region in the final and in the source at the same frame and compare high-frequency noise;
  crop a flat panel area of two consecutive frames at 1:1: identical apart from motion.
- **The head never moves.** No punch_zoom / shake on the head in any layout. Push-ins go on the animation only.
- **Beauty first, every frame.** One clean deep-ink background per section (the accent is a faint glow, never a
  coloured wash: gold / orange washes turn the frame muddy brown); no code rain, floating glyph words, neon grid,
  scanlines or grain. Build each beat as a designed card (numbered agenda rows, a chart, a flow diagram, a compare
  card), not loose chips on the background; one clear hero element per beat with real hierarchy (big title,
  supporting line, small meta); align to a grid; never a half-empty stage for more than ~2 s. Review contact sheets
  as a designer: a frame that would not pass as a polished keynote slide gets redesigned before rendering.
- **The payoff hit lands in the pause.** If the punchline word has ≥0.35s of silence before it, `pause_onset()` puts
  the visual at the start of that silence. A hit on the word itself gets swallowed by the voice.
- **No identical picture for ~7s.** A held beat is a picture that is changing (typing, a count, a slow push). A tiny
  icon in a corner is a fail: the named object is big and centred. Negation is `strike_chip` through the real
  object, not a pill that says "no".
- **A square animation stays square** (`plate_square()`). Never stretch 1:1 footage to 16:9.
- **Diagrams use `templates/flow_diagram.py`, never hand-placed boxes.** `flow_card` sizes every box from its text
  (label shrinks 44 → 28px, sub wraps to 2 lines then ellipsizes), keeps every box inside the panel, relaxes
  overlaps and routes edges side-to-side with arrowheads and spread ports; `loop_card` does the same for loops
  (nodes on an ellipse, arrowed arcs, numbered badges). Author positions on the full 0..1 range, at most ~3 columns
  x 3 rows in a 1240x820 panel, subs ≤ ~22 characters. No grey ghost nodes for future steps: a node appears on its
  spoken word, its edge draws in, then pulses. LOOK at the final state of every diagram: crossing wires or two
  boxes touching = move the `at`, not the font. The hub / loop core shows a logo: pass `core="<your logo slug>"`
  (a PNG in `assets/logos/`).
- **Text blocks are `chip()` glass tags** (dark accent-tinted gradient pill, accent hairline, glowing dot, white
  Oswald) in the hyper-edit system, and big white headers + arrow callouts in KB. Never a hand-rolled grey slab with
  a side bar.
- **No mystery cold open.** Frame 0 is a bright billboard on the ACTUAL topic (brand badges + wordmark + a chip),
  never darkened, no "?" badges.
- **Consistent palette and type across a series.** Pick your brand accents once and reuse them every episode.
- No em / en dashes on screen. Real numbers only.

## Pipeline

1. **Project folder + prep** (the clip must exist on disk):

```bash
bash $S/scripts/setup_workdir.sh <slug>                  # -> work/<slug>-longform/ with the engines, fonts, marks
cd work/<slug>-longform
python3 ../../$S/scripts/prep_longform_head.py --clip "/path/to/your/take.mov" --whisper
```

   Writes `source/talking_head.mp4` (h264 30fps CFR; HEVC .mov sources are transcoded first because cv2 reads
   sequentially and seeks only at a RANGE start), `audio/narration.{wav,m4a}`, `audio/words.json` (word-timed, the
   pack's shared transcriber), `source/meta.json` (`DUR`, `HEAD_CROP` = 680x950 face-anchored crop) and
   `renders/head_sheet.jpg`. **View the sheet**: crown and chin inside the card, face ~42% down; override
   `--crop-x/--crop-top` if you drift. Fix mishears in `words.json` first (your name, brand and product names):
   anchors, captions and number beats all read it.

   Raw take with ums, restarts and dead air? Cut it first with `skills/kb-robo-longform/scripts/filler_cut.py` (it
   writes the same `source/` + `audio/` files).

2. **Scan the source for baked-in slates** (black frame + a logo, no face): `frame[::8,::8].mean() < 40` runs. Put
   those spans on a layout with no head (KB: CANVAS / BROLL; hyper-edit: any section name other than SPLIT, FULL,
   HERO or CIRCLE = full-width slot, no head), boundaries on the first real frame, or the head card renders black.

3. **Read the whole transcript** with timestamps and plan sections at spoken anchors (`tabs("word", after)` /
   `tabs_any([...], after)` in the hyper-edit engine, `A(word, approx)` in KB). Payoff visuals use `pause_onset()`.

4. **Source assets** (before choreography):
   - logos: `python3 ../../$T/fetch_brand_asset.py --name <slug>` → `assets/logos/`. Claude family = the bundled
     invader / sphinx. SVG → PNG with `qlmanage -t -s 512` (macOS) or `rsvg-convert`; white-background Wikimedia logos
     need a white-trim crop before `logo_badge(punch=False, fill=WHITE)`. Your own logo: drop it in
     `assets/logos/<yourbrand>.png`.
   - GIFs: `python3 ../../$T/fetch_giphy.py --query ... --list`, pick by title, `--id <id> --slug <slug>`; ≤4 s.
     **Meme moments only** on long-form: skip "mind blown" / "omg" / "wow" / "shocked" / generic "excited" (corny
     here); search recognizable meme scenes tied to the line (stonks, this is fine, money printer go brrr, Leo
     pointing, Michael Scott, SpongeBob). Eyeball frame 1. One per beat.
   - thumbnails you hand over → `assets/thumbs/thumb_<i>.png` → `thumb_card(i, w)` (crops the YouTube card to the
     16:9 image, adds a play badge).
   - figures: `python3 ../../$T/fetch_figure.py` whenever a company / niche with famous faces is spoken. Real people
     get a name plate with their real photo.
   - real B-roll: yt-dlp `--download-sections "*a-b"` at 720p into `assets/footage/` (the actual talk, the actual
     slide, the actual site). Contact-sheet every clip: plain YouTube search returns other creators' faces.
   Build a contact sheet of everything and view it before authoring.

5. **Author `render.py`** (see the system sections below). Beat `t0` = spoken word (max 0.08 s lead), except a
   payoff with a pause before it. Cold-open atmosphere with `place(..., -0.35, dur=0.01)` so each section's first
   frame is packed; `exit_at` the previous big piece ≤0.06 s before the next hero.

6. **Preview, then render:**

```bash
PREVIEW="0.0,2.2,5.5,12.6,21.5,29.5,44.6,52.2" python3 render.py          # frames/out/f<n>.jpg
bash ../../$S/scripts/render_parallel.sh "Readable Name" 4                 # -> renders/final.mp4
# disk-light for long episodes: 24 segments, encode + delete per segment, ORIGINAL clip audio copied
bash ../../$S/scripts/render_segs.sh "Readable Name" "/path/to/your/take.mov" 6
```

   Tile the preview frames (3 columns at 960x540) and LOOK before encoding. A repeated still, a tiny corner icon, a
   square clip stretched wide, a caption line over a full-bleed word, a hit buried inside a spoken word, pieces
   under the face card / PIP / circle, empty halves, a FULL-layout title over your head, stamps over GIFs: each is a
   re-render, not a note. Final: `work/<slug>-longform/renders/final.mp4` (1920x1080, the clip's own audio, crf 16).

7. **Sound:** KB edits get a soft whoosh on layout changes and a soft level cue on chapter starts (see KB rule 9;
   `skills/kb-robo-longform/templates/mux.py` shows the mix at -14 LUFS). Never a music bed under your voice.

8. **Post (only when you say so):** upload with the Creator OS MCP `upload_media_from_url` / `create_upload_link` (or
   `POST https://mcp.creatoros.ca/v1/media`), then `create_post` / `POST /v1/posts` with post type `long_video` for
   YouTube.

## The KB system (default)

Engine `templates/kb.py` (built on the ROBO engine, which `setup_workdir.sh` copies in), full worked example
`templates/kb_render_reference.py` (a past 7-levels video: copy its compositor and helpers, replace the sections,
anchors, crop and assets with yours; its `_SHIFT` table and footage paths belong to that video).

Layouts (one compositor, `compose()` in the reference):
- **FULL:** your face full-bleed; overlays ONLY in the left third over a soft gradient. Never a card over your face.
- **STAGE:** canvas left (x 40..1310) + tall face card right (1352,110, 528x860). Lock the crop by hand (`CROP` in
  render.py) when Haar locks onto props in the background.
- **SCALED (default for animations):** the scene renders full-frame and is scaled into the stage area beside the big
  face card.
- **CANVAS:** full-screen animation + small face card (236x384) ONLY for chapter / level intros, the map, grids of
  many videos, a "What is X?" transition.
- **BROLL:** real footage full-bleed + small face card.
- 0.3 s zoom-dissolve between sections; soft whoosh on layout changes.

Rules:
1. **No word-by-word captions.** None.
2. **Text = massive white headers + white callouts with drawn arrows.** `header()` (Inter Black, 70-100 px,
   left-aligned top, optional accent kicker like "LEVEL 4") and `callout(text, at, arrow_to)` pointing at the thing it
   explains. No capsule pills, no small tags.
3. **Cards fit their text.** `node()` auto-shrinks title / sub; flows use 330-wide cards with ≥110 px gaps.
4. **Show how it works:** workflow flows with animated connectors (`flow_line`, data dots travel), loops, hubs, real
   code panels (`code_panel`, highlight box on the key line), the Claude composer typing the exact prompt
   (`typed_prompt`).
5. **Claude mascots move around the canvas** (`mascots()`, the invader walking + hopping) in animation scenes and
   every Claude chat UI moment.
6. **Screen-recording moments use a monitor mockup playing the real recording** (`monitor()`), not audio waves.
7. **One idea per page.** When you list examples (e.g. 3 types) each gets its own full animation page; a 3-column
   board leaves the canvas too empty.
8. **Tease the structure with a visualizer** (`level_map()`: hex nodes on a winding road + marker), reused on each
   chapter intro and the recap.
9. **Chapter starts get a SOFT level cue** (warm two-note marimba, `audio/sfx/level.wav`, synthesised by
   `skills/kb-robo-longform/assets_base/sfx/level_synth_recipe.py`) + a full-screen "LEVEL k" card. MAX 2-3 cues per
   video, never on back-to-back levels (a jingle on repeat gets obnoxious).
10. **Literal B-roll from YouTube** (yt-dlp `--download-sections` at 720p): the actual talk, slide, site.
11. **Your own work as proof:** when you mention your short-form, show your real recent videos playing as 9:16 cards
    (`short_card`, clips in `assets/shorts/sNN/`).
12. **Memes point at the line:** "your expertise" = a meme pointing at the viewer.
13. **The big face card is the default view** (SCALED / STAGE). The small face card only for scenes that need the
    whole page.
14. **Your logo top-right on every frame** (`brand_mark()` in the reference: badge + wordmark above your head).
    Replace its logo slug and wordmark text with yours, or drop it.

## Hyper-edit layouts (longform_engine)

Same visual language as the short-form flagship (Oswald + Luckiest Guy, graphite wash, neon / orange / red + your
brand accents, real marks, GIFs, light fx, rare punches), with landscape layouts:

```
HERO   (default) stage card + big FACE CARD. The 1840x950 slot is scaled into HERO_PANEL (28,160,1300x671) on a
       dark glass stage_card; your face is a tall ROUNDED RECTANGLE at FACE_OVAL (1352,70,528x860, FACE_RADIUS 64)
       with an accent ring and soft glow. Crop FACE_FILL 0.30 (face = 30% of the crop height), face centre 47% down,
       so the whole head, cap to chin, fits with headroom. LOCKED per section: the median of source/face_track.json
       (dense Haar track, ensure_face_track()) inside that section, outliers dropped; never follows frame to frame.
       run() refuses HERO with HERO_FACE = False unless ALLOW_PIP=1. Slot text is scaled ~0.71, so author pills /
       chips ~1.3-1.4x bigger. Content on the left ~1240px; the column above the face can carry a context rail (a
       "you are here" loop or chapter chip). Never a small landscape PIP, never an oval.
SPLIT  (on request) slot 1140x950 at (40,46) LEFT + head card 680x950 at x=1200 RIGHT (HEAD_CROP from meta, r=44,
       accent ring). Slot-local px: title cy≈70, left cx≈330, right cx≈850, chips y≈700, lane y≈800.
FULL   head full-bleed 1920x1080 + transparent overlay, bottom gradient under the captions. Overlays on the RIGHT
       (x 1300..1900) or a top wordmark (cy≈84); the face stays clean. Only for the hook, one dramatic claim, the
       subscribe beat and the CTA.
CIRCLE picture is 1920x1080 (scene() draws in full-frame pixels) + a 400px face disk at (1496, 627), hairline rim,
       no accent ring, no captions, no caption line. For a generated animation, a screen recording of the actual
       tool, or one kinetic word (bleed_word). Keep full-bleed heroes out of the disk (x 1496..1896, y 627..1027);
       a 1:1 plate leaves the disk in the right pillar. Optional index_chip(layer, "01", "SHAPE") top-left.
```

- Switch layouts on spoken anchors (every ~4-8 s keeps it action packed, except CIRCLE holds over a moving
  recording, which can run for minutes). Layout change = 0.24 s zoom-dissolve; same-layout section cuts whip. **No
  shake and no hyperframe flash on any section cut**; shake only fires on `extra_hits` impact beats.
- **No bottom strip:** no progress bar, label, timecode or chapter name. Accent line at y=1038, captions rest on it,
  nothing under it.
- **Captions are phrase groups** (≤4 words, Luckiest Guy 60px, white, 7px black stroke, active word in `KEY_COL`,
  unspoken words dim STEEL), baseline resting on the accent line.
- "Action packed" on HERO / SPLIT: 6 to 10 live pieces in the slot, a beat on every named product / number /
  punchline, a GIF on every joke or flex; designed animation beats change about once a second.
- **Author `render.py`** from `templates/render_template.py` (copied in as `render.py`): `SECT`, `T_*`, `KEYWORDS`,
  `KEY_COL`, bespoke cards, `scene()`, then `run(SECT, scene, punch_words, extra_hits, ...)`. Every workflow / system
  / pipeline explanation is a `flow_card` (or `loop_card`) at slot (640, ~500), w=1240, h=820..900. Engine cards:
  `chip / strike_chip / big_text_card / stamp_card / wordmark / ghost_img / ticker / sparkle_badge / round_logo /
  tool_badge + x_mark / terminal_card (typed lines) / timeline_card (fake NLE, playhead + agent cursor) /
  workflow_card (nodes light up) / thumb_card / demo_card / whisper_line`; plus `media_marks` (gif_card,
  logo_badge, topic_marks, figure_*, counter / odometer), `hyper_edits` (entrance(k), lanes / guarded_conveyor,
  punch_beats, whip, hyperframe), `light_fx` (light_hit, light_rays, bloom_orb, speed_streaks) and `claude_marks`.
  Rotate `entrance(k)`; punches = ONE hero word per section (≥8 s apart); `extra_hits` = the 3-5 biggest claims.
- `wordmark()` clips tall Oswald digits / its `sub` overlaps at big sizes: use a textbbox-sized `big_num()` + a
  chip. Oswald has no ✓ glyph (Menlo does, so terminals are fine).
- Square generated clips stay 1:1 in black pillars (`plate_square()`), and the face disk lives in the right pillar.

## Examples

**Example 1: long-form intro, KB style**
You say: "Edit this landscape intro I recorded."
1. `setup_workdir.sh <slug>`, `prep_longform_head.py --clip <take> --whisper`; view `renders/head_sheet.jpg`, fix
   mishears.
2. Read the transcript, plan one idea per page on spoken anchors (SCALED by default, FULL for the hook).
3. Fetch logos, GIFs, figures, B-roll; LOOK at a contact sheet.
4. Copy `kb_render_reference.py` to `render.py`, replace the sections, `PREVIEW=...`, then `render_parallel.sh
   "Readable Name" 4`.
Result: `work/<slug>-longform/renders/final.mp4` (1920x1080, the clip's audio).

**Example 2: full 10-minute episode, hyper-edit**
You say: "Hyper-edit my full YouTube episode, fast paced."
1. Same pipeline with `render_template.py`; plan ~60-90 sections, scan the source for baked-in slates first.
2. Render with `render_segs.sh` (24 segments).

## Troubleshooting

- `prep_longform_head.py` exits with "clip not found": pass a path to an existing file with `--clip`.
- Slow or broken frame reads: HEVC .mov; always render from `source/talking_head.mp4` (prep transcodes it).
- The head card renders black for a few seconds: baked-in slates; move those spans to a no-head layout.
- Face cut off in the card: check `renders/head_sheet.jpg` and override `--crop-x/--crop-top` (or lock `CROP` by hand
  in KB).
- Big digits clipped or `sub` overlapping in `wordmark()`; a missing check glyph: `big_num()` + a chip; Menlo for
  check marks.
- A white box around a Wikimedia logo: white-trim crop before `logo_badge(punch=False, fill=WHITE)`.
- `ImportError: robo_engine` in KB: rerun `setup_workdir.sh` (it copies `robo_engine.py` and the Inter / Instrument
  Serif / JetBrains Mono fonts from `skills/robo-edit/templates`).
