---
name: trial-reel
description: "Post an Instagram Reel as a Trial Reel, shown to non-followers first, so the owner can test a video without it landing on their followers' feeds. Use when the user says trial reel, test a reel, post to non-followers, or try a video without risking the account. Explains manual vs auto sharing and the 200+ follower rule, uploads the video, posts or schedules it after a yes, and confirms it. Offers autoblast to post winners elsewhere."
metadata:
  version: "1"
  group: "Posty"
  title: "Trial Reels"
---

# Trial Reels

A Trial Reel is shown to people who don't follow the account first. If it does well it can be shared with
followers; if not, followers never see it.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Rules

- Instagram Reels only (`post_type: "short_video"`), not images, carousels or Stories.
- Instagram requires the account to have 200+ followers. Check with `get_follower_stats` (or `list_accounts`);
  under 200, Instagram refuses it: post a normal Reel instead.
- Two modes for `trial_reel`:
  - `manual`: the owner shares it with followers from the Instagram app when they like the results.
  - `auto`: Instagram shares it with followers itself if it performs well.

## 1. Pick the account and video

1. `list_accounts` with `platform: "instagram"`. With several Instagram accounts, ask which ones: `account_ids`
   is then required.
2. The video: a public URL goes through `upload_media_from_url`; a file the user has goes through
   `create_upload_link` (give them `upload_page`), then `get_upload` with the id once they say it's done, for the
   med_ id.

## 2. Caption

Use the user's caption, or write one in the brand voice from `smarty_get` (the `auto-captions` skill does this
for every network). `check_caption_length` with the text checks Instagram's limit.

## 3. Confirm, then post

Show: account, video, caption, hashtags, mode (manual or auto), and when (now, or a `schedule_at` time with
`timezone`). Ask whether to add autoblast (post it to the other networks only if it wins); if yes, switch to the
`trial-reel-autoblast` skill. Note that a workspace autoblast default may apply on its own: check
`autoblast_get_default`, and pass `autoblast_off: true` if the owner wants none.

On an explicit yes, call `create_post` with `platforms: ["instagram"]`, `media: [<med_ id>]`,
`post_type: "short_video"`, `content`, `trial_reel`, plus `account_ids`, `schedule_at`, `timezone`, `cover` or
`cover_timestamp_ms` as needed.

## 4. Confirm it

`get_post` with the post_ id: per-platform status and link. Tell them to check views in a day or two
(`get_post_analytics` or the `postanalytics` skill) and, in manual mode, to share it from the Instagram app if it
did well.
