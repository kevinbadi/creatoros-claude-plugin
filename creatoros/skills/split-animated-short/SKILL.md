---
name: split-animated-short
description: "Turns a video script or a source video URL (Instagram reel, YouTube, TikTok) into a 55/45 split vertical short narrated by your HeyGen avatar: custom animations fill the top 55%, the avatar talks in a rounded band across the bottom 45%, with kinetic captions synced to its voice. Zero source pixels, only the words. Use when you have a script or a short-form link and want the split animated version voiced by your avatar or AI persona. Not for footage you recorded yourself (split-animated-talking-head)."
metadata:
  version: "1"
  group: "Editing"
  title: "Split Screen Reel (avatar voice)"
  beta: "true"
---

# Split Screen Reel (avatar voice)

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/split-animated-short` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

**What you need (your own accounts):**
- A **HeyGen** account and API key: `export HEYGEN_API_KEY=...`. Cost is about 1 HeyGen credit per second of
  narration; everything else runs locally.
- Your avatar's ids from HeyGen: for a talking photo, its **vertical look** `talking_photo_id` and a `voice_id`; for
  a full avatar, its `avatar_id` and `voice_id`. Write them down once per persona (a small `personas.json` in your
  work folder is handy).
- A free Giphy developer key for reaction GIFs: `export GIPHY_API_KEY=...` (developers.giphy.com).
- The script, or a link to a short you want to recreate in your own words.

In the commands below `S=skills/split-animated-short`, `T=skills/split-animated-talking-head` (shared marks and
rules) and the project folder is `work/<slug>-animated/`.

## Critical

- **55/45 is locked** with the tight head crop. Zero source pixels: only the source's words are used.
- **Identity guard before HeyGen:** the avatar speaks first-person as itself. Persona-swap any creator names in a
  recreated script (the source creator, other creators it mentions) and refuse to submit if a name you blocklisted
  still matches (keep a regex of names that must never be spoken, e.g. `/\b(source creator|other names)\b/i`).
- **Voice energy lock:** `"speed": 1.10` + `"emotion": "Excited"` (about 3.25 words/sec; 1.15 is slightly too
  fast).
- **Density lock:** 6 to 10 elements on screen at once, scene content matches the narration.
- **Claude family lock:** Claude / Claude Code / Opus / Sonnet / Haiku / Fable / Anthropic always get the invader +
  sphinx via `place_claude(...)`, never a favicon.
- **Pacing:** nothing on screen over 2.5s; white flash on the animation region only, the avatar band stays stable.
- On-screen profanity censored (`sh*t`), spoken audio uncensored. No em/en dashes on screen.
- The shared layers (figures, Giphy GIFs, hyper-edit) and the `split-animated-talking-head` locks on punch rarity
  and no synced pulses apply here too. **No HTML overlay layer.**
- **The avatar footage ships as shot:** no grain, noise, sharpen, re-grade or vignette on the band. Grain, if ever
  used, is slot-only: `PF.grain(frame, t, region=(0, LAYER_Y, W, LAYER_Y + AH))`, never a bare `PF.grain(frame, t)`.
- Post only when you say so.

Every frame is generated: the animations are authored per script, the avatar narrates, nothing is copied from a
source video except its words.

## Pipeline

1. **Get the script.**
   - Script given: use it directly.
   - URL given: YouTube / TikTok with yt-dlp; Instagram often refuses anonymous downloads, so ask for a downloaded
     file or another copy of the same video. Transcribe with the pack's transcriber
     (`python3 lib/words.py audio.wav --output_dir work/<slug>-animated/source`). If the post has a caption, it is
     GROUND TRUTH for fixing mishears.

2. **Correct and guard the script.** Fix product names (Whisper writes "Claude" as "Clod", "submit" as "admit").
   Persona-swap identities and strip other creators' names, then run the identity guard regex. Write it punchy and
   WITH PERSONALITY: named frameworks and attitude, not plain advice ("the throw it at the wall framework", "stalk
   your analytics like it's your ex's new partner", "never let the algorithm catch you lacking"). On-screen text
   censors profanity via a caption CENSOR map; spoken audio stays uncensored. For original-concept videos, pick tips
   that lead naturally to your offer so the CTA is the payoff.

3. **HeyGen narration:** ONE job, the avatar's VERTICAL look, 1080x1920:

```bash
curl -s -X POST https://api.heygen.com/v2/video/generate \
  -H "X-Api-Key: $HEYGEN_API_KEY" -H "Content-Type: application/json" -d '{
  "video_inputs": [{
    "character": {"type": "talking_photo", "talking_photo_id": "<your vertical talking_photo_id>"},
    "voice": {"type": "text", "input_text": "<the guarded script>", "voice_id": "<your voice_id>",
              "speed": 1.10, "emotion": "Excited"}
  }],
  "dimension": {"width": 1080, "height": 1920}
}'
# -> {"data": {"video_id": "..."}}; poll until status is completed, then download video_url:
curl -s "https://api.heygen.com/v1/video_status.get?video_id=<id>" -H "X-Api-Key: $HEYGEN_API_KEY"
```

   For a full avatar use `"character": {"type": "avatar", "avatar_id": "<your avatar_id>", "avatar_style":
   "normal"}`. Save the result as `work/<slug>-animated/source/heygen.mp4`. The video doubles as the band footage and
   its audio is the master timeline. Transcribe the narration to `audio/words.json` (all sync flows from the
   avatar's timing, no speed matching):

```bash
cd work/<slug>-animated
ffmpeg -y -i source/heygen.mp4 -vn -ac 1 -ar 16000 audio/narration.wav
ffmpeg -y -i source/heygen.mp4 -vn -c:a copy audio/narration.m4a 2>/dev/null || ffmpeg -y -i source/heygen.mp4 -vn -c:a aac audio/narration.m4a
python3 ../../lib/words.py audio/narration.wav --output_dir audio --initial_prompt "names in the script"
```

   (Convert the transcriber's JSON to the renderer's `[[word, start, end], ...]` shape if your template expects it;
   `skills/split-animated-short/scripts/prep_talking_head.py` writes that shape directly when you run it on the
   HeyGen file with `--whisper`.)

4. **Author the animation** (the creative step, fresh per script): split the narration into sections at spoken
   anchors ("first...", "next...", CTA), then pack **6 to 10 elements on screen at once**. Prefer motion graphics
   over lonely text pills: terminals, product logos, skill grids, screenshots, orbiting marks, HUDs. Claude family:
   copy `$T/templates/claude_marks.py` and `$T/assets/claude-invader.png` + `claude-sphinx.png`; whenever the
   narration says Claude, Claude Code, Opus, Sonnet, Haiku, Fable or Anthropic, call `place_claude(...)` (dancing
   invader + spinning sphinx; eyes `look_at=(x,y)`, arms `grab="right"` / `grab_at` / `grab_t` to pick things up).
   Keep asset edges inside x=36..1044. Asset library: `$S/templates/animation_assets_and_beats.py`. Scene content
   must MATCH what is narrated at that moment.

   Shared layers (scripts in `$S/scripts/`, rules in `split-animated-talking-head` steps 5b to 7b):
   - notable-figure portraits per niche: `fetch_figure.py` + `figure_row` / `figure_spotlight`
   - reaction GIFs: `fetch_giphy.py --query "..." --list`, then `--slug <slug> --pick N` + `gif_card`
   - spoken numbers: `number_beats.py` + the counter cards
   - hyper-edit (`hyper_edits.py`): rare punch-ins on the slot only, hyperframe inserts, whip cuts, shake, springs,
     freeze hit

5. **Pacing rules** (viewers have no attention span): nothing on screen >2.5s; 0.3s directional entrances with ±8°
   tilt + overshoot pop; exits fly up before the next beat; per-section Ken Burns; white flash cut at section starts
   (ANIMATION REGION ONLY, the avatar stays stable); ghost words parallax-drift; something always moving (spinning
   arrows, ticking checks, an arrow that points DOWN at the avatar on the comment CTA). The CTA lands with one slam
   + one highlight sweep, then holds still (no pulsing).

6. **Compose 55/45** (`$S/templates/split_55_45_compositor.py`, adapted in the project):
   - The animation layer renders TRANSPARENT in the 720x853 design space, then uniform-scales 0.823x into the top
     702px (no distortion, 64px side pads on top of the 60px in-layer safe zones; keep content ≥90px from the layer
     top for platform UI). Final canvas is 1080x1920 (scale the 720-space numbers by 1.5 at output); never deliver
     720x1280.
   - Avatar band: 704x578 at y=702 (in 720 space), rounded TOP corners r=40, 8px side margins (the background shows
     through). CROP RULE: start a SLIVER above the top of the head (around y≈420 in a 1080x1920 HeyGen render; find
     it on your look) with no headroom, so movement plays against the band edge. Pre-transcode the band to 30fps
     (HeyGen outputs 25fps; cv2 must read 1:1 with render frames). If your HeyGen render is LETTERBOXED (light bars
     above / below the content), crop inside the content, e.g. `crop=731:600:90:665,scale=704:578,fps=30` for a
     render whose picture spans y≈648..1296.
   - Kinetic captions at y≈636 in the gap: one word, bold ~44px, pop on word onset, KEYWORDS (product words,
     numbers, hook words) in the accent and ~18% bigger; dark ink on light scenes, white on dark; caption windows
     DISJOINT BY CONSTRUCTION (word times overlap).

7. **Encode:** frames + the narration audio (`audio/narration.m4a`, never the 16 kHz wav), crf 19, to
   `work/<slug>-animated/renders/final.mp4`. ffprobe must print 1080x1920. Review a tiled overview + 2 to 3 full-res
   frames for collisions.

8. **Post (only when you say so):** upload with the Creator OS MCP `upload_media_from_url` (or `create_upload_link`, or
   `POST https://mcp.creatoros.ca/v1/media`), then publish or schedule with MCP `create_post` / `POST /v1/posts`
   (post type `short_video`). Optional: the `sound-design` skill for SFX and a ducked bed first.

## Learnings baked in

- Animation density: 6 to 10 live elements on every video. Left / right edges stay inside x=24..696 in 720 design
  space (left stacks clip).
- Whisper mishears product names: always cross-check the source caption.
- HeyGen speaks ~25-30% slower than typical creators; irrelevant here (its audio IS the timeline) but relevant if you
  ever match a source's pacing.
- Cache card renders by state (a `CACHE` dict): ~1,900 frames in ~5 min.
- Ratio history: 2/3-1/3 → 3/5-2/5 → **55/45 locked** with the tight head crop.

## Examples

**Example 1: script to avatar short**
You say: "Make a split animated short with my avatar from this script: ..."
1. Fix product names, persona-swap, run the identity guard.
2. Submit one HeyGen job with your vertical talking_photo_id and voice (speed 1.10, Excited); transcribe to
   `words.json`.
3. Author the animation in `work/<slug>-animated/` from `templates/`, compose, encode crf 19.
4. Review a tiled overview + 2 to 3 full-res frames.
Result: a 1080x1920 55/45 short in `renders/final.mp4`, unposted until you say go.

**Example 2: reel URL to avatar short**
You say: "Recreate this reel as a split animated short with my second persona."
1. Get the video (yt-dlp, or the file you download) and transcribe it.
2. Correct the transcript against the post's caption, persona-swap, guard.
3. Continue as Example 1 with that persona's ids.

**Example 3: your own footage**
You say: "Here's my webcam clip, make the split animated version." Load `split-animated-talking-head` (no HeyGen).

## Troubleshooting

**Symptom:** yt-dlp fails on an Instagram URL
Solution: Instagram usually needs a login; download the reel yourself or use the creator's TikTok / YouTube copy.

**Symptom:** wrong product names in captions ("Clod" for Claude, "admit" for "submit")
Solution: cross-check against the source caption before HeyGen, and fix `words.json` after.

**Symptom:** band out of sync or stuttering
Cause: HeyGen outputs 25fps. Solution: pre-transcode the band to 30fps.

**Symptom:** light bars above / below the avatar in the band
Cause: the HeyGen render is letterboxed. Solution: crop inside the content (see step 6).

**Symptom:** left-column pieces sliced off
Solution: keep edges inside x=36..1044 (x=24..696 in 720 design space).

**Error:** `GIPHY_API_KEY not set`
Solution: `export GIPHY_API_KEY=<your key>`.

**Error:** HeyGen 401 / quota
Solution: check `HEYGEN_API_KEY` and your HeyGen credit balance; the job costs ~1 credit per narrated second.
