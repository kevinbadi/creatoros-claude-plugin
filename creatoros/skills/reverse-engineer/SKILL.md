---
name: reverse-engineer
description: "Reverse engineers the editing style of any reference video (YouTube, Reels or TikTok link, or a local file) and turns it into the first iteration of your own editing skill: measures pacing, visual events, motion, faces and layout, colour, loudness and speech pace, builds shot by shot contact sheets to study, then scaffolds a new STYLE-edit skill folder with the numbers, a style bible and a starter engine, proved by a demo render. Use for 'reverse engineer this edit', 'learn this editing style', 'copy how this video is edited' or 'make a skill from this video'."
metadata:
  version: "1"
  group: "Editing"
  title: "Copy Any Video's Edit Style"
  beta: "true"
---

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/reverse-engineer` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Also needs `yt-dlp` on PATH for `--url` sources (`pip install yt-dlp` or `brew install yt-dlp`).

# Copy Any Video's Edit Style: learn a style, ship skill iteration 1

This is how the pack's `fireship-style-edit` was born: a reference video measured shot by shot, then turned into an
engine + style bible. This skill makes that repeatable for any reference you hand it.

**Output:** a study folder (numbers + sheets) and a new skill folder `<style>-edit/` that renders a demo in that
style. Learn the grammar; never copy the reference's footage, music, logo or show name.

When the request is just "edit this in style X" and the pack already has that style, use the existing skill
instead: `fireship-style-edit` / `fireship-style-short` (faceless news), `gadzhi-edit` (warm premium long-form),
`nolan-edit` (trailer or cold open), `longform-animated-talking-head` (landscape hyper-edit),
`split-animated-talking-head` / `split-animated-short` (vertical talking heads).

## Critical rules

- No skill from numbers alone: step 2 (looking at every sheet) is mandatory.
- No reference assets in the new skill (their footage, music bed, logo, fonts-as-branding, show name).
- No "iteration 1" without a demo render and the side-by-side numbers check.
- Don't overwrite an existing skill (`--force` only when the creator asks to redo it).
- House rules carry over to every new skill (see Step 4).

## Step 1. Measure (`scripts/study.py`)

```bash
python3 skills/reverse-engineer/scripts/study.py --url "<reference url>" --slug <style> \
    [--start 0 --dur 300] [--prompt "names, products"] [--out work/<style>-study]
```

Downloads with yt-dlp (runs `yt-dlp -U` on a YouTube 403), trims to the span you want (default whole video, max
10 min; 2 to 5 min is plenty for a long-form style, the whole thing for a short), then measures:

| What | How | Why it matters |
|---|---|---|
| cuts, shot length median / mean / p10 / p90, cuts per min, % < 1 s / > 3 s | ffmpeg scene detection (`--threshold`, default 0.22, lower = more cuts) | the pacing rule |
| **visual events** (things landing: stickers, cards, cutouts) per min + median gap | frame-difference spikes at 10 fps | layered styles change every ~1 s WITHOUT cutting; cuts alone read them as slow |
| longest shots | from the cut list | the "builds" (diagrams, read-alongs) worth copying |
| motion, near-static stretches | frame differencing at 4 fps | "nothing static > X s" |
| face on screen %, face centre, face height | OpenCV face detection | faceless vs talking head vs split / band layout |
| palette, brightness | k-means on sampled frames | colour tokens |
| loudness (LUFS), loudness range, pauses | ebur128 + silencedetect | mix + jump-cut density |
| words, wpm, transcript | the pack's `lib/words.py` (faster-whisper + forced alignment) | narration pace, script formula |

Writes `report.md` / `report.json` (with measured verdicts), `audio/words.json` + `audio/transcript.txt`, and the
sheets:
- `frames/shots_NN.jpg`: ONE frame per shot, numbered, timestamped, with shot length.
- `frames/hook.jpg`: the first 3 s at 10 fps (what stops the scroll).
- `frames/dense_00_open.jpg`: the first 30 s at 2 fps (element changes inside shots).
- `frames/dense_0N_long.jpg`: the longest shots at 2 fps (how builds unfold).

If scene detection misses cuts (fades, whip pans, cuts between near-black cards) or double-counts (flashes), rerun
with `--threshold 0.15` / `0.3` and compare against the sheets. A cut list you didn't check is a guess. Learned on
the first test: a faceless news explainer read 3.65 s per shot at threshold 0.3 because most changes are elements
landing on a held black ground, not hard cuts; the visual-events metric (a new element every ~1 s) is what
captures that style.

## Step 2. LOOK (the part a script can't do)

Read every sheet with your image-reading tool (they are images). For each recurring element, write down: what it is
(card, sticker, meme, chart, cutout, caption, lower third, zoom, transition), how it **enters** (pop, slide, whip,
bulge), how long it **holds**, **where** it sits, what spoken moment triggers it, its **text style** (font family
look, colour, stroke, size, case), and how often it recurs. Also: the hook (hook.jpg), the ending, caption track
yes/no, layout (full-bleed, split, band, PiP), transitions per minute. Zoom in on anything unclear:
`ffmpeg -ss <t> -i work/<style>-study/source.mp4 -frames:v 1 x.png` and read it at full size. Fill the
"Fill in from the sheets" block at the bottom of `report.md`.

## Step 3. Scaffold iteration 1 (`scripts/scaffold_skill.py`)

```bash
python3 skills/reverse-engineer/scripts/scaffold_skill.py --study work/<style>-study \
    --name <style>-edit --title "<Creator / format name>" --base fireship|talking-head|longform|none \
    [--skills-dir <your project>/.claude/skills]
```

Pick the base engine closest to the style: **fireship** = faceless B-roll over a VO (16:9, or 9:16 when the study
is vertical); **talking-head** = vertical face-in-band compositor; **longform** = 16:9 talking head; **none** = write
a new engine. It creates `SKILL.md` with the numbers table and the rules that follow from them,
`references/study.md`, the base templates and a starter `render_template.py`. Base engines are always copied from
the pack; `--skills-dir` decides where the new skill lands (default: the pack's `skills/`; point it at your agent's
skills folder, e.g. `.claude/skills` in your project, so your agent picks the new skill up).

## Step 4. Write the style bible (fill every TODO in the new SKILL.md)

- `description:` one sentence of trigger criteria (when your agent should reach for this skill).
- **Structure**: the section formula with timings from the transcript (hook, setup, beats, payoff, CTA).
- **Devices table**: one row per recurring element from step 2, mapped to an engine function. If the base engine
  lacks a device, write it now (deterministic in t, PIL, cached) in `templates/`.
- **Text + captions**: closest open fonts (copy the TTFs into `templates/fonts/`), colours from the palette,
  stroke, size, position.
- **Don'ts**: what would break the style, phrased from the numbers.

House rules carry over to every new skill: literal visuals (what is said is what is shown, see
`fireship-style-edit` section 0), real screenshots and real post cards (never mocked up), no em or en dashes in
on-screen text, at most 10 s of any third-party clip, masters written to `renders/final.mp4` in the project folder.

## Step 5. Prove it: demo render

Build a 20 to 40 s demo in the new style using the new skill only (any VO you supply, or the study's own audio
for a side-by-side). Then compare against the reference:

1. Render, then run `study.py --file renders/demo.mp4 --slug <style>-demo --out work/<style>-demo-study` on your own
   output.
2. Put the two `report.md` number tables side by side: shot median, cuts/min, static stretches, face %, wpm, LUFS.
   Anything off by more than ~25% is a rule the skill didn't encode yet; fix the skill, not just the demo.
3. Tile both hook.jpg sheets next to each other and LOOK.
4. Keep the demo as `renders/final.mp4` in the project folder and add a Learnings line to the new SKILL.md.

That is iteration 1. The creator's notes on the demo drive iteration 2 (edit the SKILL.md rules and engine, then
re-render and re-measure).

## Examples

**Example 1: new style from a YouTube reference**
User says: "reverse engineer this video, learn the editing style: https://youtube.com/watch?v=..."
Actions:
1. `python3 skills/reverse-engineer/scripts/study.py --url "URL" --slug mrbeast --dur 300 --out work/mrbeast-study`
2. Read every sheet in `frames/` and fill the "Fill in from the sheets" block in `report.md`.
3. `python3 skills/reverse-engineer/scripts/scaffold_skill.py --study work/mrbeast-study --name mrbeast-style-edit --title "MrBeast" --base longform`
4. Fill every TODO in the new SKILL.md, render a 20-40 s demo, run `study.py --file renders/demo.mp4` on it and
   compare the number tables.
Result: `mrbeast-style-edit/` (iteration 1) plus the demo render.

**Example 2: a vertical short as reference**
User says: "Make a skill from how this reel is edited" (local file).
Actions:
1. `study.py --file work/reel.mp4 --slug reel-style` (whole clip; shorts are short).
2. Scaffold with `--base fireship` (faceless, switches to 9:16 when the study is vertical) or `--base talking-head`
   (face in a band).
Result: a vertical style skill with a demo render and side-by-side numbers.

## Troubleshooting

Error/Symptom: `study.py` exits with "--url or --file is required".
Cause: no source given.
Solution: pass `--url` or `--file`.

Error/Symptom: "download failed: ..." or a YouTube 403.
Cause: yt-dlp could not fetch the reference (Instagram often refuses anonymous downloads).
Solution: the script runs `yt-dlp -U` on a 403; otherwise download the file yourself and pass `--file`.

Error/Symptom: shot median looks too slow or too fast versus the sheets.
Cause: scene detection misses cuts (fades, whip pans, near-black cards) or double-counts flashes; layered styles
change elements without cutting.
Solution: rerun with `--threshold 0.15` / `0.3`, compare against the sheets, and read the visual-events metric.

Error/Symptom: sheets have no timestamps.
Cause: no monospace font found for the labels (Menlo on macOS, DejaVu Sans Mono on Linux).
Solution: install one of them, or read times off `cuts/cuts.txt`.

Error/Symptom: `scaffold_skill.py` exits with "... exists (pass --force to overwrite)".
Cause: the skill folder already exists.
Solution: pick a new `--name`; use `--force` only when the creator asks to redo it.
