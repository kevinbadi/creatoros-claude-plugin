---
name: youtube-to-heygen-video
description: "Turn a YouTube video into a NEW 60-second vertical avatar short of you: Gemini watches the video, writes a ~180-word punchy script plus an SEO caption, and your HeyGen avatar reads it at 1080x1920. Use when you want an avatar Reel / Short / TikTok from a YouTube link. For 10-14 minute landscape versions use youtube-to-heygen-longform."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube to Avatar Short"
  beta: "true"
---

# YouTube to Avatar Short

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/youtube-to-heygen-video` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- A **HeyGen** account with your own avatar and voice. The script runs on your HeyGen API key and bills HeyGen's
  **API credit pool** (separate from plan credits, often empty). Check it before you run.
- A **Gemini** API key (Google AI Studio). Gemini reads the YouTube link directly, nothing is downloaded.

```bash
export GEMINI_API_KEY=...
export HEYGEN_API_KEY=...
export HEYGEN_AVATAR_ID=...   # your avatar id
export HEYGEN_VOICE_ID=...    # your voice id
export GEMINI_MODEL=gemini-2.0-flash   # optional
```

The script also reads a `.env` in the current folder or the skill folder.

## What it does

1. Sends the YouTube URL to Gemini for a direct analysis of the video.
2. Gemini writes a ~180-word script (about 60 seconds of speech) on the same subject in a direct, Hormozi-style voice.
3. Gemini writes a social caption from the script: keyword rich for search, relevant hashtags, ending with the
   same comment CTA as the video.
4. HeyGen renders 1080x1920 vertical: your avatar, style `normal`, voice emotion `Excited`, black background.
5. Polls every 10 seconds (10-minute timeout; renders take 2-5 minutes), then saves to `--out`.

## Run

```bash
python3 skills/youtube-to-heygen-video/scripts/youtube_to_heygen_video.py "https://www.youtube.com/watch?v=VIDEO_ID" --out work/<project>

# Written for your niche
python3 skills/youtube-to-heygen-video/scripts/youtube_to_heygen_video.py "URL" --niche "real estate investing" --out work/<project>

# Start the render and don't wait
python3 skills/youtube-to-heygen-video/scripts/youtube_to_heygen_video.py "URL" --no-wait --out work/<project>
```

Outputs in `work/<project>/`: `script.txt`, `caption.txt`, `result.json` and `renders/avatar.mp4`.

## Script rules (built into the prompt)

- **Hook (first 3-5 s):** a bold or contrarian statement, a pattern interrupt.
- **Opening (first 15 s):** what they'll get, the pain point, quick credibility.
- **Body (60-70%):** ONE core concept, 2-3 supporting points at most, short punchy sentences, specific numbers.
- **Close (last 15-20 s):** restate the transformation, create urgency, end on a **comment CTA** tied to the topic
  ("COMMENT GEMINI and I'll send you the guide"). The caption ends with the same CTA, so a comment-to-DM
  automation on that keyword works.
- Only the spoken words: no section labels, no timings, no markdown.
- ~180 words. Never over 4000 characters, or HeyGen truncates the speech.
- **Strip every `\n`**: newlines cause unnatural pauses in the avatar's speech.

Read `script.txt` before posting: check every fact and number is true coming from you.

## Finish and post (only when you say so)

The raw avatar video is a talking head on black. To finish it, run an edit skill on `renders/avatar.mp4` (captions,
b-roll), and make a cover with `vertical-video-thumbnail`. To post: upload with Creator OS (`POST
https://mcp.creatoros.ca/v1/media` with your `CREATOROS_API_KEY`, or MCP `create_upload_link` / `upload_media_from_url`) and
publish with MCP `create_post` / `POST /v1/posts` as a `short_video`, using `caption.txt`. To send the promised
resource to commenters, set up a comment-to-DM automation on the CTA keyword (MCP `create_automation`).

## Troubleshooting

- `GEMINI_API_KEY not found`: export it or put it in `.env`.
- `HEYGEN_API_KEY` / `HEYGEN_AVATAR_ID` / `HEYGEN_VOICE_ID not found`: set all three.
- `google-genai not installed`: `pip install google-genai`.
- `HeyGen API error` / `Video generation failed`: usually an empty API credit pool.
- Speech cut off: the script went over 4000 characters. Keep it near 180 words.
