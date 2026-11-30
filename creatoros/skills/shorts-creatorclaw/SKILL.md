---
name: shorts-creatorclaw
description: "Folder-to-socials blaster: drop finished short videos into a watch folder and this uploads each one to Creator OS, writes per-platform captions with Gemini (comment-keyword CTA first line, YouTube title) and posts or schedules it to every connected social, once per file. Use when you want to publish a folder of finished shorts, blast shorts to all platforms, or run a watch-folder posting job."
metadata:
  version: "1"
  group: "Editing"
  title: "Auto Shorts (CreatorClaw)"
  beta: "true"
---

# Auto Shorts (CreatorClaw)

Watches a folder you choose for finished short videos. For each new file it writes captions with Gemini,
uploads the video to Creator OS, and posts it to your connected socials (Instagram, TikTok, YouTube Shorts,
Facebook, X, LinkedIn) through the Creator OS API. Each file is marked `{filename}.published` once sent, so it
only goes out once.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/shorts-creatorclaw` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

```bash
export CREATOROS_API_KEY=cos_live_...      # Creator OS API key (Settings, or the MCP)
export GEMINI_API_KEY=...                  # Google AI Studio key, writes the captions
export SHORTS_WATCH_FOLDER=work/shorts-inbox   # optional default for --folder
export CREATOR_CONTEXT=work/creator.json   # optional: who you are, so captions sound like you
```

`CREATOR_CONTEXT` can be JSON (`{"brand_name", "about", "audience", "url", "voice", "primary_cta"}`) or a
plain markdown file about you and your offer. The posts go to the accounts connected in the workspace your
API key belongs to.

## Critical

- **This publishes for real** to every chosen platform. Always run `--dry-run` first, show the captions, and
  confirm the target platforms with the creator before the real run.
- Videos should already be finished 9:16 shorts; nothing is edited here. Instagram Reels get Creator OS's
  default cover; set a cover in the Creator OS composer if you want a branded one.
- Don't run it on top of other scheduled posts at the same minute (stagger with `--schedule`).

## Run

```bash
# preview captions, nothing uploaded or posted
node skills/shorts-creatorclaw/scripts/shorts-creatorclaw.js --folder work/shorts-inbox --dry-run

# post now to three platforms
node skills/shorts-creatorclaw/scripts/shorts-creatorclaw.js --folder work/shorts-inbox --platforms instagram,tiktok,youtube

# schedule instead of posting now
node skills/shorts-creatorclaw/scripts/shorts-creatorclaw.js --folder work/shorts-inbox \
    --schedule 2026-12-01T18:00:00 --timezone America/New_York
```

**Flags:** `--folder <dir>`, `--platforms <csv>` (default: every connected one of instagram, tiktok, youtube,
facebook, twitter, linkedin), `--schedule <ISO time>` + `--timezone <IANA>`, `--dry-run`.

Video files: mp4 / mov / webm / avi / mkv. **The filename is the topic**: name each file after what the video
says ("3 hooks that doubled my views.mp4"), because that's all Gemini sees.

## What happens per file

1. **Captions** (Gemini, `GEMINI_MODEL` default `gemini-2.0-flash`, temperature 0.9). Rules baked into the prompt:
   - First sentence of every caption except X: `COMMENT '<KEYWORD>' and I'll send you <specific thing>`, one
     punchy keyword tied to the topic; the creator's primary CTA follows it if set.
   - Instagram: CTA, pattern-interrupt hook, 3-5 sentences of real value, "Link in bio", hashtags (max 2200).
   - TikTok: CTA, one punchy line, trending hashtags, under 300 characters.
   - YouTube Shorts: a curiosity title (max 100) and a description that opens with the CTA.
   - Facebook: CTA then a conversational 3-4 sentences, 2-3 hashtags. X: one hot take, max 280, no CTA.
     LinkedIn: CTA then a bold contrarian take ending in a question.
   - No em dashes (any that slip through are replaced).
2. **Upload**: `POST /v1/media?filename=<file>` with the raw file as the body, which returns a media URL.
3. **Post**: one `POST /v1/posts` per platform (`post_type: short_video`, that platform's caption, YouTube gets
   the title), so Creator OS applies each network's own rules (TikTok consent, Shorts, Reels).
4. **Wait**: posting now polls `GET /v1/posts/<id>` every 15 s for up to 10 minutes and prints each platform's
   result (published / failed with the reason).
5. **Mark**: writes `{filename}.published` with the media URL, the post ids per platform and the captions.

## Cron use

Folder-watcher pattern: schedule it every 15 to 30 minutes so dropped clips go out promptly. It's idempotent
through the `.published` marker, so re-runs are safe. Delete a marker only to deliberately re-send that file.

## Examples

Example 1: blast the folder
User says: "Post everything in my shorts folder"
Actions:
1. `node skills/shorts-creatorclaw/scripts/shorts-creatorclaw.js --folder work/shorts-inbox --dry-run` and show
   the captions.
2. After the creator confirms, rerun without `--dry-run` (optionally `--platforms instagram,tiktok,youtube`).
Result: each new video posted once and marked `{filename}.published`.

## Troubleshooting

Error: `CREATOROS_API_KEY not set`
Solution: export your Creator OS API key (`cos_live_...`).

Error: `GEMINI_API_KEY not set`
Solution: export a Google AI Studio key.

Message: `! <platform> skipped: no connected account in this workspace`
Solution: connect that network in Creator OS (Connect page), or drop it from `--platforms`.

Symptom: nothing happens
Cause: no new files in the folder, or every file already has a `.published` marker.
Solution: drop mp4 / mov / webm / avi / mkv files in; delete a marker only to re-send on purpose.

Symptom: a post shows `failed` for one platform
Cause: that network refused the video (length, size or format) or the account needs reconnecting.
Solution: read the printed reason; check the account on the Creator OS Connect page and repost that one
platform with `create_post`.
