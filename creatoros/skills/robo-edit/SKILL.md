---
name: robo-edit
description: "Edits a 16:9 long-form talking-head explainer in the calm ROBO style: you sit in a big locked portrait card on the left, the camera never moves, and the rest of the frame is a warm-charcoal canvas where one idea at a time gets built with blur-in titles (one orange accent word), cream cards, quotes, isometric line-art stacks with leader labels and level tiles that light up green. No captions, no stickers, no grain. Use for a calm, premium, Anthropic-looking explainer of a framework, levels or 'N agents' video. Not for the loud hyper-edit (longform-animated-talking-head) or vertical shorts (split-animated-talking-head)."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Calm Framework (ROBO)"
  beta: "true"
---

# YouTube Calm Framework (ROBO)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/robo-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** your landscape take (talking to camera), your logos / screenshots for the things you mention, and
yt-dlp for real B-roll.

The style was reverse engineered from a calm, layered YouTube explainer format (measured numbers in section 1 and
`references/study.md`). **Learn the grammar; never copy anyone's assets** (footage, music, logo, show name).

## Critical rules

1. **You are a locked portrait card on the LEFT, the whole time.** A big rounded portrait, `PIP2` (44,110,470x860,
   r 32) with a 4 px cream rim and a soft drop shadow, holding a locked crop around your head (face ~30% of the card
   height). The canvas is scaled to `K` 0.88 and offset right (`OFF_X` 215) so it clears the card. The crop is locked
   per video, never follows frame to frame, never zooms. `templates/robo_portrait.py` (`run_portrait`) does all of
   this. (`robo_engine.run` is the older small bottom-left card; don't use it for new edits.)
   **On a screen recording with your webcam already baked in, do NOT add this card**: show the recording on the
   canvas instead.
2. **The canvas builds, it rarely cuts.** Hard cuts ~3.4/min (median shot 5.7 s, holds up to ~50-90 s while a
   diagram builds), but something new lands about every 0.8 s. A section is ONE idea built piece by piece on spoken
   words.
3. **Entrance = defocus to focus.** Every element: blur 10 px → 0, alpha 0 → 1, scale 0.96 → 1 over ~0.26 s
   (`place()` + `life()`), leaving the same way. No slides, no pops, no shake, no whips.
4. **One accent colour.** Warm orange `ACC #DE683A` only for the key word in a title, a highlight box, an underline,
   a chart line. Everything else is cream / white / muted on charcoal. Green `GOOD` only for the active level tile.
5. **The camera NEVER moves** (motion of the whole frame makes viewers nauseous). No push, drift, punch or shake, on
   the canvas or on full-screen beats. Everything that moves is an element: mascots breathe and blink, waveforms
   run, timelines play, the loop light travels, counters count.
6. **No captions, no stickers, no meme GIFs, no grain, no music bed under your voice.** Master to -14 LUFS
   (`loudnorm=I=-14:TP=-1.5:LRA=7`); the measured reference sits at -13.8.
7. **No em/en dashes in on-screen text.** Real numbers only.
8. **Your footage ships as shot:** no grade, grain, sharpen or vignette on the portrait card.

## 1. The numbers (reference vs a first build)

| metric | reference | first build |
|---|---|---|
| cuts / min | 3.4 | 1.7 (35 s, 5 sections) |
| shot length median | 5.7 s | 17.6 s |
| something new lands every | 0.8 s | ~1.4 s by design |
| face on screen / centre / height | 70.5% / 0.08, 0.74 / 0.172 | 27% / 0.07, 0.65 / 0.178 |
| longest near-static | 12.5 s | 3.0 s |
| wpm | 231.9 | 214 |
| loudness | -13.8 LUFS, LRA 1.8 | -14.4 LUFS, LRA 3.5 |

Palette: `#191815` charcoal 39%, `#0f0f0e` deep 17%, `#eae9e1` cream 14%, `#242220` panel 10%, `#937e6f` taupe 5%.

A frame-difference "visual events" metric under-counts ROBO builds (small dim elements on a dark canvas barely move
the frame), so count events by design: aim for ~25 landings in 35 s.

## 2. Structure (the script formula, which is also how to plan the edit)

| beat | ref time | what happens on screen |
|---|---|---|
| Cold open: authority claim + twist | 0:00-0:09 | the source (talk photo / headline) with an orange box + label, then a 3-word title with one orange word |
| Analogy | 0:09-0:33 | ONE isometric line drawing that explodes into layers, each layer + label lands on its word (`iso_stack`) |
| Stakes + promise ("N levels") | 0:33-1:08 | serif "N Levels" heading + the tile row, all dim |
| Credibility (10 s) | 1:08-1:21 | face goes large ONCE: logo wall of brands, then back to the card |
| Myth vs reality, named quote | 1:21-2:10 | social post card struck through, speaker photo card + quote line with one orange word |
| Definition | 2:10-3:04 | question title, then the object (folder, file panel with an orange box on the key line) |
| Each level / agent | ~1.5-2.5 min each | tile row lights the current one green, then: what it is, an example, THE EXACT PROMPT typed in a panel, your own proof (a real screen recording on the canvas) |
| Mid CTA | ~6:40 + ~8:24 | the free resource panel, then the ad read, "all right, back to it" |
| Contrarian last level + coined term | ~13:30 | bell-curve / X-out, a coined word as a big serif title |
| Close | last 20 s | callback to the thesis, subscribe line |

## 3. Devices

Engine `templates/robo_engine.py`:

| Device | Engine | Use when the voice... |
|---|---|---|
| Title, one orange word | `title(text, accent=("word",), size)` | names the idea of the section |
| Serif heading | `serif_title(text)` | announces the framework ("5 agents", "7 levels") |
| Quote line | `quote(text, accent)` | quotes someone or a key line of your own |
| Cream card (+ orange variant for the winner) | `card(text, sub, fill=CREAM/ACC)` | lists options / myths; the right answer goes orange |
| Strike X drawn on | `strike(w, h, p)` | rejects an option |
| Orange highlight box | `highlight_box(w, h)` | points at the line / card that matters |
| Accent underline | `underline(cv, x0, x1, y, p)` | stresses one word in a title |
| Isometric exploded stack + leader labels | `iso_stack(cv, lt, cx, cy, layers)` | explains layers (model / OS / agents, brain / agents / outputs) |
| Level tiles (dim / done / active green) | `tiles_row(cv, lt, cx, cy, items)` | walks a numbered list; the current one glows |
| Minimal line chart | `line_chart(cv, x, y, w, h, p, "flat"/"up")` | growth stalled / took off |
| Label with sub | `label(name, sub)` | names a layer, platform, metric |

Iteration 2 devices, `templates/robo_fx.py` (additive):

| Device | What it does |
|---|---|
| `fit_card` / `fit_title` | measure, shrink and wrap so text NEVER gets cut off; cards carry a soft sheen and a top highlight so they read as objects |
| `logo` / `logo_chip` / `platform_row` | REAL brand marks on cream chips. Pull missing ones (Wikimedia, or `skills/split-animated-talking-head/scripts/fetch_brand_asset.py`) into `assets/logos` |
| `Clip` / `plate` | real B-roll (yt-dlp) in a rounded, dimmed plate. Search stock-footage phrasing, then contact-sheet every clip: raw YouTube search returns other creators' faces and handles |
| `phone` / `thumb_up` | a phone that actually scrolls a feed or holds B-roll, engagement pills floating off it; brushed metal rail, glass sheen, dynamic island, turned a few degrees |
| `term` / `typing` | terminal box that types what an agent is doing |
| `wave` `photos` `swatches` `strip` `chain` `bubble` `notes` | knowledge-base animations (voice, photos, colours, edit timeline, link, tone, research notes). `chain(p, text=...)` and `iso_tower(label=...)` take your own domain / product name |
| `mas` / `crew_row` / `hand_off` | the mascots: ONE body (the Claude invader) recoloured per agent (other bodies look worse). Idle bob, blink, arm sway; `hand_off` flies a card from one agent to the next |
| `ring_loop` | a self-improving loop: nodes on a ring with the light travelling it |
| `iso_monitor` / `iso_tower` | an old-school desktop computer, turned a few degrees, with live content mapped onto the glass |
| `dial` / `counter` / `tab_bar` / `post_card` / `grid_cards` / `pulse_ring` | score out of 100, numbers counting up, a browser tab strip, a finished social post, capability grids |

Usage notes:
- **Mascots sparingly.** Only where they mean something (introducing the crew, agents handing work to each other,
  one per beat in a closing walkthrough, the sign-off). No permanent corner mascot.
- **Nothing crosses the portrait card.** In scene coordinates keep every element's left edge at x ≥ 400 (scene x 400
  lands at 567 on the frame; the card ends at 514).
- **One idea per beat in the close.** Never stack five step cards plus a mascot column: play one step at a time with
  a small progress rail along the bottom, each step owning the canvas.

Worth building per video when the script needs it: screen recordings of the real product on the canvas, a photo card
with name + role, a prompt panel typing the exact prompt, a logo wall for the credibility beat.

## 4. Text

- Sans: Inter (variable, `templates/fonts/Inter.ttf`), Bold titles 56-84 px, SemiBold quotes 44-46, labels 30-44.
- Serif headings: Instrument Serif 96-110.
- Mono: JetBrains Mono for files, prompts, paths.
- Colours: TEXT `#F2F0EA`, MUTED `#807A73`, CREAM `#EAE9E1` objects, ACC `#DE683A`. No stroke, no shadow on text.
- Titles sit top-centre (y ~150-250) when an object builds under them, or centre stage alone.
- No caption track.

## 5. Pipeline

1. **Cut first:** ums, restarts and dead air out (the reference has 0 pauses > 0.35 s):

```bash
mkdir -p work/<slug>-robo/raw && cp "/path/to/your/take.mov" work/<slug>-robo/raw/take.mov
cd work/<slug>-robo
python3 ../../skills/kb-robo-longform/scripts/filler_cut.py raw/take.mov --prompt "your name, brand, product names"
```

   That writes `source/talking_head.mp4`, `audio/words.json` (`[[word, start, end], ...]`, force-aligned) and
   `source/meta.json`. Fix mishears in `words.json` (product names). For an already-clean take use
   `skills/longform-animated-talking-head/scripts/prep_longform_head.py --clip <take> --whisper` instead.
2. **Copy the engine in:**

```bash
T=../../skills/robo-edit/templates
cp $T/robo_engine.py $T/robo_fx.py $T/robo_portrait.py . && cp -R $T/fonts . && cp $T/render_template.py render.py
mkdir -p assets/logos assets/broll
```

3. **Plan** one section per idea; every element keyed to a spoken word (`at(word, approx)`), something new ~1 s.
4. **Write render.py:** `SECTIONS = [(t0, t1, fn)]` where `fn(cv, lt, t)` paints in 1920x1080 scene coordinates, then
   `run_portrait(SECTIONS, head="source/talking_head.mp4", out_dir=..., dur=DUR, full=FULL, crop=None)` (pass
   `crop=(x0, y0, x1, y1)` to lock it by hand). Preview, sheet, LOOK:

```bash
PREVIEW="1.0,4.0,9.5,20.0" OUT=frames/pv python3 render.py
COVERAGE=1 python3 render.py            # empty-canvas windows of 2 s or more -> coverage.json
for r in 0:3000 3000:6000 6000:9000; do RANGE=$r OUT=frames/out python3 render.py & done; wait   # 3 parallel max on a laptop
```

5. **Encode** with the cut's audio, levelled:

```bash
ffmpeg -y -framerate 30 -i frames/out/f%05d.jpg -i source/talking_head.mp4 -map 0:v -map 1:a:0 \
  -c:v libx264 -pix_fmt yuv420p -crf 17 -af "loudnorm=I=-14:TP=-1.5:LRA=7" -c:a aac -b:a 256k -ar 48000 \
  -movflags +faststart -shortest renders/final.mp4
```

   Check the start time is 0 and speech starts at 0. Deliver `work/<slug>-robo/renders/final.mp4`.
6. **Post (only when you say so):** Creator OS MCP `upload_media_from_url` / `create_upload_link` (or `POST
   https://mcp.creatoros.ca/v1/media`), then `create_post` / `POST /v1/posts` with post type `long_video`.

## 5b. Never leave the canvas empty

`COVERAGE=1 python3 render.py` sweeps the canvas at 3 fps and writes `coverage.json` with every window where almost
nothing is on screen for 2 s or more. Fill the real gaps with built content first, then hand what is left to `FULL`
(a list of `(t0, t1)` beats that belong to you alone: a personal line, the sign-off), which cuts to a full-screen,
static shot of your face with a 0.32 s blend each side.

## 6. Don'ts

- No big face card, oval or full-bleed face except ONE credibility beat and the `FULL` beats.
- No more than one accent word per title; no rainbow.
- No pop / bounce / whip / shake entrances; no flash transitions.
- No dot grids, scanlines, grain, code rain or neon on the canvas.
- No stretch where nothing new lands for more than ~3 s while you are making a point.

## Troubleshooting

- Text cut off on a card: use `fit_card` / `fit_title` from `robo_fx` instead of `card` / `title`.
- Portrait crop wrong (Haar locked onto something in the background): pass `crop=(x0, y0, x1, y1)` to `run_portrait`.
- `anchors not found` printed after a render: the word or the approx time in `at()` is off; fix it against
  `audio/words.json`.
- Frame looks busy: one idea per section, one accent word, and remove anything left of scene x 400.
