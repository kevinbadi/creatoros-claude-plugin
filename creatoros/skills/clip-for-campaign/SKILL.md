---
name: clip-for-campaign
description: "Work a Content Rewards campaign's Clippy agent: pick the moments for videos waiting on you (agent-brain runs), check the clips it made, their virality scores and post status, and fix weak ones. Use when the user says pick my clips, check clips waiting on me, how are my campaign clips, or when the scheduled pick task runs. Reads each waiting transcript, picks the strongest moments that fit the brief, sends them with scores, then reviews the finished clips. They end with clips rendering and a read on quality."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Clip for a Campaign"
---

# Clip for a Campaign

When a campaign agent runs on `brain: "agent"` (no AI key), each new video waits for the user's own Claude to pick
the moments. Clippy then cuts, captions, renders, posts at the page's open slots and submits each post itself. Your
scores decide what posts: pages post clips at or over the agent's bar.

If the plan has several workspaces, call `workspaces_list` first and ask which one (or do each), then pass
`workspace=<id>` to every tool below.

## 1. What waits for picks

`clipper_pending`. Each run carries its length rules (`clip_count`, `min_s`, `max_s`), goals, the posting bar,
what the agent learned, the campaign brief and the picking rules. Read the rules and the brief before picking.
Nothing waiting: skip to step 4.

## 2. Pick the moments

For each run:
1. `clipper_get_transcript { run_id }`. On long streams read it in parts with `from_s` / `to_s`.
2. Pick up to `clip_count` self-contained moments: a hook in the first 2 seconds, a clear payoff, inside
   `min_s` to `max_s`, and inside the brief's rules (topics it wants, anything it forbids). Follow what the agent
   learned.
3. Score each 0 to 100 honestly against the bar. A score over the bar means it will post.

## 3. Send them

`clipper_submit_picks { run_id, clips }`, each clip `{ start, end, title, hook, reason, score, start_words,
end_words }` (source seconds; `start_words` / `end_words` are the exact first and last words so the cut lands
between words). Optional: `drops` (up to 3 cuts from the middle), `fixes` (caption spelling, e.g. names), `gifs`.
Hooks are a plain intriguing sentence under 10 words, never a fragment. Nothing worth clipping: send an empty
`clips` list with a `reason` to close the run.

## 4. Check the clips

1. `clipper_list_clips` with `sort: "score"` (filter `run_id`, `status`, `min_score`, `posted`).
2. `clipper_get_clip { clip_id }` on the best and the weakest: virality score and report (breakdown, hook analysis,
   improvements, better hooks), post status.
3. `clipper_get_run { run_id }` for a run's progress.

A clip under the bar with a clear fix: `clipper_revise_clip { clip_id, instructions }` (and `score` with your new
score, only on runs you picked). One that misses the brief: `clipper_rate_clip { clip_id, feedback: "down",
note }` so the agent learns, or `clipper_discard_clip`. Ask before discarding.

## 5. Report

Runs picked (moments and scores), clips ready, scheduled or posted, the best clip with its score, anything revised
or held. Offer `/review-status` to see what the brand approved.
