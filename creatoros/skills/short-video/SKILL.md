---
name: short-video
description: "Makes a simple 30-60 s vertical (9:16) talking video of your HeyGen avatar with bold word-by-word burned-in captions: picks a topic from your topic bank (rotating your content pillars), writes the script with Gemini, renders your avatar on HeyGen, adds Hormozi-style captions, and can upload and post it through Creator OS. Use for a quick avatar Reel, Short or TikTok from a topic. Not for cloning a source video or editing your own camera footage."
metadata:
  version: "1"
  group: "Editing"
  title: "Simple Captioned Short"
  beta: "true"
---

# Simple Captioned Short (HeyGen avatar + word-by-word captions)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/short-video` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- A **HeyGen** account with your own avatar and voice (your API key bills HeyGen's API credits; check them first).
- A **Gemini** API key (Google AI Studio) for the script.
- For uploading / posting: your **Creator OS API key** (`cos_live_...`, Settings in the Creator OS app).

```bash
export GEMINI_API_KEY=...
export HEYGEN_API_KEY=...
export HEYGEN_VOICE_ID=...          # your HeyGen voice
export CREATOROS_API_KEY=cos_live_...   # only for --upload / --publish
export GEMINI_MODEL=gemini-2.0-flash    # optional
```

Your content (all optional files you keep in `work/short-video/`):
- `topics.json`: your topic bank, `[{ "topic": "...", "pillar": "travel-tips", "hook": "optional opening line" }]`.
  Pillars rotate automatically (one after the other, remembered in the output folder's `.last-pillar`).
- `avatars.json`: your HeyGen looks, so each pillar gets a fitting background:
  `{ "vertical": { "default": "studio", "looks": { "studio": { "avatar_id": "...", "setting": "indoor studio", "pillars": ["travel-tips"] }, "outdoor": { "avatar_id": "...", "voice_id": "optional", "pillars": ["adventure"] } } } }`.
  Or skip it and pass `--avatar-id <your avatar id>`.
- `voice.md`: how you talk (tone, phrases you use, words you never use). Without it the script writes warm, punchy,
  short sentences.

## Critical

- **HeyGen credits are metered.** Do a `--dry-run` first: it prints the script and caption without spending anything.
- **No em/en dashes on screen.** The script and captions swap them for commas; still read the captions before posting.
- **Posting only when you say so.** `--publish` uploads through Creator OS and posts immediately (or at `--schedule`).

## Pipeline

1. **Selection**: `--topic` wins; else a random topic of the next pillar in `topics.json`; the look comes from
   `--look`, else the first look whose `pillars` include the topic's pillar, else the default.
2. **Script**: Gemini writes a 30 to 60 s spoken script (80 to 150 words, hook first, an invite-style call to action
   at the end, no hashtags or stage directions), a 1 to 2 sentence caption and 8 to 10 hashtags.
3. **Avatar video**: HeyGen renders it at 1080x1920 (polls every 10 s, usually 2 to 5 min, gives up after 20).
4. **Captions**: word timestamps from the pack's transcriber (`lib/words.py`), then Hormozi-style captions: phrases
   of up to 4 words (or to the end of a sentence), Arial bold 100 px, white with a 5 px outline, the spoken word
   highlighted yellow, sitting 520 px above the bottom; burned in with ffmpeg (libx264 CRF 18).
5. **Creator OS (optional)**: `--upload` sends the MP4 to `POST /v1/media`; `--publish instagram,tiktok,youtube`
   also creates one post (`POST /v1/posts`, `post_type: short_video`) with the caption + hashtags.

## Usage

```bash
node skills/short-video/scripts/short-video.js [options]

  --topic "To Sua Ocean Trench"     # what the video is about (overrides the topic bank)
  --topics work/short-video/topics.json
  --pillar "travel-tips"            # override the pillar rotation
  --avatars work/short-video/avatars.json   --look studio
  --avatar-id <id>                  # or one avatar, no looks file
  --creator "Your Name" --brand "Your Brand" --voice-guide work/short-video/voice.md
  --out-dir work/short-video/renders
  --dry-run                         # print script + config, no HeyGen call
  --skip-captions                   # raw HeyGen video, no captions
  --upload                          # upload the MP4 to Creator OS (returns a med_ id)
  --publish instagram,tiktok        # upload + post to these networks
  --schedule 2026-12-01T18:00:00Z   # with --publish: schedule instead of posting now
```

## Output

- Video: `work/short-video/renders/<date>-<slug>.mp4`
- Metadata: `work/short-video/renders/<date>-<slug>.json` (script, caption, hashtags, avatar, duration, and the
  Creator OS media / post ids when uploaded)

## Examples

### Example 1: dry-run a script
User says: "Draft a short video script about my best packing tips, don't render"
Actions:
1. `node skills/short-video/scripts/short-video.js --topic "Packing tips" --avatar-id <id> --dry-run`
Result: script, caption and hashtags printed and saved as `<date>-<slug>-dryrun.json`; no HeyGen credits spent.

### Example 2: full render from the topic bank and post it
User says: "Make the next short from my topic bank and post it to Instagram and TikTok"
Actions:
1. Confirm the HeyGen credit spend.
2. `node skills/short-video/scripts/short-video.js --topics work/short-video/topics.json --avatars work/short-video/avatars.json`
3. Watch the captioned MP4. Once approved, either re-run with `--publish instagram,tiktok` or upload the file you
   watched (MCP `upload_media_from_url` / `POST /v1/media`) and `create_post` with its caption.
Result: captioned 9:16 MP4 + sidecar JSON, and a Creator OS post once you approve it.

## Troubleshooting

Error: `GEMINI_API_KEY not set` / `HEYGEN_API_KEY not set` / `HEYGEN_VOICE_ID not set`
Solution: export them (your own keys).

Error: `No avatar: pass --avatar-id ...` or `No topic: pass --topic ...`
Solution: give a topic / avatar on the command line, or the `topics.json` / `avatars.json` files above.

Error: `HeyGen video generation timed out after 20 minutes` / `HeyGen failed: ...`
Cause: HeyGen render stalled or failed (credits, avatar, or voice issue).
Solution: check HeyGen API credits and the avatar/voice ids, then re-run.

Error: `Whisper output not found at <path>`
Cause: the transcriber's Python packages are missing.
Solution: `pip install -r requirements.txt` from the pack root, or re-run with `--skip-captions`.

Error: `Creator OS upload 401` / `Creator OS post 4xx`
Solution: check `CREATOROS_API_KEY` (a read-only key can't upload or post) and that the networks are connected in
that workspace (the response lists `missing_platforms`).
