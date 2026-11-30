---
name: review-my-clips
description: "Go through Clippy's finished clips with the user: list the ready ones by score, look at each clip's hook, transcript and virality report, decide keep, fix, post or discard, give thumbs up or down with a reason so the autopilot learns, and post the keepers on the user's go. Use when the user says review my clips, which clips are good, go through what Clippy made, clean up my clips, or rate these clips."
metadata:
  version: "1"
  group: "Clippy"
  title: "Review My Clips"
---

# Review My Clips

A review pass over the clips Clippy made: what's worth posting, what needs a fix, what to throw away. Every thumbs up
or down (with a reason) is read by the autopilot and steers its next picks and hooks.

## What you need

- Clips that finished rendering. If the plan has several workspaces, call `workspaces_list` first and ask which
  one, then pass `workspace=<id>` to every tool below.

## Steps

1. **List the ready clips.** `clipper_list_clips { status: "ready", posted: false, sort: "score" }`. Narrow with
   `run_id` (one stream) or `min_score`. For context on a stream, `clipper_get_run { run_id }`.
2. **Open each one.** `clipper_get_clip { clip_id }`: the video and cover, hook, transcript, virality score and
   report (breakdown, hook analysis, improvements, better hooks, per-platform scores), post status and a link to
   the moment in the original. Watch or describe it to the user, best first.
3. **Decide with the user**, one clip at a time:
   - **Post:** score around 75 or more, a clear hook in the first seconds, a payoff, makes sense with the sound off.
   - **Fix:** close to good with a clear problem (slow start, weak hook, bad crop). Fix it in step 5.
   - **Discard:** boring, off-brand, out of context, or a repeat of a better clip.
4. **Rate it.** `clipper_rate_clip { clip_id, feedback, note }` with `feedback` `up` or `down` and a short, specific
   `note` ("hook gives away the punchline", "great reaction, more like this"). `clear` removes a rating. A thumbed
   down clip is never posted by a page.
5. **Fix the close ones.** `clipper_revise_clip { clip_id, instructions }` in plain words, or set `hook`,
   `start_s` / `end_s`, `layout`, `design` directly. It re-renders and is re-scored; check again with
   `clipper_get_clip`. If the score didn't refresh, `clipper_score_clip { clip_id }` scores it again.
6. **Discard** (ask first). `clipper_discard_clip { clip_id }` hides it for good; no autopilot will post it.
7. **Post the keepers on the user's go.** `clipper_list_accounts` for the accounts. Read back which clip goes where
   and when, then `clipper_post_clip { clip_id, account_ids, when }` (`next_slot` default, `now` or an ISO time;
   optional `caption`). Clips under an autopilot's bar that the user wants out anyway are posted this way too.

## Tell the user

A short table: clip, hook, score, decision. Then what was posted (where and when), what was revised, what was
discarded, and the main lesson the ratings taught (e.g. "you prefer reactions over explanations"). After a big
batch of ratings, offer `clipper_autopilot_learn { autopilot_id }` so the autopilot uses them now.

## Common problems

- **No ready clips:** runs are still rendering (`clipper_list_runs`) or waiting for picks (`clipper_pending`).
- **Scores feel wrong or missing:** `clipper_score_clip { clip_id }` scores it again; rate the clip anyway.
  Ratings and real post stats are what the autopilot learns from.
- **A good clip never posts:** it's under the autopilot's bar. Post it by hand, or lower the bar with
  `clipper_autopilot_update { autopilot_id, virality_threshold }`.
- **Revision didn't help:** compare the new score in `clipper_get_clip`; if it's still weak, discard it.
