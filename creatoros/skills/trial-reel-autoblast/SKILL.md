---
name: trial-reel-autoblast
description: "Post only your winners: an Instagram Trial Reel that Creator OS watches, and once it passes a view count it posts the same video to TikTok, YouTube, Facebook, X, Threads and LinkedIn automatically. Use when the user says autoblast, post only winners, test on Instagram first then post everywhere, or wants a default view threshold for every Trial Reel. Also sets workspace or per-account defaults and shows or cancels the watch list. Ends with the reel posted and the watch confirmed."
metadata:
  version: "1"
  group: "Posty"
  title: "Trial Reel Autoblast"
---

# Trial Reel Autoblast

Test a video as an Instagram Trial Reel; only if it passes the view bar does it go out to every other network.
Views are checked about every 30 minutes.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## How it works

- With autoblast on, the Trial Reel is created in Instagram's `auto` mode, so Instagram also shares a winner with
  followers.
- A winner goes to the first connected account of each platform in `autoblast_platforms` (default: every
  connected one the reel didn't go to), or to exact accounts in `autoblast_account_ids`.
- If it doesn't reach the bar in `autoblast_window_days` (default 7, 1 to 30), the watch expires and nothing
  else is posted.
- Trial Reels need 200+ Instagram followers (see `trial-reel`).

## 1. Check the current defaults

`autoblast_get_default`: the workspace default (null = none) and any Instagram accounts with their own setting.
If a default exists, a Trial Reel uses it unless the post sets its own threshold or `autoblast_off`.

## 2. Pick the bar

Suggest a threshold from the account's usual: `get_post_analytics` with the Instagram `account_id` and
`sort_by: "views"`; a bar near 2x the median Reel's views catches real winners. Common picks: 1000, 5000, 10000.

## 3. Post one Trial Reel with autoblast

1. Video to a med_ id (`upload_media_from_url`, or `create_upload_link` then `get_upload`).
2. Caption from the user or `smarty_get` voice (`auto-captions` writes one per network; the winner reuses the
   stored captions).
3. Show: Instagram account, video, caption, threshold, where winners go, the window. On an explicit yes, call
   `create_post` with `platforms: ["instagram"]`, `media`, `post_type: "short_video"`, `content`,
   `trial_reel: "auto"`, `autoblast_threshold`, and `autoblast_platforms` or `autoblast_account_ids`,
   `autoblast_window_days`, `account_ids`, `schedule_at` / `timezone` as needed.

## 4. Or set a default for every Trial Reel

On a yes, `autoblast_set_default` with `threshold` (at least 100), `platforms` or `target_account_ids`,
`window_days`. Pass an Instagram `account_id` to give one account its own setting (useful with several
Instagram accounts, each paired with its own TikTok and YouTube). `enabled: false` turns it off;
`autoblast_clear_account` sends an account back to the workspace default.

## 5. The watch list

`autoblast_list`: each watched reel with status (watching, blasted, expired, failed, cancelled), latest views
and, once blasted, `blast_post_id` (check it with `get_post`). To stop one, confirm, then `autoblast_cancel` with
its `autoblast_id`.
