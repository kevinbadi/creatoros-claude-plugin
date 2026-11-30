---
name: wan-video-clone
description: "Recreates a video with a different on-screen character: swaps your character (from a reference image) into the first frame with Nano Banana Pro, optionally converts the voice to your character's voice sample with ChatterboxHD, then runs WAN 2.2 animate/replace chunk by chunk and stitches the result, all on your own fal.ai key. Use to recreate one of your videos played by your AI character or another look you own. Slow (about 20 min per 30 s chunk) and paid per step."
metadata:
  version: "1"
  group: "Editing"
  title: "Recreate a Clip (Wan)"
  beta: "true"
---

# Recreate a Clip (WAN 2.2, chunked)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/wan-video-clone` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Takes your video in, splits it into chunks (default 30 s, `--chunk-duration`), runs each through the AI pipeline and
stitches them back together. Out the other side: your character doing the same performance in the same place,
optionally in your character's voice.

## What you need

- `FAL_KEY`: your fal.ai API key (`export FAL_KEY=...`). Every step except ffmpeg is a paid fal.ai call.
- **Your character image**: a clear, well-lit, front-facing picture of the character you want on screen
  (`--character-image <png|url>`, or save it as `skills/wan-video-clone/assets/character.png`).
- Optional **voice sample** of your character, 10 to 60 s of clean speech (`--voice-sample <mp3|url>`, or
  `skills/wan-video-clone/assets/voice-sample.mp3`). Without it the original voice is kept.
- `ffmpeg`.

## Critical (read first)

- **Rights and consent.** Only recreate footage you own, and only with a likeness and a voice you have the rights to
  (your own, your own AI character, or someone who agreed in writing). Never put a real person's face or voice on
  something they didn't say. Label AI-generated people when you post (TikTok and YouTube ask for it).
- **Cost and time.** Price a short test first: run a 5 to 10 s clip (`--chunk-duration 10`) before a full video.
- Source video must be **H.264**: AV1/VP9 make WAN hang. The script re-encodes during the split when needed.

## Pipeline

```
Your video
    |
    v
ffmpeg split (30 s chunks)
    |
    v
one frame -> Nano Banana Pro edit: your character in that frame (or --face-image / --skip-face-swap)
    |
    For each chunk:
    |-- extract audio (ffmpeg, local)
    |-- voice conversion -> your character's voice (ChatterboxHD speech-to-speech, fal.ai)
    |-- merge the converted audio back (ffmpeg, local)
    |-- upload the merged chunk to your fal storage
    |-- WAN 2.2 animate/replace (the character frame + the chunk)
    `-- download the output chunk
    |
    v
ffmpeg stitch -> work/wan-clones/<timestamp>/recreated-<timestamp>.mp4
```

## Usage

```bash
# Local file, your character + voice
node skills/wan-video-clone/scripts/wan-video-clone.js \
  --video work/source.mp4 --character-image work/character.png --voice-sample work/voice.mp3

# A URL
node skills/wan-video-clone/scripts/wan-video-clone.js --video "https://example.com/video.mp4" --character-image work/character.png

# Custom chunk size (default 30 s)
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --chunk-duration 5

# Process 2 chunks at a time
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --parallel 2

# Keep the original voice (face only)
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --skip-voice

# Skip the face swap and drive WAN with your character image directly
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --skip-face-swap

# Lock one already-swapped frame for every chunk (consistency across re-runs)
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --face-image <url of a swapped frame>

# Dry run (prints the plan, no calls)
node skills/wan-video-clone/scripts/wan-video-clone.js --video work/source.mp4 --dry-run
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--video` | required | Source video URL or local path |
| `--character-image` | `assets/character.png` if present | Your character's image (local path or URL) |
| `--voice-sample` | `assets/voice-sample.mp3` if present | Your character's voice sample (local path or URL) |
| `--face-image` | none | A finished swapped frame (URL) to reuse for every chunk |
| `--prompt` | "Replace the person in this image with the person in the second image..." | Face-swap prompt for Nano Banana Pro |
| `--chunk-duration` | `30` | Seconds per chunk |
| `--parallel` | `1` | Max concurrent chunks |
| `--resolution` | `720p` | WAN output resolution |
| `--skip-voice` | false | Skip voice conversion |
| `--skip-face-swap` | false | Use the character image directly |
| `--output` | `work/wan-clones` | Output folder (a timestamped run folder is made inside) |
| `--dry-run` | false | Show the plan without executing |

## Timing

- Face swap: ~1 min (once per run)
- Per chunk: ~15 to 20 min (WAN animate is the bottleneck)
- A 5 min video at 30 s chunks = 10 chunks x ~20 min = ~3.5 hours sequential, ~2 hours with `--parallel 2`
- A 30 s video = 1 chunk = ~20 to 25 min total
- Stitching: seconds

## Output

`work/wan-clones/<timestamp>/recreated-<timestamp>.mp4`, plus each chunk's work folder (audio, converted audio,
output chunk) and `character_face.jpg` (the swapped frame) for re-runs. The last stdout line is a JSON summary
(`status`, `outputPath`, `chunks`, `videoDuration`, `pipelineDuration`).

To post it: upload with `POST https://api.creatoros.ca/v1/media` (or MCP `upload_media_from_url`) and `create_post`, only when
you say to.

## Key APIs (all on your fal key)

- **Nano Banana Pro edit**: face swap (`fal-ai/nano-banana-pro/edit`)
- **ChatterboxHD**: voice conversion (`resemble-ai/chatterboxhd/speech-to-speech`)
- **WAN 2.2**: animate/replace (`fal-ai/wan/v2.2-14b/animate/replace`)
- **ffmpeg**: split, extract audio, merge audio, stitch (local)

## Examples

Example 1: Test run on a short clip
User says: "Recreate this 10 second clip with my AI character"
Actions:
1. `--dry-run` to confirm the plan.
2. Run with `--character-image` (and `--voice-sample` if you want the voice changed) and `--chunk-duration 10`.
Result: one recreated chunk in ~20 min; check the face and lip motion before a long video.

Example 2: Full video, two chunks at a time
User says: "Do the whole 3 minute video"
Actions:
1. Reuse the swapped frame from the test (`--face-image <url>`) so the face matches.
2. Run with `--parallel 2`.
Result: the stitched video in `work/wan-clones/<timestamp>/`.

## Troubleshooting

Error: `FAL_KEY env var not set` or `--video is required`
Solution: export your fal key / pass `--video`.

Warning: `No character image: pass --character-image ...`
Solution: give the image (or `--face-image`), otherwise the face swap has nothing to swap in.

Error: `File not found: <path>`
Solution: pass an existing file or an http URL.

Symptom: WAN hangs on a chunk
Cause: source not H.264 (AV1/VP9).
Solution: the script re-encodes during the split; if it still hangs, re-encode to H.264 first
(`ffmpeg -i in.mp4 -c:v libx264 -crf 20 -c:a aac out.mp4`).

Error: `fal submit (...): 4xx` / `fal job failed`
Cause: fal balance, an endpoint change, or an image fal can't read.
Solution: check your fal balance and the endpoint page on fal.ai; use a PNG/JPEG under 10 MB.
