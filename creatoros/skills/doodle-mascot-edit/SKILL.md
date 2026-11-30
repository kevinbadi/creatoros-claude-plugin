---
name: doodle-mascot-edit
description: "Turns a voice track (your short script read aloud) into a 9:16 cartoon video starring a code-drawn waist-up mascot of you that lip-syncs the audio and physically handles the edit: carrying elements in, punching headlines apart, slapping props off the page, stretching numbers. Art styles include clay 3D, notebook doodle, prime-time cartoon looks, block game and anime. Use when you want a mascot video, a doodle or diary-style edit, or to bring a cartoon version of yourself to life from an audio file. Not for talking-head footage edits or faceless b-roll edits."
metadata:
  version: "1"
  group: "Editing"
  title: "Cartoon You Talking Head"
  beta: "true"
---

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/doodle-mascot-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Extra for this skill:

- **PyTorch** (`pip install torch`, CPU is fine) for the 3D style, **OpenCV** for `video_card`, and openai-whisper as
  the transcription fallback (the pack's `lib/words.py` is used first when present).
- **Rhubarb Lip Sync** (real phoneme recognition, strongly recommended): download the build for your OS from the Rhubarb
  Lip Sync GitHub releases and either put `rhubarb` on your PATH or unzip it into `~/.local/share/rhubarb/` (on Apple
  silicon the x86 build runs under Rosetta). `lipsync.py` uses it automatically and prints `(rhubarb)`; if it prints
  `(words)` the binary was not found and it fell back to dictionary phonemes.
- The **sound-design** skill (`skills/sound-design` in the same pack) does the mix.
- Optional: a **Giphy API key** of your own (`export GIPHY_API_KEY=...`) for reaction GIFs.
- The `terminal` prop and the example edit use the Menlo font at its macOS system path; on Linux / Windows point
  those two `ImageFont.truetype` calls at any monospace `.ttf`.

## What you supply

- `voice.m4a` (or .mp3): your script read aloud. This is the whole video's clock.
- `look.json`: what your cartoon looks like (below). Without it you get the starter character (tan skin, cyan cap,
  black tank top with the Creator OS icon).
- Your logos / brand marks / screenshots for props, in `work/<project>/assets/`.
- Optional `audio/bed.mp3`: a background sound you have the rights to.

## Make it look like you: `look.json`

Everything is drawn in code (Python + PIL, no image generation, no credits). Put `look.json` in the project folder
(or set `MASCOT_LOOK=path/to/look.json`):

```json
{
  "skin": "#e9b48f",
  "skin_shade": "#cf9470",
  "blush": "#f0967f",
  "stubble": "#be8c70",
  "eyes": "#704828",
  "hair": "#2c221e",
  "cap": "#2b8cf0",
  "cap_dark": "#1c68c4",
  "shirt": "#18181c",
  "shirt_hi": "#4e505c",
  "logo": "assets/my-logo.png"
}
```

Every key is optional; colours are `"#rrggbb"` or `[r, g, b]`. `skin_shade` and `cap_dark` are derived when left out.
Set `stubble` to the same colour as `skin` for a clean-shaven face. `logo` is the chest mark (a square PNG on a black
background melts into a black shirt best); `""` gives a plain shirt. The 3D render, the block render and every drawn
style read the same file (the drawn cartoon styles keep their own skin convention, e.g. the yellow prime-time look,
but take your hair and shirt). Check it before anything else:

```bash
python3 skills/doodle-mascot-edit/scripts/mascot3d.py work/<project>/turnaround.png   # 3D turnaround + seconds per frame
python3 skills/doodle-mascot-edit/scripts/styles.py work/<project>/styles.png        # every drawn style side by side
python3 skills/doodle-mascot-edit/scripts/mascot.py work/<project>/rig.png           # the rig's model sheet
```

(run them with the project folder as the working directory, or with `MASCOT_LOOK` set, so they find `look.json`.)

## Critical rules

- **Waist-up only. No legs, ever.** The mascot rises from the bottom edge of the frame; it slides, ducks and hops, it does not walk on feet.
- **Never a white or pale background.** Pages are saturated colour (`TEAL_BG` default, `GRAPHITE`, `SUN`, `CORAL`, `VIOLET`); change colour per section with `st.scene(t, COLOR)`. The mascot carries a white die-cut sticker edge, and text carries a white or ink stroke, so both read on any page.
- **Lip sync runs on Rhubarb** (real phoneme recognition), not on guessed timings. The lip sync is the product.
- **It is real 3D.** `scripts/mascot3d.py` sphere-traces a signed-distance-field body in torch (CPU) and shades it like a clay toy; the head truly turns (yaw / pitch / roll) and the face is projected onto it. The flat `mascot.py` drawing is only the rig (pose maths, IK, mouth shapes), never the picture in the 3D style. (`MASCOT_GPU=1` tries Apple's GPU; CPU is usually faster here because of the many tiny ops.)
- **It never bends sideways.** No lean. It turns its head toward what it is doing, slides, ducks, hops, and can be pushed in or pulled back with `st.zoom()`. At any size the waist stays under the bottom edge; nothing below the torso is ever shown. When other content owns the page it drops into a round corner badge with `st.bubble(t0, t1)` and keeps talking.
- **Motion is spring-smoothed.** Every channel (position, scale, arm angles, head, brows) is run through a spring before it reaches the body (`Actor.bake`), which gives the overshoot and settle that makes it feel alive. Do not add hard snaps or a line boil.
- **3D look:** real eyeballs with lids, brows as geometry, cheeks, soft key light with ambient occlusion and a warm skin terminator, a cool rim light, no outline, a soft cast shadow, a soft glow on the cap. Flat painted-on eyes on a ball, a cartoon ink outline or sticker edge around a 3D render, and toon-banded skin all looked bad; don't bring them back. Keep the motion system exactly as it is.
- **Page and type:** lifted graphite wash (`CHAR`), never white; captions are Luckiest Guy caps, white, 7px black stroke, key words in `KEY_COL` with a tight halo and one impact pop as the word lands; overlay text is Oswald Bold; accents NEON / ORANGE / HOT. Tools: `title_card`, `chip`, `gif` (a Giphy reaction GIF, fetched first, see Pipeline), `counter_card` (an Apple-style rolling counter), `st.hit` (shockwave + sparks + flare + small shake), `st.punch` (rare whole-frame punch-in), 2-frame RGB split on `st.scene` cuts. Choreography: the named thing is big, one use per GIF per video, no synced pulse, punch-ins at least 8 s apart.
- **Sound design is its own skill: `skills/sound-design`** (read its SKILL.md for the cue kinds and mixing rules). Every action here logs a cue; `sound_design.design(stage, voice, out, bed)` (a shim in `scripts/` that loads the sound-design skill) turns the cues into a mix: one effect per cue from the sound-design skill's free SFX bank, your background sound underneath (`audio/bed.mp3`, put in place with `pick_sound.mjs`), voice on top, ducked and levelled to -14 LUFS. It writes `<mix>.cues.json`, the cue sheet.
- **Art styles.** `Stage(..., style=)` picks the look; the rig, motion, lip sync, effects and sound are identical across all of them. `3d` (clay render, `mascot3d.py`), `minecraft` (ray-cast boxes with pixel textures, `mascot_mc.py`), and the drawn ones in `styles.py`: `wimpy` (notebook doodle), `simpsons`, `familyguy`, `pokemon` (90s TV-anime cel), `anime` (modern shonen). Run one with `MASCOT_STYLE=simpsons python3 edit.py render` -> `renders/final_simpsons.mp4`. Each style has its own page colour; in an edit use `st.page` / `st.tone(k)` for section colours, never a hard-coded one. These are original drawings of your mascot in the manner of each style: never copy a character, logo or frame from the shows. New style = a head function + a palette row in `STYLES`; check it with `python3 styles.py sheet.png`.
- **Strongest styles: `wimpy` and `familyguy`.** Start with those two unless you want another.
- **Second character: `anime_glam`.** `Stage(lip, scale=1.7, style="anime_glam")` (`scripts/anime_glam.py`): a modern-anime adult woman (platinum-blonde waves, silver heart necklace, black corset top, cropped pink jacket slipping off the shoulders, winged liner, rose lipstick). Edit the palette constants at the top of the file to match your own look or brand. Keep it non-explicit (no nudity). Same rig, IK, arm poses and lip sync as the main mascot. Expressions: `st.express(t0, t1, name)` with `anime_glam.EXPRESSIONS` (neutral, smile, laugh, smirk, wink, flirty, surprised, shocked, pout, angry, sad, thinking). Character sheet: `python3 scripts/anime_glam.py sheet.png`.
- **Accent mode: the mascot inside a faceless fast-cut short.** Build the short with the `fireship-style-short` skill as usual, then let the mascot ride its `post=` hook: `st = stage.Stage("lipsync.json", scale=1.5, style="familyguy"); st.hide_mascot()`, one `st.pop_up(t0, t1, prop=...)` per important beat (hook, product name, punchline, CTA; it comes up holding the plate over its head, or `pose=` for a gesture), and `post = lambda canvas, t: (st.overlay(canvas, t), captions(canvas, t))`. Captions drop to y=1478 while it is up (`st.mascot_up(t)`) so they sit under its chin, not on its mouth. Sound: log sticker and cut cues with `st.cue`, then `design(st, voice, mix, bed)` and mux the frames with that mix. Reference: `references/example_fireship_short.py`. Import the stage as a module (`import stage as MS`), never `from stage import *`, in a fast-cut render.py: both define `sticker`, `card`, `font`.
  - **Entry edges:** `st.pop_up(..., edge="bottom"|"top"|"left"|"right", along=px)`. Top hangs it in upside down, left/right lean it in sideways, its waist always behind that edge; captions drop under its chin only for bottom entries (`st.mascot_low(t)`). Props are held on bottom entries only (a sign would read sideways or upside down).
  - **Never both hands over its head** (that pose looks bad): a held prop rides above its head shifted to `side`, on one raised palm, the other arm down.
- What makes it look "higher quality": shading on skin, a real face (iris, lids, beard shadow), the sticker edge and coloured pages. Push there first.

## Pipeline

```bash
cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"
SK=skills/doodle-mascot-edit
P=work/<project>                                     # your project folder: voice.m4a, look.json, assets/
mkdir -p $P/assets $P/audio $P/renders
python3 $SK/scripts/lipsync.py $P/voice.m4a --out $P/lipsync.json --prompt "<your brand>, <product names>, <tool names>"
cp $SK/references/example_edit.py $P/edit.py         # then rewrite the beats for your script
(cd $P && python3 ../../skills/split-animated-talking-head/scripts/fetch_giphy.py --query "mind blown" --list)   # needs GIPHY_API_KEY; then --id <id> --slug <slug>
node $SK/scripts/pick_sound.mjs --file <your-sound.mp3> --out $P/audio/bed.mp3          # optional background sound
python3 $P/edit.py sheet 1.0 5.2 9.3                 # contact sheet at those times -> sheet_<style>.png (look before rendering)
python3 $P/edit.py render                            # sound design + video -> $P/renders/final.mp4 ; `render 12 18` renders one stretch
```

`fetch_giphy.py` writes `assets/gifs/<slug>/` (frames + meta.json) relative to where it runs, which is where `gif()`
reads them; the example `edit.py` changes into its own folder for the same reason. `edit.py` finds the skill through
`$CREATOROS_EDIT_HOME` (default `~/.creatoros/edit-skills`).

1. `lipsync.py` prints the transcript. Fix product-name mishears in `lipsync.json` `words` and rerun with `--words`.
2. Write `edit.py`: one beat per spoken idea, timed off the word timestamps the script prints.
3. Sheet, fix, render, watch. Final file: `work/<project>/renders/final.mp4` (or `final_<style>.mp4`).

Render time: the drawn styles do about 35 s of video in about 20 s; the 3D style takes about 1.2 s per full-size frame
(a 32 s video takes roughly 5 minutes on 9 cores).

## The files

| File | What it is |
|---|---|
| `scripts/mascot3d.py` | The 3D picture: SDF body, clay shading, cap glow, face texture. `python3 mascot3d.py out.png` renders a turnaround sheet and prints seconds per frame. |
| `scripts/mascot.py` | The rig and the look loader. `State` = every control (mouth, blink, brows, head, lean, crouch, both arms). Arms are two-bone IK with rubber-hose stretch, so a hand can be sent to any point. `python3 mascot.py out.png` draws the model sheet. |
| `scripts/styles.py`, `scripts/mascot_mc.py`, `scripts/anime_glam.py` | The other looks on the same rig. |
| `scripts/lipsync.py` | Audio to mouth shapes. Whisper gives the words (captions + beat timing); Rhubarb gives the mouth cues (A to H mapped onto our 10 shapes); the loudness envelope opens the jaw wider on loud syllables and shuts it in silence. `--engine words` is the no-Rhubarb fallback (CMU dict phonemes spread across word times). |
| `scripts/stage.py` | The world. Props (`text` (use `plate=True` when it holds it in front of its body), `caption`, `card`, `video_card`, `counter`, `doodle`, `sticker`, `brand` (an svg / png logo as a sticker; simple-icons svgs come from `https://cdn.simpleicons.org/<slug>`), `terminal` (types itself), `checklist_item`) with keyframe tracks, the `Actor`, the action verbs, `hit()` impact lines, `render()` and `sheet()`. |
| `scripts/pick_sound.mjs` | Copies or downloads your background sound to `audio/bed.mp3`. |
| `scripts/sound_design.py` | Shim that loads the sound-design skill. |

## Writing an edit

The mascot and every element share one world (1080x1920, mascot scale 1.05: waist at the bottom edge, shoulders near y=1690, head top near y=1070).
Actions write keyframes on the mascot and on the prop together, and its hands are pinned to points on the prop, so contact
is exact. Each action returns the time it ends. `t` is seconds on the audio clock.

| Verb | What happens |
|---|---|
| `carry_in(t, prop, x, place=(x,y))` | Comes in from off screen with the prop over its head, tosses it up to `place`. |
| `jump_hit(t, prop, effect)` | Jump-punches it from below at `t`. `shatter` (text flies apart), `swap` (becomes another prop, the ? block move), `fly`, `count`, `bump`. |
| `slap(t, prop, direction)` | Backhands it off the page (`kick` is an alias). It must be beside the mascot within reach. |
| `pull_in(t, prop, x, side)` / `push(t, prop, to_x)` | Drags it in from off screen by its edge / shoves it along and off. |
| `hold_up(t, prop, dur, side)` then `toss(t, prop, (x,y))` | Presents it on one palm beside its head, then lobs it onto the page. |
| `draw_in(t, prop, dur)` / `erase(t, prop)` | Writes it on with a finger tracing the edge / wipes it off. |
| `stretch(t, prop, sx)` | Pulls it down to its chest, grabs both ends, stretches it wider. |
| `pump(t, prop, reps, value=(track, [..]))` | Overhead-presses it; each rep pushes a `counter` up. |
| `tap(t, prop, swap=)` | Pokes it; it pops or turns into something else. |
| `walk`, `enter`, `jump`, `gesture`, `flex`, `look_at` | Plain movement and acting. |

Finish every edit with `st.captions(y=250)` (word-by-word captions from the transcript) and `st.auto_gestures()`
(talking gestures in every gap between actions, so it never stands frozen). Blinks, slides, breathing and head bob
on loud syllables are automatic.

`references/example_edit.py` is a complete real edit (a 32 s product short: logos carried in and slapped off, a job
title punched apart, a terminal with the mascot as a corner badge, a rolling skill counter, a written checklist that
scrolls away, a GIF reaction and a held comment-keyword CTA). Copy it and replace the beats; its asset names
(`claude.svg`, `hootsuite.svg`, ...) are that video's, so swap in your own files.

## Rules

- **One physical beat per spoken idea, on the word.** The mascot does the edit; nothing just fades in. If a prop appears, it brought it, drew it, pulled it out or punched it into existence.
- **Reach.** Hands reach to about y=1100 (arms stretch 1.6x). Anything higher is a `jump_hit` (it hops), a `toss` target, or gets brought down (`stretch` does this itself). Things it holds sit in front of it (z >= 12), page elements behind (z = 5).
- **Layout.** Captions y=215, headline zone y=440 to 700, things it punches around y=880, side props beside its head (y 1000 to 1500) after sliding it to x=262 or so.
- **Mouth first.** Do not shrink it under scale 0.9 while it is talking; the lip sync is the product.
- **No em or en dashes** in any on-screen text (`clean()` scrubs them; keep it on any new text path).
- **Pointing hand = index finger on the thumb edge with the thumb out.** Never draw a lone centred finger on a fist.
- A list in the script becomes a checklist it writes row by row (`checklist_item` + `draw_in`, tick `pop_in` after each); when it scrolls away, fade each row before it reaches the captions.
- Look at a `sheet` at every action's contact time before a full render.

## Extending

- New arm pose: add an `Arm(a1, a2, hand)` to `ARM_POSES` (0 = hanging, 90 = out to the side, 180 = up, negative = across the body), then check it on the model sheet.
- New prop type: a function that returns `Prop(image_or_fn_of_t)`. New verb: a `Stage` method that keys the actor tracks and calls `k.grab(side, t0, t1, lambda tt: prop.pt(tt, u, v))` for hand contact, then `k.mark_busy(t0, t1)`.
- 16:9: change `W, H, GROUND` at the top of `stage.py`.

## Posting (only when you say so)

Upload the render through Creator OS: MCP `create_upload_link` (or `upload_media_from_url`), or `POST https://api.creatoros.ca/v1/media`
with your `CREATOROS_API_KEY` and the raw file body (`?filename=final.mp4`). Then publish with MCP `create_post` or
`POST /v1/posts` (`short_video`) to the accounts you pick.

## Troubleshooting

Error/Symptom: an arm crosses the face during a reach.
Cause: the target is on the other side of the body, so the elbow flips up.
Solution: use the near-side hand (`side=`), or slide the mascot so the prop is on that side.

Error/Symptom: hands do not touch the prop.
Cause: the grab point is beyond 1.6x arm reach.
Solution: move the prop or the mascot, or use `jump_hit` / `toss` for anything overhead.

Error/Symptom: `Can't pickle local object` on render.
Cause: the stage was passed to a worker instead of read from the fork.
Solution: render through `stage.render()` only; build the whole stage before calling it.

Error/Symptom: mouth moves during silence or lags a word.
Cause: Whisper word boundaries drifted.
Solution: fix that word's `start`/`end` in `lipsync.json`, rebuild with `--words`.

Error/Symptom: the mascot still has the starter colours.
Cause: `look.json` was not found (it is read from the current working directory or `MASCOT_LOOK`).
Solution: run from the project folder or `export MASCOT_LOOK=work/<project>/look.json`.
