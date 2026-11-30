---
name: veo-video
description: "Generates an AI video clip with Google Veo (text-to-video and image-to-video) through the Gemini API on your own key, with an optional Imagen 4 reference frame made on the fly. Use to make B-roll from a prompt, animate a still image into a clip, or generate a short scene for social media or YouTube. Supports Veo 2, Veo 3, Veo 3 Fast, Veo 3.1 and Veo 3.1 Fast."
metadata:
  version: "1"
  group: "Editing"
  title: "Generate a Clip (Veo)"
  beta: "true"
---

# Generate a Clip (Veo)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/veo-video` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Generate AI videos via the Gemini API using Google's Veo models. Supports text-only prompts and image-referenced
generation (image-to-video).

## What you need

- `GEMINI_API_KEY`: your Google AI Studio key, with **billing enabled** (Veo requires it).

```bash
export GEMINI_API_KEY=...
```

## Critical

- **Paid generation.** Every run spends money on your Google account. Use free footage you already have first when
  it fits, and confirm before batch runs.
- **Real people.** Don't generate a real person (including yourself) saying or doing things they didn't, for posted
  content. For a talking version of you, use your own footage or your HeyGen avatar.
- Output path goes to stdout, progress to stderr.

## Quick Usage

Keep clips in a working folder: `mkdir -p work/veo` first (the script doesn't create folders).

### Text-to-video
```bash
node skills/veo-video/scripts/veo-generate.js \
  --prompt "A young developer typing at a modern desk with code on monitors" \
  --output work/veo/desk-broll.mp4
```

### Image-to-video (reference frame)
```bash
node skills/veo-video/scripts/veo-generate.js \
  --prompt "The person types at the desk, focused, slow push-in" \
  --image work/veo/reference.png \
  --output work/veo/desk.mp4
```

### Generate a new reference image on the fly (Imagen 4)
```bash
node skills/veo-video/scripts/veo-generate.js \
  --prompt "The person types on a laptop at a coffee shop" \
  --image-prompt "A 30-year-old woman with curly dark hair in a green sweater, sitting at a coffee shop with a laptop, natural lighting, portrait photo" \
  --output work/veo/coffee-shop.mp4
```

This generates a reference image via Imagen 4 first, saves it as `coffee-shop-ref.png`, then uses it as the Veo
reference frame. Use it to put a recurring character in a setting you don't have a photo of. For a consistent
character across clips, keep one fixed description and paste it into every `--image-prompt` (hair, eyes, age,
clothes), then add the setting ("at a coffee shop", "on a rooftop", "in a conference room").

### Use a different model
```bash
node skills/veo-video/scripts/veo-generate.js --prompt "..." --model veo-3.0-fast-generate-001 --output work/veo/fast.mp4
```

## Available Models

| Model | ID | Notes |
|-------|-----|-------|
| Veo 2 | `veo-2.0-generate-001` | Older, requires billing |
| Veo 3 | `veo-3.0-generate-001` | Default, best quality |
| Veo 3 Fast | `veo-3.0-fast-generate-001` | Faster, slightly lower quality |
| Veo 3.1 | `veo-3.1-generate-preview` | Latest preview |
| Veo 3.1 Fast | `veo-3.1-fast-generate-preview` | Latest fast preview |

`--imagen-model` picks the reference-image model (default `imagen-4.0-generate-001`).

## Output

- **stdout**: absolute path to the saved video file
- **stderr**: progress messages (generation time, download status)
- **Exit 0** success, **Exit 1** error
- Typical output: 8 s video, 1280x720, h264+aac, ~1.7 MB

## How It Works

1. Sends the prompt (+ optional base64 image) to Veo via `predictLongRunning`
2. Polls the operation every 10 s until `done: true` (typically 30 to 90 seconds, gives up after 5 minutes)
3. Downloads the generated video from the response URI
4. Saves it to the `--output` path

## Image Reference Tips

- Use a clear, well-lit photo of the subject
- The generated video starts from / matches the reference image
- Resize large images before sending (1280 px wide is plenty): `ffmpeg -i in.png -vf scale=1280:-1 ref.png`
- Supported formats: PNG, JPEG, WebP
- The prompt should describe the motion/action; the image provides the look

## Prompt Tips

- Be specific about the scene, lighting and camera movement
- Include "cinematic" or "shallow depth of field" for a film-like look
- Describe the action: "typing on keyboard", "walking through city"
- Veo 3 generates audio too: mention sounds if relevant

## Using the clip

The clip is 16:9. For a vertical edit, crop or blur-fill it to 1080x1920
(`ffmpeg -i clip.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4`). To post it, upload with
`POST https://mcp.creatoros.ca/v1/media` (or MCP `upload_media_from_url`) and `create_post`, only when you say to.

## Examples

Example 1: B-roll from a prompt
User says: "Make a Veo clip of a developer typing at a desk with code on the monitors"
Actions:
1. `node skills/veo-video/scripts/veo-generate.js --prompt "..." --output work/veo/desk-broll.mp4`
2. Wait 30 to 90 s while it polls every 10 s.
Result: 8 s 1280x720 mp4; absolute path printed on stdout.

Example 2: Animate a still
User says: "Animate this image into a short clip"
Actions:
1. Resize to about 1280 px wide, then run with `--image <path>` and a motion-only prompt.
Result: a video that starts from the reference frame.

## Troubleshooting

Error: `Error: --prompt is required`
Solution: pass `--prompt`.

Error: `Error: GEMINI_API_KEY env var is required`
Solution: `export GEMINI_API_KEY=...` (or `node --env-file=.env ...` with the key in a `.env` file).

Error: `Error: Image not found: <path>`
Solution: fix the `--image` path (PNG, JPEG or WebP).

Error: `API error: ...` on start
Cause: often billing not enabled for Veo, or a retired/preview model id.
Solution: check billing; try the default `veo-3.0-generate-001`.

Error: `Generation timed out after 5 minutes`
Solution: rerun, or use a Fast model.
