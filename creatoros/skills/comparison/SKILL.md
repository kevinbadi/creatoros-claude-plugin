---
name: comparison
description: "Head to head A vs B reaction reel (9:16): you react full bleed at the bottom while two labelled contender panels float above you, both running the SAME job done by two different tools, with caption cards, a drop-your-vote beat and a WHO WON scorecard that never names a winner so the comments do. Use when asked for a comparison, head to head, A vs B, which one is better, who edits better or a battle between two models, tools or agents."
metadata:
  version: "1"
  group: "Editing"
  title: "A vs B Showdown"
  beta: "true"
---

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/comparison` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

# A vs B Showdown (head to head)

A reverse engineered viral format: a host reacting on a phone while two contender clips play side by side above
them. The reference reel pulled 865 comments on 28k views, because it ends on "who do you think won this round?"
and never answers. `reference/example_project.json` is a complete working project file to copy.

**What you supply:** a host reaction clip of yourself (filmed, or generated from your own photo, see below), the
two contender clips (A and B), and optionally your voiceover (`voice`).

## The layout (measured off the reference, 1080x1920)

| part | where |
|---|---|
| host | full bleed behind everything, framed so the head sits in the **lower half** |
| panels | 340 x 590 each, y=118, left x=100, right x=640, 200 px gutter, 18 px corners, soft drop shadow |
| labels | letterspaced caps under each panel at y=742, white with a dark shadow. Check they clear the host's head: at y=814 they landed on a cap |
| caption card | white rounded rect, black bold, lower third (y≈1340), one at a time |
| vote card | its own beat, dark green card, y≈846, gentle bob |
| scorecard | WHO WON, y≈1320, two bars, no winner declared |

## Critical

1. **The two panels run the SAME job.** Same raw file, same prompt, same brief. The only thing the viewer is
   allowed to see change is the tool. A comparison where the inputs differ is not a comparison, it is two clips.
2. **Never declare a winner.** The whole engine is "who do you think won this round?". The scorecard shows both
   bars and asks. Unique comments are the KPI this format exists to farm; declaring a winner kills the reason to
   comment.
3. **The host reacts, they do not present.** Looking at a phone, not down the lens. The panels are the content;
   the host is the reaction shot. Keep the head low in the frame or the panels have nowhere to sit.
4. **Label both sides from the first second.** The viewer has to know what they are judging before they have
   watched anything.
5. **Name a real tool only when the comparison is real.** Never invent a version number or a result for a named
   product. Either run it for real, or label the sides by approach ("by hand" vs "on autopilot").
6. Standing rules: open on the first spoken word, frame 0 is a picture, no em or en dashes on screen, CTA keyword
   is 1-2 syllables and comes from the transcript.

## The script skeleton (from the reference, timings are its own)

1. **0s hook** "It's time for another head to head to find out who is better at X."
2. **4s the contenders** "Today we've got A versus B."
3. **8s the rules** "Both get the exact same prompt, the same tools, and complete creative freedom."
4. **11s vote card** "Drop your vote below."
5. **14-45s the beats** one capability at a time, both panels showing it at once. Three or four is plenty.
6. **~30s mid CTA** "If you want the setup, just comment KEYWORD."
7. **~48s the proof** "No editing apps were touched. No CapCut, no Premiere, nothing."
8. **~58s the vote** "So tell me, who won?" then the scorecard.

## Pipeline

```bash
mkdir -p work/<slug>
cp skills/comparison/reference/example_project.json work/<slug>/project.json
# put host.mp4, a.mp4, b.mp4 (and your voice track) in work/<slug>/, then edit project.json:
#   duration, host, a{clip,label}, b{clip,label}, captions[{at,until,text,y?}], vote{at,until,text},
#   scorecard{at}, voice (optional audio file, the render ends with the shorter of video and voice)
python3 skills/comparison/scripts/render.py work/<slug>
# -> work/<slug>/out/final.mp4
```

Short contender clips ping-pong instead of jump cutting, so a 10 s clip covers a 60 s reel. Pull a few frames of
the result (`ffmpeg -ss <t> -i work/<slug>/out/final.mp4 -frames:v 1 check.png`) and look: labels clear of the
head, one caption card at a time, the scorecard landing last.

## Making the plates from a photo of yourself (optional, Higgsfield)

Needs your own Higgsfield account connected as an MCP connector (about 65 credits for the three clips).

1. Pull a clean frame of yourself from a real take (`ffmpeg -ss <t> -i raw.mp4 -frames:v 1 me.png`), upload it
   with `media_upload`, PUT the bytes, `media_confirm`.
2. `generate_image` x3 on `nano_banana_pro`, role **`image_references`** (not `reference`, it is rejected):
   - host: *"seated at a desk holding a smartphone, head in the LOWER HALF of the vertical frame with generous
     empty wall space above the head"*. Asking for the empty space is what makes the layout work.
   - panel A and panel B: the **same person, same clothes, same pose, same room**, differing only in grade and
     caption style. Feed panel A back in as a reference for panel B or the two scenes drift apart.
   - say *"full bleed, NOT a phone mockup, no phone bezel"* or it renders a phone inside the phone.
3. `generate_video` on `magi_2` with each image as `start_image`, `generate_audio: false`, 10 s, 9:16.
4. Drop the three mp4s in the project and render.

The host audio is your own filmed take or your own voice clone, set as `voice` in project.json. The generated host
video is a reaction shot, so it carries no dialogue of its own.

## Posting (only when you say so)

Upload `out/final.mp4` with Creator OS (MCP `create_upload_link` / `upload_media_from_url`, or `POST /v1/media`) and publish
with MCP `create_post` / `POST /v1/posts`. The caption repeats the question ("who won?") and the CTA keyword.
