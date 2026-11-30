---
name: megan-longform-clone
description: "Remake one of your horizontal YouTube videos fronted by an avatar persona (preset A): the transcript is persona-swapped (your name and brand become the persona's, with an identity guard so your name never reaches the avatar), rendered by your own HeyGen avatar, composited in one single pass over the original (fullscreen talking head plus webcam-bubble PIP), checked frame by frame, and given a persona-swapped description with every link kept. Use when you want a second presenter or channel persona to re-front an existing longform video. For your own clone use the plain remake; not for 9:16 reels."
metadata:
  version: "1"
  group: "Editing"
  title: "Avatar Remakes a YouTube Video (preset A)"
  beta: "true"
---

# Avatar Remakes a YouTube Video (preset A)

Re-front one of your longform YouTube videos with an **avatar persona**: a different on-screen presenter (a
HeyGen avatar you own or are licensed to use) who says your script in their own name. This is the persona
wrapper around the `longform-video-clone-edit` engine: it carries the persona's identity settings and the
locked v2 pipeline (persona swap, identity guard, single-pass render, every-frame QA).

Presets A and B are the same pipeline with their own persona file, so you can keep two personas (two
presenters, or two channels) configured side by side. This is preset A: its persona lives in
`work/personas/a.json`. To put your own clone in place of the speaker of any talking-head video, use `heygen-remake-video`.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/megan-longform-clone` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

The four helper scripts named below (`transcript_swap.py`, `run_heygen.py`, `build_singlepass.py`,
`qa_everyframe.py`) are written by the agent into `work/<VIDEO_ID>-a/` the first time, from the contracts in
this file and the engine steps in `skills/longform-video-clone-edit/SKILL.md`; copy them into each new project.

## What you need

- **The persona's HeyGen avatar** (one you created or are licensed to use) and its voice, and either the
  **HeyGen MCP connector** (renders on your plan credits, recommended) or `HEYGEN_API_KEY` (bills HeyGen's
  separate API wallet). Credits are metered: resubmit only chunks that changed.
- **Your own videos** (or ones you have the rights to re-front).
- Optional: `FAL_KEY` (your fal account) to recreate the thumbnail with the persona.
- `CREATOROS_API_KEY` to publish through Creator OS, and the persona's YouTube channel connected in Creator OS.

### The persona file: `work/personas/a.json`

```json
{
  "name": "Sam",
  "brand": "Sam Studio",
  "look_horizontal": "<HeyGen look id for 16:9 / YouTube>",
  "look_vertical": "<HeyGen look id for 9:16, optional>",
  "voice_id": "<HeyGen voice id>",
  "character": "talking_photo",
  "reference_image": "work/personas/a/reference.png",
  "gender": "female",
  "source_names": ["<your full name>", "<your nickname>", "<your channel name>"],
  "mishears": ["<how captions mishear your name, e.g. Nick for Nate>"],
  "swap": [
    ["<your name> <your channel name>", "Sam Studio"],
    ["<your name>", "Sam"],
    ["<your nickname>", "Sam"]
  ]
}
```

- `character` is `talking_photo` (photo avatar: payload `{"type": "talking_photo", "talking_photo_id": <look>}`)
  or `avatar` (`{"type": "avatar", "avatar_id": <look>}`).
- `swap` pairs run longest first, possessives included (`<your name>'s` -> `Sam's`).
- `reference_image` is a clean, front-facing still of the persona (used for the thumbnail).

## Critical

- **PERSONA SWAP + IDENTITY GUARD are never skipped.** No chunk containing any of `source_names` or
  `mishears` may reach HeyGen. One unguarded run can spend hundreds of credits voicing your name in the
  persona's mouth.
- **Credits are metered**: resubmit only the chunks that changed; identity-free chunks are reusable as-is.
- **QA is never skipped**: ship only at 0 flags from the every-frame check.
- **Publish only when the creator says so**, and read the post back before reporting a URL.
- **Disclose it**: every upload is marked as containing synthetic media.

## Pipeline (v2, locked)

1. **Download + probe** into `work/<VIDEO_ID>-a/`:
   `yt-dlp -f "bv*[height<=1080]+ba/b[height<=1080]" -o source/video.mp4 <url>`.
   Grab the DESCRIPTION one-for-one (every link the video mentions must carry over):
   `yt-dlp --skip-download --print description <url> > source/description.txt`, then
   `transcript_swap.swap_description()` -> `source/description_a.txt`. URLs are placeholder-protected and
   NEVER touched (your identity often lives inside link slugs: a GitHub handle, a community URL; a swap there
   breaks the link). The persona swap applies to prose only. This file is the upload description at publish.
2. **Transcript: grab YouTube's own captions, don't run Whisper.** The compositor retimes on the global duration
   ratio and never reads word timings, and Whisper with word timestamps can burn 20+ minutes on a 9-minute video
   for nothing:
   `yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs "en.*" --sub-format json3 -o source/subs <url>`.
   You get seconds, and product names come through spelled right. Join the json3 segments turning `\n` into a
   SPACE (dropping it glues words: "your boyNick"). Whisper `base.en` without word timestamps only when a video
   has no captions.
   **Scrub caption artifacts before chunking (TTS speaks them verbatim):** `>>` speaker markers, duplicated audio
   from clips played on screen, `[clears throat]`-style bracket events, stutter duplicates ("puts the puts the"),
   dropped words, and **name mishears**: auto-captions hear names wrong (a "Nate" heard as "Nick"), which a guard
   on your real name can't catch and would ship "it's your boy Nick" in the persona's voice. Grep the `mishears`
   list too, not just `source_names`.
3. **PERSONA SWAP (never skip)**: `python3 transcript_swap.py work/personas/a.json` swaps the identity pairs,
   prints every replacement with its context, and flags gendered tells when the persona's `gender` differs from
   yours (`my girlfriend`, `I'm a guy`, `my name is`) for a hand fix. Everything else (product names, "this
   channel", "like and subscribe") stays. It then chunks the SWAPPED text at <= 3800 chars into
   `source/chunks_swapped.json`: that's what actually goes to HeyGen.
4. **HeyGen**: `run_heygen.py` (resume-safe submit / poll / download; MCP `create_video` with the persona's
   horizontal look + voice, `aspect_ratio "16:9"`, or the API with the key). It prefers `chunks_swapped.json` and
   carries an **IDENTITY GUARD** that refuses to submit any chunk still containing a `source_names` or `mishears`
   entry (case-insensitive, word boundaries), so it can never re-chunk the raw transcript over the swap. Watch for
   `MOVIO_PAYMENT_INSUFFICIENT_CREDIT` (the API wallet is separate from plan credits). If only some chunks change
   after a swap fix, resubmit ONLY those chunk indexes.
5. **Segment map**: OpenCV per-second classification with PIP priority: a face in the bubble zone first
   (`cy > 0.6H, w < 0.3W`), then a big face (`w >= 0.16W`), else noface (largest-face picking grabs slide
   thumbnails and poisons the map). Then snap EVERY boundary to the exact cut frame (max frame-diff scan within
   +-2 s; verify weak-difference boundaries visually: per-second classification has been 6-13 s off). Measure the
   webcam bubble rects off 100 px-gridded frames and pad +14 px per side; the bubble can MOVE mid-video, so detect
   it per section.
6. **Render SINGLE-PASS** (`build_singlepass.py`): one ffmpeg `filter_complex` over the source timeline: the
   cropped avatar overlays time-gated on the PIP windows (avatar face at 0.42 of the crop height), the full-frame
   avatar overlay on fullscreen windows, avatar audio muxed (lip sync). Never per-segment cut + concat (frame
   rounding leaks at the joins). Speed-match first exactly as the engine does (factor = avatar / source).
7. **QA (never skip)**: `qa_everyframe.py` compares every frame with the source: fullscreen windows must DIFFER
   everywhere, PIP windows must MATCH outside the bubble and DIFFER inside it. Ship only at 0 flags.
8. **Thumbnail** (optional, needs your `FAL_KEY`): grab `i.ytimg.com/vi/<ID>/maxresdefault.jpg` and recreate it
   with the persona via fal `nano-banana-2/edit` (an edit model that takes a reference image; text-to-image models
   can't): `image_urls=[original, reference_image]`, prompt = same outfit / pose / layout / text, swap the person for
   the reference person, `16:9`, `1K`. Check identity and the exact text by eye. Without fal, ask the creator for
   the thumbnail.
9. **Deliver**: a 720p preview (`scale=1280:-2`, crf 26) + the thumbnail for review; the 1080p crf 18 master
   `renders/final_clone.mp4` stays in the project. Publish only on the creator's go:
   - Upload the FULL-QUALITY master as-is (never crush it to fit a size cap) and the thumbnail: MCP `upload_media_from_url`,
     or `POST https://mcp.creatoros.ca/v1/media?filename=final_clone.mp4` with `CREATOROS_API_KEY` and the raw file
     as the body (multi-GB is fine). From Node, the pack's helper does it:
     `const { uploadMedia } = require("./lib/media"); const url = await uploadMedia("work/<VIDEO_ID>-a/renders/final_clone.mp4", "final_clone.mp4", "video/mp4");`
   - `create_post` / `POST /v1/posts`: `content` = `description_a.txt`, `title` = the original title
     one-for-one, `post_type: "long_video"`, `media: [<master url>]`, `cover: <thumbnail url>`, and the persona's
     YouTube account as an advanced target:
     `platforms: [{ "platform": "youtube", "account_id": "acc_...", "options": { "title": "...", "visibility": "public", "madeForKids": false, "containsSyntheticMedia": true } }]`.
     Without `schedule_at` it publishes now.
   - Read back `GET /v1/posts/<id>` until the YouTube leg is published with its link before reporting a URL.
     After publishing, check the custom thumbnail took on `i.ytimg.com/vi/<id>/hqdefault.jpg`.

## Examples

Example 1: standard remake
User says: "Remake this with persona A: https://www.youtube.com/watch?v=VIDEO_ID"
Actions:
1. Create `work/<VIDEO_ID>-a/`; download, probe, save `source/description_a.txt`.
2. Pull the json3 captions, scrub artifacts and mishears, persona-swap, chunk at 3800 chars.
3. Submit the chunks with the persona's horizontal look and voice; download.
4. Segment map, single-pass render, every-frame QA to 0 flags.
5. 720p preview for review.
Result: 1080p master in the project; nothing published.

Example 2: publish after approval
User says: "Looks good, post the persona A version to YouTube"
Actions:
1. Upload the crf 18 master and thumbnail with `POST /v1/media`.
2. `create_post` with the original title, `description_a.txt`, `containsSyntheticMedia: true`.
3. `GET /v1/posts/<id>` until the YouTube link exists.
Result: the live YouTube URL.

## Troubleshooting

Error: `MOVIO_PAYMENT_INSUFFICIENT_CREDIT`
Cause: the HeyGen API wallet is separate from plan credits.
Solution: render through the HeyGen MCP on plan credits, or top up the wallet; if both are empty, stop and say so.

Symptom: the persona says your name, or a mishear of it ("it's your boy Nick")
Cause: captions misheard the name, so the swap and the guard missed it.
Solution: add the mishear to `mishears`, re-run the swap, resubmit only the affected chunks.

Symptom: glued words in the script ("your boyNick")
Cause: json3 segments joined without turning `\n` into a space.
Solution: join with a space.

Symptom: transcription takes 20+ minutes
Cause: Whisper with word timestamps.
Solution: use YouTube's captions; Whisper `base.en` without word timestamps only when there are none.

Symptom: segment boundaries 6-13 s off, or slide thumbnails treated as faces
Cause: per-second classification and largest-face picking.
Solution: PIP-priority classification, then snap every boundary with the frame-diff scan and check weak ones.

Symptom: a link in the description is broken
Cause: the persona swap ran inside a URL.
Solution: protect URLs with placeholders before swapping; swap prose only.

## The real footage ships as shot

No look pass touches the source's footage: no grain, noise, denoise, sharpen, re-grade or vignette over the
screen recording or the avatar. Measure high-frequency noise on a flat patch of the same frame in the final and
the source before delivering: they must match.
