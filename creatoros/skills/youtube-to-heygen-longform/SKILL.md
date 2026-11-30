---
name: youtube-to-heygen-longform
description: "Turn a YouTube video into a NEW 10-14 minute landscape avatar video of you: Gemini watches the video and writes a punchy long-form script (up to 2000 words), then your HeyGen avatar reads it at 1920x1080. Use when you want a long-form avatar video from a YouTube link. For a 60-second vertical version use youtube-to-heygen-video."
metadata:
  version: "1"
  group: "Editing"
  title: "YouTube to Avatar Long-form"
  beta: "true"
---

# YouTube to Avatar Long-form

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/youtube-to-heygen-longform` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- A **HeyGen** account with your own avatar (a clone of you, or any avatar you're allowed to use) and a voice.
  The script runs on your HeyGen API key and bills HeyGen's **API credit pool**, which is separate from plan
  credits and often empty. Check the balance before a run: a long video is many minutes of avatar time.
- A **Gemini** API key (Google AI Studio). Gemini reads the YouTube link directly, nothing is downloaded.

```bash
export GEMINI_API_KEY=...
export HEYGEN_API_KEY=...
export HEYGEN_AVATAR_ID=...   # your avatar id (HeyGen > Avatars)
export HEYGEN_VOICE_ID=...    # your voice id (your voice clone, or any HeyGen voice)
export GEMINI_MODEL=gemini-2.0-flash   # optional
```

The script also reads a `.env` in the current folder or the skill folder.

## What it does

1. Sends the YouTube URL to Gemini, which analyzes the whole video.
2. Gemini writes a full script on the same subject in a direct, Hormozi-style teaching voice (aims for 2000 words).
3. A second Gemini pass condenses it to `--max-words` (default 2000, about 13-14 minutes at ~150 words a minute).
4. HeyGen renders a 1920x1080 landscape video: your avatar, style `normal`, voice emotion `Excited`, black
   background (`#000000`). Scripts over HeyGen's 5000-character limit per input are split at sentence ends
   (4800-character segments) into several `video_inputs`, which HeyGen joins into one video.
5. The script polls HeyGen every 30 seconds (30-minute timeout), then saves everything to `--out`.

## Run

```bash
# Default: 2000 words max, waits for the render
python3 skills/youtube-to-heygen-longform/scripts/youtube_to_heygen_longform.py "https://www.youtube.com/watch?v=VIDEO_ID" --out work/<project>

# Shorter video, written for your niche
python3 skills/youtube-to-heygen-longform/scripts/youtube_to_heygen_longform.py "URL" --max-words 1500 --niche "home fitness for busy parents" --out work/<project>

# Start the render and don't wait (prints the HeyGen video id)
python3 skills/youtube-to-heygen-longform/scripts/youtube_to_heygen_longform.py "URL" --no-wait --out work/<project>
```

Outputs in `work/<project>/`: `script.txt`, `result.json` (script, word count, HeyGen video id, video URL) and
`renders/avatar.mp4` once the render is done. With `--no-wait`, find the finished video in HeyGen later
(or `GET https://api.heygen.com/v1/video_status.get?video_id=...` with your key).

## Script rules (built into the prompt)

- **Hook:** pattern interrupt (a bold or contrarian claim), what the tool / idea is, and what the viewer will
  learn. Value declaration, then the pain point that makes it urgent.
- **Body (60-70%):** ONE core concept explained thoroughly, 2-3 supporting points at most, each as explanation,
  then example, then application. Metaphors from business, physics or everyday life.
- **Close:** restate the transformation in new words, the cost of doing nothing, then a **comment CTA** tied to
  the topic ("COMMENT GEMINI and I'll send you the guide").
- Tone: confident without arrogance, teaching with urgency, no fluff, short punchy sentences, specific numbers.
- Output is only the words the avatar says: no `[HOOK]` labels, no timings, no markdown.
- **Strip every `\n`**: newlines make the avatar pause unnaturally. The script already replaces them with spaces;
  keep that if you edit the text by hand.
- ~150 words = 1 minute of speech. Use `--max-words` to control length.

Read `script.txt` before you post: the rewrite keeps the original video's facts, so check claims, numbers and
anything that would not be true coming from you.

## Short vs long

| | Short (youtube-to-heygen-video) | Long (this skill) |
|---|---|---|
| Words | ~180 | up to 2000 |
| Length | ~60 s | ~13-14 min |
| Size | 1080x1920 | 1920x1080 |
| Caption | yes | no |
| Render time | 2-5 min | 15-30 min |
| Polling | 10 s, 10 min timeout | 30 s, 30 min timeout |

## Posting (only when you say so)

Upload `renders/avatar.mp4` with Creator OS (`POST https://api.creatoros.ca/v1/media` with your
`CREATOROS_API_KEY`, or MCP `create_upload_link` / `upload_media_from_url`) and publish with MCP `create_post` or
`POST /v1/posts` as a `long_video` (YouTube). Add a cover with the `youtube-thumbnail` skill.

## Troubleshooting

- `GEMINI_API_KEY not found`: export it or put it in `.env`.
- `HEYGEN_API_KEY` / `HEYGEN_AVATAR_ID` / `HEYGEN_VOICE_ID not found`: set all three.
- `google-genai not installed`: `pip install google-genai`.
- `HeyGen API error` / `Video generation failed`: usually an empty API credit pool. Check the balance in HeyGen.
- Times out after 30 minutes: long renders can take that long. Rerun with `--no-wait` and fetch it later.
- Gemini refuses or can't read the link: the video must be public on YouTube.
