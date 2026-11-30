---
name: clippy-analytics
description: "Report how Clippy's posted clips are doing: views and engagement per clip, per page, per network and per autopilot, the best and worst performers with links to the live posts, and what to change next. Use when the user says how are my clips doing, Clippy stats, which clips went viral, best clips this week, or which page is working."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Analytics"
---

# Clippy Analytics

Pulls the numbers on everything Clippy posted, ranks the winners and the flops, and turns them into a short
plan: what to clip more, which pages to push, which clips to fix or retire.

## What you need

- A Creator OS connection with clips that were posted (by an autopilot or with `clipper_post_clip`).
- Several workspaces: call `workspaces_list` first and pass `workspace=<id>` to every tool below.

## What the tools give you

`clipper_analytics { days }` (default 30) gives the summary: totals, views by posting day, per network, and every
posted or booked clip with its stats and links to the live posts. For detail per clip, each clip also carries
`post` (`status`, `accounts` with platform and username, `posted_at`, `stats` with views / likes / comments /
shares / saves, `stats_at`, `links` to the live posts), its `virality_score` and the owner's `feedback`.

## Steps

1. `clipper_analytics { days }` for the totals, the day-by-day views and the per-network split. Then
   `clipper_list_clips { posted: true }` (add `sort: "score"` to see the scorer's favourites first). For one
   autopilot, list its runs with `clipper_list_runs { autopilot_id }` and filter clips by `run_id`.
2. For each clip read `post.stats`, `post.accounts` and `post.links`. Stats refresh hourly for the first 2 days,
   then every 12 hours, so a clip a few hours old is not a verdict yet.
3. Build the report:
   - Totals: posts live, views, likes, comments, shares, saves.
   - Per page: group by `post.accounts[].username`. Per network: group by platform. A clip posted to several
     networks reports one combined set of numbers, so count its posts per network but don't split its views.
   - Per autopilot: names from `clipper_autopilot_list`.
   - Top 5 and bottom 5 by views (with engagement rate = (likes + comments + shares + saves) / views), each with
     its title, hook, score and link.
4. Check the scorer: do high `virality_score` clips actually get more views? If the posting bar lets weak clips
   through, suggest a higher `virality_threshold`; if strong clips sit unposted, a lower one.
5. Look at what wins: open the top clips with `clipper_get_clip { clip_id }` (hook, transcript, length, layout,
   source creator) and name the pattern (topic, hook type, length, creator).

## What to do next (always ask before changing anything)

- Teach the pattern: `clipper_rate_clip { clip_id, feedback: "up", note }` on winners and `"down"` on flops,
  so the autopilot's learnings follow the numbers (see the clippy-learnings skill).
- Tune the autopilot: `clipper_autopilot_update { autopilot_id, virality_threshold, min_s, max_s, goals,
  creators, account_ids }`.
- Fix a promising clip that underperformed: `clipper_revise_clip { clip_id, instructions }` (new hook, tighter
  start), then repost with `clipper_post_clip` only on the user's go.
- Retire one: `clipper_discard_clip { clip_id }` (only unposted clips are worth hiding; ask first).

## Common problems

- `stats` is null: the post is new, failed (`post.status`), or the network has not synced yet. Check again later.
- A page posts too little or too much: read it with `clipper_pages` and change posts per day, hours or pause
  with `clipper_page_update` on the user's go (see the clippy-pages skill).
- Views look low on one network: check `post.accounts` to confirm it really posted there.
