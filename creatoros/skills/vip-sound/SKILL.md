---
name: vip-sound
description: "Keeps a local library of trending sounds: drop a TikTok, Reels or Shorts link and it downloads the audio, marks it as a VIP sound for the next few days so it rides the top of your sound queue, and tells every edit which sound to use next. Use when you share a video link and want its sound used or prioritized ('use this sound', 'VIP this', or a bare TikTok / Reel link in a sounds context), or when an edit needs its next music bed."
metadata:
  version: "1"
  group: "Editing"
  title: "Trending Sound Picker"
  beta: "true"
---

# Trending Sound Picker

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/vip-sound` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need:** `yt-dlp` and `ffmpeg` on PATH. Optional: `CREATOROS_API_KEY` (your `cos_live_` key) to also keep
each sound in your Creator OS media library.

You find trending sounds on TikTok / Reels throughout the day. Their algorithmic boost lasts only a few days, so they
must jump the queue NOW. This skill is the queue.

## Critical

- Every sound goes through `skills/vip-sound/scripts/vip_sound.py`. The library lives in `work/sounds/`
  (`SOUNDS_DIR` overrides it): the mp3s plus `library.json`.
- TikTok `/music/...` pages are NOT videos: ask for a link to a video that uses the sound.
- Sounds are for your edits' music bed. Use sounds you have the right to use on the platform you post to; the
  safest pattern is a very low bed in the edit plus selecting the same sound natively in the app when posting.

## Run

```bash
python3 skills/vip-sound/scripts/vip_sound.py add <video url> \
     [--days 4] [--title "..."] [--gender any|female|male] [--notes "..."] [--upload]
python3 skills/vip-sound/scripts/vip_sound.py next [--gender female] [--mark-used]
python3 skills/vip-sound/scripts/vip_sound.py list
python3 skills/vip-sound/scripts/vip_sound.py favorite <id> [--off]
python3 skills/vip-sound/scripts/vip_sound.py remove <id>
```

- `add` downloads the audio with yt-dlp (mp3), stores it as `favorite`, with `vip_until = now + days` (default 4),
  and prints the expiry in your local time. `--upload` also sends the mp3 to Creator OS (`POST /v1/media`) and keeps
  the returned media id on the row.
- **Queue semantics** (`next`): active VIPs first (least recently used among them; a VIP MAY repeat across posts while
  its window lasts), then favorites never used yet (newest first), then everything else (least recently used).
  Expiry is automatic: no cleanup needed.
- `next --mark-used` is what an edit calls when it actually uses the sound: it bumps `used_count` and `last_used`.
- Hand the chosen file to the `sound-design` skill as the bed (`--bed work/sounds/<id>.mp3`, default -24 dB, ducked
  under the voice).

## Examples

Example 1: bare link
You say: "https://www.tiktok.com/@someone/video/123 VIP this"
1. `python3 skills/vip-sound/scripts/vip_sound.py add https://www.tiktok.com/@someone/video/123`
2. Report the expiry it prints.
Result: the sound tops the queue for 4 days; the next edit's bed is it.

Example 2: longer window, tagged
You say: "Use this sound for my second persona's posts all week" plus a Reel link
1. `vip_sound.py add <url> --days 7 --gender female --title "..."`
Result: VIP for 7 days; `next --gender female` returns it.

Example 3: an edit needs a bed
1. `vip_sound.py next --mark-used` → take `file` from the JSON.
2. `sound_design.py --video renders/final.mp4 --auto-cuts --bed <file> --mux renders/final_sound.mp4`.

## Troubleshooting

Symptom: yt-dlp fails on an Instagram Reel
Cause: Instagram Reels often require a login for yt-dlp.
Solution: use the TikTok version of the sound, or run `yt-dlp -U` and retry.

Symptom: link is a TikTok `/music/...` page
Solution: ask for a video link that uses the sound.

Symptom: not sure which sound the next edit will use
Solution: `vip_sound.py list` shows the queue in order (VIP / fav tags).
