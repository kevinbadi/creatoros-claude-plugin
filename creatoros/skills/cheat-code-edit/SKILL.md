---
name: cheat-code-edit
description: "Edit a talking-head take into the leaked cheat code reel (9:16): black canvas, your webcam head band in the middle, a title up top, then real screenshot cards that cut in on the word that names them, and plain 2-4 word captions. Use for 'cheat code', 'money glitch' or 'how I make X with this one trick' scripts where each step is a real website or app screen."
metadata:
  version: "1"
  group: "Editing"
  title: "Leaked Cheat Code Reel"
  beta: "true"
---

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/cheat-code-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

# Leaked Cheat Code Reel

Reverse engineered from a creator whose every "leaked money glitch" reel uses the same edit. The script is a
numbered list of steps ("go to this site, sign up, open rewards, pick a campaign..."), and each step's screen
appears above your face the moment you say it. The pack ships a ready card bank of Creator OS screens (the site,
the sign-up form, the live Rewards numbers and campaign cards); point it at your own screenshots for any other
product.

**What you supply:** one filmed talking-head take (webcam or phone, face roughly centred), a title, and
screenshots for each step if you're not using the Creator OS bank.

## The layout (measured from the reference, 1080x1920)

| Part | Where | What |
|---|---|---|
| Canvas | full frame | pure black |
| Head band | y 430 to 1290, full width | your take, locked crop on the face, never re-framed |
| Title | top, until the first card | white bold 2 lines + optional green line (a real number) |
| Cards | above the band, bottom edge 60 px into it | a real screenshot, cut in on the word it illustrates, held until the next one (5 s max) |
| Captions | y ~1545 | white Inter Medium 54, 2-4 words, sentence case, no box, no highlight |
| Audio | | the take only, -14 LUFS, no music |

No zooms, no grain and no transitions beyond a 0.1 s fade on the cards. Each card fires once, on its first cue in
speech order.

## Run it

```bash
python3 skills/cheat-code-edit/render.py --take work/<project>/take.mp4 --out work/<project>/renders/final.mp4 \
  --title "How I make more than a doctor|with this cheat code" --sub '$1,524,503 waiting to be paid out'
```

- `|` splits the title into lines; `--sub` is the optional green line. Only use a real, current number, and keep it
  in sync with the stats card.
- Cut fillers and dead air first. The renderer opens 40 ms before the first word and shifts every timestamp, but it
  does not remove ums or retakes. `--cut` runs a filler-cut tool first if you set `FILLER_CUT_TOOL` to one;
  otherwise trim the take before rendering.
- Transcription is the pack's shared `lib/words.py` (faster-whisper + forced alignment), cached in
  `<out>_work/words.json`. Delete that file after re-cutting the take.
- `<out>_work/plan.json` lists which cards fired and when. Check it, then pull a few frames
  (`ffmpeg -ss <t> -i final.mp4 -frames:v 1 f.png`) and look before delivering: the card's bottom edge tucks into the
  band without covering your eyes, captions never overlap the band.
- Layout tests without a full render: `--force-cues "2:site.png,6:signup.png"`, `--start <s>`, `--dur <s>`.

## Card bank

Default bank (`skills/cheat-code-edit/cards/`, Creator OS screens):

| Cue said | Card | Source |
|---|---|---|
| "creatoros.ca" / "Creator OS" | `site.png` | creatoros.ca hero |
| "sign up" / "create an account" | `signup.png` | creatoros.ca/sign-up form |
| "rewards" / "million" | `stats.png` | the live "Brands are paying for clips right now" numbers on creatoros.ca |
| "campaign" | `campaigns.png` | the live top-paying campaign cards on creatoros.ca |
| "connect" / "autopilot" / "Clippy" / "submit" | `connect.png` / `autopilot.png` / `clippy.png` / `submitted.png` | in-app screens. Drop a PNG with that name in the cards folder and it fires automatically. Missing ones are skipped. |

**Your own product:** make a folder (e.g. `work/<project>/cards/`) with your screenshots and a `cues.json`, a list
of `[regex over the spoken words, card file]` in priority order, then pass `--cards work/<project>/cards`:

```json
[
  ["mysite|my site", "site.png"],
  ["sign up|signup|create (a|an|your) (free )?account", "signup.png"],
  ["dashboard", "dashboard.png"]
]
```

Words are lowercased, punctuation stripped and dots split ("mysite.com" becomes "mysite com"); a pattern is matched
against the next four words from each spoken word. Cards are fitted into 1000 x 430, so crop screenshots to the part
that matters (wide and short reads best). Use real screenshots of the live page, re-shot when the numbers on them
move; a screenshot API (e.g. treg `anyapi.web.screenshot` on your own treg key) or a browser capture both work.

## Posting (only when you say so)

Upload `renders/final.mp4` with Creator OS (MCP `create_upload_link` / `upload_media_from_url`, or `POST /v1/media`) and
publish with MCP `create_post` / `POST /v1/posts`.
