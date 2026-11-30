---
name: infographic-gen
description: "Make a 4:5 infographic fact post or a newspaper-style viral news post for your niche, with a written caption and hashtags: Gemini writes the concept (or finds this week's most viral news in your niche), Nano Banana 2 on your fal.ai key makes the image, ffmpeg lays out the title, facts and your brand name. Use when you want an infographic, a fact post image, or a breaking-news style post for Instagram, Facebook or X."
metadata:
  version: "1"
  group: "Editing"
  title: "Infographic / News Post Image"
  beta: "true"
---

# Infographic / News Post Image

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/infographic-gen` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

```bash
export GEMINI_API_KEY=...        # Google AI Studio (writes the concept; news mode uses Google Search grounding)
export FAL_KEY=...               # fal.ai (Nano Banana 2 images, billed to your fal account)
export GEMINI_MODEL=gemini-2.0-flash   # optional
```

Your brand settings, as flags or env vars:

| Flag | Env | What |
|------|-----|------|
| `--brand "Name"` | `INFOGRAPHIC_BRAND` | Shown on the image (top banner / footer) and used in the prompts. Empty = no brand text. |
| `--niche "..."` | `INFOGRAPHIC_NICHE` | What your account is about ("travel in Portugal", "strength training over 40"). Drives topics and the news search. |
| `--voice "..."` or `--voice voice.md` | `INFOGRAPHIC_VOICE` | Your voice guide for captions (text, or a path to a file). Smarty's brand voice works well here. |
| `--pillars "a,b,c"` | `INFOGRAPHIC_PILLARS` | Content pillars to rotate through (optional). |
| `--topics topics.json` | | Your topic bank: `[{ "topic": "...", "pillar": "...", "hook": "..." }]` (optional). |
| `--ref photo.jpg` | | Your reference photo, used only when the plan puts you in the background. |
| `--out DIR` | | Output folder (default `work/infographics`). |

## Two modes

### 1. Standard (default): infographic fact post

1. **Concept:** Gemini writes the topic (yours via `--topic`, the next pillar's from your topic bank, or its own
   pick within your niche), a title (max 6 words), 3-5 facts (max 10 words each, a number or stat where possible),
   a background prompt (muted / darker tones or natural vignetting so white text reads, 4:5, no text in the image),
   a 3-5 sentence caption in your voice with a CTA, and 8-10 hashtags.
2. **Background:** Nano Banana 2 at 4:5 (with your `--ref` photo through the edit endpoint if the plan wants you
   in it, otherwise scene only).
3. **Layout (ffmpeg, ~1080x1350):** 45% black overlay over the whole image, title 64 px centered at y=160 with a
   3 px border, a 240 px divider line under it, facts 40 px left-aligned at x=100 stacked 62 px apart, brand 28 px
   centered 80 px from the bottom. Emojis are stripped (drawtext can't render them).
4. **Output:** `<out>/{date}-{slug}/infographic.png` + `infographic.json`.

Pillars rotate: the last one used is stored in `<out>/.last-pillar`, the next run takes the next pillar.

### 2. News (`--news`): newspaper-style viral news post

1. **Search:** Gemini with Google Search finds the 5 most viral stories in your niche from the past 7 days and
   rates each 1-10 for virality; the top one is used (all five are printed).
2. **Post:** headline (max 8 words), subheadline (max 15), body (max 60 words, your voice), CTA (max 20), an image
   prompt (editorial cover / photojournalism look, vivid, dramatic light, no text), caption (2-4 sentences),
   8-10 hashtags.
3. **Image:** Nano Banana 2 at 4:5, 2K. By default it's a standalone bold image with no text (the words live in
   the caption).
4. With `--newspaper`, the image is scaled to 1080x1350 and the newspaper front-page layout goes on top: 55% black
   overlay, brand name + date at the top, divider, headline 56 px, subheadline 28 px, divider, body wrapped at ~38
   characters (32 px, 46 px line height, max 8 lines), a CTA bar 180 px from the bottom, brand footer.
5. **Output:** `<out>/{date}-news-{slug}/infographic.png` + `infographic.json` (`type: "news"`, source, original
   headline).

## Run

```bash
# Standard, Gemini picks a topic in your niche
node skills/infographic-gen/scripts/infographic-gen.js --brand "Lisbon Local" --niche "travel in Portugal" --out work/infographics

# A set topic, 4 facts, plan only (no image, nothing billed on fal)
node skills/infographic-gen/scripts/infographic-gen.js --niche "travel in Portugal" --topic "Sintra day trip" --facts 4 --dry-run

# News post with the newspaper layout
node skills/infographic-gen/scripts/infographic-gen.js --news --newspaper --brand "Lisbon Local" --niche "travel in Portugal" --voice brand/voice.md
```

`--dry-run` prints the plan, caption and hashtags and writes `{date}-{slug}-dryrun.json` without making images.
Dates in folder names are your local date.

## Before you post

- Read every fact and the news body: Gemini can be wrong or out of date. Check numbers against a source, and in
  news mode open the story yourself.
- No em or en dashes in on-screen text: check the rendered title, facts and headline.
- ffmpeg uses the `Arial` font name; if your system lacks it, ffmpeg falls back to a default font. Install Arial or
  edit the `font=` in the script.
- Long titles can run off the sides (drawtext doesn't wrap the title or facts). Keep to the word limits or shorten
  by hand and rerun.

## Platforms and posting (only when you say so)

4:5 feed posts for Instagram and Facebook, image + text for X. Not for YouTube or TikTok. Upload
`infographic.png` with Creator OS (`POST https://api.creatoros.ca/v1/media` with your `CREATOROS_API_KEY`, or MCP
`upload_media_from_url` / `create_upload_link`) and publish with MCP `create_post` / `POST /v1/posts` as an `image` post,
using the sidecar's `caption` + `hashtags`.

## Troubleshooting

- `GEMINI_API_KEY not set`: export your Google AI Studio key.
- `FAL_KEY not set`: export your fal.ai key (or use `--dry-run`).
- `Gemini returned no parseable facts` / `No news stories parsed from Gemini response`: Gemini's answer didn't follow
  the format. Rerun, or pass `--topic` to steer standard mode, or a narrower `--niche` for news.
- `FAL API error <status>` / `FAL returned no images`: key, balance or a rejected prompt. Check fal.
- ffmpeg `drawtext` errors: your ffmpeg build needs `--enable-libfreetype` (most builds have it).
