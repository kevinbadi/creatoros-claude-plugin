---
name: nano-banana-image-gen
description: "Generate and edit images with Nano Banana 2 on your own fal.ai key: text-to-image, or image-to-image from your reference photos so the same person, product or character stays consistent across images, at 0.5K to 4K and any aspect ratio. Use when you want an AI image, a scene with you in it from your reference photo, a product shot, or a background for a cover or post."
metadata:
  version: "1"
  group: "Editing"
  title: "AI Image Generator"
  beta: "true"
---

# AI Image Generator

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/nano-banana-image-gen` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- A **fal.ai** API key: `export FAL_KEY=...`. Every image bills your fal account.
- For edits: one or more reference images (your photo, your product, a style reference), anywhere on disk.

## Why Nano Banana 2

- Keeps up to 5 people consistent across generations when you pass their reference photos.
- Image-to-image edits that keep the subject's exact look (face, hair, outfit, product shape).
- Renders text inside the image well (spell the exact words in the prompt).
- 0.5K to 4K output.

Endpoints: text-to-image `POST https://fal.run/fal-ai/nano-banana-2`, edit `POST https://fal.run/fal-ai/nano-banana-2/edit`.

## Usage

### Image-to-image (use this whenever a real person or product must look like itself)

```bash
node skills/nano-banana-image-gen/scripts/nano-banana-gen.js \
  --prompt "the person from the reference photo at a sunny rooftop cafe, laughing, candid phone photo" \
  --name rooftop --ref brand/me.jpg --aspect-ratio 4:5 --out work/<project>/images
```

Pass `--ref` several times for several references (e.g. you + your product, or a style reference + the object).
Say in the prompt which reference is which ("the person from the first image holding the bottle from the second").

### Text-to-image (no reference)

```bash
node skills/nano-banana-image-gen/scripts/nano-banana-gen.js --prompt "..." --name hero --text-only --aspect-ratio 16:9 --out work/<project>/images
```

### Options

- `--prompt`: image description (required)
- `--name`: output file name without extension (required)
- `--ref`: reference image for edit mode (repeatable; at least one unless `--text-only`)
- `--text-only`: use the text-to-image endpoint
- `--resolution`: `0.5K`, `1K` (default), `2K`, `4K`
- `--aspect-ratio`: `1:1` (default), `16:9`, `9:16`, `4:5`, `4:3`, `3:4`, ...
- `--num`: 1-4 images (default 1); several are saved as `name-1`, `name-2`, ...
- `--format`: `png` (default), `jpeg`, `webp`
- `--out`: output folder (default `work/images`)

## Rule

**Always use image-to-image with the reference when the image shows a real person (you) or a real product.**
Text-to-image invents a new face every time. Only generate images of people who agreed to it (yourself, or someone
who gave you their photos for this).

## Prompting tips

- Describe the shot like a photographer: subject, action, setting, light, lens / framing, mood.
- For covers and backgrounds, ask for empty space where text will go ("keep the top third empty, plain background").
- For text in the image, spell it exactly in quotes and keep it to a few words.
- Ask for "no text, no logos, no watermark" when you'll add typography yourself.
- Generate 2-4 options (`--num`) and pick, rather than retrying one at a time.

## Output

- Images in `--out` as `<name>.<format>`.
- A JSON array on stdout: `name`, fal `url`, `localPath`, `width`, `height`.

## Cost (fal list prices, check fal.ai for current)

- 1K: about $0.08 an image
- 2K: about $0.12
- 4K: about $0.16

## Posting (only when you say so)

Upload with Creator OS (`POST https://mcp.creatoros.ca/v1/media` with your `CREATOROS_API_KEY`, or MCP
`create_upload_link` / `upload_media_from_url`) and publish with MCP `create_post` / `POST /v1/posts` as an `image` post.

## Troubleshooting

- `Usage: node nano-banana-gen.js ...`: `--prompt` or `--name` missing.
- `FAL_KEY not set`: export your fal.ai key.
- `Edit mode needs at least one --ref image`: pass `--ref` or use `--text-only`.
- `FAL API error <status>`: bad key, empty fal balance, or a rejected prompt. Check the key and balance; don't
  retry in a loop.
- Face drifts from the reference: use a sharper, well-lit, front-facing reference, add a second reference, and
  say "keep the person's face exactly as in the reference".
