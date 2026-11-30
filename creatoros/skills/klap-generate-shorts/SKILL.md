---
name: klap-generate-shorts
description: "Chop a long YouTube video (or any video URL) into vertical shorts on your own Klap account: submit, wait for Klap's AI edit, export every short with its virality score and ready captions, download them and write a manifest. Use when you want quick auto-clipped shorts from a long video, to chop a video into shorts, or to use Klap for clipping."
metadata:
  version: "1"
  group: "Editing"
  title: "Auto-Clip Long Video (Klap)"
  beta: "true"
---

# Auto-Clip Long Video (Klap)

End-to-end: submit a long video URL to Klap, poll until its AI editor is done, export every short, download
them locally, and write a manifest with titles, virality scores and Klap's ready-to-use captions.

## Setup (once)

This skill runs on your own machine with your own agent (Claude Code or any agent that can run a shell). Its
scripts live in the Creator OS editing pack:

1. If `${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}/skills/klap-generate-shorts` doesn't exist, call the Creator OS MCP
   tool `editing_pack` (or `GET https://mcp.creatoros.ca/v1/skills/editing-pack` with your Creator OS API key). It
   returns a download link and the install command: download the zip and unzip it into that folder.
2. Once per install, from the pack root: `bash setup.sh` (needs ffmpeg, Python 3 and Node 20+; it installs the
   Python requirements and downloads the public models and sound effects the pack doesn't ship).
3. Run every command below from the pack root: `cd "${CREATOROS_EDIT_HOME:-$HOME/.creatoros/edit-skills}"`.

## What you need

- A **Klap** account with API access and your own key (klap.app). Every run spends your Klap credits, so run it
  only on a URL you actually want clipped.
- `pip install requests python-dotenv` (already in the pack's requirements).

```bash
export KLAP_API_KEY=...          # or put it in a .env in the current folder
# optional: keep a record of every job in your own Postgres (table video_to_shorts_agent, see below)
export DATABASE_URL=postgresql://...
export NOTIFICATION_WEBHOOK_URL=https://hooks.slack.com/services/...   # optional Slack / Discord ping
```

## Critical

- **Paid API.** Every run spends Klap credits.
- **Does not publish.** Clips land in your folder; posting is a separate, explicit step (see "Post the winners").
- Full API walkthrough, the status machine and polling config: `skills/klap-generate-shorts/references/klap_generate_shorts.md`.

## Run

```bash
# up to 5 clips, 30 s max each, into work/<project>/
python3 skills/klap-generate-shorts/scripts/klap_generate_shorts.py "https://youtube.com/watch?v=VIDEO_ID" --out work/<project>

# more and longer clips, another language
python3 skills/klap-generate-shorts/scripts/klap_generate_shorts.py "URL" --out work/<project> \
    --max-clips 8 --max-duration 45 --language es
```

Output: `work/<project>/klap_<folder_id>_<YYYYmmdd_HHMMSS>/`

- `<n>_<title>.mp4`: every exported short (Klap's own edit: reframed 9:16 with its captions burned in)
- `manifest.json`: source URL, Klap dashboard link, and every clip sorted by virality score with `name`,
  `virality`, `virality_explanation`, `captions` (Klap's `publication_captions` per platform), `local_path`,
  `remote_url` and size

## Workflow steps

1. **Submit**: `POST /tasks/video-to-shorts` with the source URL, language, `max_duration`, `max_clip_count`
   and `editing_options.intro_title: false` (no intro title overlay).
2. **Poll task**: `GET /tasks/{task_id}` every 30 s until status is `success` / `complete` / `ready`; the
   task's `output_id` is the folder holding the shorts.
3. **List shorts**: `GET /projects/{folder_id}`.
4. **Export**: `POST /projects/{folder_id}/{short_id}/exports` for each short (every short must be exported
   on its own before it can be downloaded).
5. **Poll export**: `GET .../exports/{export_id}` every 5 s until the download URL is ready.
6. **Download** each MP4, then write `manifest.json`.
7. **Store** (only with `DATABASE_URL`) and **notify** (desktop notification on macOS / Linux / Windows, plus the
   webhook if set).

## Polling configuration

```python
TASK_POLL_INTERVAL = 30    # seconds between task checks
EXPORT_POLL_INTERVAL = 5   # seconds between export checks
MAX_TASK_POLLS = 60        # ~30 min max wait for processing
MAX_EXPORT_POLLS = 40      # ~3 min max wait per export
```

Processing takes 5 to 30 minutes depending on the video's length.

## Optional database table: `video_to_shorts_agent`

Only used when `DATABASE_URL` is set. One parent row per job plus one row per clip:

| Column | Description |
|--------|-------------|
| `id` | Klap clip id (parent rows: `job_<task_id>`) |
| `name` | Generated clip title |
| `status` | processing, complete, generated, downloaded, exported, failed |
| `src_url` | Original video URL |
| `folder_id` / `project_id` | Klap folder that groups the clips |
| `output_video_url` | Exported video URL |
| `virality_score` / `virality_score_explanation` | Klap's predicted virality (0-100) and why |
| `publication_captions` | Ready-to-use captions (JSONB) |
| `author_id` | `--user-id` |
| `descriptions`, `created_at`, `finished_at` | bookkeeping |

## Post the winners (only when you say so)

Pick clips from `manifest.json` (highest virality first), then publish through Creator OS:

1. Upload each file: MCP `upload_media_from_url`, or `POST https://mcp.creatoros.ca/v1/media?filename=<name>.mp4` with your
   `CREATOROS_API_KEY` as a Bearer token and the raw file as the body (`Content-Type: video/mp4`). It returns a
   media `url`.
2. Post: MCP `create_post`, or `POST /v1/posts` with `{ "content": "<caption>", "platforms": ["tiktok",
   "instagram", "youtube"], "media": ["<media url>"], "title": "<YouTube title>" }` (add `schedule_at` to
   schedule). Klap's `captions` in the manifest are a good first draft for `content`.

## Examples

Example 1: clip a long video
User says: "Make shorts from this YouTube video with Klap: https://youtube.com/watch?v=VIDEO_ID"
Actions:
1. `python3 skills/klap-generate-shorts/scripts/klap_generate_shorts.py "URL" --out work/<project>`.
2. Wait 5 to 30 minutes while it polls, then exports each short.
Result: up to 5 clips (30 s max) in `work/<project>/klap_<folder_id>_<date>/` with `manifest.json`.

Example 2: post the best two
User says: "Post the top two Klap clips to TikTok and Reels tomorrow at 6pm"
Actions: read `manifest.json`, upload the two highest-virality files with `POST /v1/media`, then one
`create_post` each with `schedule_at`.

## Troubleshooting

Error: `KLAP_API_KEY is not set`
Solution: export `KLAP_API_KEY` or put it in a `.env` in the folder you run from (or the skill folder).

Error: `Task failed: ...`
Cause: Klap reported an error status for the task.
Solution: open the task on `https://klap.app/spaces/{folder_id}`; retry with a reachable URL.

Error: `Task polling timeout`
Cause: processing went past 60 polls (~30 min).
Solution: check the Klap dashboard; long videos can need more time.

Error: `Export polling timeout` / `Export failed`
Cause: one export took over ~3 min or failed.
Solution: the script carries on with the other shorts; re-export the missing one from the Klap dashboard.

Message: `DATABASE_URL not set (database step skipped)` or `Database error`
Cause: no database configured, or it's unreachable.
Solution: nothing to do unless you want the table; downloads and the manifest still complete.
