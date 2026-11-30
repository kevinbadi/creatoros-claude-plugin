---
name: nolan-edit
description: "Cinematic 'Nolan edit' of your own footage (16:9, 1920x1080): 2.39 letterbox, a cold desaturated teal/cream grade with grain, tiny wide-tracked title cards on black, black-frame punctuation, cross-cut timeline labels, slow push-ins and an original synthesized score (ticking clock, Shepard-tone riser, low brass hits) that builds and then drops to total silence before the title. Use for a movie-trailer style cut, an epic cold open for a video, chapter openers or a dramatic recap. Not for a full tutorial edit, a warm premium long-form, vertical talking heads or faceless news B-roll."
metadata:
  version: "1"
  group: "Editing"
  title: "Cinematic Trailer / Cold Open"
  beta: "true"
---

# Cinematic Trailer / Cold Open (Nolan trailer grammar)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/nolan-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your footage**: a talking-head video (or several) with lines worth quoting, plus any screen recordings.
- **macOS's Avenir Next** (the title face, `/System/Library/Fonts/Avenir Next.ttc`). On Linux / Windows set `AVENIR`
  and `FONT_IDX` at the top of `skills/nolan-edit/templates/nolan_engine.py` to a clean geometric sans you have.

No paid API is involved: the whole score is synthesized by the engine.

The grammar was learned by measuring 7 official Nolan trailers (Oppenheimer x2, Interstellar, Dunkirk, Tenet x2,
Inception): cut timing, black frames, silences, loudness curve, letterbox and colour. Numbers:
`references/trailer-stats.json`. **Learn the grammar, never the assets:** no film footage, no score, no studio logos,
no title treatments copied. Full films are never downloaded.

Engine: `skills/nolan-edit/templates/nolan_engine.py`.

## Critical rules

- **Loudness is static gain, never dynamic loudnorm**: dynamic loudnorm lifts the silent cold open to -9 dB and
  flattens the whole build. The engine runs a two-pass linear loudnorm to -14 LUFS (it lands about -15.6 when the
  true-peak ceiling binds; that's fine).
- Subtitles live in the bottom letterbox bar, never over the picture. No em/en dashes on screen (the subtitle builder
  swaps them).
- Screen recordings take the grade well (they read as "the lab"); keep them under 3 s each here.
- Only original audio in the score: no film score, no samples ripped from anything.
- Avenir Next (system font) is the title face. Don't imitate a specific film's title logo.
- Lines are your real words, never reordered into a claim you didn't make; title cards state only true numbers.

## 1. The numbers (measured)

| Measure | Trailers | Use in your edits |
|---|---|---|
| Median shot | 1.1 to 1.6 s (Dunkirk, Oppenheimer, Tenet); 2.3 to 3.3 s (Interstellar, Inception) | dialogue shots 2 to 6 s, montage beats 1 to 2 s |
| Cut density | **accelerates**: Oppenheimer 0.16 -> 0.78 cuts/s by quarter, Dunkirk 0.41 -> 0.66 | slow first third, fastest just before the drop |
| Black frames | 6 to 39 per trailer, 8 to 26 s total | a black beat between lines, before every title |
| Silence | cold opens start silent (Oppenheimer 6.2 s); 1 to 8 s total silence right before the end title | `score.silence(drop, title)` then `score.hit(title)` |
| Loudness | builds steadily, peak at 90 to 99% of the runtime, then the drop | ticks + drone -> Shepard riser -> swell -> hit -> silence -> hit |
| Aspect | 2.2 to 2.4 | 2.39 bars; open to full frame ONCE for the biggest reveal (`open_imax=True`) |
| Colour | mean luma ~0.2 (dark), saturation 0.26 to 0.47, shadows green-teal, highlights warm cream | `grade()` |
| Titles | small, widely tracked caps, centred, white on pure black, a bold line over a light line | `Title([...])`, `big=True` only for the final card |

## 2. Devices (engine -> when)

- `Black(dur)`: punctuation. 0.25 to 0.6 s between lines; 1.5 to 2 s for the drop before the title.
- `Title(dur, ["LINE ONE", "line two"])`: 2 to 3 s, fades 0.35 s. The script's thesis in 2 to 4 words per line
  ("NINE VISITORS / A DAY", "A SELF-IMPROVING / SEO ENGINE"). Facts only.
- `Clip(src, t0, t1, push=(1.0, 1.05))`: your line, letterboxed, slow push-in, subtitles in the bottom bar (from the
  words list), graded. `label=("THE PROBLEM", "WEEK 2")` puts a cross-cut timeline label in the top bar
  (Dunkirk-style parallel timelines, your own text).
- `Clip(..., aspect=16/9, open_imax=True)`: the bars retract on the one reveal (the big number).
- `Clip(..., over_black=True)`: the **button line**: your last line plays over black after the title.
- `Clip(..., audio_t0=X)`: J/L cut, the line from elsewhere over this picture (voice over b-roll).
- Score (all original, synthesized): `ticks` (accelerating clock, e.g. 52 -> 176 bpm), `drone`, `boom` (low thud on
  a black beat), `shepard` (endless rising tension, crescendo), `swell` (reverse rise into a cut), `hit` (low brass
  "braam" + sub + impact), `silence` (mutes music AND dialogue). Dialogue ducks the music automatically.

## 3. Structure (the trailer arc, works for educational content)

1. **Cold open** (0 to 5 s): black, near silence, ticks start. "<YOUR CHANNEL> / PRESENTS".
2. **The problem** (5 to 20 s): 1 to 2 honest lines, a black beat and a title card with the hard number.
3. **The build** (20 to 35 s): the Shepard riser starts, label "THE BUILD", a title with the thesis.
4. **Acceleration** (35 to 45 s): shorter shots (1 to 2 s), screen recordings graded like film, ticks speeding up.
5. **Reveal**: the result on screen, bars open to full frame, a hit.
6. **Drop**: 1.5 to 2 s of black and TOTAL silence.
7. **Title**: hit + big card (the video's name / "the full build on <your channel>").
8. **Button**: one human line over black.

For a long educational video use the arc as the **cold open / trailer** (30 to 60 s) and as chapter openers
(Title + label + one push-in line). Don't Nolan-grade a 10-minute screen tutorial.

## 4. Pipeline

```bash
export PYTHONPATH="$PWD/skills/nolan-edit/templates"
WD=work/<slug>-nolan && mkdir -p $WD/renders && cp "<your footage>" $WD/raw.mov
```

1. **Words** -> `$WD/words.json` (`[[word, start, end]]`); reuse the one from another edit of the same source when it
   exists. Find each line's exact start/end from the words.
   ```bash
   python3 lib/words.py $WD/raw.mov --output_dir $WD
   python3 -c "import json;d=json.load(open('$WD/raw.json'));json.dump([[w['word'],w['start'],w['end']] for s in d['segments'] for w in s['words']],open('$WD/words.json','w'))"
   ```
2. **Shot list**: `out time | line (verbatim) | device | label`. Lines are your real words, never reordered into a
   claim you didn't make. Title cards state only true numbers.
3. **`render.py`** in `$WD` (score events are placed on the OUTPUT timeline):
   ```python
   import json, os
   from nolan_engine import *
   WORDS = json.load(open("words.json"))
   src = Source("raw.mov")
   shots = [
       Black(2.0), Title(3, ["YOUR CHANNEL", "presents"]), Black(0.4),
       Clip(src, 11.9, 13.9, push=(1.0, 1.05), label=("THE PROBLEM", "DAY 1")), Black(0.4),
       Title(2.5, ["NINE VISITORS", "a day"]),
       # ... the build, the acceleration ...
       Clip(src, 40.2, 42.0, aspect=16 / 9, open_imax=True),          # the reveal
       Black(1.8),                                                      # the drop
       Title(3.2, ["THE FULL BUILD", "on your channel"], big=True),
       Clip(src, 55.0, 57.5, over_black=True),                          # the button line
   ]
   score = Score()
   score.ticks(2, 30, bpm0=52, bpm1=176); score.drone(0, 30); score.shepard(18, 38)
   score.hit(30.4); score.silence(32.2, 34.0); score.hit(34.0)
   prev = os.environ.get("PREVIEW")
   render(shots, score, "renders/final.mp4", words=WORDS, preview=[float(x) for x in prev.split(",")] if prev else None)
   ```
   Print `timeline(shots)` to get each shot's output start time and place the score events on it.
4. **Preview**: `cd $WD && PREVIEW="1,4,8,..." python3 render.py` -> `renders/*_preview.jpg`; LOOK.
5. **Render**: `python3 render.py` (about 2 min for 50 s; frames pipe straight to x264), then QA: a 1/2 s contact
   sheet + per-second RMS (quiet open, silence before the title, hit on the title):
   `ffmpeg -i renders/final.mp4 -af "astats=metadata=1:reset=30,ametadata=print:key=lavfi.astats.Overall.RMS_level" -f null - 2>&1 | grep RMS_level`.

Output: `work/<slug>-nolan/renders/final.mp4`. To post it: upload with `POST https://mcp.creatoros.ca/v1/media` (or MCP
`create_upload_link` / `upload_media_from_url`), then `create_post` / `POST /v1/posts`, only when you say to.

## Examples

**Example 1: trailer for a long-form video**
User says: "Make a Nolan edit trailer for my latest video."
Actions:
1. Make `work/<slug>-nolan/`, write `render.py` from the template above, set the source and words.
2. Make `words.json`, pick verbatim lines for the trailer arc (section 3).
3. Shot list `out time | line (verbatim) | device | label`, with `Black`, `Title`, `Clip` and the score calls.
4. `PREVIEW=...`, `python3 render.py`, QA a 1/2 s contact sheet + per-second RMS.
Result: a ~48 s letterboxed trailer at `work/<slug>-nolan/renders/final.mp4`.

**Example 2: cinematic cold open / chapter openers**
User says: "Give my new tutorial an epic cinematic cold open."
Actions:
1. Build a 30 to 60 s arc (cold open, problem, build, reveal, drop, title, button) from your best lines.
2. Optionally reuse `Title` + label + one push-in line as chapter openers; leave the screen tutorial itself un-graded.
Result: a cold open clip to place before the main edit.

## Troubleshooting

Error/Symptom: the silent cold open comes out loud and the build sounds flat.
Cause: dynamic loudnorm.
Solution: keep the engine's two-pass linear loudnorm to -14 LUFS (landing near -15.6 when the true-peak ceiling binds is fine).

Error/Symptom: no silence before the title, or the hit is missing.
Cause: score calls not placed on the drop.
Solution: `score.silence(drop, title)` then `score.hit(title)` at the output times from `timeline(shots)`; confirm with the per-second RMS QA.

Error/Symptom: subtitles sit over the picture or show dashes.
Cause: text placed outside the bottom bar or raw transcript text.
Solution: subtitles live in the bottom letterbox bar (the subtitle builder swaps em/en dashes).

Error/Symptom: `OSError: cannot open resource` on the font.
Cause: not on macOS.
Solution: set `AVENIR` / `FONT_IDX` in `nolan_engine.py` to a font you have.

Measured numbers per trailer: `references/trailer-stats.json`.
