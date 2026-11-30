---
name: multi-cursor-explainer
description: "One command turns a raw talking-head take into a finished 9:16 multi-cursor split short: named agent cursors (Smarty, Scrolly, Clippy, Posty, Loop or any agent you name) glide, click, drag, type and hand work to each other Figma-multiplayer style above your face, each action landing just before its spoken word, with auto cuts, locked face crop, big captions, a GIF hook on frame 0 and a comment-keyword CTA. Use when you want to show agents, skills or a workflow passing work between parts, or ask for agent cursors."
metadata:
  version: "1"
  group: "Editing"
  title: "Agent Cursors Explainer"
  beta: "true"
---

# Agent Cursors Explainer

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/multi-cursor-explainer` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

This skill also uses three other skills of the pack, so keep them installed: `split-animated-talking-head`
(split layout, captions, CTA card, hook GIF loader), `robo-edit` (Inter + JetBrains Mono fonts) and `sound-design`
(the UI SFX bank). `lib/words.py` transcribes on your machine (faster-whisper), no key needed.

## What you need

- **A raw talking-head take** (phone or webcam, any length; 30-100 s works best) whose script explains agents,
  skills or a workflow where work passes from one part to the next. Say the agent names out loud.
- Optional: `--handle @you` (shown on the post cards), `--link your.site/go` (the link chip in the DM beat),
  `--thumbs <folder>` with a few of your own reel covers for the research feed (otherwise stills from your take are
  used), and your own reaction GIF (see "Hook GIF" below).
- Optional `--llm`: an Ollama-compatible model on your own `OLLAMA_API_KEY` (plus `OLLAMA_BASE_URL`,
  `OLLAMA_TEXT_MODEL`) re-labels beats. Never required; any failure keeps the rule plan. Keys are read from the
  environment or a `.env.local` at the pack root.

## One command (end to end)

```bash
python3 skills/multi-cursor-explainer/scripts/run.py --take path/to/raw.mov \
    [--work work/<project>] [--agents Smarty,Scrolly,Clippy,Posty,Loop] [--keyword AGENTS] \
    [--handle @you] [--link your.site/go] [--thumbs path/to/covers] [--hook-gif SLUG] \
    [--out path/to/name.mp4] [--preview] [--llm] [--keep]
```

Raw take in, postable 1080x1920 mp4 out at `work/<take-slug>/renders/final.mp4` (or `--out`). Zero hand edits.
`--preview` renders 6 stills only (~40 s incl. transcription) into `renders/preview.jpg`. Work files live in
`work/<take-slug>/` (plan.json, words json, `renders/contact.jpg` at 4 fps + `contact_1s.jpg`); intermediates
are deleted after a good render (`--keep` keeps them). About 1 min of render per 30 s of output. It needs 3 GB+
free disk.

What it does, in order:
1. **Prep**: h264 30 fps CFR transcode, `lib/words.py` twice (turbo + forced alignment for captions, verbatim for
   cuts), auto-cut with MAX_GAP 0.30 / KEEP_GAP 0.14 rules, fillers out, restarts out (a repeated n-gram within ~3 s
   keeps the second take; 1-2 word repeats only when you broke off with a comma / pause), first segment snapped
   40 ms before the measured audio onset.
2. **Band**: YuNet face detect (bundled `templates/assets/models`, Haar fallback) on 16 frames, ONE locked crop,
   eyes at y~1280.
3. **Plan** (deterministic, `--llm` optional): beats of <= 2.6 s; agent names (+ "an agent called X", "agent number
   five", "agent posts" = Posty) spawn / label cursors; verbs map to actions: find/research/scroll = select zone over
   a thumb feed, write/type/build = type into a field, cut/clip/edit/turn = chop a waveform into clip cards,
   post/ship/launch = post cards flip to posted, send/pass/share = handoff (to "You" on "back to me", to everyone on
   "all agents"), loop/learn/analytics/"feed back" = chart + insights.md dragged back to the first cursor,
   comment/DM = funnel. Otherwise: logo tiles, live counters for numbers, typed notes, chips dropped into the tray,
   word-synced checklists. Work changes form in a tray (brand.md / SKILL.md / clip / post / DM sent). Idle cursors
   dock and drift.
4. **Layout**: SPLIT 900 (cursor panel on top, your face band below, Luckiest Guy captions on the split line),
   frame 0 = a hook GIF picked from the transcript + hook card, headers per agent, comment-keyword CTA (`--keyword`,
   else "comment X" from the transcript; 1-2 syllables, never an agent name).
5. **Finish**: UI SFX -4 dB under the voice, -14 LUFS, no grain, no shake. QA fails the run unless video + audio
   start at 0, frame 0 has a picture and speech starts <= 0.12 s. LOOK at `renders/contact.jpg` before delivering.

Fix the pipeline, not the output: if a take comes out wrong, change `scripts/run.py` (rules, vocab, layouts) and
re-run, instead of patching one render by hand.

Known agents (name, role, colour, verb affinity) are in `AGENTS` in `run.py`: Smarty (brand brain, purple),
Scrolly (research, yellow), Clippy (clips, red), Posty (posts, pink), Loop (self-improving, green), DMs (comment to
DM, blue). Any other agent you name ("an agent called Rex") gets the next free colour and a role from its verbs.
Pass your own cast with `--agents`.

### Hook GIF

Short-form opens on a real picture on frame 0, never a chip and a text card alone: the render hard-fails without
one. Two GIFs ship in `skills/multi-cursor-explainer/templates/assets/gifs/` (`phone-blowup`, `mind-blown`), and
the planner picks by transcript keywords. To use your own, add a folder
`templates/assets/gifs/<slug>/` with frames `f0001.jpg, f0002.jpg, ...` (or `.png`, 30 fps) plus a
`meta.json` (`{"fps": 30, "frames": N, "width": W, "height": H}`); the planner then considers it by its slug
words, and `--hook-gif <slug>` forces it. To pull one from Giphy on your own `GIPHY_API_KEY`, run the fetcher from
the templates folder so it lands in the right place:

```bash
cd skills/multi-cursor-explainer/templates
python3 ../../split-animated-talking-head/scripts/fetch_giphy.py --query 'mind blown' --list
python3 ../../split-animated-talking-head/scripts/fetch_giphy.py --query 'mind blown' --slug my-reaction --pick 2
cd ../../..
```

Pick reactions that fit the opening line; avoid GIFs of real, recognisable people unless you have the rights.

## Critical

1. **One cursor per agent or role**, its own colour, a white rim and a rounded name tag with the Claude starburst.
   Tags start as dots, spring open to the name, can be renamed to a job, and flip to a check when the beat is done.
2. **Motion = the measured reference numbers** (defaults in `templates/cursors.py`): moves 0.25-0.45 s
   smootherstep, 3 % overshoot settling in ~0.16 s, ~3 px/s idle drift so a cursor never freezes, directional
   motion blur on moving tags. Do not slow these down.
3. **Each action lands 0.1-0.4 s BEFORE its word** (word times from `lib/words.py`).
4. **The cursors interact**: drag zones, type into fields, hand items to each other (`handoff`), follow, point at,
   gather at the end. A cursor that only floats around is a fail. Work should change form as it passes down the
   line (brand.md, then SKILL.md, clip, post, "DM sent").
5. Opaque objects stay off your face; cursors may cross it. Captions: big white words, upcoming ones faded.
6. Quiet UI SFX only (click, type, pop) mixed under the voice via `sc.sfx_mix`. No grain, no em dashes on screen
   (`clean()` enforces it).

## Reference study

`references/REVERSE.md` is the frame-by-frame study of the reel this style was rebuilt from ("5 Claudes are editing
this video"): canvas, cursor shape and colours, tag lifecycle, measured motion (durations, speed profile,
overshoot, idle drift, blur), how the cursors interact, the beat-by-beat sync table, captions, layout and sound,
plus the reference-vs-remake numbers. Read it before changing motion or layout rules.

## Template API (hand-built overlays or faceless versions)

```python
import sys; sys.path.insert(0, "skills/multi-cursor-explainer/templates")
from cursors import Scene, PALETTE as P
sc = Scene(1080, 1920, dur=20)
smarty = sc.cursor("Smarty", "brand brain", P["purple"], start=(200, 900)); smarty.label(0.4)
clippy = sc.cursor("Clippy", "clips", P["red"], start=(900, 700)); clippy.label(0.8)
card = sc.item(sc.file_card("SKILL.md", "edit style", P["yellow"]), (540, 1200), t_in=0.5)
smarty.drag(card, (800, 1400), 1.2, 1.6); smarty.handoff(card, clippy, 2.0, 2.4); smarty.done(9.5)
sc.render_mov("work/<project>/layer.mov")   # transparent ProRes 4444 overlay
sc.render_mp4("work/<project>/demo.mp4", bg=sc.canvas(), audio="work/<project>/mix.m4a")
```

Building blocks (docstrings in `templates/cursors.py`):
- Cursor: `move_to`, `click`, `hover`, `point_at`, `drag`, `handoff`, `type_into`, `follow`, `idle`, `label`,
  `done`, `say` (a mono role tag beside the work), `show`.
- Item: `move_to`, `highlight`, `fade`, `swap` (the same object changes form).
- Scene: `cursor`, `item`, `select` (Figma selection box: marching dashes, handles, label, dims badge), `field`
  (typing field with caret and send), `captions`, `layer`, `cue` (an SFX cue), and sprites `file_card`, `chip`,
  `clip_card`, `post_card` (pass your `handle`), `tile` (a logo from `templates/assets/logos`), `glass_card`,
  `hook_card`, `canvas`; output `frame`, `render_mov`, `render_png`, `render_mp4`, `sfx_mix`.
- `arrow_layer(sc, a, b, col, t, ...)` draws a curved arrow; `frame_at(video, t, w)` grabs a still from a video.

For a split short, render a panel-sized scene (1080 x 1056 design space) and compose per frame with
`split-animated-talking-head`'s `split_frame` exactly like `scripts/run.py` does (`compose()` in `main`). For an
overlay on a full-frame talking head, `render_mov` and lay the ProRes layer over your footage with ffmpeg.

## Post it (only when you say so)

Upload `work/<take-slug>/renders/final.mp4` with the Creator OS MCP tool `create_upload_link` / `upload_media_from_url` (or
`POST https://mcp.creatoros.ca/v1/media` with your `CREATOROS_API_KEY`), then publish with MCP `create_post` (or
`POST /v1/posts`). Pair the comment keyword with a Creator OS comment-to-DM automation so "comment AGENTS" really
sends the link.
