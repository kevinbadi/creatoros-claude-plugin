---
name: price-race-split
description: "Price Race Split, a 9:16 comparison beat: the same example video shown twice, stacked on black with gutters all round, each copy with a label pill and a live price counter; the expensive side races up while the cheap side crawls, then a '10X CHEAPER' style stamp lands. Use when an edit needs to show that one tool or model is N times cheaper (or faster) than another. Not a full edit on its own: drop it into a split-animated or other vertical edit as one beat."
metadata:
  version: "1"
  group: "Editing"
  title: "Price Race Comparison"
  beta: "true"
---

# Price Race Comparison

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/price-race-split` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** an example clip of the thing being priced (a generated or demo video), the two prices as you say
them, and the word timings of your narration (`audio/words.json` from your edit) to land the counters on.

## Critical

1. **The picture is an example video, never your face.** Both copies play the same clip so the only difference the
   viewer sees is the price. Use a generated / demo clip of the thing being priced.
2. **Black gutters all round.** Two 960x540 frames at y=330 and y=1090 on pure black. That keeps both copies inside
   the middle ~800px a scroller sees first. Never full-bleed stacked bands.
3. **Counters race, they don't jump.** Linear meters from 0. The expensive side lands on its price first, at the
   moment it is spoken. The cheap side lands on its own spoken price. The difference in speed IS the message.
4. **Cheap side on top, lime; expensive side underneath, red.** Labels are dark pills centred on the top edge of each
   frame: `NAME  $0.00` in Oswald 60.
5. **Stamp lands in the pause on the cheap price** ("10X CHEAPER"), centred under the bottom frame. Header line above
   the top frame ("SAME VIDEO, SAME PROMPT").
6. Captions sit on the middle bar between the frames.
7. **Check the brief before using it on a sponsored post.** Many brands don't allow comparisons with, or naming of,
   a competitor. Ask or read the brief first, and keep a non-comparison version of the beat ready (Example 2).
8. Real prices only, current on the day you render, and the same unit on both sides (per video, per second, per
   1,000 credits...).

## Use

Standalone segment (then splice or overlay it into the edit at the spoken anchor):

```bash
python3 skills/price-race-split/scripts/price_race.py --clip work/<project>/assets/example.mp4 \
  --out work/<project>/renders/race.mp4 --dur 8.1 \
  --top "Model A" 0.15 7.2 --bottom "Model B" 1.54 5.1 --stamp "10X CHEAPER" 6.1 \
  --header "SAME VIDEO, SAME PROMPT" --audio work/<project>/audio/narration.m4a --audio-start 6.7
```

`--top/--bottom = LABEL FINAL_PRICE LAND_SECONDS` (seconds from the segment start when that counter reaches its
price: land the cheap one on the spoken price, the expensive one earlier so it visibly races). Without `--audio` the
segment is silent.

Inside a bespoke PIL edit: put `skills/price-race-split/scripts` on `sys.path`, `from price_race import frame`, and
return `frame(t - seg_start, clip_frame, cfg)` for the segment, then draw captions at
`y = (EX_TOP + EX_H + EX_BOT) // 2`. Land times come from `words.json` anchors (the spoken prices). The font is the
pack's Oswald Bold (`skills/longform-animated-talking-head/templates/fonts/`).

## Examples

**Example 1: model price comparison**
You say: "Show that Model A is 10x cheaper than Model B, money counter going up faster on Model B."
Find a demo clip, anchor the land times on the two spoken prices, run `price_race.py`, splice at the line.
Result: the stacked race beat in the middle of the reel.

**Example 2: the brand vetoes comparisons**
Swap the beat for a single-model showcase: the same letterboxed frame on black, typed prompt above it, the result
playing, spec chips popping on the spoken words. In the split-animated skill that is `KD.showcase(...)` from
`skills/split-animated-talking-head/templates/kev_devices.py`.
