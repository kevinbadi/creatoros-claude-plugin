---
name: clippy-autopilot-setup
description: "Set up a Clippy autopilot step by step: pick the creators it watches on Twitch, Kick or YouTube, the pages it posts to, the posting bar, the editing template and design, where to start from, Trial Reels and a comment-to-DM funnel, then change, pause or delete it later. Use when the user says put Clippy on autopilot, clip this streamer automatically, post the best clips for me, set up a clip page, or change my autopilot."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Autopilot Setup"
---

# Clippy Autopilot Setup

An autopilot watches creators for new streams and uploads, clips each one, scores every clip out of 100, and hands
the clips that clear its bar to the pages it posts to. It also learns from post stats and the user's thumbs.

## What you need

- The creators to watch (name or channel link) and at least one connected video account to post to.
- If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass
  `workspace=<id>` to every tool below.

## How the bar and pages work (explain this to the user)

- **The bar** is `virality_threshold` (default 67). Only clips scoring at or over it are posted. Higher bar = fewer,
  stronger posts.
- **Pages** are the accounts in `account_ids`. Each page has its own posting budget and hours (see the
  `clippy-pages` skill). Every autopilot posting to a page feeds one queue there, and the page books its open slots
  with the best clips waiting. The page's settings decide how often it posts.
- With `one_page_per_clip: true` each clip goes to only one page (for campaigns that count reposts as spam).

## Steps

1. **Check what exists.** `clipper_autopilot_list`. Offer to change an existing one instead of making a duplicate.
2. **Creators.** `clipper_search_creators { network, query }` to confirm each one, then pass them as
   `creators: [{ network, handle }]` (or `[{ url }]`), or `creator_ids` of pinned ones (`clipper_pin_creator`).
3. **Pages.** `clipper_list_accounts` lists the video accounts. Ask which ones it should post to: `account_ids`.
4. **Recipe.** `clipper_designs` shows the templates (comedy, podcast, gaming, golf) with example clips and the
   caption presets. Set `template`, and optionally `style`, `clips_per_video` (1 to 10), `min_s` / `max_s`,
   `goals` (audience, tone, what to look for) and `design`. `design.brand_logo: true` puts the workspace's logo on.
5. **The bar and starting point.** `virality_threshold` (0 to 100), `since` (an ISO time or `last_week`; default
   now, so only new streams are clipped).
6. **Options.** `trial_reel` (`auto`, `manual` or `off`) for Instagram Trial Reels. `dm: { links, keyword, note }`
   runs a comment-to-DM funnel on every post. `learn` (default true). `autopost: false` makes clips without posting.
   `brain`: `auto` runs on the user's AI key from Smarty Keys when saved, otherwise their own agent picks the
   moments through `clipper_pending` (see `clip-for-campaign`).
7. **Confirm, then create.** Read back the full setup and the fact that it will post on its own. On a yes:
   `clipper_autopilot_create { name, creators, account_ids, template, virality_threshold, since, ... }`.
8. **Check it started.** `clipper_activity` shows the channel checks and new videos as they happen;
   `clipper_list_runs { autopilot_id }` once a new video appears.
9. **Tune the pages.** `clipper_pages` shows each page's posts per day, hours and queue; change them with
   `clipper_page_update { account_id, ... }` on the user's go (see the `clippy-pages` skill).

## Change, pause, delete

- `clipper_autopilot_update { autopilot_id, ... }` changes any field; `enabled: false` pauses, `true` resumes.
- `clipper_autopilot_delete { autopilot_id }` (ask first). Its clips stay; nothing new is clipped or posted.
- `clipper_add_skill { autopilot_id, name, skill_md }` gives it an editing style to follow (up to 5).
- `clipper_autopilot_learn { autopilot_id }` rewrites what it learned now instead of at the daily pass.

## Common problems

- **Nothing is clipped:** no new videos since `since`, or the run waits for picks (no AI key). Check
  `clipper_activity`, `clipper_pending` and `clipper_list_runs`.
- **Clips are made but not posted:** scores are under the bar, `autopost` is off, or the page is paused or full.
  Compare scores in `clipper_list_clips { sort: "score" }` against `virality_threshold`, and check the page in
  `clipper_pages`.
- **Wrong kind of moments:** sharpen `goals`, and rate clips (`review-my-clips`) so it learns.
