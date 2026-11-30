---
name: kevbuildsapps-thumbnail
description: "Build a long-form YouTube thumbnail in the clean cream style that wins in the AI / tech niche: warm cream background, one huge black Lora headline (one word ending in a period), a glossy translucent glowing 3D mascot or you from your own photos (shocked face, close), an optional brand tile, a pill with a real number from the video and a logo row. One text-free plate is generated, all type is set locally, and you get ~10 headline variants plus a contact sheet and a 168x94 sidebar preview. Use for a YouTube thumbnail, new headline options, or re-headlining a cream thumbnail. Not for 9:16 Reel covers (vertical-video-thumbnail) or the dark navy style (youtube-thumbnail)."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube Thumbnail (cream + mascot)"
  beta: "true"
---

# YouTube Thumbnail (cream + mascot)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/kevbuildsapps-thumbnail` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- For plates (the picture, no text), one of:
  - **treg** (your own account, the `treg` CLI signed in): Nano Banana Pro, about US$0.03 an image. Default path.
  - **Higgsfield** MCP connector with your own **Element** (an identity-locked character, e.g. your mascot), about
    80 credits a thumbnail.
- **Your mascot** (optional): a clean image of your mascot character for `--mascot-ref`, or your Higgsfield Element
  id. Without one, the prompt describes a glossy coral mascot.
- **Your face** (optional): 3 sharp, well-lit photos of you (different angles), for person plates. Only use photos
  of people who agreed to it.
- Everything after the plate is local and free (Python + Pillow).

Look at `references/examples/` and `references/plates/` BEFORE designing anything. Match them.

## Rules

1. **Format.** Warm cream background (#F5F1EA-ish), black **Lora** headline, and EITHER a glossy translucent
   glowing 3D mascot OR a real person generated from real photo refs. One hero, lots of clean cream space.
2. **Headline = ONE word, max 2 syllables, ending on a period** ("Unfair.", "Hired.", "Payday."). Three keywords
   ("FULL AUTOPILOT" style) is too much. A stacked 3-line statement is OK when the claim needs it:
   `Skills|[Killed]|Agents` (middle word white in a red box). A headline ending in a version number takes no
   period ("Marketing 3.0"). It must say what happened or what the subject became, and make sense with the title.
3. **Make the headline BIG.** compose.py auto-fits every line to fill the column width or the box height,
   whichever binds first. If it still looks small, widen the `--box`, don't shrink it.
4. **Font: Lora only.** Bold for key words, Regular for supporting words (`_word_` or `--regular`). Never Playfair
   (its oldstyle figures turn "3.0" into "3.o"). Pill and labels are **Inter** (Black in the pill, Bold beside it).
5. **Brand tile = a CLEAN drawn tile** (`--claude`: a flat coral rounded square + white starburst with a padded soft
   shadow, for videos about Claude). Never crop a logo out of a generation: it leaves a weird border. The tile must
   never overlap the headline; compose.py stacks it above the text inside the same box.
6. **Real people: ~15% closer than the first generation** (`recompose_person.py --scale 1.15`) with an emotional
   face. SHOCKED (both hands on the cheeks) beats scared, excited and pointing. Real photo refs only.
7. **Pill = a REAL number from the video** ("$1.5M | paid out monthly", "NEW | 5 Agents"): coral or orange pill
   with white text, label in near-black. Never green-on-green (it vanishes). Add the logo row (creatoros, whop,
   youtube, tiktok, instagram, x, kick, twitch) when the platforms are part of the story.
8. **Plate first, type local.** Generate a TEXT-FREE plate, set every word locally. Headline variants are then free
   and the layout never drifts. Always deliver **~10 headline variants** on the chosen plate + `_contact sheet.jpg`
   + `_sidebar preview.png` (168x94, dark and light).
9. **Reuse plates before spending.** Check your earlier `work/*/plates` and `references/plates/` first.
10. **Output** to `work/thumbnails/<video>/`: the winner prefixed `WINNER - `, renamed `LIVE - ` once it's on
    YouTube.
11. **Text hygiene.** No em or en dashes anywhere (compose.py raises). Every headline and pill goes through the typo
    check (compose.py prints words not in the dictionary: read each one and confirm the spelling).

## Pipeline

```bash
cd skills/kevbuildsapps-thumbnail/scripts
```

**1. Plate.** Reuse one if anything fits. Otherwise generate 2-4 text-free takes:

```bash
# mascot scene, text on the right (treg, ~$0.03 each). --dry prints the prompt without spending.
node gen_plate.mjs --scene "the glossy coral mascot in a gaming chair at a curved desk with 4 monitors, \
  wearing black headphones, cutting a film strip with gold scissors, dollar bills raining" --text-side right --n 3 --out ../../../work/<project>/plates --name A
# your own mascot from a reference image
node gen_plate.mjs --mascot-ref ../../../brand/mascot.png --mascot "a glossy translucent blue robot mascot" --scene "..." --n 2 --out ../../../work/<project>/plates --name M
# you, from your photos, with a mood, text on the right
node gen_plate.mjs --faces ../../../brand/me1.jpg,../../../brand/me2.jpg,../../../brand/me3.jpg \
  --who "short dark hair, grey backwards cap, white tee" --mood shock --text-side right --n 2 --out ../../../work/<project>/plates --name K
# strip text from an existing thumbnail to reuse it as a plate
node gen_plate.mjs --clean old.png --out ../../../work/<project>/plates --name C
# Higgsfield Element path: prints params for the Higgsfield MCP tool generate_image
node gen_plate.mjs --higgsfield --element "<<<your-element-id>>>" --scene "mascot wearing a crown standing on a pile of grey tool blocks"
```

Options: `--style crown|room|machine|desk|none|<file>` picks the style reference (bundled finished thumbnails in this
style; default `crown` for mascot plates, none for person plates), `--layout ref.png` keeps a reference's composition,
`--text-width 40` sets the empty column, `--mood shock|scared|excited|point|skeptical|grin` or your own words.

Higgsfield notes: the Element placeholder goes INSIDE `params.prompt`, never in `medias`. Works on nano_banana_pro,
nano_banana_2, gpt_image_2_6, seedream_v4_5. A pose library of your mascot (crown, clapper, megaphone, money bag,
headset...) on flat grey is worth building once, ready to key and composite. Colour-shifted mascots for "several
agents" scenes: coral #D97757, cyan #38C8F8, green #3DDC84, violet #A78BFA, amber #FFC53D.

LOOK at every plate. Reject baked text, mangled hands, a cropped mascot, or no free column for the type.

**2. Person plates with baked text or a too-far subject:** recompose locally (no credits).

```bash
python3 recompose_person.py gen.png plate.png --side left --scale 1.15 \
  --headline "Skills|[Killed]|Agents" --claude --final final.png
```

The mask is cream-aware (background = every channel at least as bright as the cream minus a margin); plain colour
distance fails on the bright glow behind the subject. The person grows toward the frame edge and bottom, never into
the text column. Use the resulting `plate.png` with variants.py. `--thr R,G,B` overrides the auto threshold;
`--debug-mask m.png` shows what was kept.

**3. Variants.** Ten headlines on the chosen plate:

```bash
python3 variants.py --plate ../../../work/<project>/plates/A-3.png --video "Autonomous Clipping Engine" \
  --box 0.675,0.12,0.98,0.88 --pill '$1.5M|paid out monthly' --pill-color orange \
  --logos creatoros,whop,youtube,tiktok,instagram --title "Autonomous Clipping|Engine" --channel "Your Channel" \
  --heads "Unfair." "Rigged." "Cheating." "Payday." "Printing." "Hired." "Passive." "Easy." "Paid." "Clipped." \
  --out ../../../work/thumbnails/"Autonomous Clipping Engine"
```

- `--box x0,y0,x1,y1` = the free text column as frame fractions. Everything (tile, headline, pill, logos) is centred
  in it as one block. Mascot scene with text right: `0.675,0.12,0.98,0.88`. Person on the left: `0.54,0.03,0.985,0.97`.
- `--claude` adds the clean tile above the headline; `--regular "your,the"` draws those words in Lora Regular.
- `--pill-color coral|orange|ink` (orange for money numbers, coral for NEW).
- `--winner "Unfair."` also writes `WINNER - ...`. `--config spec.json` takes the same keys as the flags.
- `--max-size`, `--anchor`, `--align center|left|right` fine-tune the headline block.

Each headline gives `NN <video> - <Head>.png` at 1280x720 (the upload size) + a `1920x1080/` copy.

Single image instead of variants: `python3 compose.py PLATE OUT "Headline." --box ... [--pill ...] [--logos ...] [--claude]`.

**4. Check before delivering.** Open the contact sheet AND the sidebar preview. At 168x94 the headline must still
read; if it doesn't, the box is too small or the plate too busy behind the column. Read the typo-check output.

**5. Deliver.** Show the contact sheet and the 2-3 strongest, say which plate and pill. When the creator picks, rename
to `WINNER - `; once it's on YouTube, `LIVE - `. To upload it with the video: Creator OS `POST
https://api.creatoros.ca/v1/media` (your `CREATOROS_API_KEY`) or MCP `upload_media_from_url`, then the video's `coverUrl` in
MCP `create_post` / `POST /v1/posts`.

## Files

- `scripts/compose.py`: the one composer (plate + headline + Regular words + pill + logo row + tile + box, auto-fit).
  Python API `compose(plate, out, headline, box, ...)` returns `(image, layout)`.
- `scripts/variants.py`: plate + headlines to numbered finals (1280x720 + 1920x1080/), contact sheet, sidebar preview.
- `scripts/recompose_person.py`: cut out, scale, rebuild the background, re-set the type.
- `scripts/gen_plate.mjs`: text-free plates via treg Nano Banana Pro (style refs + your mascot / face refs + mood) or
  your Higgsfield Element.
- `assets/fonts/` Lora (variable, Regular..Bold) + Inter; `assets/logos/`; `assets/claude-starburst.png`.
- `references/examples/` finished thumbnails in this style; `references/plates/` reusable text-free plates (a
  mascot control room, five colour-shifted mascots blasting off).
