---
name: clip-live-streams
description: "Clip a Twitch streamer while they are still live: a Clippy autopilot watches the channel and clips the stream window by window as it is recorded, then the last part when it ends, and posts the winners. Use when the user says clip this streamer live, clip while they stream, clip launch day as it happens, or why hasn't my live stream been clipped yet."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clip Live Streams"
---

# Clip Live Streams

Twitch keeps a stream's recording while the stream is still going, so a Clippy autopilot can clip it during the
broadcast instead of waiting hours for it to end. Clips land a couple of hours after the moment, and a launch
day marathon gets clipped all day.

## What you need

- A Twitch channel (live clipping works on Twitch only; Kick and YouTube streams are clipped once they end).
- Accounts to post to, from `clipper_list_accounts`, if the clips should post.
- Several workspaces: call `workspaces_list` first and pass `workspace=<id>` to every tool below.

## How it works

- The autopilot checks its creators every few minutes. When it sees a live stream that started after its
  `since` time (and within the last week), it queues one run per window of the recording.
- Windows are 2 hours by default. A window is clipped only once it is fully recorded, and the recording trails
  the live stream by about 5 minutes, so the first clips arrive roughly 2 hours and 10 minutes into the stream
  plus clipping time. The first 4 minutes ("starting soon" screens) are skipped.
- When the stream ends, the remaining part is clipped as a last window. Up to 24 hours of one stream are clipped.
- Every window is its own run with its own clips, scored like any other; pages post the ones at or over the
  autopilot's `virality_threshold` in their open slots.

## Steps

1. Find the streamer: `clipper_search_creators { network: "twitch", query }`. `clipper_creator_streams
   { network: "twitch", handle }` shows whether they are live right now (`live: true`).
2. Create the autopilot (confirm the accounts and whether it posts first):
   `clipper_autopilot_create { creators: [{ network: "twitch", handle }], template: "gaming", account_ids,
   virality_threshold, autopost, since }`. Use `template: "podcast"` for just chatting or IRL streams. `since`
   defaults to now, so a stream already live counts only if it started after that time: pass an earlier ISO
   time (or `"last_week"`) to include a stream in progress.
3. Watch it work: `clipper_activity` is the live feed (channel checks, a new live window queued, listening,
   transcribing, picks, edits, scores, schedules); pass `after` with the last read's time to get only newer
   lines. `clipper_list_runs { autopilot_id }` shows one run per window with its progress;
   `clipper_get_run { run_id }` lists that window's clips.
4. Review the best ones: `clipper_list_clips { run_id, sort: "score" }`, `clipper_get_clip { clip_id }`.
   Fix with `clipper_revise_clip`, or post one now with `clipper_post_clip { clip_id, account_ids, when: "now" }`
   only on the user's go.
5. Stop: `clipper_autopilot_update { autopilot_id, enabled: false }` pauses it; `clipper_cancel_run { run_id }`
   stops one window.

## What to tell the user

- When the first clips will land (about 2 hours plus clipping after the stream started, then every 2 hours).
- That the last part arrives after the stream ends, and anything past 24 hours of one stream is not clipped.
- That posting follows each page's own schedule (spread through the day, spaced from other posts), not the
  moment a clip is ready.

## Common problems

- Nothing after 2 hours: the stream started before `since`, the autopilot is paused (`enabled`), or the
  window is still being recorded. Check `clipper_activity` and `clipper_list_runs { autopilot_id }`.
- A one-off live clip: `clipper_clip_stream` treats a stream still recording as not clippable; use an
  autopilot, or clip the VOD after the stream ends (with `window_start_s` / `window_end_s` for a part).
- Window length and the 24 hour cap are fixed for every account; they are not settings on the autopilot.
- Loud game audio: see the podcast-gaming-clips skill for the caption and length caveats.
