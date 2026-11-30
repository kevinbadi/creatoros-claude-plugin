---
name: vertical-video-thumbnail
description: "Build a 9:16 Reel / Shorts / TikTok cover plus a comment-CTA caption (Instagram / TikTok and a Threads-safe cut) from your finished talking-head video. The keyword comes from your spoken 'comment the word X' line, the cover's floating icons match the products you actually say, and you are generated from your own photos with the hook kept out of the profile-grid crop. Use when you want a Reel cover, Shorts thumbnail, comment-to-DM caption, or both from an edited video. Not for editing the video itself."
metadata:
  version: "1"
  group: "Editing"
  title: "Short-form Cover + Caption"
  beta: "true"
---

# Short-form Cover + Caption

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/vertical-video-thumbnail` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your identity photos:** 2 clear, well-lit photos of you (face visible, chest up, different expressions), e.g.
  `brand/me-a.png`, `brand/me-b.png`. They lock the generated face to yours.
- **A style reference** (optional): a cover in the look you want (layout, logos around the head, background). Only
  its framing and background are used; its person is blurred out and never copied. Without one, a frame of your
  video is used for layout.
- **An image model**, on your own account, one of:
  - **treg** (`TREG_TOKEN`, optional `TREG_ORG`): Nano Banana Pro, about $0.03 a cover. Runs first. treg needs public
    URLs for the references, so they're hosted through Creator OS: set `CREATOROS_API_KEY` (`POST
    https://api.creatoros.ca/v1/media`).
  - **fal.ai** (`FAL_KEY`): `nano-banana-pro/edit`, then `nano-banana-2/edit`. Runs if treg is missing or fails.
  - Neither: the cover is composited from your first photo on a dark plate with platform logos (no AI scene).
- **Captions:** `ANTHROPIC_API_KEY` (optional `CAPTION_MODEL`) or an Ollama gateway (`OLLAMA_API_KEY`, optional
  `OLLAMA_BASE_URL`, `OLLAMA_TEXT_MODEL`). Without either, a heuristic caption is built from the transcript.
- **Transcription:** local (the pack's `lib/words.py`, or the `whisper` CLI with `WHISPER_MODEL`, default `base.en`),
  then fal Whisper as a fallback when `FAL_KEY` is set. Or pass `--transcript t.txt`.
- ffmpeg, Python 3 + Pillow.

## Run

```bash
node skills/vertical-video-thumbnail/scripts/generate.mjs \
  --video work/<project>/renders/final.mp4 \
  --identity brand/me-a.png,brand/me-b.png --subject man --look "short dark hair, trimmed beard, black tee" \
  --out work/<project>/cover/cover.png
```

Writes (with `--out .../cover.png`):

- `cover.png`: the 1080x1920 cover
- `caption.txt`: the full Instagram / TikTok caption
- `caption-threads.txt`: the same caption fitted to Threads' 500-character cap
- `cover.json`: sidecar (keyword, transcript, hook, icons, pose, model, files)
- `narration.json` when it transcribed, plus `cover-scene*.png` intermediates

Without `--out` it writes `<video>-thumbnail.png`, `-caption.txt`, `-caption-threads.txt` beside the video.

Options:

| Flag | What |
|------|------|
| `--identity a.png,b.png` | your photos (env `COVER_IDENTITY`) |
| `--subject man\|woman\|person` | pronouns in the prompt (env `COVER_SUBJECT`) |
| `--look "..."` | a short description of you so the face locks better (env `COVER_LOOK`) |
| `--style ref.png` | layout / background reference (env `COVER_STYLE`) |
| `--glow "teal/cyan"` | background circuit glow colour (default orange/gold, env `COVER_GLOW`) |
| `--theme orange\|beige\|blue\|silver\|black` | one-colour background + payoff box |
| `--keyword X` | override the CTA keyword |
| `--no-cta` | caption with no comment CTA |
| `--resource-url`, `--title` | used to derive a keyword when none is spoken; the title also steers the icons |
| `--line1`, `--line2` | override the hook |
| `--logos "..."` | override the icon list (free text) |
| `--pose "..."`, `--pose-index N`, `--pose-seed S` | override / pick the pose |
| `--transcript t.txt` | skip transcription (`.txt` or whisper `.json`) |
| `--caption-only` | captions + sidecar, no cover |
| `--scene-grid scene-grid.png --line1 .. --line2 ..` | re-burn a new hook on an existing scene (no model call) |
| `--no-llm` | icon resolution without the LLM pass |

## Rules

- **Cover icons must match what is SAID.** Never a random app icon. See "Icons" below.
- **Banned poses:** chin-rest thinker, point-at-camera grin, prayer / namaste, temple-tap, open-palm "present" reveal.
  Not the thumb-on-chin pose every time: poses rotate (below).
- **The hook lives only in the bottom 240px.** The 3:4 grid window (y=240..1680) is the photo, no type. Never put a
  black plate in the center.
- No em / en dashes or `---` in overlay copy or captions. No fake view counts.
- The cover step never fails the post: if every image model fails it still writes a cover (the composited fallback).

## Caption format

With a CTA (five blocks, blank line between each):

1. CTA sentence only: `Comment "KEYWORD" to get [short offer].`
2. `How it works:` then 3-5 numbered steps from THIS video (what to install, click or do). Short lines, not a
   transcript dump.
3. SEO paragraph: 3-5 sentences naming the tools, the job to be done and who it's for, in phrases people search.
4. CTA reminder: `Comment "KEYWORD" and I'll DM you the resource.`
5. 8-12 lowercase hashtags on their own last line.

Without a CTA (`--no-cta`): How it works, SEO paragraph, hashtags. No em / en dashes, no emoji, under 2200
characters. The spoken "comment the word X, I'll DM you" outro is stripped from the body (the first line already is
the CTA). Common Whisper errors are fixed ("Cloud Code" to "Claude Code"...).

Threads rejects anything over 500 characters, so `caption-threads.txt` is always written (no hashtags, no leading
CTA, fitted to 500).

## Keyword

From the transcript: `comment the word X`, `comment "X"`, `comment X` (the last one wins); fast-speech mishears
("come in X", "commit X", "common X") are only trusted in the last 600 characters and when "send / DM / link / I'll"
follows. If nothing is heard, a keyword is derived from `--resource-url` (a repo name, never the owner) or
`--title`, preferring 1-2 syllable words the transcript actually says. No keyword and nothing to derive from is an
error (pass `--keyword` or `--no-cta`).

## Cover

### Grid crop

Instagram Reels and TikTok profile grids are **3:4, center-cropped** out of 9:16 (a 1080x1440 window at y=240..1680).
They do **not** take the top 75%.

That 3:4 window is the photo: you + logos + circuit, fully lit, no type. The hook lives only in the bottom 240px the
grid crops away. Never put a black plate in the center or the grid cell shows cut-off headlines.

Compose: take the top 1440px of the generated scene and pin it to y=240. Headroom above is a blurred continuation
(hidden under the app's chrome when opened). Hook: white kicker line (48px) at `y=H-186`, payoff line (56px) in a
red box at `y=H-88`, Arial Black (else the pack's `assets/fonts/Manrope-ExtraBold.ttf`, DejaVu or Liberation Bold).
In ffmpeg `drawbox`, `h` is the box height, so the plate is `y=ih-240`.

### Scene

1. Transcribe (unless `--transcript`).
2. Draft hook + icons + caption (`scripts/caption.mjs`: Ollama gateway, then Anthropic, then the heuristic).
3. Image model with **no on-screen text**: references = [your photos, the style reference with its bottom 240px
   painted black, brightened, and its center figure blurred so the pose isn't copied]. treg first, then fal pro, then
   fal banana-2 (pro can be out of credit while banana-2 still works). If all fail, the composited fallback.
4. The top ~18% is lifted (models copy a reference's dark top vignette), the scene is pinned into the 3:4 slot, the
   bottom 240px goes black and the type is burned.

### Prompt rules (built in)

- Same person as your photos (identity lock): a flattering glow-up of THAT person, not a different face.
- The center 3:4 is a fully lit photo; only the bottom 240px is the black plate. Headroom above the head.
- Logos match the video, sit around the head inside the center 3:4, never cover the face, not in the bottom quarter.
- No letters, captions, watermarks, UI chrome, editor gizmos or view-count badges in generated pixels. Natural hands,
  five fingers.

### Poses

A bank of 7 face + hands combinations (cross-armed smirk, mind-blown, pointing up at a logo, flexed cross, counting
three, shrug, karate-chop explain), picked by a hash of the video name, so retries match but every video differs.
`--pose "..."` overrides. The style reference drives framing and background only.

### Creator OS logo

If the video is about Creator OS, the image model leaves an empty patch at the upper right and the real logo
(`assets/logos/creatoros-badge.png`) is stamped there afterwards. Never let a model draw it.

## Icons (must match what is said)

`scripts/cover-entities.mjs` picks the floating icons.

- `KNOWN_MARKS` (~80 entries): products, models, companies, apps and games with the ways they get **spoken**
  (including Whisper mishears, e.g. "cloud code" = Claude Code) and a drawable **visual** description. Add a row when
  you talk about a product that's missing; describe the mark's shape and colour, never its wordmark.
- An LLM pass (Ollama gateway, when `OLLAMA_API_KEY` is set) names the subjects the video is ABOUT plus 3 props. Only
  entities actually spoken (or in `--title`) survive; an unknown-but-spoken product gets one abstract emblem slot;
  posting platforms are dropped unless the video is about them (2+ mentions, or the LLM says so).
- Nothing named: topic PROPS (stopwatch, controller, coins...) and an explicit ban on every other brand / app icon.
- `--logos "<free text>"` overrides everything. Dry run:
  `node skills/vertical-video-thumbnail/scripts/cover-entities.mjs --transcript t.txt --title "..."`.
  The result is saved in the sidecar as `logo_entities`.

## Check before delivering

1. The logged `hook:`, `kw:` and `icons (...)` lines: the keyword is the spoken CTA word and the icons are the
   products actually named.
2. Open the cover: the 3:4 center has no type, the hook sits in the bottom 240px, the face is yours.
3. Wrong hook: rerun with `--scene-grid <cover>-scene-grid.png --line1 ... --line2 ...` (free). Wrong icons:
   rerun with `--logos ...`.

## Posting (only when you say so)

Upload the video and the cover with Creator OS (`POST https://api.creatoros.ca/v1/media` with your
`CREATOROS_API_KEY`, or MCP `upload_media_from_url` / `create_upload_link`) and publish with MCP `create_post` /
`POST /v1/posts` as a `short_video` with the cover as `coverUrl` and `caption.txt` as the text (use
`caption-threads.txt` for Threads). For the DM, set up a comment-to-DM automation on the keyword (MCP
`create_automation`).

## Troubleshooting

- `no CTA keyword in the transcript ...`: pass `--keyword`, `--resource-url` or `--title` (or `--no-cta`).
- `local whisper failed (...) and FAL_KEY is not set`: fix local whisper or pass `--transcript t.txt`.
- `[cover] no --identity photos`: pass `--identity`, otherwise the cover is built from a video frame.
- A composited cover instead of an AI scene: no `TREG_TOKEN` / `FAL_KEY`, both out of credit, or treg can't host the
  refs (`CREATOROS_API_KEY` missing). The log says which.
- `missing font: ...`: install Arial Black or keep `assets/fonts/Manrope-ExtraBold.ttf` in the pack.
- Icons don't match the video: a Whisper mishear or a product missing from `KNOWN_MARKS` (see Icons).
