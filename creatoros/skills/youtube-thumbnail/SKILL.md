---
name: youtube-thumbnail
description: "Build a 16:9 (1280x720) YouTube thumbnail in a bold tech style: dark navy ground, one big glowing glossy hero object, a 2-3 word heavy white headline with a soft glow, a highlighter slab, a glossy badge. Generated with an image model from your references, or composited locally from bundled Python templates when you have no credits. Use for a long-form YouTube video thumbnail. Not for 9:16 Reel / Shorts covers (use vertical-video-thumbnail)."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Thumbnail"
  beta: "true"
---

# YouTube Thumbnail

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/youtube-thumbnail` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

Work in `work/<project>/thumb/`. Final file: `work/<project>/thumb/thumbnail.png` (1280x720).

## Rules (what makes these work, and what makes them look amateur)

- **Never cut yourself out of the video's webcam footage.** It's soft, badly lit and reads amateur. You don't have
  to be in the thumbnail. If you should be, generate yourself from a good, well-lit reference photo of you
  (image-to-image, see Route A).
- **Open your last good thumbnails (or ones you admire) and match them before designing anything.** Look first,
  then build.
- **One hero, big.** The real product or object, large, rim-lit, glowing. A supporting object second. Nothing else
  competes.
- **Headline: 2 to 3 words**, heavy white rounded sans (Montserrat Black in `fonts/`), soft glow, no coloured
  stroke, no subline. The YouTube title carries the sentence; never repeat the title on the image.
- **Dark ground:** near-black navy, a localized colour bloom behind each object, a faint floor grid. Not a
  full-frame pattern.
- **Glossy, not flat:** gradients, highlights, drop shadow and glow on badges and devices.
- **No outlined "glass" label pills**: they don't match the rest. A second line of text is a solid highlighter
  slab (yellow gradient, black Montserrat Black, tilted -2 degrees) tucked under the headline so it belongs to the
  headline block. One slab, one badge, nothing else.
- **Put the idea inside the headline:** "PS5 [arrow] PC" with a gradient arrow as a glyph beats "PS5 ON PC".
- **Layout that works:** headline block top-left; the hero enters big from the left edge and runs off the bottom; a
  fat curved gradient arrow carries the eye into an angled (perspective-warped) screen; a secondary object and the
  badge on the right. Dark ground, saturated elements.
- **Pick the hero's most recognisable angle** (a console's three-quarter view with its distinctive shell, not the
  front-on slab).
- A reference thumbnail someone sends is inspiration for structure only: keep the dark ground and your own assets.
- Keep the **bottom-right corner clear** (YouTube's timestamp) and nothing clipped by the frame edge (the hero
  running off an edge on purpose is fine).
- **Claims on the image must match the video** (if the video says 79%, don't write "100%").
- Look at the result at **320x180** before delivering (`python3 -c "from PIL import Image; Image.open('thumbnail.png').resize((320,180)).save('thumb_small.png')"`).

## Route A (preferred): generated glossy 3D render

Nano Banana Pro or Nano Banana 2 (about $0.03-0.12 an image), on your own account:

- **fal.ai** (`FAL_KEY`): the `nano-banana-image-gen` skill:
  `node skills/nano-banana-image-gen/scripts/nano-banana-gen.js --prompt "..." --name concept --ref style.png --ref hero.png --aspect-ratio 16:9 --resolution 2K --num 3 --out work/<project>/thumb`
- or **treg** (your treg account): `reapi.image-gen.gemini-3-pro-image` with `size: "16:9"`, `resolution: "2K"`,
  `image_urls` = [style reference, real photo of the hero object], both hosted with `treg host <file>`. Run
  `treg balance` first: a 402 means you're out of credit.

References: a style reference (a thumbnail in the look you want) and a real photo of the hero object (and your own
photo if you appear). Prompt: "match the rendering style of the first reference", describe the composition, spell
the headline exactly, "no person" unless wanted, "keep the bottom-right corner empty". Generate 3 concepts in
parallel, read them, pick one. Image models misspell text sometimes: check the headline letter by letter.

## Route B (no credits): composited locally

`templates/object_hero_thumb.py` is a full example (a "PS5 to PC" thumbnail): copy it into `work/<project>/thumb/`
as `make_thumb.py`, copy the fonts next to it, put your images in, and edit the layout block.
`templates/object_hero_thumb_v2_centered.py` is a centred layout with an energy stream (takes the headline as the
second argument).

```bash
mkdir -p work/<project>/thumb
cp skills/youtube-thumbnail/templates/object_hero_thumb.py work/<project>/thumb/make_thumb.py
cp skills/youtube-thumbnail/fonts/*.ttf work/<project>/thumb/
cd work/<project>/thumb && python3 make_thumb.py thumbnail.png
```

The template expects its images in the same folder (it `chdir`s there): the hero cutout (`ps5e_cut.png` in the
example) and the screen content (`game2.png`). Rename them in the script for your project.

It's drawn at 2x and downsampled. Pieces you reuse: `screen()` additive glows, `warp()` perspective screen,
`curved_arrow()` + `fill_grad()`, the highlighter slab, a glossy starburst badge, a headline with an inline arrow.

- **Hero cutout:** take a clean, sharp frame or official photo of the real object, then on macOS
  `swift skills/youtube-thumbnail/scripts/cutout.swift in.png out.png` (Vision subject mask, no dependencies).
  Elsewhere use any background remover (e.g. `rembg`).
- **Screen content** for a monitor: a sharp, colourful, recognisable frame (not motion-blurred).

## Reaction-face variant

`templates/reaction_face_thumb.py`: a "[NO] EMULATOR" headline (first word in a yellow box), hero object with a
mint code tag (`game.exe`) and a red curved arrow, a FREE burst, a shocked face on the right with a white outline.

- The face should be **yours** (or someone who agreed to it): film a big reaction in front of a green screen or
  plain wall at 1080p, grab the best frame. A green-screen shot keys cleanly with `chroma()` (far cleaner than a
  subject mask). Don't use other people's faces without permission.
- Keep the headline clear of the head; the face may run off the right and bottom edges.
- The template also uses `../fonts/SpaceMono-Bold.ttf` for the code tag: point it at any monospace bold font you
  have.

## Flat logo to glossy 3D object

`scripts/puff.py` `puff(mask, color, ...)` turns any flat mark into a puffy 3D object (blurred-mask height map,
Lambert + specular + rim), so a flat app icon can stand next to real 3D renders. Use a convex-hull body mask (a raw
colour mask with holes gives creases) and puff the line art separately on top. Its `__main__` block is a worked
example on an app icon: read it, then import `puff` from your own script. 3D characters from launch films cut cleanly
with `cutout.swift` when cropped to the screen they sit on. A "VS" layout (hero left, glossy VS with an energy
clash, crowned rival right, other rivals behind it) works for comparison videos.

## Deliver and post

Upload the thumbnail with the video when the creator says to: Creator OS `POST https://api.creatoros.ca/v1/media`
(your `CREATOROS_API_KEY`) or MCP `upload_media_from_url`, then pass it as the YouTube cover in MCP `create_post` /
`POST /v1/posts` (the video's `coverUrl`).

## Troubleshooting

- A hard vertical edge or dark box beside a cutout: the glow / shadow layer was clipped to the cutout's own size.
  Place the cutout on a full-canvas transparent layer before blurring (`on()` in the template).
- `treg call` returns HTTP 402: your balance is under the image price. Top up, or use Route B.
- Font not found: copy `fonts/*.ttf` next to the script (the templates load fonts by file name).
