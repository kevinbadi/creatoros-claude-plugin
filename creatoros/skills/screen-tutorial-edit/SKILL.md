---
name: screen-tutorial-edit
description: "Build a silent, timed screen-tutorial short (1080x1920) from a screen recording plus a silent webcam clip: a hook card, then a body with the webcam strip on top, a running speedrun clock, one numbered step line and the zoom-cropped screen recording below, then a payoff card with the comment CTA. Use for a screen tutorial, a step-by-step over your screen, a no-talking-head tutorial, a speedrun tutorial or a how-I-did-X-in-under-N-seconds reel. Not for edits where someone speaks to camera or for animated explainers."
metadata:
  version: "1"
  group: "Editing"
  title: "Silent Screen Tutorial (speedrun)"
  beta: "true"
---

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/screen-tutorial-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

# Screen tutorial (silent, timed, step-by-step)

The format was decoded from a real silent screen-tutorial reel (43.4s). Every geometry number and
timing in this skill was measured off that file; the measurements and the full beat map live in
`skills/screen-tutorial-edit/references/format-anatomy.md`. Read that before the first build.

What you supply: the screen recording (or one composed capture, see below), a silent webcam take
of you at the desk, the feature or tool the video shows, and the niche. Everything else is built
here. No paid tools or keys are needed: the music and the hit are synthesised locally.

## Critical

- **Nobody speaks.** The bed is music, start to finish. No voiceover, no transcript, no
  `words.json`, no caption engine, no filler cut. The step lines are the script.
- **The open-on-the-first-word rule does not apply, the picture rules still do.** There is no
  first spoken word to open on, but frame 0 is still a picture (the hook clip), never black, and
  both streams must report `start_time=0`. `render.py` hard-fails on a black frame 0.
- **Coming out of the last step, hand the frame back to the camera with a move, not a dissolve.**
  A cross-dissolve between a full-bleed UI and a centred clip ghosts one through the other and
  reads rough. `payoff.move` (0.5 to 0.7s) slides the screen panel out of frame downwards, travels
  the head from the tutorial strip into the card position as it grows into it, fades the clock
  and step line off and the CTA on. `payoff.fade` is the cheap fallback, not the answer.
- **Three acts, two hard cuts, nothing else.** Hook card ~7.5s, tutorial ~32s, payoff card ~4s.
  No transitions, no whips, no punch zooms, no shake, no glass, no counters, no GIFs, no grain.
  Dropping talking-head editing craft into this breaks the format: it only works because it
  looks like an unedited capture.
- **Geometry lock (1080x1920):** webcam strip `y 0..600` full width, timer pill centred on the
  seam at `y=600`, step line centred at `y=726` (~52px), screen recording `y 842..1920`. Hook and
  payoff cards: clip at `y 595..1325`, caption block centred at `y=466` above, `y=1415` below.
  These are in `templates/layout.py`; do not re-derive them per project.
- **Zoom-crop the desktop capture, always.** A full 16:9 desktop shown at 1080 wide is unreadable
  on a phone and it is the number one way this format fails. The reference pushes ~1.7x. Crop in
  `prep_sources.py` to the window the step is about, then push further per step with the step's
  `zoom`/`ax`/`ay`.
- **The clock sells it.** `MM:SS.hh`, counting up in real time, starting ~0.7s after the cut into
  the tutorial layout, never pausing, never resetting. The hook line is therefore a TIME claim
  ("in under 40 seconds"), and the clock has to still be under that number at the last step. If
  the run does not fit, speed the screen capture up in prep (`--speed 0.85`), do not fake the
  clock.
- **One tool, named once, in a middle step, with `(Link in bio)`.** That is the only promotion in
  the body. The ask lives in the payoff card: `Comment "<KEYWORD>" for <the thing>`, and the
  keyword matches the caption and your comment-to-DM automation.
- **On-screen text:** white, one system sans, no stroke, no em/en dashes (sanitised in
  `overlays.py`), sentence case, one emoji at most per card line. Step lines stay under ~45
  characters or they auto-shrink and stop looking native.
- Publish only when you say so, through Creator OS (see Posting).

## What has to be captured

**Capture it in ONE file, already laid out.** Two separate files mean the body is cut and sped up
while the audio comes from the webcam take, so the keyboard clatter drifts off the typing. One
file fixes it at the source.

The OBS / Streamlabs scene to save once:

```
Canvas / output resolution  1080 x 1920   (Settings > Video, both Base and Output)
Source 1  webcam        cropped and placed at x=0  y=0    w=1080  h=600
Source 2  display capture  scaled ~1.7x, cropped, placed at x=0 y=842 w=1080 h=1078
          (the 600..842 band stays black: the clock and the step line go there)
Audio     mic + desktop audio on the same track, so clicks and keys are in the file
Recording Settings > Output > Recording, mp4, 30fps, CRF ~18
```

Then the capture IS the body layout, `plan.json` points at it with `tutorial.composed`, and the
renderer only draws the clock and the step line over it. Nothing is recomposited, so the sound
cannot drift. Cut the long bits out with `prep_sources.py --trim/--speed` and run the SAME trim
and speed over the audio with `--audio`, then `--join` both in step order.

Shoot the hook bit and the laid-back payoff in the same session, on the same camera, as their
own short takes (the cards use a centred clip, not the vertical layout).

**Fallback, two files:**

1. **The screen recording.** The whole workflow, done properly, at full desktop resolution. Do
   not stop and restart; one take, mistakes included, is fine because the tutorial act is cut
   from the good middle. Keep the cursor visible.
2. **The silent webcam clip.** Same room, same framing, whole session: you at the desk with the
   keyboard and hands in frame. You never talk. It needs (a) ~8 seconds of a bit to camera for
   the hook (the reference eats a chip and reacts), (b) the body, where your only job is to be
   visibly typing, and (c) ~4 seconds of a reaction with the phone or the result for the payoff.

If there is only one webcam file, all three acts can point at it with different `in` offsets.

With two files the audio is a compromise: take the capture's own audio per window with
`--audio` (same trim, same speed) and join it, so the clicks still land on the clicks. The
webcam take's room tone is only a bed, never the sound of the workflow.

**A capture is only as legible as its pixels.** A 1280x720 screen recording has to be pushed
~2x to read on a phone, which is the ceiling on how tight a crop can go. Record at 1920x1080 or
higher. A webcam PIP burned into the corner of the capture gets in the way of every crop near
it: mask it with `prep_sources.py --mask WxH+X+Y` before cropping.

## The landscape scene

A common working setup is a **1920x1080** OBS / Streamlabs scene: the browser on the left, a large
webcam block bottom-right, one file for the whole run. The screen keeps its native pixels so a
push into it is sharp, and the head block carries the upscale. `tutorial.cam_rect` / `screen_rect`
compose the vertical frame from those two rectangles; `hook.rect` / `payoff.rect` pull the intro
and the sign-off out of the same capture, so a single recording is the whole video. A worked set
of numbers is in `templates/briefs.json` under `_scene_landscape`; measure your own scene's
rectangles and use those.

```
   0 .. 100    black      SAFE_TOP, Instagram's top row
 100 .. 920    head       cam_rect (1372, 470, 548x610), cam_ay 0.32
 920 .. 1060   band       the clock on the seam, the step line in the gap
1060 .. 1920   screen     screen_rect (0, 140, 1360x940), scr_ax 0.42
```

`cam_ay 0.32` is not cosmetic: people lean in and out while they work, and a crop anchored at the
top of the block puts the band across the mouth. 0.32 holds hat-to-chin in every posture.

**The ending:** `payoff.move` 0.45s (the screen slides away and the head travels into the card),
`dur` 2.9s, `cta_at` 0.45 with `cta_dur` 2.45. Three seconds, CTA up for almost all of it. The
move reads the live geometry, never the module defaults, or the head jumps on its first frame.

## The brief is two words

All the engine needs besides the raw video is the feature the video shows and the niche (GTA
clipping, streamer clipping, podcast clipping...), which decides the text on screen.

```bash
python3 skills/screen-tutorial-edit/scripts/new_project.py rent-gta --feature clippy --niche gta --sec 40
```

That resolves, from `templates/briefs.json` + `templates/captions.json`: the step lines, the hook
block, the payoff CTA, the keyword, the caption with its hashtags, and a `dm_key` label for the
DM copy your comment-to-DM automation sends. The footage is the only other input. Niches `gta`,
`streamer`, `kick`, `youtuber`, `podcast`, `irl`, `sports`, `tv`, `general` differ in the channels
named in step 1, the hook subject and one topical hashtag. `--method` picks how step 1 finds the
work (`content-rewards`, `whop`, `ask-claude`, `ask-chatgpt`, `ask-gemini`, `ask-grok`,
`search-youtube`, `search-twitch`); only the step 1 line changes. `--hook N` / `--caption N` pick
variants.

`clippy` (a Creator OS agent) is the one feature shipped as a worked example. **Add your own
product or tool** as a new key under `features` in `templates/briefs.json`: `keyword`, `label`,
`dm_key`, `steps`, `hooks`, `payoff_top`, `hashtags`.

Only the window trims are left to decide, because only a human watching the capture knows where
each step starts and ends.

**Adding a feature:** record that flow once and watch it before writing its steps. A step line
names a literal UI action, so it cannot be written from product docs; a step that does not match
the picture is the second way this format fails (see `_adding_a_feature` in briefs.json).

## The research step as an animation

Many step-1 methods are "ask Claude / ChatGPT / Gemini / Grok" or a search. Screen recording those
is the weakest beat in the format: the window is the wrong shape, the typing runs at whatever
speed you typed, and the answer lands when it lands. `templates/chat_ui.py` +
`scripts/chat_anim.py` rebuild it as an animation at 1360x940, the same size `prep_sources`
writes, so it joins with the real windows and the renderer treats it as any other step.

```bash
CHAT_GREETING="Back at it, Sam" \
python3 skills/screen-tutorial-edit/scripts/chat_anim.py --app claude \
  --prompt "best clipping programs for GTA" --answer work/<slug>-screen/work/answer.txt \
  --dur 6.5 --out work/<slug>-screen/work/w1.mp4
```

Beats: empty input with a greeting (`CHAT_GREETING`, put your own name in it), the prompt types in
with a caret, it lifts into a user bubble, a thinking shimmer, then the answer streams. Four
palettes and marks (Claude, ChatGPT, Gemini, Grok). `--link URL` underlines a link in the answer,
clicks it and pops "Copied link", the bridge into the next step. `--no-search` drops the
"Searched the web" pill. Prompts come from the niche list: "best clipping programs for GTA" /
"for Twitch streamers" / "for podcasts" / "for IRL streamers".

**The answer must be what the model actually said.** Paste a real reply into `--answer` (a text
file, one line per line). An invented answer that happens to recommend your product is a
fabricated endorsement on a public page. With nothing real to show, `--no-answer` ends on the
thinking state: honest, and it looks the same.

## Caption

One short line, an emoji, the comment keyword, the hashtags. Nothing else: no SEO paragraph, no
line breaks, no em dashes. The caption has to read like it was typed in five seconds, because the
video already did the explaining. `templates/captions.json` holds the bank (26 lines) plus hashtag
sets per topic; add your own. Rotate it so two posts never open the same way, and swap `{KW}` for
the video's keyword.

```
No way it's this easy 😂 comment "clip" for a guide
#clippingwithai #aisidehustle #aitoolsforcreators #whop
```

The keyword is one word, and it is the same word in the payoff card, the caption and the
comment-to-DM setup. The usual rule puts `Comment "KEYWORD"` in the caption's first sentence (it
has to clear the "more" fold); this format puts a one-line reaction in front of it instead, which
is what the reference reel does. Trial-reel posts keep the keyword first.

## Two variants: silent and spoken

| | silent | spoken |
|---|---|---|
| audio | synth techno bed + the countdown hit | **your voice only**, highpass 70 + loudnorm -14, no bed |
| windows | chosen by eye, sped up to fit the clock | your sentences, **speed 1.0 always** |
| step timing | wherever the window starts | when you **say** that step |
| cut pass | none needed | ums, false starts and dead air out |
| opens on | the hook clip's picture | your **first spoken word** |

Everything else is identical: same geometry, same clock, same zooms and marks, same cards. For the
spoken variant run:

```bash
python3 skills/screen-tutorial-edit/scripts/speech_cut.py work/<slug>-screen/raw/capture.mp4 \
  --steps work/<slug>-screen/work/steps.txt --out work/<slug>-screen/work/cut.json
```

It transcribes with the pack's shared word-timed transcriber (`lib/words.py`, verbatim so the ums
are in the transcript to cut), builds the keep list, tells you where each step line lands in your
speech and prints the window commands. A step that prints `t=None` was never said, or its line
needs to match the spoken words more closely.

**Keep spoken windows at real speed, and cut tighter instead.** A step's window has to last as
long as the sentence, and the wrong way to get there is compressing a long stretch of screen into
it: 18 seconds of settings squeezed into 5 reads as a blur while you calmly describe one action.
Pick a SHORTER source window around the moment you are describing and play it at 1.0. Hold every
spoken window between about 0.8 and 1.2; if a step needs 4 seconds, cut the right 4 seconds.

**Never speed a spoken window past that.** `--speed 0.6` on a silent capture is free; on a voice
it chipmunks it. If a spoken run is too long, cut more of it, do not compress time.

**Never put music under the voice:** a bed reads as random background noise messing with the
speech. The hit on the countdown is fine because nobody is talking over it.

## Sound

Three layers, in this order of importance:

1. **The capture's own audio:** keys, clicks, UI. This is the point of the format and it stays
   on top. Build it per window with `prep_sources.py --audio` (same trim and speed as the
   picture) and `--join` it.
2. **A hit on the "1"** of the countdown, where the layout cuts. `sound.py --impact OUT.wav` writes a
   riser that *ends* at `--lead` seconds in, followed by the drop, so place it at
   `cut - lead`.
3. **A techno / coding bed** under the body. `sound.py --music OUT.wav --dur N --bpm 126` synthesises
   it: four-on-the-floor that adds bass at bar 2 and an arp at bar 3.

**When the body is a montage, drop the capture audio after the cut and run music only.** Cutting
and speeding six windows means the keys land near, but not on, the typing; near is worse than
absent. Keep the hook's own audio, fade it under the hit, and let the bed carry the body. With a
single composed capture this does not apply: the audio is in sync by construction and the keys
stay in.

`sound.py` generates both from scratch with numpy. That is deliberate: a post should not carry a
copyrighted or trending sound it has no rights to, and this format has no voiceover to carry it
instead. Mix the music around 0.25 and the hit around 0.7 against the capture audio at 1.0, then
`alimiter` + `loudnorm=I=-14:TP=-1.5`. If the music ever fights the keyboard, the music loses.

## Workflow

```bash
# 0. from the pack root
cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"

# 1. scaffold (writes work/<slug>-screen/: raw/ assets/ renders/ work/ plan.json + the templates)
python3 skills/screen-tutorial-edit/scripts/new_project.py <slug> --feature <feature> --niche <niche> --sec 40
S="$PWD/skills/screen-tutorial-edit/scripts/prep_sources.py"
cd work/<slug>-screen            # put your captures in raw/

# 2. look at the sources, then normalise them into assets/
python3 $S --probe raw/screen.mov
python3 $S --screen raw/screen.mov --out assets/screen.mp4 --trim 12 70 \
           --crop 1980x1045+1150+500 --speed 0.85     # crop onto the panel, speed to fit the clock
python3 $S --cam raw/webcam.mov --out assets/webcam.mp4 --trim 12 70
python3 $S --cam raw/webcam.mov --out assets/hook.mp4   --trim 0 7.5
python3 $S --cam raw/webcam.mov --out assets/payoff.mp4 --trim 92 96

# 2b. music and the hit (no licensed track needed)
python3 sound.py --music assets/music.wav --dur 45 --bpm 126   # set plan.json "music" to it
python3 sound.py --impact work/impact.wav --lead 1.1           # riser ENDS at the hit: place at cut - lead

# 3. write plan.json: the hook claim, the step list with its times, the CTA
#    (the step `t` values from the brief are placeholders: use the ones prep_sources --join prints)
# 4. look before you encode
python3 render.py --contact-sheet          # renders/contact_sheet.png, 12 stills
# 5. render (4 slices in parallel) and mux
mkdir -p renders/parts
for r in "0 330" "330 660" "660 990" "990 1290"; do a=${r% *}; b=${r#* }; \
  (python3 render.py --range $a $b > renders/parts/log_$a.txt 2>&1) & done; wait
python3 render.py --concat                 # renders/final.mp4 + the 1080x1920 / start_time check
```

The finished video is `work/<slug>-screen/renders/final.mp4`.

`plan.json` is the whole edit: three acts, a step list, four clip paths and a music track. The
schema with every field is in the docstring at the top of `templates/render.py` (copied into the
project). A second video is a new `plan.json`, never a new renderer.

## Writing the steps

Five or six steps in ~32 seconds, in the reference's shape: a long establishing step 1 (~12s),
two short middle steps that almost flicker (~2 to 4s), then a long payoff step (~10s). Each line:

- starts `Step N:` and names one literal UI action: go to, copy, paste, click, pick, schedule
- is one sentence, sentence case, under ~45 characters
- matches what is actually on the screen at that second, to the frame

Write the step list FIRST, then record the screen to it. A step that describes something the
viewer cannot see happening is the second way this format fails.

The hook line is a claim plus a time: *"Clipping GTA 6 to retire my parents / in under 40
seconds"*. The payoff is a reaction line plus the comment CTA.

## QA before delivery

1. `renders/contact_sheet.png`: is the screen readable in every tile at phone size?
2. Frame 0 is the hook picture, not black (`render.py` fails the render otherwise).
3. `ffprobe`: 1080x1920, video and audio both `start_time=0`, duration matches the plan.
4. The clock at the last step is still under the number the hook promised.
5. Step text matches the screen at that second; no em dash; the keyword matches the caption.
6. The music is a bed you are allowed to use. No trending or copyrighted sound you lack rights to.

## Posting (only when you say so)

Post through Creator OS, never a platform's own upload:

1. Upload `renders/final.mp4` with `POST https://api.creatoros.ca/v1/media` (raw body +
   `?filename=final.mp4`, bearer `$CREATOROS_API_KEY`), or MCP `create_upload_link` /
   `upload_media_from_url`.
2. Publish with MCP `create_post` / `POST /v1/posts` as a `short_video`, with the caption from the
   brief. To catch comments on the keyword, set up a comment-to-DM automation in Creator OS on
   the same keyword.
3. Running several posts a day on one page: space them at least 30 minutes apart. Instagram
   refuses Trial Reels on pages under roughly 200 followers; when a Trial Reel is refused,
   re-post the same video as a normal reel rather than dropping the slot.

## Troubleshooting

Symptom: the screen recording is unreadable on a phone.
Cause: the desktop was fitted, not zoom-cropped.
Solution: re-run `prep_sources.py --crop` onto the window itself, and add a per-step `zoom`.

Symptom: emoji missing from the hook or CTA line.
Cause: PIL could not open a colour emoji font (`fonts.py` looks for Apple Color Emoji, which
only exists on macOS, and warns).
Solution: drop the emoji from the line, or add the machine's working size to `EMOJI_SIZES`.

Symptom: the clock passes the time promised in the hook.
Cause: the real workflow is longer than the claim.
Solution: speed the capture up in prep, or cut a step. Never re-time the clock in the renderer.

Symptom: parallel slices produce nothing and the shell prints no error.
Cause: the background jobs' output was discarded.
Solution: redirect each slice to `renders/parts/log_<a>.txt` as in the workflow above.
