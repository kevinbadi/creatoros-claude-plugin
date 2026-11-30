---
name: longform-video-clone-edit
description: "Remake a long (10-60 min) horizontal YouTube video with your HeyGen avatar clone in place of the on-camera speaker: download, transcribe, chunk the script for HeyGen, classify every second as fullscreen talking head, webcam-bubble PIP or no face, detect the exact bubble bounds, then composite the lip-synced avatar over every face beat. Use when you want a longform clone of a YouTube video, to replace the face in a screen-recorded tutorial with your avatar, or to remake one of your own videos with your clone. For a persona swap with a locked single-pass render use the avatar remake presets; not for 9:16 reels."
metadata:
  version: "1"
  group: "Editing"
  title: "Your Clone Remakes a YouTube Video"
  beta: "true"
---

# Your Clone Remakes a YouTube Video

Remake a longform YouTube video (10-60 min) by replacing the on-camera speaker with your HeyGen avatar.
Handles mixed content: fullscreen talking head, screen recordings with a PIP webcam bubble, and no-face
segments (slides, b-roll), which pass through untouched.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/longform-video-clone-edit` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://api.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

This skill is a pipeline the agent runs step by step (the code is below, written into the project folder as it
goes); there is no single script to call.

## What you need

- **Your own HeyGen avatar** (a clone of you, or an avatar you're licensed to use) and its voice. Get the
  **look id** (the photo / video look, not the avatar group id) and the **voice id** from HeyGen.
- **HeyGen access**, one of:
  - the **HeyGen MCP connector** (recommended): renders spend your HeyGen plan credits;
  - or `HEYGEN_API_KEY`: renders bill HeyGen's separate **API wallet**, which is often empty even when the plan
    has credits. Check it before a long video.
- `ffmpeg`, `ffprobe`, `yt-dlp`, `python3` with `opencv-python-headless` and `requests`; Whisper only as a
  fallback for videos without captions.
- **Rights to the source.** Remake your own videos, or videos you have permission to remake. Your avatar
  reads the original script, so it must be yours to reuse.

## Critical

- **HeyGen credits are metered.** Chunk once, submit once, and never re-render a chunk that already
  downloaded. If HeyGen reports insufficient credit, stop and tell the creator.
- **Chunk at 3800 characters** (HeyGen's hard limit is 4000 per input).
- **Speed-match direction:** factor = avatar duration / source duration. Verify the output duration after.
- **Avatar audio only** in the final mux; render every video segment with `-an`.
- **Fullscreen = the raw avatar frame**, never cropped and rescaled (it warps).
- **No look pass touches the real footage** (see the last section).
- **Nothing publishes** until the creator says so. The job stops at `renders/final_clone.mp4`.

## Key parameters (per project)

- **HeyGen look id**: your avatar look (horizontal / 16:9 look for YouTube)
- **HeyGen voice id**: your voice
- **Working dir**: `work/<project>/` (one folder per video)

## Working directory structure

```
work/<project>/
├── source/
│   ├── video.mp4              # downloaded source video
│   ├── transcript.json        # transcript (YouTube captions, or Whisper)
│   ├── chunks.json            # text chunks for HeyGen (<= 3800 chars each)
│   ├── heygen_jobs.json       # HeyGen video ids per chunk
│   ├── classification.json    # segment classification (pip / fullscreen / noface)
│   └── bubble_bounds.json     # detected webcam bubble coordinates
├── avatar/
│   ├── chunk_0.mp4 ... chunk_N.mp4  # downloaded HeyGen outputs
│   ├── avatar_stitched.mp4    # concatenated avatar chunks
│   └── avatar_sped.mp4        # speed-matched to the source duration
├── segments/                   # cut video segments (no audio)
├── frames/                     # extracted frames for analysis
└── renders/                    # final composited outputs
```

## Pipeline overview

1. Download the source video
2. Transcribe (YouTube's own captions first; Whisper as a fallback)
3. Chunk the transcript and submit to HeyGen (<= 3800 chars per chunk)
4. Poll and download the HeyGen chunks
5. Stitch the chunks and speed-match to the source duration
6. Face detection: classify every second as fullscreen / PIP / noface
7. Detect the exact webcam bubble bounds from source pixels
8. Composite: overlay the avatar on each segment type
9. Mux the AVATAR audio onto the final video (not the source audio)
10. Compress previews for review

---

## Step 1: Download the source video

```bash
mkdir -p work/<project>/{source,avatar,segments,frames,renders}
cd work/<project>
yt-dlp -f "bv*[height<=1080]+ba/b[height<=1080]" -o "source/video.mp4" "YOUTUBE_URL"
ffprobe -v error -show_entries format=duration,stream=width,height,r_frame_rate -of json source/video.mp4
# keep the description too: every link the video mentions should carry over to your upload
yt-dlp --skip-download --print description "YOUTUBE_URL" > source/description.txt
```

## Step 2: Transcribe

Grab YouTube's own captions first: they're instant, already in seconds, and spell product names right.
The compositor retimes on the global duration ratio, so word timings are never needed.

```bash
yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs "en.*" --sub-format json3 -o source/subs "YOUTUBE_URL"
```

Join the json3 segments turning every `\n` into a SPACE (dropping it glues words together). Then scrub
caption artifacts before chunking, because the TTS reads them verbatim: `>>` speaker markers, duplicated audio
from clips played on screen, `[music]` / `[clears throat]` style bracket events, stutter duplicates ("puts the
puts the"), dropped words, and name mishears (auto-captions often mangle names; grep for your name's usual
mishears too).

No captions on the video? Fall back to Whisper `base` without word timestamps:

```bash
whisper source/video.mp4 --model base --output_format json
```

Output either way: `source/transcript.json` with a `text` field.

## Step 3: Chunk the transcript for HeyGen

HeyGen has a **4000 character limit** per input. Split at sentence boundaries, 3800 max:

```python
import json

transcript = json.load(open("source/transcript.json"))
full_text = transcript["text"]

chunks = []
current = ""
for sentence in full_text.replace(". ", ".\n").split("\n"):
    if len(current) + len(sentence) + 1 > 3800:
        chunks.append(current.strip())
        current = sentence
    else:
        current += " " + sentence
if current.strip():
    chunks.append(current.strip())

json.dump(chunks, open("source/chunks.json", "w"))
print(f"{len(chunks)} chunks, max {max(len(c) for c in chunks)} chars")
```

## Step 4: Submit HeyGen jobs

**With the HeyGen MCP** (plan credits): `create_video` per chunk with

- `type`: `"avatar"`
- `avatar_id`: your look id (photo / video look, not the group id)
- `voice_id`: your voice id
- `script`: one chunk (<= 3800 chars)
- `aspect_ratio`: `"16:9"`

The MCP field is `script` + `voice_id`; don't send the deprecated `"type": "id"` voice shape.

**With `HEYGEN_API_KEY`** instead: `POST https://api.heygen.com/v2/video/generate` with one `video_inputs` entry
(`character: {type: "avatar", avatar_id, avatar_style: "normal"}`, `voice: {type: "text", input_text: <chunk>,
voice_id}`) and `dimension: {width: 1920, height: 1080}`.

Save the returned video ids to `source/heygen_jobs.json` (resume-safe: skip chunks that already have an id).
Sleep ~2 s between submissions.

## Step 5: Poll + download chunks

Poll with MCP `get_video` (or `GET https://api.heygen.com/v1/video_status.get?video_id=...` with the key). When
the status is completed, download the signed `video_url` into `avatar/chunk_{i}.mp4`.

**Watchdog:** pollers can die silently, and a chunk takes 10-20 min. Always re-check every job before
stitching; never assume.

## Step 6: Stitch + speed-match

```bash
# concat list (run from avatar/: paths in the list are relative to the list file)
for i in $(seq 0 $((N-1))); do echo "file 'chunk_${i}.mp4'"; done > avatar/concat_list.txt
cd avatar && ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy avatar_stitched.mp4

SOURCE_DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 ../source/video.mp4)
AVATAR_DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 avatar_stitched.mp4)

# factor = avatar / source
#   avatar < source -> factor < 1 -> SLOWS the avatar down (stretches it)
#   avatar > source -> factor > 1 -> SPEEDS it up (compresses it)
FACTOR=$(python3 -c "print(f'{$AVATAR_DUR / $SOURCE_DUR:.6f}')")

ffmpeg -y -i avatar_stitched.mp4 \
    -filter_complex "[0:v]setpts=PTS/${FACTOR}[v];[0:a]atempo=${FACTOR}[a]" \
    -map "[v]" -map "[a]" -r 30 -c:v libx264 -preset fast -crf 18 -c:a aac -b:a 128k \
    avatar_sped.mp4
```

Get the direction right, then re-probe `avatar_sped.mp4`: it must match the source duration. `atempo` only
accepts 0.5-2.0; chain it for extreme values (`atempo=0.5,atempo=0.8`).

## Step 7: Face detection + segment classification

Classify every second as:
- **fullscreen**: the speaker's face is the main content (talking head)
- **pip**: screen recording with a webcam bubble holding the speaker's face
- **noface**: no face (b-roll, slides without a webcam)

```python
import cv2
import json

cap = cv2.VideoCapture("source/video.mp4")
fps = int(cap.get(cv2.CAP_PROP_FPS))
total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
cc = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')

classifications = []  # (frame_num, type, face_cx, face_cy, face_w)
for sec in range(0, total_frames // fps):
    frame_num = sec * fps
    cap.set(cv2.CAP_PROP_POS_FRAMES, frame_num)
    ret, frame = cap.read()
    if not ret:
        break
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = cc.detectMultiScale(gray, 1.1, 5, minSize=(50, 50))
    if len(faces) == 0:
        classifications.append((frame_num, "noface", 0, 0, 0))
        continue
    # PIP PRIORITY: a face in the bubble zone wins over a bigger face elsewhere (a slide thumbnail
    # with a face in it would otherwise poison the map)
    bubble = [f for f in faces if f[1] + f[3] // 2 > height * 0.6 and f[2] < width * 0.3]
    big = [f for f in faces if f[2] >= width * 0.16]
    if bubble:
        x, y, w, h = max(bubble, key=lambda f: f[2] * f[3])
        classifications.append((frame_num, "pip", x + w // 2, y + h // 2, w))
    elif big:
        x, y, w, h = max(big, key=lambda f: f[2] * f[3])
        classifications.append((frame_num, "fullscreen", x + w // 2, y + h // 2, w))
    else:
        classifications.append((frame_num, "noface", 0, 0, 0))
cap.release()
```

### Merge into ranges

```python
ranges = []
if classifications:
    curr_type = classifications[0][1]
    start_frame = classifications[0][0]
    face_positions = [(classifications[0][2], classifications[0][3])]
    for frame_num, seg_type, cx, cy, w in classifications[1:]:
        if seg_type != curr_type:
            avg_cx = int(sum(p[0] for p in face_positions) / len(face_positions))
            avg_cy = int(sum(p[1] for p in face_positions) / len(face_positions))
            ranges.append({"start": start_frame, "end": frame_num, "type": curr_type,
                           "face": [avg_cx, avg_cy] if curr_type != "noface" else None})
            curr_type, start_frame, face_positions = seg_type, frame_num, [(cx, cy)]
        else:
            face_positions.append((cx, cy))
    avg_cx = int(sum(p[0] for p in face_positions) / len(face_positions))
    avg_cy = int(sum(p[1] for p in face_positions) / len(face_positions))
    ranges.append({"start": start_frame, "end": total_frames, "type": curr_type,
                   "face": [avg_cx, avg_cy] if curr_type != "noface" else None})

# absorb noface blips < 8 s between face ranges: dramatically less fragmentation
merged = [ranges[0]]
for r in ranges[1:]:
    dur_s = (r["end"] - r["start"]) / fps
    if dur_s < 8 and merged[-1]["type"] != "noface" and len(merged) > 1:
        merged[-1]["end"] = r["end"]
    else:
        merged.append(r)
json.dump(merged, open("source/classification.json", "w"), indent=2)
```

### Snap every boundary to the real cut

Per-second classification lands 6-13 s off on some boundaries. Snap EVERY boundary to the exact cut frame: scan
the frame-to-frame difference within +-2 s of it and take the maximum. Check weak-difference boundaries by eye
(extract the frames on either side into `frames/`).

## Step 8: Detect the webcam bubble bounds (critical for PIP)

Find the **exact pixel boundaries** of the bubble from real frames. Never estimate.

```python
import cv2

def detect_bubble_bounds(frame, face_cx, face_cy):
    """Scan outward from a known face centre for the bubble's edges."""
    h, w = frame.shape[:2]
    left_edge = face_cx
    for x in range(face_cx, max(face_cx - 500, 0), -1):
        if frame[face_cy, x, :].mean() > 230 and frame[face_cy, min(x + 5, w - 1), :].mean() < 200:
            left_edge = x + 1
            break
    right_edge = face_cx
    for x in range(face_cx, min(face_cx + 500, w)):
        if frame[face_cy, x, :].mean() > 230:
            right_edge = x - 1
            break
    top_edge = face_cy
    for y in range(face_cy, max(face_cy - 400, 0), -1):
        if frame[y, face_cx, :].mean() < 200 and frame[y - 1, face_cx, :].mean() > 220:
            top_edge = y
            break
    bottom_edge = min(face_cy + 200, h)
    for y in range(h - 1, face_cy, -1):
        if frame[y, face_cx, :].mean() > 230:
            bottom_edge = y
            break
    return {"x": left_edge, "y": top_edge, "w": right_edge - left_edge, "h": bottom_edge - top_edge}
```

Webcam bubbles in screen recordings are usually:
- in a bottom corner, a rounded rectangle with a subtle shadow / border, often running to the frame edge;
- a consistent size (~389x292 at 1080p);
- but they can MOVE mid-video (left / right switch): detect per range, sampling several PIP frames each.

Measure rects off frames with a 100 px grid drawn on them to sanity-check, and pad +14 px per side so no sliver
of the original face shows. Save to `source/bubble_bounds.json`.

## Step 9: Detect the avatar face position

```python
import cv2

cc = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')
cap = cv2.VideoCapture("avatar/avatar_sped.mp4")
positions = []
for t in [30, 60, 120, 180]:
    cap.set(cv2.CAP_PROP_POS_MSEC, t * 1000)
    ret, frame = cap.read()
    if not ret:
        continue
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = cc.detectMultiScale(gray, 1.1, 5, minSize=(100, 100))
    if len(faces) > 0:
        x, y, w, h = max(faces, key=lambda f: f[2] * f[3])
        positions.append((x + w // 2, y + h // 2, w, h))

avg_cx = int(sum(p[0] for p in positions) / len(positions))
avg_cy = int(sum(p[1] for p in positions) / len(positions))
avg_w = int(sum(p[2] for p in positions) / len(positions))

# crop centred on the face, ~2x face width, at the bubble's aspect ratio
CROP_W = int(avg_w * 2.0)
CROP_H = int(CROP_W * bubble_h / bubble_w)
CROP_X = avg_cx - CROP_W // 2
CROP_Y = avg_cy - CROP_H // 2
```

Keep the avatar's face at ~0.42 of the crop height so it sits where the original face sat in the bubble.

## Step 10: Build the composite

All segments render WITHOUT audio (`-an`); the avatar audio is muxed at the very end, which is what keeps lip
sync perfect.

```bash
SOURCE="source/video.mp4"
AVATAR="avatar/avatar_sped.mp4"

# for each range in classification.json:
case $type in
  fullscreen)   # raw avatar frame: no crop / rescale (that warps)
    ffmpeg -y -ss $start -t $dur -i "$AVATAR" -c:v libx264 -preset fast -crf 18 -an -f mpegts segments/seg_${i}.ts ;;
  pip)          # cropped avatar over the exact bubble
    ffmpeg -y -ss $start -t $dur -i "$SOURCE" -ss $start -t $dur -i "$AVATAR" \
      -filter_complex "[1:v]crop=${CROP_W}:${CROP_H}:${CROP_X}:${CROP_Y},scale=${BUB_W}:${BUB_H}[pip];[0:v][pip]overlay=${BUB_X}:${BUB_Y}[out]" \
      -map "[out]" -c:v libx264 -preset fast -crf 18 -an -f mpegts segments/seg_${i}.ts ;;
  noface)       # the source, untouched
    ffmpeg -y -ss $start -t $dur -i "$SOURCE" -c:v libx264 -preset fast -crf 18 -an -f mpegts segments/seg_${i}.ts ;;
esac

ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy renders/nosound.mp4
# AVATAR audio, never the source audio
ffmpeg -y -i renders/nosound.mp4 -i avatar/avatar_sped.mp4 -map 0:v -map 1:a -c:v copy -c:a aac -shortest renders/final_clone.mp4
```

**Better (and what the avatar remake presets use): one single-pass render.** One ffmpeg `filter_complex` over
the source timeline: the cropped avatar overlays time-gated on the PIP windows (`enable='between(t,a,b)'`), the
full-frame avatar overlay on the fullscreen windows, avatar audio muxed. No per-segment cut + concat, so no
frame-rounding leaks at the joins.

### Why avatar audio?
The avatar's lips follow the avatar's generated speech. HeyGen paces speech differently from the original, so
speed-matching gets the total length right but the micro-timing still differs. Avatar audio = perfect lip sync.

## Step 11: QA, then previews

QA every frame against the source before shipping: fullscreen windows must DIFFER from the source everywhere,
PIP windows must MATCH outside the bubble and DIFFER inside it. Ship only at 0 flags.

```bash
# small review copy
ffmpeg -y -i renders/final_clone.mp4 -vf "scale=1280:-2" -c:v libx264 -crf 26 -preset fast -c:a aac -b:a 96k renders/preview_720p.mp4
# tiny copy for chat apps (e.g. a 16 MB limit on a 30-min video)
ffmpeg -y -i renders/final_clone.mp4 -vf "scale=360:-2" -c:v libx264 -crf 40 -preset fast -c:a aac -b:a 32k renders/telegram_preview.mp4
```

## Publish (only when the creator says so)

1. Upload the full-quality master (the crf 18 `final_clone.mp4`, never a crushed copy): MCP `upload_media_from_url`, or
   `POST https://api.creatoros.ca/v1/media?filename=final_clone.mp4` with your `CREATOROS_API_KEY` and the raw file
   as the body (`Content-Type: video/mp4`). Large files are fine. Upload the thumbnail the same way. From Node,
   the pack's helper does it: `const { uploadMedia } = require("./lib/media");`
   `await uploadMedia("work/<project>/renders/final_clone.mp4", "final_clone.mp4", "video/mp4")` returns the URL.
2. Post with MCP `create_post` or `POST /v1/posts`:

```json
{
  "content": "<the description, with every link from source/description.txt>",
  "title": "<the video title>",
  "post_type": "long_video",
  "media": ["<master media url>"],
  "cover": "<thumbnail media url>",
  "platforms": [{ "platform": "youtube", "account_id": "acc_...",
                  "options": { "title": "<the video title>", "visibility": "public",
                               "madeForKids": false, "containsSyntheticMedia": true } }]
}
```

   `account_id` comes from `GET /v1/accounts`. Always mark the video as containing synthetic media.
3. Read it back with `GET /v1/posts/<id>` until the YouTube leg shows published with its link before reporting
   a URL.

---

## Lessons learned

### Speed-match direction
- `avatar_duration / source_duration` = factor; < 1 slows down (stretch), > 1 speeds up (compress).
- Wrong direction = completely wrong duration. Verify the output duration after.

### ffmpeg concat paths
- Paths in a concat list are **relative to the list file**, not the cwd. Run ffmpeg from the list's folder or
  use absolute paths.
- Use `-f concat -safe 0` (pipe concat causes moov atom problems).

### HeyGen
- 4000 char limit per input: chunk at 3800.
- Pollers die silently: always verify with a watchdog.
- Watch for "insufficient credit" failures (the API wallet and plan credits are separate pools).
- Typical processing: 10-20 min per chunk.

### PIP detection
- Bubble zone: face centre below 60% of the frame height and face width under 30% of the frame width.
- Bubble faces win over bigger faces; a largest-face rule picks slide thumbnails.
- Dense 1-second scanning catches transitions; merge < 8 s gaps to cut fragmentation.
- The bubble's position can change mid-video: detect per range.

### Webcam bubble bounds
- Never estimate the size: detect exact pixel boundaries by scanning out from the face centre.
- Typical: ~389x292 at 1080p, bottom corner, rounded rectangle, running to the frame edge.

### Audio
- Avatar audio, never source audio. Render every segment with `-an`, mux `-map 0:v -map 1:a` at the end.

### Fullscreen segments
- Use the raw avatar frame. Cropping 800x550 and scaling to 1920x1080 warps it horizontally; the avatar
  already renders at the right size.

### Long encodes
- 30+ minute videos: run the encode in the background (`nohup bash render.sh &`) and poll for the output /
  a done marker instead of blocking the session for 15 minutes.

## Examples

Example 1: clone one of your tutorials
User says: "Remake this YouTube video with my avatar: https://www.youtube.com/watch?v=VIDEO_ID"
Actions:
1. Steps 1-3: download + probe into `work/<VIDEO_ID>/`, pull captions, scrub, chunk at 3800 chars.
2. Steps 4-5: submit each chunk with your look and voice, poll, download.
3. Steps 6-10: stitch, speed-match, classify, detect bubbles, composite, mux the avatar audio.
4. Step 11: every-frame QA, then the 720p preview.
Result: `work/<VIDEO_ID>/renders/final_clone.mp4` plus `renders/preview_720p.mp4`. Nothing posted.

Example 2: publish after review
User says: "Looks good, post it to my YouTube"
Actions: upload the master and thumbnail with `POST /v1/media`, `create_post` with the original title and
description (`containsSyntheticMedia: true`), read the post back until the YouTube link exists.

## Troubleshooting

Error: output duration is wildly off after the speed-match
Cause: factor direction inverted, or `atempo` outside 0.5-2.0.
Solution: factor = avatar_dur / source_dur; chain `atempo`; re-probe the output.

Error: ffmpeg concat can't find the chunk files, or moov atom errors
Cause: concat list paths are relative to the list file; pipe concat was used.
Solution: run ffmpeg from `avatar/` (or absolute paths) with `-f concat -safe 0`.

Error: a HeyGen job never finishes, or fails with "insufficient credit"
Cause: a silent poller, or the credit pool you're billing is empty.
Solution: re-check every job id; on credit errors stop and top up (plan credits for the MCP, the API wallet for
the key).

Symptom: lip sync drifts in the final render
Cause: source audio was muxed, or segments carried audio.
Solution: render segments with `-an`, then mux `-map 0:v -map 1:a` from `avatar/avatar_sped.mp4`.

Symptom: fullscreen segments look horizontally stretched
Cause: the avatar was cropped and rescaled to 1920x1080.
Solution: use the raw avatar frame.

Symptom: the avatar says a wrong name
Cause: a caption mishear survived the scrub.
Solution: grep the chunks for names and their common mishears before submitting; resubmit only the chunks you
fixed.

## The real footage ships as shot

No look pass may touch real camera footage in this pipeline: no film grain, no noise, no denoise, no sharpen,
no re-grade, no vignette over a face. Any grain or light effect is a finish for generated graphics only, never
for the source's screen recording or the avatar. Before delivering, measure high-frequency noise on a flat
patch of the same frame in the final and in the source: they must match.
