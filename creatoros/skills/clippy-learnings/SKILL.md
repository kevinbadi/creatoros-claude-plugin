---
name: clippy-learnings
description: "Read and steer what a Clippy autopilot learned from its posted clips and your ratings: the summary, what to do more of, what to avoid and the hooks that worked, then teach it with thumbs up / down and notes. Use when the user says what has Clippy learned, why is it picking these clips, teach my clipper, it keeps posting boring clips, or rate my clips."
metadata:
  version: "1"
  group: "Clippy"
  title: "What Clippy Learned"
---

# What Clippy Learned

Every Clippy autopilot with `learn` on (the default) studies how its clips actually did and how you rated them,
then rewrites a short set of notes that steer which moments it picks next and how it writes hooks. This skill
reads those notes, explains them in plain words, and helps the user steer them.

## What you need

- A Creator OS connection with at least one Clippy autopilot (`clipper_autopilot_list`).
- A few clips that were posted or rated. Learning starts once 3 or more clips carry a signal.

If the plan has several workspaces, call `workspaces_list` first and pass `workspace=<id>` to every tool below.

## How it learns

- Signals: post stats (views, likes, comments, shares, saves) read from each network, plus the owner's thumbs
  and notes. Views only count once a post has had time to settle (about a day); thumbs count at once.
- It learns per page: it reads every post on the pages it posts to, whichever autopilot made it.
- At most once a day, when the results moved (a new rating, a new post, views clearly up), it rewrites
  `learnings`: `summary` (two sentences), `works` (up to 5 things to do more), `avoid` (up to 5 to stop) and
  `hooks` (up to 3 hook patterns that worked). The scout and the editor read them on every new run.

## Steps

1. `clipper_autopilot_list`. For each autopilot read `learn`, `learnings`, `learned_at`, `learn_state` and
   `learn_delta`. `learn_state` means:
   - `waiting`: fewer than 3 clips with a signal yet. Rate a few (step 3).
   - `ready`: results moved since the last notes; the next daily pass rewrites them (or re-learn now, step 6).
   - `queued`: a rewrite is on its way.
   - `current`: the notes match the latest results.
2. Tell the user, per autopilot: the summary, the "do more" and "avoid" lines, the hook patterns, when it last
   learned, and what moved since (`learn_delta`: new views, ratings, posts).
3. Steer it with ratings. Find clips with `clipper_list_clips { posted: true, sort: "score" }` (or
   `run_id` from `clipper_list_runs { autopilot_id }`), open one with `clipper_get_clip { clip_id }` to see
   its stats, hook and score, then `clipper_rate_clip { clip_id, feedback: "up" | "down", note }`. The note
   is what teaches it most: say why ("boring topic", "hook gave away the ending", "great reaction, more like
   this"). `feedback: "clear"` removes a rating.
4. Steer it with goals. Learnings are notes on top of the autopilot's own `goals`. For a firm rule ("never clip
   ad reads", "always name the guest in the hook") change the goals with
   `clipper_autopilot_update { autopilot_id, goals }` after the user confirms the wording.
5. To pause learning (for example while testing a new niche), `clipper_autopilot_update { autopilot_id,
   learn: false }`; the old notes stop being used until it is turned back on. Ask first.
6. To rewrite the notes now instead of waiting for the daily pass (after a batch of ratings, say),
   `clipper_autopilot_learn { autopilot_id }` on the user's go, then read the new notes with
   `clipper_autopilot_list` (`learnings`, `learned_at`) a few minutes later.

## What to tell the user

- Read the notes back in their words, then point at 2 or 3 clips that show each lesson (best and worst by views).
- If a note looks wrong (it learned from one fluke), suggest a thumbs down with a note on that clip and a goal
  line that overrides it.

## Common problems

- `learn_state` stuck on `waiting`: no posts are old enough and nothing is rated. Rate 3 clips.
- Notes never change: `learn` is off, or nothing moved. A fresh rating counts as a change.
- Want the new ratings used right away: `clipper_autopilot_learn { autopilot_id }`. Otherwise the next daily
  pass picks them up.
- Clips posted outside Creator OS are not read. Only posts Clippy booked count.
