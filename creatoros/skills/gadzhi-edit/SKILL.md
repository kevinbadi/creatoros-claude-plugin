---
name: gadzhi-edit
description: "Warm, premium long-form edit of your own talking head in the Iman Gadzhi style (16:9, 1920x1080): calm cuts on sentence ends, a two-angle illusion, a warm lamp-lit grade, serif italic lines typed on beside your head with starburst bullets, handwritten accent words, glowing bold headlines, paper-on-wood explainer cards with scorecards, dark hero-object scenes with a blue horizon glow, glass icon tiles, screen-recording cards and an original warm music bed. Use for a premium, calm business, money or self-improvement long-form, or a classy explainer. Not for fast hyper-edits, vertical talking heads, faceless news B-roll or trailers."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Premium Warm"
  beta: "true"
---

# YouTube Premium Warm (Gadzhi-style long-form)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/gadzhi-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your talking-head footage** (one continuous take works best; 16:9). Film with a warm practical lamp in frame and
  a lowered key light: the grade warms the picture, it can't fake a dark set.
- Optional: your **screen recordings** and the **logos** of the tools you name (PNG with transparency).
- **macOS fonts.** The engine draws with the system Baskerville Italic, Snell Roundhand, Bradley Hand and Avenir Next
  (`/System/Library/Fonts/...`). On Linux / Windows, edit the font constants at the top of
  `skills/gadzhi-edit/templates/gadzhi_engine.py` (`SERIF_IT`, `SERIF`, `SCRIPT`, `MARKER`, `SANS_HEAVY`, `SANS`) to
  fonts you have (an elegant serif italic, a script, a marker hand, a geometric sans).

No paid API is involved: the music bed is synthesized by the engine.

The grammar was learned by measuring five of Iman Gadzhi's long-form uploads (notes in
`references/study-notes.md`, numbers in `references/video-stats.json`). **Learn the grammar, never the assets:** no
frames, music, avatars, branding or set copied. Your own footage, fonts, procedural textures, real brand logos and a
synthesized bed.

Engine: `skills/gadzhi-edit/templates/gadzhi_engine.py`.

## Critical rules

- **Learn the grammar, never the assets** (see above).
- **On-screen text summarises your words truthfully; never invent numbers or claims.**
- **No em/en dashes on screen** (`clean()` swaps them).
- **No 3D cartoon-avatar scenes** (the reference uses AI-generated cartoon versions of the host; this engine doesn't
  reproduce them). Use your footage, a PaperCard or a HeroScene there instead.
- **A scene must show something within 0.5 s of starting**: tiles timed to late words leave seconds of empty navy.
  Land the first element ~0.4 s in, the rest on their words.
- Loudness: two-pass linear loudnorm to -14 LUFS (static gain), built into `render()`.

## 1. The numbers

| Measure | Reference videos | Default |
|---|---|---|
| Hard-cut median shot | 3.0 to 5.0 s (p10 0.5 to 2, p90 7 to 12) | angle switch or scene every 3 to 6 s, ON sentence ends |
| Hook (first 60 s) | 1.3 to 2x more cuts than the body (0.27 to 0.48 vs 0.15 to 0.25 cuts/s) | densest devices in the first minute |
| Speech | ~212 wpm, steady | no jump-cut chop, keep breaths short |
| Black frames | almost none | none; scenes cross-dissolve 6 frames |
| Music | warm bed under everything | `warm_bed()` ducked under the voice |

## 2. Devices (engine -> when)

On the talking head (`ed.add(...)`):
- `TypedList(t0, t1, [(text, t), ...], xy)`: THE signature. Serif italic, typed at 24 chars/s, a starburst bullet
  pops 0.18 s before each line, soft shadow, no box, in the negative space beside the head. 2 to 4 short lines that
  summarise what you're saying ("Self-improving / Generates leads").
- `TypedLine(t0, t1, text, xy)`: one serif italic line typed across the lower frame for direct-address beats
  ("This video isn't for you").
- `Script(t0, t1, word, xy)`: handwritten accent word in pen blue, written left to right. One emotional word, on the
  word ("terribly").
- `Headline(t0, t1, [(word, t), ...], xy)`: bold white caps with a warm glow, one pop per word. Hype beats only
  (1 per 30 to 60 s).
- `ed.angles([...])`: the two-camera illusion. Alternates wide / 1.28x tight on the face at the listed output times.
  Put switches on sentence starts.

Full-frame scenes (picture replaced, the voice keeps going):
- `GlassTiles(t0, t1, [logo paths], times, title)`: tools/platforms named in the line, popping in on their words, on
  navy with a blue horizon glow.
- `HeroScene(t0, t1, img, caption, word_times)`: one glowing object + a short white caption.
- `PaperCard(t0, t1, title, [(item, t), ...], score, score_t, sub)`: printed sheet on a wooden table, items type on
  and get ticked in marker, a circled handwritten score. Use for frameworks, checklists, "what you'll learn",
  comparisons/scorecards.
- `ScreenCard(t0, t1, clip, caption)`: your screen recording as a glowing rounded card.

## 3. Pipeline

```bash
export PYTHONPATH="$PWD/skills/gadzhi-edit/templates"
WD=work/<slug>-gadzhi && mkdir -p $WD/{renders,logos} && cp "<your footage>" $WD/raw.mov
```

1. **Words**: transcribe and print `word@time` for the range you're editing, then plan from it:
   ```bash
   python3 lib/words.py $WD/raw.mov --output_dir $WD
   python3 -c "import json;d=json.load(open('$WD/raw.json'));print(' '.join(f\"{w['word'].strip()}@{w['start']:.1f}\" for s in d['segments'] for w in s['words']))"
   ```
2. **Face position**: grab one frame with a grid and set `face=(x, y)`:
   `ffmpeg -ss 5 -i $WD/raw.mov -frames:v 1 -vf "scale=1920:1080,drawgrid=w=120:h=120:t=1:c=white@0.5" $WD/grid.jpg`.
   Typed lists go in the clean negative space beside the head (e.g. a plain wall at x 1240+, y 260+).
3. **Shot list**: `time | your words | device | text on screen`. On-screen text summarises your words truthfully;
   never invent numbers or claims. A device every 3 to 6 s in the hook, every 6 to 12 s after.
4. **`render.py`** in `$WD` (output time = source time - `src0`):
   ```python
   import os
   from gadzhi_engine import *
   ed = Edit(Source("raw.mov"), src0=0.0, src1=50.0, face=(1180, 380))
   ed.angles([3.9, 11.3, 20.0])
   ed.add(TypedList(20.5, 30.0, [("Self-improving", 25.5), ("Generates leads", 27.2)], xy=(1180, 300)))
   ed.add(Script(12.6, 15.0, "terribly", xy=(1240, 640)))
   ed.add(Headline(17.0, 20.0, [("THE", 17.1), ("BEST", 17.4)], xy=(960, 180)))
   ed.add(HeroScene(30.5, 36.4, "logos/tool.png", "An engine that gains traction every day", [31.0, 31.6]))
   ed.add(PaperCard(36.4, 44.0, "What you'll learn", [("Set it up", 37.0), ("Make it improve", 39.2)], score="23/25", score_t=42.0))
   prev = os.environ.get("PREVIEW")
   ed.render("renders/final.mp4", preview=[float(x) for x in prev.split(",")] if prev else None)
   ```
5. **Preview**: `cd $WD && PREVIEW="2.5,9,13.8,..." python3 render.py` -> `renders/final_preview.jpg`; LOOK.
6. **Render**: `python3 render.py` (~100 s per 50 s of video), QA a 1/2 s contact sheet
   (`ffmpeg -i renders/final.mp4 -vf "fps=2,scale=320:-1,tile=8x8" renders/sheet.jpg`) and check loudness is about
   -14 LUFS (`ffmpeg -i renders/final.mp4 -af ebur128 -f null -`).

Output: `work/<slug>-gadzhi/renders/final.mp4`. To post it: upload with `POST https://mcp.creatoros.ca/v1/media` (or MCP
`create_upload_link` / `upload_media_from_url`), then `create_post` / `POST /v1/posts` with `post_type: "long_video"`, only when
you say to.

## Examples

**Example 1: premium edit of a long-form talking head**
User says: "Do an Iman Gadzhi style edit of the first minute of my video."
Actions:
1. Make `work/<slug>-gadzhi/`, write `render.py` from the template above, set the source, `src0/src1`, `face`.
2. Transcribe, print `word@time`, place typed lists in the negative space.
3. Shot list `time | your words | device | text on screen`, devices every 3 to 6 s in the hook.
4. `PREVIEW=...` then `python3 render.py`, QA a 1/2 s contact sheet and LUFS (~-14).
Result: a warm 1920x1080 edit at `work/<slug>-gadzhi/renders/final.mp4`.

**Example 2: framework or checklist beat**
User says: "Make the 'what you'll learn' part look like a scorecard on paper."
Actions:
1. Add a `PaperCard(t0, t1, title, [(item, t), ...], score, score_t, sub)` with item times from the transcript.
2. Preview the frames around it and check something lands within 0.5 s.
Result: a full-frame paper-on-wood card with ticked items and a circled handwritten score while the voice continues.

## Troubleshooting

Error/Symptom: a scene shows empty navy for seconds.
Cause: tiles or items timed to late words.
Solution: land the first element ~0.4 s into the scene, the rest on their words.

Error/Symptom: the grade does not look warm enough.
Cause: a cool daylight room; the grade can't fake a dark set.
Solution: film with a warm practical lamp in frame and lower the key light.

Error/Symptom: `OSError: cannot open resource` on a font.
Cause: not on macOS (the engine uses macOS system fonts).
Solution: point the font constants at the top of `gadzhi_engine.py` to fonts you have.

Error/Symptom: ffmpeg prints "Broken pipe" at the end of a render.
Cause: the source stream is closed after the last frame.
Solution: harmless; ignore it.

More grammar detail: `references/study-notes.md` (devices, pacing) and `references/video-stats.json` (measured numbers).
