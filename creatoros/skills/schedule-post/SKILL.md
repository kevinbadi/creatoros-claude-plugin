---
name: schedule-post
description: "Schedule a post to one or more networks (Instagram, TikTok, YouTube, Facebook, LinkedIn, X, Threads) at a set time, then list, move, edit or cancel scheduled posts. Use when the user says schedule this, post this tomorrow at 9, put this on my calendar, when should I post, move my post, or cancel a scheduled post. Uploads the media, suggests the best time from their own data, confirms the plan, and books it."
metadata:
  version: "1"
  group: "Posty"
  title: "Schedule Posts"
---

# Schedule Posts

Book a post for a set time on the networks the user picks, and manage what is already on the calendar.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Where it goes

`list_accounts`: the connected accounts and their platforms. If the user names a network that isn't connected,
offer `get_connect_link` for it and stop there. When a network has several connected accounts (an à la carte
plan with 5 Instagram accounts), ask which ones: `create_post` needs `account_ids` then.

`get_account_health` (no params) for anything that needs reconnecting before the post time. A post scheduled on a
broken account fails at publish time.

## 2. The media

- A public file URL (it must serve the file, not a page): `upload_media_from_url` with `url`, keep the `med_` id.
- A file the user has (attached, on their computer): `create_upload_link` (`filename`), give them `upload_page`,
  wait until they say it's done, then `get_upload` with `upload_id` for the `med_` id. Several files at once:
  `filenames`.
- Text only (X, Threads, LinkedIn, Facebook): no media needed.

Media rules: one video, or up to 10 images for a carousel. TikTok and YouTube need a video. Check the caption
with `check_caption_length` (`text`) when it goes to X (280) or Threads (500).

## 3. The time

If the user gave a time, use it and ask their timezone if it isn't clear. If not, call `get_best_time_to_post`
(optionally `platform` or `account_id`) and suggest the next slot from it. Say it comes from their own past
performance, and if it returns nothing (a new account) say so and suggest a normal time instead.

## 4. Confirm, then book

Show the plan: networks and accounts, the caption (first lines), the media, `post_type` if not obvious, the time
with its timezone. Ask for a yes. Then `create_post` with:

- `platforms`, `content`, `media`, `schedule_at` (ISO 8601), `timezone` (IANA, e.g. America/New_York; UTC if left out)
- `account_ids` where a network has several accounts
- `title` for YouTube, `cover` for videos, `hashtags` if they want them appended
- optional: `first_comment` for a link (see `/first-comment`), `collaborators` for an Instagram Collab
  (see `/collab-post`), `trial_reel` for an Instagram Reel

Then `get_post` with the returned `post_id` and show its per-platform status.

## 5. Manage the calendar

- See what's booked: `list_posts` with `status: "scheduled"` (and `from_date` / `to_date`, `platform`).
- Move or edit: `update_post` with `post_id` and the new `schedule_at` + `timezone`, `content`, `media` or
  `cover`. Show the change first.
- Post it right now: `update_post` with `publish_now: true`, after a yes.
- Cancel: `delete_post` with `post_id`, only after the user confirms (it won't go out).

## 6. Report

One line per post: networks, time in the user's timezone, status. Offer `/draft-post` to park ideas, or
`/post-everywhere` when one video should go to every network in its own shape.
