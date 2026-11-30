---
name: short-form-video-clone-edit
description: "Remake a finished 9:16 Reel, Short or TikTok with your HeyGen avatar as the speaker: the original animation, captions and b-roll stay, the talking head is replaced by your clone and the edit is retimed to your voice, then fitted to the original length. Covers the 55/45 split (graphics on top, talking-head band at the bottom) and full-frame 9:16 talking heads. Use when you want your clone version of a reel. Not for horizontal YouTube videos or for editing your own footage."
metadata:
  version: "1"
  group: "Editing"
  title: "Your Clone Remakes a Reel"
  beta: "true"
---

# Your Clone Remakes a Reel

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/short-form-video-clone-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- **Your HeyGen avatar and voice.** For the 55/45 split you need a **horizontal (16:9) look** of your avatar; for
  full-frame you need a **vertical (9:16) look**. Have the avatar / look id and the voice id ready.
- **HeyGen MCP connector** in your agent (tools `create_video_from_avatar`, `get_video`). It renders on your HeyGen
  plan credits. If you use the HeyGen REST API with `HEYGEN_API_KEY` instead, it bills HeyGen's separate API
  credit pool. Either way: **one take per job**, and never re-render if `avatar/avatar_full.mp4` already exists.
- `ffmpeg`, `ffprobe`, `yt-dlp` (to download the source), `whisper` (`pip install openai-whisper`).
- Only remake videos you have the right to reuse (your own, a client's, or with permission).

Do not stop until `work/<project>/renders/final_clone.mp4` exists. `WORKDIR` below is that project folder.

## Hard rules

- **Never atempo / setpts the HeyGen take** to match the source. Stretching the voice per window makes it pop
  (static). Keep `avatar/avatar_full.mp4` at 1x for picture and audio. The edit is retimed to the voice, not the
  other way round.
- **Browser-safe encode:** `-pix_fmt yuv420p -color_range tv -movflags +faststart`. `yuvj420p` won't play in web
  players.
- Download signed HeyGen URLs with **Python urllib**, not curl in zsh (zsh expands `~` inside CloudFront signatures
  and the download 403s).
- No em or en dashes in on-screen text.
- **Don't publish** until the creator says so. Stop at the local master.
- **Footage ships as shot.** No grain, noise, denoise, sharpen, re-grade or vignette on the talking head. Grain and
  light effects are a finish for generated graphics only. If you add any finish, keep it out of the head band and
  check: high-frequency noise on a flat patch inside the head region must match between the final and the avatar
  take at the same frame.

## Layouts

### 55/45 split (graphics on top, talking-head band at the bottom)

For a 1080x1920 source with a talking-head card at the bottom.

- Band: `1056x960` at `(12, 960)` on a `1080x1920` canvas.
- Use the avatar's **horizontal** look, `aspect_ratio` **16:9**, `1920x1080`. Do **not** use a vertical 9:16 look:
  it warps in the band.
- Crop lock: `HEAD_ZOOM=0.539` `HEAD_TOP=0.159`, which on a 1920x1080 take is `crop=640:582:640:172`, then
  `scale=1056:960`. Hair flush with the top of the band, so the platform's captions and buttons don't cover the
  face. Only retune if your look sits noticeably higher or lower (env `CLONE_HEAD_ZOOM`, `CLONE_HEAD_TOP`).
- If the source's talking-head card starts somewhere else, override the band with `CLONE_BAND_X`, `CLONE_BAND_Y`,
  `CLONE_BAND_W`, `CLONE_BAND_H` (e.g. a card starting at y=790).
- **Always overlay** the band for the full duration: `overlay=12:960:eof_action=repeat`. Never `enable=` from face
  detection ranges: every gap flashes the original speaker.

### Full-frame 9:16 talking head

- Vertical look, `aspect_ratio` 9:16.
- About a 4x crop (`270x480` from `1080x1920`, face-centered, slight upward offset), scaled to `1080x1920`.
- If you must cut between talking head and b-roll, scan every frame for the original face, pad ranges 2 frames,
  keep only face hits taller than 8% of the frame. Mux the avatar audio only. Then run the same global fit.

## Pipeline

```bash
WORKDIR=work/<project>
mkdir -p "$WORKDIR"/{source,avatar,audio,renders}
```

### 1. Source

Download or copy the finished vertical to `$WORKDIR/source/video.mp4` (`yt-dlp -o "$WORKDIR/source/video.mp4" URL`).

### 2. Transcribe the source (word timestamps)

```bash
whisper "$WORKDIR/source/video.mp4" --model base --language en --word_timestamps True --output_format json --output_dir "$WORKDIR/source"
mv "$WORKDIR/source/video.json" "$WORKDIR/source/source.json"
```

Rewrite the transcript for you **before** HeyGen: swap the original speaker's name, brand, personal stories and
claims for yours (or neutral wording). Keep the sentence structure and length close to the original so the edit
lines up.

### 3. HeyGen (one take)

MCP `create_video_from_avatar`:

- `avatar_id` = your look id (horizontal for 55/45, vertical for full-frame)
- `voice_id` = your voice
- `script` = your rewritten transcript
- 55/45: 16:9 / 1920x1080. Full-frame: 9:16 / 1080x1920.

Poll `get_video` until completed and save to `$WORKDIR/avatar/avatar_full.mp4` (Python urllib). Then transcribe it:

```bash
whisper "$WORKDIR/avatar/avatar_full.mp4" --model base --language en --word_timestamps True --output_format json --output_dir "$WORKDIR/audio"
# must end up as $WORKDIR/audio/avatar_full.json
```

### 4. Composite (your clone, retimed edit)

```bash
python3 skills/short-form-video-clone-edit/scripts/pipeline_composite_ffmpeg.py "$WORKDIR"
```

1. Aligns source and avatar words (`difflib.SequenceMatcher`, a knot on every aligned word start).
2. Warps **only the source video** so each source word lands on the clone's time
   (`setpts=(PTS-STARTPTS)*out/in`; STARTPTS must be reset or `-t` drops every frame).
3. Crops / scales the **unwarped** HeyGen take into the band.
4. Muxes the **native** HeyGen audio (no atempo).
5. Always-on overlay with rounded top corners; pads avatar and source so the band is never empty.

The master is now the clone's duration (often longer than the source).

### 5. Global fit to the original duration

```bash
python3 skills/short-form-video-clone-edit/scripts/pipeline_fit_original_duration.py "$WORKDIR"
```

If the composite is longer than `source/video.mp4`, the whole mux (animation, captions, talking head and voice) is
sped up with **one** `atempo` / `setpts`, so the length equals the original. Everything moves together, so word
sync holds, and the hold frames that appear when the clone speaks slower than the edit get shorter. Don't skip
this step. The native-pace master is kept as `renders/final_clone.pre-fit.mp4`; revert with:

```bash
cp "$WORKDIR/renders/final_clone.pre-fit.mp4" "$WORKDIR/renders/final_clone.mp4"
```

### 6. Deliver

Print `DONE $WORKDIR/renders/final_clone.mp4` and stop. To post (only when the creator says so): upload with Creator
OS (`POST https://api.creatoros.ca/v1/media` with `CREATOROS_API_KEY`, or MCP `create_upload_link` /
`upload_media_from_url`) and publish with MCP `create_post` / `POST /v1/posts` as a `short_video`. A cover:
`vertical-video-thumbnail`.

## Do not

- Gate the 55/45 overlay on face ranges.
- Stretch a 9:16 look into the 1056x960 band.
- Per-window atempo on the HeyGen audio.
- Mux with `-shortest` unless both streams are already the target length.

## Troubleshooting

- `missing .../avatar/avatar_full.mp4`: the HeyGen take isn't downloaded yet. Finish step 3 first.
- 403 downloading the HeyGen URL: use Python urllib.
- Static pops in the voice: something stretched the take per window. Keep it at 1x; only the global fit may speed
  the whole mux.
- Original speaker flashes through the band: the overlay was gated with `enable=`. Use
  `overlay=12:960:eof_action=repeat`.
- Face warped in the band: a vertical look was used. Use the horizontal look at 16:9 with
  `crop=640:582:640:172,scale=1056:960`.
- Warped source drops every frame: `setpts` without resetting STARTPTS.
- Won't play in a browser: re-encode `-pix_fmt yuv420p -color_range tv -movflags +faststart`.
- Fit went wrong: restore `final_clone.pre-fit.mp4` and rerun the fit script.
