---
name: clip-a-stream
description: "Clip one stream, podcast or video into edited vertical clips with Clippy: find the creator on Twitch, Kick or YouTube, pick a past stream, start a run with the clip count, length and caption design, watch it finish, review the scored clips and post the good ones on the user's go. Use when the user says clip this stream, make clips from this VOD, turn this podcast into shorts, clip Kai Cenat's last stream, or find the best moments in this video."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip a Stream"
---

# Clip a Stream

Clippy turns one long video into up to 10 vertical clips: it finds the best moments, cuts them on word boundaries,
lays them out (speaker tracking for podcasts, facecam over gameplay for gaming), burns in captions and a hook, and
scores every clip out of 100. Nothing is posted until the user says so.

## What you need

- A creator name or a video link (Twitch or Kick VOD, YouTube video, any other video link, or an uploaded file).
- For posting: at least one connected video account (`clipper_list_accounts`).

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below.

## Steps

1. **Find the creator** (skip with a direct link). `clipper_search_creators { network, query }` with network
   `twitch`, `kick` or `youtube`. Confirm the right one with the user (handle, followers, live or not).
2. **Pick the video.** `clipper_creator_streams { network, handle, limit }`. Show the newest few: title, date,
   length, views, and any runs already made from it. A video marked `live` is still recording and can't be clipped
   yet. Use the chosen video's `url`.
3. **Choose the look.** `clipper_designs` lists the editing templates, the caption presets (bold_pop, clean,
   karaoke_box, comic, gamer, neon, headline, marker), fonts, styles and layouts. Ask what fits, or use the default.
4. **Start the run.** `clipper_clip_stream { source_url, template, style, clip_count, min_s, max_s, design }`.
   - `template`: `comedy`, `podcast`, `gaming` or `golf` sets the whole recipe; anything else sent wins over it.
   - `style`: `podcast` (podcasts, IRL, just chatting) or `gaming` (facecam over gameplay).
   - `clip_count` 1 to 10 (default 5), `min_s` default 20, `max_s` default 60 (up to 180).
   - Optional: `quick_find` (a specific moment to hunt for), `goals` (audience and tone),
     `window_start_s` / `window_end_s` (only part of a long stream), `layout`, `aspect`.
   - `brain`: `auto` (default) uses the user's own AI key from Smarty Keys when one is saved; without one the run
     waits for the user's agent to pick the moments (see the `clip-for-campaign` skill for picking).
5. **Watch it.** `clipper_get_run { run_id }` every minute or two: status, step, progress. A short video takes a few
   minutes, a multi-hour stream longer (up to 3 hours are scanned). `clipper_cancel_run` stops it; finished clips stay.
6. **Review the clips.** `clipper_list_clips { run_id, sort: "score" }`, then `clipper_get_clip { clip_id }` on each:
   video, hook, transcript, virality score and report (what drags it down, better hooks, per-platform scores).
7. **Fix what's close.** `clipper_revise_clip { clip_id, instructions }` in plain words ("start 3 seconds earlier",
   "make the hook shorter"), or set `start_s` / `end_s`, `hook`, `layout`, `design`. It re-renders and is re-scored.
8. **Post on the user's go only.** Show the clip, score and the accounts, then ask. On a yes:
   `clipper_post_clip { clip_id, account_ids, when }` with `when` = `next_slot` (default), `now` or an ISO time.
   Optional `caption` for the user's own caption to adapt.

## Tell the user

- How many clips came out, each one's hook and score, best first.
- Scores of 75 and up are worth posting, 45 to 74 usually need a fix first, under 45 skip.
- Where and when each posted clip is scheduled.

## Common problems

- **The video is still live:** wait until the stream ends, or set up an autopilot (`clippy-autopilot-setup`), which
  clips live Twitch streams in windows.
- **Run waits for picks:** no AI key is saved and `brain` was `auto`. Pick the moments with `clipper_pending`,
  `clipper_get_transcript` and `clipper_submit_picks`, or add a key in Smarty Keys.
- **Wrong crop or facecam:** `clipper_revise_clip` with `layout` or `boxes` (fractions of the source frame).
- **Too many runs at once:** a few runs can be in flight; wait for one to finish.
- **Want the same recipe every time:** pass the same `template` (comedy, podcast, gaming, golf) on each run, or
  set it on an autopilot.
