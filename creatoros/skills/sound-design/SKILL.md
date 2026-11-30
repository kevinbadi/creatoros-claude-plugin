---
name: sound-design
description: "Sound design for video edits: puts a sound effect on every on-screen action (whoosh, pop, hit, type, ding and more), lays a music bed under the voice that ducks when someone speaks, and levels the result to -14 LUFS. Works on a finished video from the shell or inside any Python render script. Use when you ask for sound design, sound effects, SFX, a music bed or background sound on an edit, or when another editing skill needs its final audio mix."
metadata:
  version: "1"
  group: "Editing"
  title: "Sound Design + Music Bed"
  beta: "true"
---

# Sound Design + Music Bed

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/sound-design` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Turns a list of moments ("at 1.2 s a card slams in") into a finished audio mix: the right effect on each moment,
music quietly underneath, voice on top. One Python file, ffmpeg, and a bank of free effects. It plugs into any
editing workflow because all it needs is the voice track and a list of cues.

## Requirements

- `ffmpeg` and `ffprobe` on PATH, Python 3.9+ (standard library only)
- Internet once, to download the effect bank on first run (about 1.3 MB, 50 clips from Mixkit's free sound effects
  library). The clips are not shipped in the pack: Mixkit's licence lets each person download their own copy for
  free, it does not allow passing the files on.

## The two ways to use it

**1. On a finished video (no code changes to the editor):**

```bash
S=skills/sound-design/scripts
python3 $S/sound_design.py --video work/<project>/renders/final.mp4 --cues cues.json --bed music.mp3 --mux work/<project>/renders/final_sound.mp4
python3 $S/sound_design.py --video edit.mp4 --auto-cuts --mux edit_sound.mp4     # a whoosh on every hard cut
python3 $S/sound_design.py --video edit.mp4 --cues cues.json --plan             # print the cue sheet, write nothing
```

`--voice` takes a separate voice file when the video has no audio yet. `--mux` copies the picture untouched and
replaces the audio.

**2. Inside a Python render script (best results, the editor already knows when things happen):**

```python
import os, sys
sys.path.insert(0, os.path.join(os.environ.get("CREATOROS_EDIT_HOME", os.path.expanduser("~/.creatoros/edit-skills")),
                                "skills", "sound-design", "scripts"))
from sound_design import design, mux

cues = []                                  # log one every time something lands on screen
cues.append((1.20, "hit"))                 # (time in seconds, kind)
cues.append((2.10, "type", 0.9))           # optional third value: how long the sound should run

mix = design(cues, voice="voice.m4a", out="audio/mix.m4a", bed="audio/bed.mp3")
mux("renders/silent.mp4", mix, "renders/final.mp4")
```

`design` also accepts any object that has `.cues` and `.duration`, so an editor class can be passed in directly.

## Workflow for the agent

1. **Find the moments.** Read the edit script, shot list or transcript and list every visible event with its time:
   cuts, things appearing, things hitting, text typing, counters, ticks, reveals. If only a rendered video exists,
   start from `--auto-cuts` and add the rest by looking at a contact sheet of frames.
2. **Pick a kind for each** from the table below. Match what the viewer sees, not what the script says.
3. **Write `cues.json`** (see `examples/cues.json`) or append to the cue list in the render script.
4. **Run `--plan` first** and read the cue sheet. Thin it if it is crowded (see the rules).
5. **Add a bed** only if you supplied or approved a track (the `vip-sound` skill keeps a library of trending sounds
   and tells you which one is up next). Start at the default -24 dB.
6. **Build the mix, mux it, and say you have not listened to it.** An agent cannot hear. Report the cue count, the
   bed level and the cue sheet path, and ask the user to check levels by ear.

## Cue kinds

| Kind | Use it for | Level |
|---|---|---|
| `whoosh` | Hard cuts, something flying in or out, fast camera moves | -13 dB |
| `pop` | A card, sticker, logo or emoji popping in | -11 dB |
| `hit` | Impacts: a title slamming in, a punch, a stamp | -7 dB |
| `slap` | Something knocked away or swiped off screen | -7 dB |
| `click` | UI taps, selections, small button presses | -14 dB |
| `type` | Text typing on, terminal commands (give it a length) | -15 dB |
| `ding` | Ticks, check marks, a correct answer, a win | -12 dB |
| `rise` | Build-up into a reveal (place it before the reveal, give it a length) | -14 dB |
| `boing` | Jumps, bounces, cartoon hops | -12 dB |
| `write` | Handwriting, drawing a line, scribbles (give it a length) | -15 dB |
| `slide` | A panel or list sliding along (give it a length) | -14 dB |
| `coin` | Money, counters rolling up, numbers going up | -11 dB |
| `glitch` | Glitch cuts, digital transitions | -15 dB |

Levels are relative to the voice and live in `LEVEL` in `sound_design.py`. A kind with no clips falls back to a close
relative (for example `slap` to `hit`).

## Rules that make it sound good

- **About two effects per second is the ceiling.** More than that turns into noise. A 30 second short reads well at
  40 to 65 cues. If the plan shows more, keep the cuts and the big moments and drop the rest.
- **One sound per event.** A card that flies in and lands gets a whoosh or a hit, not both.
- **Loud sounds are rare.** `hit` and `slap` sit 6 dB above everything else. Save them for the one or two moments per
  section that deserve it.
- **Effects never fight the voice.** Keep the default levels. `sfx_db=-3` (or `--sfx-db -3`) pulls everything down
  together if the effects are too loud.
- **The bed is felt, not heard.** -24 dB by default and it ducks roughly 8 dB more under speech. Go to -20 only for an
  edit with long gaps in the voice. Use `bed_start` to begin on the recognisable part of the track.
- **Give long sounds a length.** `type`, `write`, `slide` and `rise` should stop when the action stops.
- **Close repeats are dropped automatically.** Two cues of the same kind inside the gap in `MIN_GAP` keep only the
  first, and clips rotate so the same file never plays back to back.
- **Calm long-form edits** (robo-edit, kb-robo-longform) want almost nothing: a soft whoosh on layout changes, a soft
  cue on chapter starts, no bed under the voice.

## The effect bank

`skills/sound-design/assets/sfx/<kind>/` holds the clips and `assets/sfx/index.json` lists them. If the bank is
empty, the first run downloads it with `fetch_sfx.py`.

```bash
python3 skills/sound-design/scripts/fetch_sfx.py           # build or top up the bank
python3 skills/sound-design/scripts/fetch_sfx.py --list    # what is in it
```

**Add your own sounds:** drop any `.mp3` or `.wav` into `assets/sfx/<kind>/`. It is picked up on the next run. A new
folder name becomes a new kind (add a row to `LEVEL` to set its volume; without one it plays at -12 dB).

**Change what gets downloaded:** edit `WANT` in `fetch_sfx.py`. Each kind has the Mixkit category pages to read,
words the title must contain, words it must not contain, a maximum length and how many clips to keep.

## Music bed

The bed is any audio file you pass in. Use a track you have the rights to for the platform you are posting on. A
common pattern: mix a trending sound in at a very low level here, then also select the same sound natively in TikTok
or Instagram when posting.

## Output

- `<out>`: the mix (AAC, 48 kHz stereo, -14 LUFS, true peak -1.5 dB)
- `<out>.cues.json`: the cue sheet: every effect with its time, kind, clip title and level, plus the bed and its level

## Troubleshooting

| Problem | Fix |
|---|---|
| "cannot read a duration" | The voice file has no audio stream. Pass `--voice` with the real voice track, or `duration=` in Python. |
| Effect bank download finds nothing | Mixkit changed their page. Drop your own clips into `assets/sfx/<kind>/` and they are used instead. |
| Effects land early or late | The cue times are wrong, not the mixer. Check them against the frame times in the edit. |
| `--auto-cuts` misses cuts or finds too many | Lower or raise `--cut-threshold` (default 0.3). |
| Bed drowns the voice | Lower `bed_db` to -28. If the voice itself is quiet, fix the voice recording first. |
| Too busy | Run `--plan`, delete cues until it is under two per second. |
